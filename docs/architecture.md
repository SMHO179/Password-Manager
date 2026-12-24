# Architecture

Password Manager is a local Python application with two front ends: a Rich-based terminal interface and a PyQt6 desktop interface. The current source defines `VERSION = "1.5.0"`. Both interfaces use the same service, encryption, and SQLite persistence layers.

## High-level structure

```text
CLI                                 GUI
main.py + app/cli/*                 main_gui.py
        │                                  │
        └────────────────┬─────────────────┘
                         ▼
                  PasswordService
                  │             │
                  ▼             ▼
          app/crypto/*      Repository
     (Fernet + key file)       │
                               ▼
                  app/database/* (SQLite)
                               │
                               ▼
                  vault.db (+ WAL/SHM sidecars)
```

The generator, strength checker, and clipboard helpers are called directly by the UI layers rather than through `PasswordService`:

- `app/services/password_generator.py` generates passwords.
- `app/utils/password_strength.py` rates and styles them for each front end.
- `app/utils/clipboard.py` is used by the CLI; the GUI uses Qt's clipboard API directly.

## Entry points

| Entry point | Purpose |
|:--|:--|
| `main.py` | Starts the CLI. Supports `--version`. |
| `main_gui.py` | Starts the PyQt6 GUI and contains its widgets, dialogs, and styles. |
| `generate_key.py` | Creates a key file only when one does not already exist. |

There is no separate `app/gui` implementation. `app/gui/__init__.py` is an empty package marker; the GUI code lives in `main_gui.py`.

### Startup sequence

Both main entry points follow the same initialization order:

1. Load an existing key with `load_or_create_key()` or create one atomically if the key path is absent.
2. Initialize the process-wide Fernet cipher with `init_fernet(key)`.
3. Create the `passwords` table if needed with `init_db()`.
4. Instantiate `Repository` and pass it to `PasswordService`.
5. Start either `menu(service)` or `MainWindow(service)`.

Details that differ by entry point:

- **CLI (`main.py`)**
  - If `--version` appears in `sys.argv`, `print_version()` prints the version and exits before any key or database access.
  - A new key is announced only when the key path did not exist before startup.
  - `KeyFileError` is printed as an encryption-key error and exits with status `1`. `KeyboardInterrupt` during startup or the menu prints a goodbye message.
  - Other runtime exceptions are not wrapped by the CLI.
- **GUI (`main_gui.py`)**
  - `KeyFileError` and `EncryptionError` during key loading/initialization are shown in a critical `Startup Error` dialog and exit with status `1`.
  - The GUI has no `--version` flag; the version is shown in the window title and sidebar.
- **Standalone key generator (`generate_key.py`)**
  - Exits with status `1` if `KEY_FILE` already exists or if key creation raises `KeyFileError`.
  - On success it prints the absolute key path.

### Working directory

`app/config.py` defines:

| Constant | Value | Meaning |
|:--|:--|:--|
| `VERSION` | `"1.5.0"` | Displayed version string |
| `DB_NAME` | `Path("vault.db")` | SQLite database path, relative to the process working directory |
| `KEY_FILE` | `Path("secret.key")` | Encryption key path, relative to the process working directory |
| `STYLE` | colour mapping | Shared Rich colour names used by CLI panels and menus |

Because both paths are relative, the directory from which the process is started determines which key and vault are used.

## Module responsibilities

