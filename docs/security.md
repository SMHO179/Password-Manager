# Security

This document describes the security properties and limitations of Password Manager 1.5.0 as implemented in the repository. The application is a local credential store, not a multi-user service or a hardware-backed secrets manager.

## Summary of protections

| Asset | Protection |
|:--|:--|
| Password values | Encrypted with Fernet before insertion into SQLite; authenticated decryption detects tampering, corruption, truncation, or a mismatched key. |
| `site`, `username`, `id`, `created_at` | Stored and displayed in plaintext; not encrypted or authenticated. |
| Encryption key | Stored in a local `secret.key` file; reading uses no-follow/non-regular-file checks where the platform provides them, validates key format, and requests owner-only permissions. |
| Vault files | SQLite database file is not encrypted as a whole; best-effort `0600` permissions are applied on POSIX systems to the database and WAL/SHM sidecars. |
| Displayed vault data | Control/format characters are stripped before terminal or table display; CLI table cells additionally escape Rich markup. |

## Encryption

Fernet encryption is implemented in `app/crypto/encryption.py` using the pinned `cryptography` dependency.

- **Algorithm:** Fernet provides authenticated encryption using AES-128-CBC and HMAC-SHA256, with a fresh random IV per token and an authenticated timestamp.
- **Encrypted field:** Only the `password` value is passed to `encrypt_password()`. It is encoded to UTF-8, encrypted, and stored as a text token in `passwords.password`.
- **Metadata:** `site`, `username`, `id`, and `created_at` are not encrypted or included in the authenticated token. The SQLite file itself is not encrypted.
- **Initialization:** `init_fernet(key)` creates a module-level `Fernet` instance. Calling encryption or decryption before initialization raises `EncryptionError`.
- **Decryption checks:** `decrypt_password(token)` rejects a missing/non-string/empty token, then decrypts and decodes the result. Any `InvalidToken`, `ValueError`, or `TypeError` is converted into `DecryptionError`.
- **Failure behavior:** Authentication failure is never treated as an empty password. A tampered, truncated, corrupt, or differently encrypted token causes `DecryptionError`.

Because every successful encryption uses a fresh IV/token, updating a credential creates a new token. The old token is replaced in the row; the application does not keep history.

## Key management

Key handling is implemented in `app/crypto/key_manager.py`.

### Generation and loading

- `load_or_create_key()` reads the existing key when `KEY_FILE` exists as a path entry. If it does not exist, it creates a new key with `Fernet.generate_key()`.
- `_create_key_file()` opens the path with exclusive creation (`O_CREAT | O_EXCL`), sets owner-only mode `0600`, writes the key, calls `fsync()`, and removes the file if writing fails. It never overwrites an existing key.
- If another process creates the key concurrently between the existence check and creation, `load_or_create_key()` loads that file instead.
- `generate_key_file()` is the explicit standalone operation used by `generate_key.py`. It raises `KeyFileError` if the key path already exists or appears during generation.
- The key is validated by constructing `Fernet(key)`. Invalid content raises `KeyFileError`.

### File validation and permissions

When reading a key file, the logic:

1. Opens the path with `O_NOFOLLOW` and `O_CLOEXEC` where available.
2. Refuses the file if it is not a regular file, which rejects directories, FIFOs, and symlink targets on platforms supporting those flags.
3. Reads up to 512 bytes, strips whitespace, and validates the result as a Fernet key.
4. Restricts permissions on the opened descriptor using `fchmod` where available, otherwise `os.chmod`.

Missing permissions, symlinks, malformed content, and write failures raise `KeyFileError`. At CLI and GUI startup these are surfaced as a key/startup error and the process exits with status `1`.

**Platform note:** POSIX flags and mode bits do not have equivalent semantics on Windows. On Windows the code attempts its normal fallback permissions call, but it cannot provide Unix `0600` enforcement or `O_NOFOLLOW` guarantees. File protection there depends on the operating system account and ACL configuration.

### Important consequences

- The key is stored in plaintext in `secret.key`; it is not derived from a master password and is not kept in an OS keychain.
- The application does not detect that a newly generated key does not match an existing `vault.db`. If `secret.key` is missing, the next launch creates a new key; existing rows remain encrypted under the lost key and cannot be decrypted with the new one.
- There is no key-rotation or automatic re-encryption workflow. Running `generate_key.py` when a key exists is refused by design and must not be used to replace the key of an existing vault.

## File permissions

- **Key file:** Created with mode `0600` and re-restricted when read.
- **Database and sidecars:** `_create_db_file()` and `_ensure_db_permissions()` attempt `0600` on `vault.db`, `vault.db-wal`, and `vault.db-shm`. Hardening is skipped where the required POSIX calls are unavailable.
- **Runtime caveat:** Permissions are checked when the first connection is created and after WAL mode is enabled. This protects against other local accounts on a correctly configured POSIX system, but it does not protect data from the same user account, administrators, malware, or an attacker who copies the unlocked files.

