Maximum size that MacType will interpret.

When font size is large enough, there is really no noticeable difference between ClearType and MacType. 

But due to the reason that ClearType works in kernel mode, it has better efficiency than MacType. 

It is recommended to only enable MacType for small/middle sized font.

***
Possible values:
* 0/65535 = MacType will take care of fonts sized from 1 to 65535pt
* 1-65534 = MacType will take effect for fonts below the size you specified.
***
Default: 0