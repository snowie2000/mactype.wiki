A list of executable filenames that MacType will do nothing with.

--------

MacType will completely ignore the applications in this list in `service mode` and `tray mode`.

MacType will still try to inject to the application in the `registry mode` which may cause some incompatibility issues with anti-malware software, although it won't success since MacType.dll will refuse to load if it is listed in the unload list.
(The injection action is initiated by Windows which can't be bypassed by MacType).

In the `compatible mode`, MacType will always inject to every process. In this mode, UnloadDll acts the same as [[ExcludeModule]]