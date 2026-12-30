# AppLocker

# App Locker

A small Windows desktop app that password-locks your applications and encrypts your files and folders.

> The app and installer interface are currently in Turkish.

## Features

- **App lock:** A locked program is suspended until you enter the password. It is closed after 3 wrong attempts.
- **Easy to add apps:** Pick an `.exe` or shortcut, or drag and drop it from the desktop.
- **Unlock duration:** Until the app closes, 5 minutes, 30 minutes, or for the whole session.
- **File and folder encryption:** AES-GCM encryption into `.kilitli` files. The original is deleted only after the encrypted copy is verified.
- **Runs in the background:** Lives in the system tray. Settings and exit require the password.
- **Safety guard:** System folders and critical Windows processes cannot be locked.

## Installation

1. Download `AppLocker-v1.0.0_Setup.exe` from [Releases](../../releases).
2. Run it and follow the steps. No administrator rights are needed.
3. On first launch, set a master password of at least 6 characters.

Requires Windows 10/11 (64-bit).

## Important

- **If you forget your password, your locked files cannot be recovered.**
- Unlock your files before uninstalling.
- App locking works only while App Locker is running. Anyone who can end it from Task Manager can bypass the lock, so it is not a complete security solution.

## Build from source

```bat
python -m venv venv
venv\Scripts\activate
pip install customtkinter psutil pystray pillow pycryptodome tkinterdnd2 pyinstaller

:: Run
python app_locker.py

:: Build the exe
pyinstaller app_locker.spec
```

To build the installer, copy `app_locker_kurulum.iss` into `dist\app_locker`, open it with [Inno Setup](https://jrsoftware.org/isinfo.php) and compile (`Ctrl+F9`).
