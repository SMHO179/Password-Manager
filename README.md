# 🔐 Password Manager

<p align="center">
  <strong>A simple, local-first password manager built with Python.</strong>
  <br />
  Manage your credentials through a rich terminal interface or a native desktop GUI.
</p>

<p align="center">
  <a href="https://github.com/SMHO179/Password-Manager/stargazers">
    <img src="https://img.shields.io/github/stars/SMHO179/Password-Manager?style=flat-square&logo=github&label=Stars" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/SMHO179/Password-Manager/network/members">
    <img src="https://img.shields.io/github/forks/SMHO179/Password-Manager?style=flat-square&logo=github&label=Forks" alt="GitHub Forks" />
  </a>
  <a href="https://github.com/SMHO179/Password-Manager/issues">
    <img src="https://img.shields.io/github/issues/SMHO179/Password-Manager?style=flat-square&label=Issues" alt="Issues" />
  </a>
  <img src="https://img.shields.io/github/license/SMHO179/Password-Manager?style=flat-square&label=License" alt="License" />
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Encryption-Fernet-2E8B57?style=flat-square" alt="Fernet" />
  <img src="https://img.shields.io/badge/CLI-Rich-000000?style=flat-square" alt="Rich" />
  <img src="https://img.shields.io/badge/GUI-PyQt6-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PyQt6" />
</p>

---

## Overview

**Password Manager** is a lightweight credential management application written in Python.

It provides two ways to interact with your password vault:

- **CLI:** An interactive terminal interface powered by [Rich](https://github.com/Textualize/rich).
- **GUI:** A desktop application built with [PyQt6](https://www.riverbankcomputing.com/software/pyqt/).

Credentials are encrypted using Fernet before being stored in a local SQLite database. The application generates and manages its own encryption key.

## Screenshots

### Terminal Interface

<p align="center">
  <img src="assets/main.png" alt="Password Manager CLI" width="850" />
</p>

### Desktop Interface

<p align="center">
  <img src="assets/main_gui.png" alt="Password Manager GUI" width="850" />
</p>

---

## Features

| Feature | Description |
|:--|:--|
| 🔒 Encrypted Storage | Encrypts stored passwords using Fernet authenticated encryption. |
| 🖥️ Dual Interface | Use either the Rich-powered CLI or PyQt6 desktop application. |
| 🎲 Password Generator | Generate cryptographically secure random passwords. |
| 📊 Password Strength | Evaluate password strength with four rating levels. |
| 📋 Clipboard Support | Copy generated passwords to your clipboard. |
| 🗂️ Credential Management | Add, view, edit, list and delete saved credentials. |
| 🛡️ Key Protection | Restricts encryption key file permissions on Unix-like systems. |
| 💾 Local Database | Store encrypted credentials in a SQLite database. |

---

## Tech Stack

| Technology | Purpose |
|:--|:--|
| Python 3.10+ | Core application |
| SQLite | Local data storage |
| Cryptography / Fernet | Authenticated encryption |
| Rich | Terminal interface |
| PyQt6 | Desktop GUI |
| Pyperclip | Clipboard integration |

---

## Getting Started

### Requirements

- Python 3.10 or newer
- pip
- SQLite3 (included with Python)

### 1. Clone the repository

```bash
git clone https://github.com/SMHO179/Password-Manager.git
cd Password-Manager
```

### 2. Create a virtual environment

**Linux / macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

Choose the dependencies for your preferred interface.

**CLI**

```bash
pip install -r requirements.txt
```

**GUI**

```bash
pip install -r requirements-gui.txt
```

---

## Usage

### Command Line Interface

Launch the terminal application:

```bash
python main.py
```

Display the application version:

```bash
python main.py --version
```

The interactive menu provides access to:

1. Add a credential
2. List saved credentials
3. Delete a credential
4. Edit an existing credential
5. Generate a password
6. Exit

### Desktop GUI

Launch the graphical application:

```bash
python main_gui.py
```

The GUI provides dedicated sections for adding credentials, managing the vault and generating passwords.

---

## Project Structure

```text
Password-Manager/
│
├── app/
│   ├── cli/                 # Terminal interface
│   │   ├── menu.py
│   │   ├── panels.py
│   │   └── prompts.py
│   │
│   ├── crypto/               # Encryption and key management
│   │   ├── encryption.py
│   │   └── key_manager.py
│   │
│   ├── database/             # SQLite database layer
│   │   ├── connection.py
│   │   ├── queries.py
│   │   └── repository.py
│   │
│   ├── services/             # Application business logic
│   │   ├── password_generator.py
│   │   └── password_service.py
│   │
│   ├── utils/                # Shared utilities
│   │   ├── clipboard.py
│   │   ├── helpers.py
│   │   └── password_strength.py
│   │
│   └── config.py
│
├── assets/                   # README screenshots
├── tests/                    # Automated tests
│
├── main.py                   # CLI entry point
├── main_gui.py               # GUI entry point
├── generate_key.py           # Encryption key generator
│
├── requirements.txt
├── requirements-gui.txt
├── .gitignore
└── LICENSE
```

---

## Configuration

Application settings are defined in `app/config.py`.

| Constant | Description |
|:--|:--|
| `VERSION` | Application version |
| `DB_NAME` | SQLite database location |
| `KEY_FILE` | Encryption key location |
| `STYLE` | Rich terminal color configuration |

You can modify these values to customize the application's defaults.

---

## Running Tests

The project includes automated tests for application behavior, database permissions, encryption integrity, key file security and CLI/GUI flows.

Install the GUI dependencies and pytest:

```bash
pip install -r requirements-gui.txt pytest
```

Run the test suite:

```bash
python -m pytest
```

---

## Security

Security is an important part of this project. However, this application should not be considered a professionally audited password manager.

A few important considerations:

- **Encryption:** Stored passwords are encrypted using Fernet authenticated encryption.
- **Key storage:** The encryption key is stored locally in `secret.key`.
- **Key permissions:** On Unix-like systems, the key file is restricted to owner-only access (`0600`).
- **Backups:** Keep a secure backup of your encryption key. Without it, existing encrypted credentials cannot be recovered.
- **Git protection:** The encryption key and database are excluded from version control through `.gitignore`.

> [!CAUTION]
> The encryption key is stored separately from the encrypted database, but both files may reside on the same machine. Anyone who obtains both files may be able to access the stored credentials. Keep your key protected and never commit it to a public repository.

> [!IMPORTANT]
> `generate_key.py` does not overwrite an existing key. The application automatically creates a key on first launch if one does not already exist. Never replace or delete an existing key if you need access to your current vault.

---

## Contributing

Contributions, bug reports and feature suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run the test suite.
5. Open a pull request.

For bugs and suggestions, feel free to use [GitHub Issues](https://github.com/SMHO179/Password-Manager/issues).

---

## License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">
  <sub>Built with Python and a focus on simplicity.</sub>
  <br />
  <a href="https://github.com/SMHO179/Password-Manager">GitHub Repository</a>
</p>
