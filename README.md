# Password Manager

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](#requirements)
[![SQLite](https://img.shields.io/badge/Storage-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](docs/database.md)
[![Fernet](https://img.shields.io/badge/Encryption-Fernet-2E8B57?style=flat-square)](docs/security.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

A local password manager written in Python. Credentials are stored in SQLite and password values are encrypted with Fernet. The project provides a Rich-based terminal interface and a PyQt6 desktop interface that share the same vault, encryption, and service layers.

> **Security note:** Only password values are encrypted. Site names, usernames, IDs, and timestamps are stored in plaintext. The encryption key lives in a local `secret.key` file and is not protected by a master password. Losing the key makes existing passwords unrecoverable. See [Security](docs/security.md) before storing real credentials.

## Interfaces

| | CLI | GUI |
|:--|:--|:--|
| Entry point | `main.py` | `main_gui.py` |
| Dependencies | `requirements.txt` | `requirements-gui.txt` |
| Interface | Interactive Rich menu | PyQt6 desktop window |
| Credential actions | Add, list, edit, delete | Add, list, view password, edit, delete |
| Password generator | Prompt for length, optional clipboard copy with `pyperclip` | Length spinner (4–128), clipboard copy with Qt |
| Password visibility | List shows metadata only; no decrypted view | `View Password` shows the decrypted password for the selected row |

Both front ends read and write the same `vault.db` and `secret.key` paths when started from the same working directory.

## Quick start

```bash
git clone https://github.com/SMHO179/Password-Manager.git
cd Password-Manager

python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\Activate.ps1     # Windows PowerShell
```

Install the dependencies for the interface you want to use.

### CLI

```bash
pip install -r requirements.txt
python main.py
python main.py --version
```

### GUI

`requirements-gui.txt` includes the core dependencies and PyQt6.

```bash
pip install -r requirements-gui.txt
python main_gui.py
```

On first launch, the application creates `secret.key` and `vault.db` in the current working directory. `generate_key.py` is available for explicit key creation and refuses to overwrite an existing key.

The menu in the CLI and the three pages in the GUI cover adding credentials, managing stored entries, and generating passwords. See the interface guides for complete workflows, prompts, validation rules, and examples.

## Documentation

| Document | Contents |
|:--|:--|
| [Architecture](docs/architecture.md) | Entry points, module responsibilities, layer communication, and execution flows |
| [CLI Guide](docs/cli.md) | Menu options, prompts, editing/deleting behavior, generator, and example sessions |
| [GUI Guide](docs/gui.md) | Window layout, Add/Password List/Generator pages, dialogs, validation, and limitations |
| [Security](docs/security.md) | Fernet usage, key handling, file permissions, threat model, limitations, backup and recovery |
| [Database](docs/database.md) | SQLite schema, queries, repository behavior, connection settings, and inspection examples |
| [Development Guide](docs/development.md) | Environment setup, tests, CI workflows, and contribution guidelines |

## Requirements

- Python 3.10 or newer
- `pip`
- SQLite support through Python's standard library

Core dependencies are pinned in [requirements.txt](requirements.txt); the GUI adds PyQt6 in [requirements-gui.txt](requirements-gui.txt).

## Screenshots

| CLI | GUI |
|:--|:--|
| ![CLI](assets/main.png) | ![GUI](assets/main_gui.png) |

## Tests

The repository includes a pytest suite covering CLI flows, GUI integrity handling, key and database permissions, decryption integrity, terminal injection, and repository hygiene. GitHub Actions runs `python -m pytest` on pushes and pull requests using Ubuntu and Python 3.11–3.13, with GUI dependencies installed and PyQt6 import verified so GUI tests are not silently skipped.

Run the tests locally with:

```bash
pip install -r requirements-gui.txt pytest
python -m pytest
```

See [Development Guide](docs/development.md#running-tests) for test coverage details and environment caveats.

## Contributing

Contributions and bug reports are welcome. Create a branch from `main`, keep changes focused, add or update tests, and run the test suite before opening a pull request. Do not commit `secret.key`, `vault.db`, or real credentials.

## License

[MIT](LICENSE)
