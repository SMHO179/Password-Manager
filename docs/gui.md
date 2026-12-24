# GUI Guide

The graphical interface is a PyQt6 application implemented in `main_gui.py`. It shares the encryption, service, and database layers with the CLI.

## Requirements and startup

Install the GUI requirements (core dependencies plus PyQt6):

```bash
pip install -r requirements-gui.txt
python main_gui.py
```

The window title is `Password Manager v1.5.0`, and the sidebar shows the version. The minimum window size is 900×600.

Startup behavior:

- Creates `secret.key` and `vault.db` in the current working directory if absent.
- Shows a critical `Startup Error` dialog and exits with status `1` if `load_or_create_key()` raises `KeyFileError` or `init_fernet()` raises `EncryptionError`.
- Database initialization errors are not caught by that startup handler.

There is no login, master-password, or unlock screen. Opening the application opens the vault with the key file found at the configured path.

## Window layout

The main window has three parts:

- **Left sidebar:** navigation buttons for the three pages.
- **Center stack:** the selected page.
- **Status bar:** temporary status messages, shown for five seconds with `showMessage(message, 5000)`.

| Sidebar button | Page | Contents |
|:--|:--|:--|
| `Add Password` | `AddPasswordWidget` | Form for a new credential |
| `Password List` | `PasswordListWidget` | Vault table and view/edit/delete actions |
| `Generator` | `PasswordGeneratorWidget` | Random password generator and clipboard copy |

The application starts on the Add Password page. Selecting `Password List` reloads the table from the database. The initial status is `Ready`.

## Add Password page

The form contains:

| Field | Behavior |
|:--|:--|
| `Site` | Text input; example placeholder `e.g., github.com`. |
| `Username` | Text input; example placeholder `e.g., john@example.com`. |
| `Password` | Masked input with a `Show password` checkbox. |
| Strength label | Updates as the password text changes; blank when the password field is empty. |

Controls:

- **Save Password:** trims leading/trailing whitespace from site and username, reads the password as entered, and requires all three values to be non-empty. If any value is empty, a `Validation Error` warning with `All fields are required.` is shown and nothing is saved. Otherwise it calls `PasswordService.add()`, clears the form, and shows `Password saved successfully` in the status bar.
- **Clear:** clears site, username, password, and the strength label.
- **Show password:** switches the password field between masked and normal echo mode.

The strength label uses four levels from `check_password_strength_gui()`: `Weak`, `Medium`, `Strong`, and `Very Strong`, with corresponding colour styles.

## Password List page

The table has four read-only columns:

```text
ID | Site | Username | Created
```

Rows are loaded with `service.list_all()`, ordered by descending ID. The table allows selecting one full row at a time and cannot be edited inline. Cells are passed through `strip_control_chars()` before display. The status bar reports `Loaded N password(s)`.

Controls:

- **Refresh:** reloads all rows from the database.
- **View Password:** decrypts the selected credential with `service.get_details()` and shows a `Password Details` message box containing site, username, and the plaintext password. The plaintext is shown in the dialog; this page has no separate copy button.
- **Edit:** decrypts the selected entry and opens the edit dialog prefilled with its current site, username, and password.
- **Delete:** asks for confirmation in a `Confirm Delete` dialog with `Yes`/`No`; `No` is the default. Choosing `Yes` deletes the row, reloads the table, and shows `Password deleted`.

If no row is selected, or the selected row has no numeric ID, View, Edit, and Delete show a `No Selection` information dialog and do not continue.

### Decryption errors

View Password and Edit catch `DecryptionError` and show a `Vault Integrity Error` warning explaining that the entry could not be decrypted because it may have been tampered with, corrupted, or encrypted with a different key. No plaintext is shown and the edit dialog does not open.

## Edit Password dialog

`EditPasswordDialog` is a modal dialog opened from the Password List page. It contains:

- Prefilled `Site`, `Username`, and masked `Password` fields.
- A `Show password` checkbox.
- A live strength label that is initialized from the current password.
- **Save Changes:** applies the same non-empty validation as the Add form (site and username trimmed, password required), calls `service.update()`, and closes the dialog as accepted. The Password List page then reloads its rows and shows `Password updated successfully` in the status bar.
- **Cancel:** closes the dialog without saving.

Editing does not change the row's ID or creation timestamp. Saving re-encrypts the password with a new Fernet token.

## Generator page

The generator is local to the page and does not save anything to the vault.

| Control | Behavior |
|:--|:--|
| `Password Length:` spinner | Range `4` to `128`; default `16`. |
| `Generate` | Calls `generate_password(length)`, displays the result in a selectable, wrapping label, updates the strength label, and shows `Password generated` in the status bar. |
| `Copy to Clipboard` | Copies the displayed generated password using `QApplication.clipboard().setText()` and shows `Password copied to clipboard`. It does nothing while the placeholder `Click 'Generate' to create a password` is displayed. |

The generated password is not automatically added to the vault. The clipboard is not cleared automatically, and there is no timer or background cleanup.

## Not available in the current GUI

The following capabilities are not implemented in the current source:

- Master-password unlock, lock button, or automatic lock.
- Search, filtering, or user-controlled column sorting.
- Copying a stored password from the Password Details dialog.
- Automatic clipboard clearing.
- Import/export, backup/restore, or key rotation.
- Viewing or editing the key path and database path from the interface.

For security implications see [Security](security.md).
