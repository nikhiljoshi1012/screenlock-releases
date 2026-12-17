# ScreenLock

ScreenLock is a Windows 11 tray app that keeps your desktop visible but blocks mouse and keyboard input until you type your password. Handy for stepping away from your PC without a full Windows lock.

This repository only hosts downloads. The app updates itself from here.

## Download and install

1. Go to [**Releases → Latest**](https://github.com/nikhiljoshi1012/screenlock-releases/releases/latest).
2. Download `ScreenLock-<version>-win-x64.zip`. (Ignore `update.json` and `update.json.sig`; the app uses them for updates.)
3. Right-click the zip → **Properties** → tick **Unblock** → **OK**. Then extract it to a folder you keep, such as `%LOCALAPPDATA%\Programs\ScreenLock`.
4. Run `ScreenLock.exe`.
   - Windows SmartScreen may say "Windows protected your PC" because the app isn't code-signed yet. Click **More info → Run anyway**.
5. Create a password on first launch. ScreenLock then sits in the notification area (system tray).

Lock with **Ctrl+Alt+L**, or from the tray icon.

No .NET install needed. Requires Windows 11, 64-bit.

## Good to know

- It's a privacy lock, not the Windows lock screen. Ctrl+Alt+Delete and Task Manager still work, so you can always get out.
- Settings and logs live in `%LOCALAPPDATA%\ScreenLock\`. Logs never contain your password.
- To uninstall: quit from the tray icon, delete the folder you extracted, and optionally delete `%LOCALAPPDATA%\ScreenLock\`.
- Updates: the app checks here once a day and asks before installing anything. Turn it off under Settings → Updates.

## Feedback

This is an early test build. Found a bug or have an idea? [Open an issue](https://github.com/nikhiljoshi1012/screenlock-releases/issues/new) and include what you were doing and, if you can, the latest file from `%LOCALAPPDATA%\ScreenLock\logs\`.
