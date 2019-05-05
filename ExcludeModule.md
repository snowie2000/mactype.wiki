A list that MacType first stage loader will apply to, but the MacType core will not.

-------

The MacType first stage loader (MacType(64).dll) is responsible for the child process hooking and injects to all the application except those listed in the [[UnloadDll]] section.

The MacType core (MacType(64).Core.Dll) which is responsible for the actual rendering will not be applied to the application in both [[ExcludeModule]] and [[UnloadDll]].