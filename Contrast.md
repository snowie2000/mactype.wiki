DirectWrite and GDI contrast can now be modified separately. This setting changes the contrast of the whole font (both edges and stroke weight):

In GDI:
* Higher settings shove gray pixels to extreme black or white, and tuning too high can lead to colored and jagged font edges
* Lower settings make for more gray pixels

In DW:
Unknown effect

Example use:
```
[General]
Contrast=3.0

[DirectWrite]
Contrast=1.0
```

Range:
***

Min: 0.0625

Max: 10.0

***
Default: 1

Windows default: 0