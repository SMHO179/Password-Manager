# CLI Guide

The command-line interface is started with `main.py` and uses Rich for prompts, tables, panels, and messages.

## Requirements and startup

Install the core dependencies from the repository root:

```bash
pip install -r requirements.txt
python main.py
```

The CLI uses the current working directory for runtime files:

- `secret.key` — encryption key, created automatically if absent.
- `vault.db` — SQLite vault, created automatically if absent.

On first launch the key and database are created. If an existing key path is invalid, unreadable, a symlink/non-regular file, or contains malformed key data, the CLI prints an encryption-key error and exits with status `1`. Database errors and runtime errors after startup are not wrapped in a friendly error handler.

Show the version without opening the vault or touching the key:

```bash
$ python main.py --version
Password Manager v1.5.0
```

`--version` is detected as a literal argument in `sys.argv`; the CLI does not use a subcommand parser.

## Main menu

After startup, the menu loops until option `6` is selected:

| Option | Action | Handler |
|:--|:--|:--|
| `1` | Add password | `add_password(service)` |
| `2` | List passwords | `list_passwords(service)` |
| `3` | Delete password | `delete_password(service)` |
| `4` | Edit password | `edit_password(service)` |
| `5` | Generate password | `handle_generate_password()` |
| `6` | Exit | Prints `Goodbye` and returns from `menu()` |

The main `Select` prompt accepts only `1` through `6`.

### Returning with `b`

The menu displays "Type b anytime to return", but this behavior is implemented by `prompt_or_back()` in `app/cli/prompts.py`. It applies to the fields that use that helper:

- Add: `Site`, `Username`, `Password`
- Edit: `ID to edit`, `New site`, `New username`, `New password`
- Delete: `ID to delete`

Typing `b` (case-insensitive) returns `None` and cancels the current operation before any write. It does **not** apply to the main menu selection, generator `Length`, the clipboard confirmation, or the "Press Enter" pause prompt.

## Credential operations

### Add a password

Prompts, in order:

1. `Site`
2. `Username`
3. `Password` — hidden input through Rich's password prompt.

The CLI does not explicitly trim or format-validate site and username. After all fields are entered, it computes and prints the password strength, calls `PasswordService.add()`, prints `Saved securely`, and waits for Enter. The saved password is not echoed back.

Cancelling at any prompt with `b` skips saving.

### List passwords

Calls `PasswordService.list_all()` and prints a table with these columns:

```text
ID | Site | Username | Created
```

Rows are ordered by descending ID. The password column is never selected for this view, so the CLI cannot show stored plaintext passwords. If no rows exist, it prints `No passwords found`.

Displayed cells are passed through `safe_display_text()`: control/format characters are stripped and Rich markup is escaped before rendering.

### Edit a password

1. Displays the current list and waits for Enter.
2. Prompts `ID to edit`.
3. Prompts `New site`, `New username`, and `New password` (hidden).
4. Calls `PasswordService.update()`.

Existing values are **not** preloaded; all fields must be entered again. `b` at the ID or field prompts cancels without changing the row. The edited row keeps its original `id` and `created_at`.

The entered ID is passed to the service as text; the CLI does not convert it to an integer first. SQLite resolves numeric IDs through the integer primary-key column's affinity. A non-matching or non-numeric ID results in `ID not found`.

### Delete a password

1. Displays the current list and waits for Enter.
2. Prompts `ID to delete`.
3. Calls `PasswordService.delete()` immediately.

There is no confirmation prompt before deletion. `b` cancels before the delete call. The result is either `Deleted` or `ID not found`.

## Password generator

Option `5` generates a password without saving it to the vault.

| Setting | Behavior |
|:--|:--|
| Default length | `16` |
| Non-integer length | Falls back to `16` |
| Minimum length | Values below `4` are clamped to `4` |
| Maximum length | No upper limit is enforced by the CLI |
| Alphabet | ASCII letters, digits, and `string.punctuation` |
| Random source | `secrets.choice()` through `generate_password()` |

The password is printed and its strength is not displayed by this menu option. The CLI then asks:

```text
Copy to clipboard? [y/n] (y):
```

- `y` (the default) calls `copy_to_clipboard()`. If `pyperclip` cannot be imported, the CLI prints a message asking you to select and copy manually.
- `n` skips clipboard access.

The clipboard is not cleared afterward. Generation does not guarantee that every character class appears, so a generated password can receive a lower strength rating when evaluated elsewhere.

## Example session

Text after the prompt in the following example is user input. The hidden password entered for this example is `CorrectHorse!42`, which the strength checker labels `Very Strong`:

```text
$ python main.py

Select [1/2/3/4/5/6]: 1
Site: example.com
Username: alice@example.com
Password: ********
Password strength: Very Strong
✔ Saved securely

Press Enter to return to menu:

Select [1/2/3/4/5/6]: 2
                Password Vault
 ID   Site         Username            Created
 1    example.com  alice@example.com   2026-12-24 12:00:00
```

Example generator interaction:

```text
Select [1/2/3/4/5/6]: 5
Length [16]: 20
Generated password:
<generated value>
Copy to clipboard? [y/n] (y): n
```

Exit with `6`, or press Ctrl+C, to get the goodbye message.
