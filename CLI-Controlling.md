### Works for version 2023.5.31 and later

MacType instances running in tray mode (admin or non-admin) can be controlled by launching another instance of `mactray.exe` with the following parameters:

- `mactray.exe /s enable` Enable mactype globally
- `mactray.exe /s disable` Disable mactype globally
- `mactray.exe /s stop` Exit mactype gracefully. Whether rendering would be disabled before exiting is determined by settings in the `mactype.ini`
- `mactray.exe /s restart` Refresh mactype settings. This is equivalent to clicking `Refresh` in the tray context menu.