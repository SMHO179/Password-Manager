# Development Guide

This guide covers setting up a local development environment, running the application and tests, and contributing changes.

## Prerequisites

- Python 3.10 or newer. The Pylint and Pytest workflows run on Python 3.11, 3.12, and 3.13 on Ubuntu.
- Git, for cloning the repository and for the repository hygiene tests.
- SQLite is used through Python's built-in `sqlite3` module; no separate server is required.

## Environment setup

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/SMHO179/Password-Manager.git
cd Password-Manager
python -m venv .venv
```

Activate it:

```bash
# Linux / macOS
source .venv/bin/activate
```

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
# CLI only
pip install -r requirements.txt

# CLI + GUI
pip install -r requirements-gui.txt
```

Pinned runtime dependencies:

| Package | Version | Purpose |
|:--|:--|:--|
| `cryptography` | `50.0.2` | Fernet encryption and key validation |
| `rich` | `15.0.0` | CLI prompts, panels, and tables |
| `pyperclip` | `1.11.0` | CLI clipboard integration |
| `pyqt6` (from `requirements-gui.txt`) | `6.11.0` | PyQt6 desktop interface |

There is no development requirements file. Install `pytest` and `pylint` separately when needed. The project has no packaging configuration (`pyproject.toml` or `setup.py`); it is run from source.

## Running the application

From the repository root:

```bash
python main.py                 # CLI
python main.py --version       # CLI version only
python main_gui.py             # GUI
python generate_key.py         # Create a key only if none exists
```

`vault.db` and `secret.key` are resolved relative to the process working directory. Running the application from the repository root creates these ignored runtime files there. To keep them elsewhere, start the program with a different working directory, for example:

```bash
# Linux / macOS: run from a separate data directory
mkdir -p ../pm-data
cd ../pm-data
python /path/to/Password-Manager/main.py
```

```powershell
# Windows PowerShell: run from a separate data directory
New-Item -ItemType Directory -Force ..\pm-data | Out-Null
Set-Location ..\pm-data
python C:\path\to\Password-Manager\main.py
```

Use the same working directory for the CLI and GUI when they should share one vault and key.

## Running tests

The test suite uses `pytest`. Install test tooling and the GUI dependencies so GUI tests are collected instead of skipped:

```bash
pip install -r requirements-gui.txt pytest
python -m pytest
```

Useful targeted runs:

```bash
python -m pytest tests/test_end_to_end.py
python -m pytest tests/test_key_file_security.py tests/test_database_permissions.py
python -m pytest tests/test_gui.py
```

### Test suite overview

| File | Coverage |
|:--|:--|
| `tests/test_end_to_end.py` | Subprocess CLI startup/exit, key and database creation and permissions, CLI add/list output, malformed/symlinked key handling, service CRUD, encrypted-at-rest check. |
| `tests/test_key_file_security.py` | Key file permissions under permissive umasks, re-locking existing permissive keys, symlink/directory/FIFO refusal, malformed key errors, refusal to overwrite. |
| `tests/test_database_permissions.py` | `0600` permissions for new and existing databases and WAL/SHM sidecars under several umasks. |
| `tests/test_decryption_integrity.py` | Fernet roundtrip, tampered/truncated/garbage/wrong-key tokens, uninitialized cipher failure, end-to-end service integrity errors. |
| `tests/test_cli_flows.py` | Cancelling prompts, no secret echo, password generation length/alphabet/clamping. |
| `tests/test_gui.py` | Tampered-entry warnings on view/edit, non-numeric ID handling, control-character stripping, valid decryption. Requires PyQt6; skipped locally when it is unavailable, but GUI dependencies are installed and verified in CI. |
| `tests/test_terminal_injection.py` | Rich markup and ANSI/OSC injection handling, bidi override stripping, benign rows still rendering. |
| `tests/test_repo_hygiene.py` | No vault/key artifacts tracked, `.gitignore` coverage, no Fernet-key-shaped material in tracked files, no secret artifacts in the worktree. |

### Test caveats

