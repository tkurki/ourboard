# Plan: Add SQLite3 Support Alongside PostgreSQL

## 1. Overview

The goal is to allow ourboard to run with **either** PostgreSQL (existing) or SQLite3 as the database backend, selectable via environment variable. SQLite3 is attractive for single-instance / self-hosted / development deployments that don't want to depend on an external PostgreSQL server.

---

## 2. Current State Analysis

### 2.1 Files That Directly Use the Database

| File | Role |
|------|------|
| `backend/src/db.ts` | Connection pool, migrations, `withDBClient`, `inTransaction` |
| `backend/src/board-store.ts` | All board CRUD, history streaming, snapshots |
| `backend/src/user-store.ts` | User + user↔board association |
| `backend/src/compact-history.ts` | History compaction (row-level locking) |
| `backend/src/board-state.ts` | Uses `inTransaction` for saving events |
| `backend/src/board-yjs-server.ts` | Uses `withDBClient` for CRDT updates |
| `backend/src/server.ts` | Calls `initDB()` |
| `backend/src/api/board-history-get.ts` | Uses `withDBClient` for history streaming |

### 2.2 PostgreSQL-Specific Features in Use

| Feature | Location | SQLite3 Equivalent / Workaround |
|---------|----------|-------------------------------|
| **`JSONB` column type** | `board.content`, `board_event.events` | `TEXT` (store as JSON string); use `json()` in SQLite 3.38+ or handle in app layer |
| **`jsonb_set`, `jsonb_agg`, `jsonb_build_object`, `jsonb_strip_nulls`, `jsonb_array_elements`** | `board-store.ts` `selectBoardQuery` | Build in application code instead of SQL |
| **`json_build_object` / `->>` / `->` operators** | Migrations 003, 004 | Only needed in migration; can skip for fresh SQLite DBs |
| **`BYTEA` column type** | `board_event.crdt_update` | `BLOB` |
| **`ON CONFLICT ... DO UPDATE`** (upsert) | `user-store.ts` | `INSERT OR REPLACE` or `ON CONFLICT` (supported in SQLite 3.24+) |
| **`SELECT ... FOR UPDATE`** (row-level locking) | `compact-history.ts` | Not needed — SQLite uses DB-level locking; use `BEGIN EXCLUSIVE` |
| **`LISTEN / NOTIFY`** | `db.ts` `initDB` return value | Not used by any consumer currently; skip for SQLite or use polling |
| **`pg-query-stream` (`QueryStream`)** | `board-store.ts` streaming history | Use `db.each()` from `better-sqlite3` or iterate over `stmt.iterate()` |
| **Connection pooling (`pg.Pool`)** | `db.ts` | Not needed for SQLite (single file, in-process) |
| **`node-pg-migrate`** | `db.ts` | Use a custom lightweight migrator or `better-sqlite3-migrate` |
| **`SET SESSION CHARACTERISTICS AS TRANSACTION READ ONLY/WRITE`** | `db.ts` | Not applicable to SQLite; omit |
| **`CREATE EXTENSION IF NOT EXISTS "uuid-ossp"`** | Migration 005 | Not needed — generate UUIDs in application code (already using `uuid` npm package) |
| **Parameterized queries with `$1, $2, ...`** | Everywhere | SQLite uses `?` positional params or `:name` / `@name` named params |
| **`TIMESTAMP` column with `DEFAULT now()`** | Migrations | `TEXT` or `INTEGER` with `DEFAULT (datetime('now'))` |
| **`BOOLEAN` column** | `board.public_read/write` | SQLite stores as `INTEGER` (0/1); works transparently |
| **`CHECK` constraint** | Migration 008 | Supported in SQLite |
| **`CREATE INDEX`** | Migration 009 | Supported in SQLite |

---

## 3. Architectural Approach

### 3.1 Database Abstraction Layer

