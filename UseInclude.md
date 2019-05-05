# UseInclude

Change how MacType chooses the applications to apply
***
When `UseInclude` is not set (or set to 0), MacType applies to all the userland applications except for those in the [[UnloadDll]] list. (MacType still applies to the application in the [[ExcludeModule]] list, but the renderer is disabled)

With the `UseInclude` set to 1, MacType only applies to the applications listed in the [[IncludeModule]] list which, in normal cases, is totally ignored.

If an application is both in the include list and unload list, it will not be applied.

***
Default: 0