| Path | Responsibility |
|:--|:--|
| `main.py` | CLI entry point: version flag, startup error handling, dependency wiring, and calling `menu(service)`. |
| `main_gui.py` | GUI entry point and all PyQt6 UI classes: `SidebarButton`, `AddPasswordWidget`, `PasswordListWidget`, `EditPasswordDialog`, `PasswordGeneratorWidget`, and `MainWindow`. |
| `generate_key.py` | Explicit key-file creation helper that refuses to overwrite an existing path. |
| `app/config.py` | Shared constants and Rich colour configuration. |
| `app/cli/__init__.py` | Creates the shared Rich `Console` instance as `console`. |
| `app/cli/menu.py` | Menu loop and handlers: `add_password`, `list_passwords`, `delete_password`, `edit_password`, `handle_generate_password`, `print_version`, `menu`. |
| `app/cli/prompts.py` | `prompt_or_back` (returns `None` when the user enters `b`) and `pause`. |
| `app/cli/panels.py` | `make_section_panel` for section headings. |
| `app/crypto/key_manager.py` | `load_or_create_key`, `generate_key_file`, validation and permission hardening for the key file, and `KeyFileError`. |
| `app/crypto/encryption.py` | Global Fernet initialization and password encryption/decryption: `init_fernet`, `encrypt_password`, `decrypt_password`, `EncryptionError`, `DecryptionError`. |
| `app/database/connection.py` | Shared SQLite connection, database file creation/permission hardening, WAL configuration, and the `db()` transaction context manager. |
| `app/database/queries.py` | SQL statement constants for schema creation and CRUD operations. |
| `app/database/repository.py` | `Repository`: executes the SQL statements and returns query results or affected-row booleans. |
| `app/services/password_service.py` | `PasswordService`: coordinates encryption/decryption with repository operations. |
| `app/services/password_generator.py` | `generate_password(length=16)`: generates passwords with `secrets.choice`, with a minimum length of 4. |
| `app/utils/password_strength.py` | `check_password_strength` for the CLI and `check_password_strength_gui` for Qt stylesheet object names. |
| `app/utils/helpers.py` | `strip_control_chars` removes control, format, and line/paragraph separator characters; `safe_display_text` also escapes Rich markup. |
| `app/utils/clipboard.py` | `copy_to_clipboard`: imports `pyperclip` at call time and returns `False` if the import fails. |
| `app/gui/__init__.py` | Empty package marker; no GUI logic. |

## Layer communication

### Service and persistence

`PasswordService` accepts an optional `Repository` in its constructor and creates one if omitted. Its responsibilities are:

- `add(site, username, plain_password)`: encrypts the password, then calls `Repository.add`.
- `list_all()`: returns repository summaries without decrypting anything.
- `delete(entry_id)` and `update(entry_id, site, username, plain_password)`: delegate to the repository; `update` encrypts the new password first.
- `get_details(entry_id)`: reads `(site, username, token)`, returns `None` when the row is missing, and otherwise returns `(str(site), str(username), decrypt_password(token))`.

`Repository` enters the `db()` context manager for each operation. The context manager reuses one module-level `sqlite3.Connection` and commits on normal exit or rolls back on an exception. SQL values are always supplied through `?` placeholders in `app/database/queries.py`.

### Encryption boundary

Passwords are encrypted only inside `PasswordService` via `encrypt_password` and decrypted only for `get_details` via `decrypt_password`. Raw passwords are never included in `list_all()` results, which select only `id`, `site`, `username`, and `created_at`. See [Security](security.md) for what is and is not protected.

### Front-end boundaries

- **CLI:** calls `PasswordService` for add, list, edit, and delete; it does not call `get_details` and has no decrypted-password viewer. It calls generator, strength, and clipboard helpers directly.
- **GUI:** calls `PasswordService` for all credential operations, including `get_details` for the View Password action and for prefilling the edit dialog. It calls the generator and strength helpers directly and copies generated passwords through `QApplication.clipboard()`.

## Typical execution flows

### Adding a credential

```text
User input
  -> UI collects site, username, password
  -> PasswordService.add()
  -> encrypt_password() creates a Fernet token string
  -> Repository.add() executes SQL_INSERT_PASSWORD
  -> db() commits
  -> SQLite stores the row in passwords
```

### Viewing a credential (GUI only)

```text
Selected row ID
  -> PasswordService.get_details(id)
  -> Repository.get_by_id(id)
  -> decrypt_password(token)
       ├─ valid token and matching key -> plaintext shown in dialog
       └─ tampered/corrupt token or wrong key -> DecryptionError shown as integrity warning
```

### Listing credentials

`PasswordService.list_all()` calls `Repository.get_all()`, which executes `SQL_SELECT_PASSWORDS` ordered by `id DESC`. Both interfaces display ID, site, username, and creation time only; no password column is read or decrypted.

## Runtime state and error types

- `app.crypto.encryption` keeps the active `Fernet` instance in the module-level `_fernet` variable. Operations before `init_fernet()` raise `EncryptionError`.
- `app.database.connection` keeps the active connection in `_conn`. There is no application-level close operation; the connection lasts for the process lifetime.
- `KeyFileError` covers missing/unusable key paths, invalid key content, and permission/write failures while creating or reading the key.
- `EncryptionError` covers an uninitialized cipher or an invalid key passed to `init_fernet`.
- `DecryptionError` subclasses `EncryptionError` and signals a failed authentication/decryption attempt.
- SQLite and other operating-system errors are not translated into application-specific exceptions.

For interface-specific behavior see [CLI](cli.md) and [GUI](gui.md).
