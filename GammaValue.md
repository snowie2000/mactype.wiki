DirectWrite and GDI settings can now be modified separately. GammaValue determines the gamma applied to the whole font (edges and stroke weight).

If the DirectWrite GammaValue is not defined, it it automatically calculated from in General value.

Example use:
```
[General]
GammaValue=1.2

[DirectWrite]
GammaValue=1.4
```