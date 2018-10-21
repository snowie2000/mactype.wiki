## About Secure Boot notes:
Secure boot is a security standard developed by members of the PC industry to try and ensure software is trusted. Part of this standard ensures one piece of software can only interact with another piece of software in certain ways.

Because of what it needs to do, MacType must interact with other software on a PC to change the font rendering of that software. There are several ways to achieve this. One method is what we call *Registry Mode*.

Registry Mode uses a registry string called AppInit_DLLs, which is called when any software loads on the PC. MacType adds itself to AppInit_DLLs, to incercept the API calls for software—thus changing the font rendering for that software. This is an accepted way of achieving this outcome—that's why AppInit_DLLs exists in the first place.

However, AppInit_DLLs could also be used by malicious software, and for that reason, [Secure Boot won't allow it](https://docs.microsoft.com/en-us/windows/desktop/dlls/secure-boot-and-appinit-dlls).

So for this reason, if you want to have Secure Boot enabled, you'll need to select another mode for MacType. In addition it's probably a good idea for Secure Boot to be enabled for the average user if you can.

## Modes that work with Secure Boot on
  - Service Mode* (recommended)
  - Tray Mode
  - Manual Mode

*Note: Service Mode and Registry Mode give the same results in most cases*

## Modes that will work with Secure Boot off
  - Any of the above, plus
  - Registry Mode