- **GUI tests:** `tests/test_gui.py` calls `pytest.importorskip("PyQt6.QtWidgets")` and sets `QT_QPA_PLATFORM` to `offscreen` if it is not already set. Without PyQt6 the file is skipped locally. The Pytest workflow installs `requirements-gui.txt`, sets `QT_QPA_PLATFORM=offscreen`, and runs an explicit `PyQt6.QtWidgets` import check before pytest so a missing GUI dependency fails the job instead of silently skipping `test_gui.py`.
- **Fixtures:** `tests/conftest.py` redirects `KEY_FILE` and `DB_NAME` into pytest temporary directories so tests do not use a real vault or key. End-to-end tests run `main.py` with `cwd` set to a temporary directory.
- **Repository hygiene:** `tests/test_repo_hygiene.py` calls Git and expects a Git checkout. It also asserts that `vault.db`, `vault.db-wal`, `vault.db-shm`, and `secret.key` do not exist in the repository working tree. If you ran the app in the repository root, move or remove those ignored runtime files before running the suite.
- **Platform behavior:** Permission, symlink, and FIFO tests target POSIX semantics. `test_key_file_not_group_or_world_accessible` is explicitly skipped on `win32`; other permission-related tests are not platform-skipped, so Windows results can differ from Linux/macOS results. The CI test matrix therefore runs on `ubuntu-latest` only; Windows and macOS are not covered by the Pytest workflow.

## Linting and CI

The repository has four GitHub Actions workflows in `.github/workflows/`:

| Workflow | Trigger | What it does |
|:--|:--|:--|
| `pytest.yml` | `push`, `pull_request` | On Ubuntu (`ubuntu-latest`) with Python 3.11, 3.12, and 3.13, installs `requirements-gui.txt` and `pytest`, verifies `PyQt6.QtWidgets` can be imported, and runs `python -m pytest` with `QT_QPA_PLATFORM=offscreen`. |
| `pylint.yml` | `push`, `pull_request` | On Ubuntu with Python 3.11, 3.12, and 3.13, installs `requirements.txt` and `pylint`, then runs `pylint $(git ls-files '*.py')`. |
| `release.yml` | Tags matching `v*` | Creates a zip archive excluding `.git`, `.github`, `__pycache__`, and `.venv`, then creates a GitHub Release with generated notes and the archive attached. |
| `stale.yml` | Daily schedule (`28 5 * * *`) and manual dispatch | Marks inactive issues/PRs stale after 30 days and closes them after 7 more days. |

The Pytest workflow targets Linux/Ubuntu only, matching the POSIX expectations of the permission and symlink tests described above. `pytest` and `pylint` are installed by the workflows but are not pinned in the project requirement files.

Run the same checks locally before opening a pull request:

```bash
pip install -r requirements-gui.txt pytest
python -m pytest
pip install pylint
pylint $(git ls-files '*.py')
```

The Pylint command uses Bash syntax and matches the Pylint workflow.

## Contribution guidelines

1. Create a focused branch from `main`.
2. Keep changes consistent with the existing layer boundaries:
   - UI code belongs in `app/cli/*` or `main_gui.py`.
   - Credential orchestration belongs in `PasswordService`.
   - Encryption and key handling belong in `app/crypto/*`.
   - SQL stays in `app/database/queries.py` and database access in `Repository`.
3. Use bound SQL parameters for all values and keep display sanitization for untrusted vault data.
4. Add or update tests for behavior changes. Security-sensitive fixes should include regression tests, following the existing test modules.
5. Update the relevant file in `docs/` when behavior, schema, security properties, or setup steps change.
6. Run the tests and, when available, Pylint before submitting a pull request.

Do not commit `secret.key`, `vault.db`, their sidecars, or real credentials in tests, issues, or pull requests. Use the temporary fixtures in `tests/conftest.py` for test data.

## Documentation checks

The documentation uses relative Markdown links between files in the repository. When adding pages, keep filenames and link targets consistent with the actual source paths. There is no documentation build step or link-checker dependency configured in the repository.

## License

Contributions are accepted under the repository's [MIT License](../LICENSE).
