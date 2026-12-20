# passwordmanager

## TL;DR
A Tkinter password manager. It generates random passwords, copies them to the clipboard, saves website logins to a local JSON file and looks them up by website.

## What
- **Generate**: creates a password of 8–10 letters, 2–4 digits and 2–4 symbols in shuffled order, puts it in the field and copies it to the clipboard.
- **Add**: asks you to confirm, then saves `{website: {email, password}}` to `password.json`. The file is created if it doesn't exist.
- **Search**: looks up a website in `password.json` and shows the saved email and password in a dialog.
- Empty fields are rejected with an error dialog.

## Why
A learning project built while following Angela Yu's *100 Days of Code: The Complete Python Pro Bootcamp*, to practise Tkinter GUIs, JSON storage and exception handling.

## How

### Data
- `password.json` is created locally on first save and isn't committed.
- Asset: `logo.png`.

### Approach
- Tkinter form (Website, Email/Username, Password) with Generate, Add and Search buttons.
- Passwords are built with `random.choice` and `random.shuffle`, and copied with `pyperclip`.
- `json` is used to read and write entries, with `try/except/else/finally` around file access.

### Tech stack
Python 3.11 (from the PyCharm project config), Tkinter, pyperclip.

## Results
No metrics. This is an interactive app. The screenshot uses placeholder values and a freshly generated password:

<img src="screenshots/app.png" alt="Password manager form" width="450">

**Security note:** passwords are stored in **plain text** in `password.json`, and generation uses Python's `random` instead of `secrets`. Treat this as a learning project, not a real password vault.

## How to run
There is no requirements file in the repo. These dependencies come from the imports:

```bash
pip install pyperclip
python main.py   # run from the repo root so logo.png is found
```

The Email/Username field is pre-filled with a hard-coded default. Change it in `main.py` (`uname_entry.insert(...)`).

## Links
- Repo: https://github.com/AchintyaShah25/passwordmanager