The CLI never prints the key or stored passwords in listings. The password prompt is hidden. The password generator intentionally prints and may copy a newly generated password, and the GUI intentionally reveals a selected stored password on explicit request.

## Input handling and display safety

- **SQL:** All queries use bound parameters from `app/database/queries.py`; values are not formatted into SQL text.
- **CLI display:** `safe_display_text()` from `app/utils/helpers.py` strips C0/C1 control characters, Unicode format characters (`Cf`), and line/paragraph separators (`Zl`, `Zp`), then escapes Rich markup. This prevents vault text from injecting terminal escape sequences, Rich styles/links, or bidi display overrides.
- **GUI display:** Table cells pass through `strip_control_chars()` before being placed in `QTableWidgetItem`s. Non-numeric IDs are treated as invalid selections.
- **Validation scope:** Site, username, and password fields have no length/format policy beyond non-empty checks in the GUI. The CLI does not perform explicit trimming or format validation. Validation is not a security boundary for the contents of the vault.

## Threat model and limitations

The design protects mainly against offline disclosure of `vault.db` without the key, and against undetected modification of individual password tokens.

| Scenario | Outcome |
|:--|:--|
| Attacker obtains only `vault.db` | Password values are encrypted; `site`, `username`, `id`, and timestamps remain readable. |
| Attacker modifies/truncates a password token | Viewing or editing that entry in the GUI raises `DecryptionError` and shows an integrity warning. |
| Wrong key is loaded for an existing vault | Decryption of old tokens fails with `DecryptionError`. |
| `secret.key` is missing | Startup silently creates a new key. Old rows are not readable with it; no built-in recovery exists. |
| Attacker has both `vault.db` and `secret.key` | Password values can be decrypted. |
| Malware, keylogger, or same-user process | Can read the key, database, process memory, or clipboard; file permissions do not prevent this. |
| Attacker can write to `vault.db` | Can alter plaintext metadata, delete rows, or copy a valid token from one row into another. Tokens are not bound to a record's `id`, `site`, or `username`, and the database as a whole is not authenticated. |
| Clipboard monitoring | Generated passwords copied to the clipboard remain there until overwritten by the OS or another application. Neither front end clears the clipboard automatically. |
| Rollback to an older database backup | Not detected by the application. |

Additional limitations:

- No master password, key derivation function (KDF), OS credential-store integration, or two-factor unlock.
- No automatic screen lock, idle timeout, re-authentication, or per-action authorization.
- No memory zeroization; plaintext passwords and the key exist in Python memory and UI widgets. The GUI edit dialog decrypts and prefills the current password.
- No encrypted database file or encrypted metadata. Only password values are encrypted.
- No built-in backup, export/import, key rotation, audit log, or tamper-evident ledger.
- No security audit is documented in the repository. Treat this as a learning/small-project password manager, not a drop-in replacement for an audited secrets manager.

## Backup and recovery

There is no built-in backup or restore command. Because the database and key are separate files, both must be preserved together for a usable backup.

### What to back up

When the application is stopped, the data set can include:

```text
secret.key         # required to decrypt stored passwords
vault.db           # main SQLite database
vault.db-wal       # include if present
vault.db-shm       # include if present
```

Do not copy only `vault.db` while the application is running: recent transactions may still be in the WAL, so an independent copy of the main file may be incomplete or inconsistent. Stop the application first. If any sidecar files exist, keep them with the database as one snapshot, or use SQLite-aware backup tooling. Store backups on access-controlled media; if the key and vault are stored together, anyone who obtains the backup can decrypt the passwords.

### Restore procedure

1. Stop the application.
2. Place the matching `vault.db` snapshot (and its sidecars, if part of the snapshot) and the matching `secret.key` in the intended working directory.
3. Do not run `generate_key.py` and do not accept a newly generated key for that vault.
4. Start the application from that working directory and verify the entries.

### Recovery scenarios

- **Key lost or deleted:** `load_or_create_key()` creates a new key on the next launch, but tokens encrypted with the old key cannot be decrypted. Restore the original key from backup. If no copy exists, the passwords are unrecoverable.
- **Password token corrupted or tampered:** `DecryptionError` is shown as an integrity warning in the GUI when the affected entry is viewed or edited. Restore both files from a known-good snapshot; restoring only one file is insufficient.
- **Wrong key restored with an old database:** decryption fails with an integrity error. Restore the key that was used when that database snapshot was written.
- **Key compromised:** the application cannot re-encrypt the vault automatically. There is no built-in rotation feature, and generating a new key does not migrate existing entries.
