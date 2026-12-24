# Database

The application stores credentials in a local SQLite database at `DB_NAME`, defined in `app/config.py` as `Path("vault.db")`. The path is relative to the current working directory.

SQLite is accessed through Python's built-in `sqlite3` module. The database is initialized at CLI or GUI startup by `init_db()`.

## Schema

`init_db()` executes `SQL_CREATE_TABLE` from `app/database/queries.py`:

```sql
CREATE TABLE IF NOT EXISTS passwords(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    site TEXT NOT NULL,
    username TEXT NOT NULL,
    password TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

| Column | Type | Constraints / default | Stored content |
|:--|:--|:--|:--|
| `id` | `INTEGER` | Primary key, auto-increment | Numeric row identifier used by UI actions. |
| `site` | `TEXT` | `NOT NULL` | Site or service name in plaintext. |
| `username` | `TEXT` | `NOT NULL` | Username in plaintext. |
| `password` | `TEXT` | `NOT NULL` | Fernet token string, not plaintext. |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | SQLite's UTC creation timestamp. It is not changed by edits. |

Only `password` is encrypted. `site`, `username`, `id`, and `created_at` are plaintext metadata. There are no uniqueness constraints, indexes beyond the primary key, foreign keys, schema-version table, or migration mechanism in the codebase. `init_db()` only creates the table if it is absent.

## SQL operations

All statements live in `app/database/queries.py`. User-supplied values are passed as bound parameters (`?`), not interpolated into SQL.

| Constant | SQL behavior | Called by |
|:--|:--|:--|
| `SQL_CREATE_TABLE` | Creates `passwords` if missing. | `init_db()` |
| `SQL_INSERT_PASSWORD` | Inserts `site`, `username`, and encrypted `password`. | `Repository.add` |
| `SQL_SELECT_PASSWORDS` | Selects `id`, `site`, `username`, `created_at`, ordered by `id DESC`. | `Repository.get_all` |
| `SQL_SELECT_PASSWORD_BY_ID` | Selects `site`, `username`, `password` for one `id`. | `Repository.get_by_id` |
| `SQL_UPDATE_PASSWORD` | Replaces `site`, `username`, and encrypted `password` for one `id`. | `Repository.update` |
| `SQL_DELETE_PASSWORD` | Deletes one row by `id`. | `Repository.delete` |

### `Repository` behavior

`Repository` in `app/database/repository.py` exposes five methods:

| Method | Returns |
|:--|:--|
| `get_all()` | List of `(id, site, username, created_at)` tuples in descending ID order. |
| `get_by_id(entry_id)` | `(site, username, encrypted_password)` or `None` if no row matches. |
| `add(site, username, encrypted_password)` | `None`. |
| `update(entry_id, site, username, encrypted_password)` | `True` if at least one row was updated, otherwise `False`. |
| `delete(entry_id)` | `True` if at least one row was deleted, otherwise `False`. |

Each method uses `with db() as conn:`. The docstring of `Repository` describes this as opening a fresh connection for each call, but the implementation actually reuses the shared, persistent `_conn` managed by `app/database/connection.py`.

`PasswordService` wraps `Repository` for application use:

- `add` and `update` encrypt the password before writing.
- `list_all` returns repository summaries unchanged.
- `get_details` decrypts the password token and returns `(str(site), str(username), plaintext)`, or `None` for a missing row.
- A missing or tampered token raises `DecryptionError`; see [Security](security.md).

## Connection and transactions

`app/database/connection.py` manages a module-level connection through the `db()` context manager.

On the first `db()` call:

1. `_create_db_file()` pre-creates `vault.db` with owner-only mode (`0600`) when the path does not exist, using exclusive creation and no-follow flags where the platform provides them.
2. `_ensure_db_permissions()` attempts to restrict `vault.db`, `vault.db-wal`, and `vault.db-shm` to `0600`. This step only runs when `os.O_NOFOLLOW` and `os.fchmod` are available.
3. SQLite connects to the file.
4. The connection executes `PRAGMA journal_mode=WAL` and `PRAGMA synchronous=NORMAL`.
5. Permissions are checked again after WAL mode is enabled.

Permissions are best effort and POSIX-oriented; see [Security](security.md#file-permissions).

On every `with db()` block:

- Normal exit commits the transaction.
- Any exception triggers `rollback()` and is re-raised.
- The connection is not closed. It remains open for the process lifetime and is only closed by process exit (tests explicitly close and reset it).

WAL mode creates sidecar files while in use:

```text
vault.db
vault.db-wal   # write-ahead log, when present
vault.db-shm   # shared-memory index, when present
```

`synchronous=NORMAL` reduces disk synchronization compared with stricter modes, which is a performance/durability trade-off on power loss or crashes.

## Data files and version control

`.gitignore` excludes `vault.db`, `*.db`, `*.db-wal`, `*.db-shm`, and `secret.key` (among other patterns). Runtime vaults and keys should never be committed. Repository hygiene tests also assert that `vault.db` and `secret.key` are not present in the working tree.

## Inspecting a vault

With the application stopped and any SQLite client, inspect schema and metadata without reading password values:

```sql
.schema passwords
SELECT id, site, username, created_at FROM passwords ORDER BY id DESC;
```

With Python's standard library, from the directory containing `vault.db`:

```bash
python -c "import sqlite3; c = sqlite3.connect('vault.db'); print(c.execute('SELECT id, site, username, created_at FROM passwords ORDER BY id DESC').fetchall()); c.close()"
```

Do not edit the `password` column manually. It must contain a valid Fernet token produced with the current key; altering it causes `DecryptionError` when the GUI tries to view or edit that entry. Direct database edits also bypass application validation.

## Backup and recovery

The database alone is not sufficient to recover credentials. A consistent backup must preserve both the database state and the matching `secret.key`. See [Backup and recovery](security.md#backup-and-recovery) for the required scenarios and caveats.
