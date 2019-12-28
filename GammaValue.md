DirectWrite and GDI settings can now be modified separately. GammaValue determines the gamma applied to the whole font (edges and stroke weight).

If the DirectWrite GammaValue is not defined, it it automatically calculated from in General value.

Example use:
```
[General]
GammaValue=1.2

[DirectWrite]
GammaValue=1.4
```

Values around 2.2 are correct. For example 2.2, 2.3, 2.4, 2.1, etc. . This does not apply to DirectWrite, as it does not utilize the gamma setting correctly.