Introduce a **`DbAdapter` interface** in a new file `backend/src/db-adapter.ts` that abstracts the two key functions (`withDBClient`, `inTransaction`) and the client interface:

```typescript
// Unified client interface used by store code
export interface DbClient {
  query(text: string, params?: any[]): Promise<{ rows: any[]; rowCount: number }>
  queryStream?(text: string, params: any[], onRow: (row: any) => void): Promise<void>
}

export interface DbAdapter {
  init(backendDir?: string): Promise<DbInitResult>
  withClient<T>(f: (client: DbClient) => Promise<T>): Promise<T>
  inTransaction<T>(f: (client: DbClient) => Promise<T>): Promise<T>
  close(): void
}

export type DbInitResult = {
  onEvent?: (eventNames: string[], cb: (n: any) => any) => void
}
```

### 3.2 Two Implementations

- **`backend/src/db-postgres.ts`** — Extracts existing `pg.Pool` logic into the `DbAdapter` interface. Minimal changes.
- **`backend/src/db-sqlite.ts`** — Implements `DbAdapter` using [`better-sqlite3`](https://github.com/WiseLibs/better-sqlite3) (synchronous, fast, well-maintained).

### 3.3 Adapter Selection

In `backend/src/db.ts`, select the adapter based on an environment variable:

```typescript
const DB_BACKEND = process.env.DB_BACKEND || (process.env.DATABASE_URL ? "postgres" : "sqlite")
```

If `DATABASE_URL` is set, default to PostgreSQL. Otherwise default to SQLite (stored at e.g. `./data/ourboard.db`).

---

## 4. Implementation Steps

### Phase 1: Introduce the Abstraction (no behavior change)

1. **Create `DbAdapter` interface** (`backend/src/db-adapter.ts`)  
   Define `DbClient`, `DbAdapter`, `DbInitResult`.

2. **Create `db-postgres.ts`**  
   Move the current `pg.Pool` logic from `db.ts` into a class implementing `DbAdapter`.

3. **Refactor `db.ts`** to be a thin dispatcher:
   - Reads `DB_BACKEND` env var
   - Instantiates the appropriate adapter
   - Re-exports `withDBClient`, `inTransaction`, `initDB`, `closeConnectionPool` delegating to the adapter

4. **Normalize the query interface** across call sites:
   - The `PoolClient` type from `pg` is used directly in `board-store.ts`, `compact-history.ts`, `user-store.ts`. Replace with `DbClient`.
   - This is the most pervasive change — every function signature that takes `PoolClient` must change to `DbClient`.

5. **Move the `selectBoardQuery`** complex JSONB SQL from the database layer into application code:
   - Fetch the raw `board` row and `board_access` rows separately
   - Assemble the `accessPolicy` object in TypeScript
   - This removes the dependency on `jsonb_set`, `jsonb_agg`, `json_build_object`, etc.

6. **Replace `QueryStream`** usage with the `DbClient.queryStream()` abstraction:
   - PostgreSQL adapter: implement using `pg-query-stream` as today
   - SQLite adapter: implement using `stmt.iterate()` from `better-sqlite3`

7. **Verify all tests still pass** (existing integration and unit tests).

### Phase 2: Add SQLite Backend

8. **Add `better-sqlite3` dependency**  
   ```
   npm install better-sqlite3
   npm install -D @types/better-sqlite3
   ```

9. **Create `db-sqlite.ts`** implementing `DbAdapter`:
   - **Connection**: Open a single `better-sqlite3` database file
   - **`withClient`**: Since SQLite is in-process, just pass through a wrapper around the db instance
   - **`inTransaction`**: Use `db.transaction()` from `better-sqlite3` (wraps in `BEGIN`/`COMMIT`/`ROLLBACK`)
   - **Query param translation**: Convert `$1, $2, ...` style to `?` positional params in the `DbClient.query()` wrapper. This is a straightforward regex replacement at the adapter level, so **no call-site changes** are needed.
   - **`queryStream`**: Implement using `stmt.iterate()` which yields rows lazily
   - **LISTEN/NOTIFY**: Return a no-op from `init()` (not currently consumed anyway)
   - **Row-level locking** (`SELECT ... FOR UPDATE`): Ignore; SQLite's `BEGIN EXCLUSIVE` handles concurrency at the DB level
   - **JSONB columns**: Store as `TEXT`; serialize/deserialize JSON at the adapter boundary

10. **Create SQLite migrations** (`backend/migrations-sqlite/`):
    Write equivalent schema DDL for SQLite. Since SQLite `ALTER TABLE` is limited, create the final schema directly in one migration:

    ```sql
    CREATE TABLE IF NOT EXISTS board (
      id TEXT PRIMARY KEY,
      name TEXT NOT NULL,
      content TEXT NOT NULL,  -- JSON
      ws_host TEXT,
      created_at TEXT DEFAULT (datetime('now')),
      public_read INTEGER,   -- boolean
      public_write INTEGER   -- boolean
    );

    CREATE TABLE IF NOT EXISTS board_event (
      board_id TEXT NOT NULL REFERENCES board(id),
      first_serial INTEGER,
      last_serial INTEGER NOT NULL,
      events TEXT,            -- JSON
      crdt_update BLOB,
      saved_at TEXT DEFAULT (datetime('now')),
      CHECK (crdt_update IS NOT NULL OR first_serial IS NOT NULL)
    );
    CREATE INDEX IF NOT EXISTS board_event_board_index ON board_event(board_id);

    CREATE TABLE IF NOT EXISTS board_access (
      board_id TEXT NOT NULL REFERENCES board(id),
      domain TEXT,
      email TEXT,
      access TEXT
    );

    CREATE TABLE IF NOT EXISTS board_api_token (
      board_id TEXT REFERENCES board(id),
      token TEXT NOT NULL
    );

    CREATE TABLE IF NOT EXISTS app_user (
      id TEXT PRIMARY KEY,
      email TEXT NOT NULL UNIQUE
    );

    CREATE TABLE IF NOT EXISTS user_board (
      user_id TEXT REFERENCES app_user(id),
      board_id TEXT REFERENCES board(id),
      last_opened TEXT NOT NULL,
      PRIMARY KEY (user_id, board_id)
    );
    ```

11. **Implement a simple migration runner for SQLite**:
    - Track applied migrations in a `_migrations` table
    - Run `.sql` files in order
    - Can be ~30 lines of code using `better-sqlite3`

### Phase 3: Compatibility Fixes

12. **Handle JSON serialization/deserialization**:
    - PostgreSQL auto-parses JSONB → JS objects. SQLite stores TEXT.
    - In the SQLite adapter's `query()` method, detect known JSON columns (`content`, `events`) and `JSON.parse()` them before returning rows.
    - Alternatively, wrap the result rows with a column-type-aware deserializer.

13. **Handle `ON CONFLICT` upsert** in `user-store.ts`:
    - SQLite 3.24+ supports `ON CONFLICT` with identical syntax — likely works as-is.
    - Verify and test.

14. **Handle `SELECT ... FOR UPDATE`** in `compact-history.ts`:
    - In the SQLite adapter, strip `FOR UPDATE` from queries (no-op since SQLite locks the whole DB in a write transaction).
    - Or: use `BEGIN EXCLUSIVE` in the `inTransaction` call when a write is expected.

15. **Handle `DELETE ... WHERE x IN (...)`** in `compact-history.ts`:
    - Works identically in SQLite. No change needed.

16. **Handle `TIMESTAMP` / `Date` conversion**:
    - PostgreSQL returns `Date` objects for timestamp columns. SQLite returns strings.
    - In the SQLite adapter, parse date strings into `Date` objects for columns like `saved_at` and `last_opened`.

### Phase 4: Testing & Documentation

17. **Add SQLite-specific integration tests**:
    - Use an in-memory SQLite database (`:memory:`) for fast tests
    - Mirror the existing test scenarios

18. **Update `docker-compose.yaml`**:
    - Add a profile/variant for running without PostgreSQL (SQLite mode)

19. **Update `README.md`** with:
    - How to select SQLite vs PostgreSQL (`DB_BACKEND` env var)
    - SQLite data file location (`SQLITE_PATH` env var, default `./data/ourboard.db`)
    - Limitations of SQLite mode (single-instance only, no LISTEN/NOTIFY for multi-server)

20. **Update CI** to run tests against both backends.

---

## 5. Key Design Decisions

| Decision | Recommendation | Rationale |
|----------|---------------|-----------|
| SQLite library | `better-sqlite3` | Synchronous API is simpler, faster, well-typed. Avoids callback complexity. |
| Param style translation | Adapter-level `$N` → `?` rewriting | Zero changes needed at call sites |
| JSONB handling | Application-level assembly | Removes complex PG-specific SQL; simpler for both backends |
| Migration strategy | Separate migration directories per backend | SQLite migrations can be a single "create schema" file; PG keeps its incremental history |
| Row-level locking | `BEGIN EXCLUSIVE` for SQLite | Sufficient for single-instance use |
| Streaming | `stmt.iterate()` wrapper | Gives same chunked-processing behavior as `pg-query-stream` |

---

## 6. Files to Create

| File | Purpose |
|------|---------|
| `backend/src/db-adapter.ts` | `DbAdapter` and `DbClient` interfaces |
| `backend/src/db-postgres.ts` | PostgreSQL implementation of `DbAdapter` |
| `backend/src/db-sqlite.ts` | SQLite implementation of `DbAdapter` |
| `backend/migrations-sqlite/001_init.sql` | SQLite schema (single file, final state) |

## 7. Files to Modify

| File | Change |
|------|--------|
| `backend/src/db.ts` | Refactor to dispatch between PG and SQLite adapters |
| `backend/src/board-store.ts` | Replace `PoolClient` with `DbClient`; refactor `selectBoardQuery` to remove JSONB functions; replace `QueryStream` with `queryStream()` abstraction |
| `backend/src/user-store.ts` | Replace `PoolClient` type import |
| `backend/src/compact-history.ts` | Replace `PoolClient`; handle `FOR UPDATE` abstraction |
| `backend/src/board-state.ts` | No direct changes needed (uses `inTransaction` from `db.ts`) |
| `backend/src/board-yjs-server.ts` | No direct changes needed (uses `withDBClient` from `db.ts`) |
| `backend/src/server.ts` | No changes needed (calls `initDB()`) |
| `backend/src/api/board-history-get.ts` | No direct changes needed (uses `withDBClient`) |
| `backend/package.json` | Add `better-sqlite3` + `@types/better-sqlite3` |

---

## 8. Risk Assessment

| Risk | Mitigation |
|------|-----------|
| **SQLite concurrency limits** | Document that SQLite mode is single-instance only. Use WAL mode for better read concurrency. |
| **JSON column performance** | Board content is typically fetched by PK; no complex JSON queries needed after removing `selectBoardQuery` JSONB assembly. |
| **Data migration PG→SQLite** | Out of scope for initial implementation. Can add an export/import tool later. |
| **`better-sqlite3` native build** | Requires node-gyp / C++ toolchain. Document in README. Pre-built binaries exist for most platforms. |
| **Subtle SQL dialect differences** | Comprehensive integration tests against both backends. |

---

## 9. Estimated Effort

| Phase | Effort |
|-------|--------|
| Phase 1: Abstraction layer + refactor | ~2-3 days |
| Phase 2: SQLite implementation | ~1-2 days |
| Phase 3: Compatibility fixes | ~1 day |
| Phase 4: Testing & docs | ~1-2 days |
| **Total** | **~5-8 days** |
