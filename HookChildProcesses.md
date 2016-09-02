# HookChildProcesses

***
If set to 1 MacType will try to automatically hook its child processes.

This function may conflict with some anti-malware softwares, 'cause they are hooking the same API too.

Currently, there is no way for a x86 process to hook the x64 processes it spawned.