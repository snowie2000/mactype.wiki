# FontLoader

Determine which engine will be used to generate font outline
***
Possible values:
* 0=Load font with FreeType
* 1=Load font with Win32 API
***
Default: 0
* win32 loader is already obsolete, you should not use it in any cases. It may have many unknown bugs.