DirectWrite and GDI share the same gamma but settings are now separated. This setting changes the contrast of the whole font, not just the edges:

* Higher settings make fonts sharper with lighter stroke weight, and tuning too high can lead to colored font edges
* Lower settings can make fonts less sharp (depending on other settings especially [[GammaValue]]), and with darker stroke weight

Example use:
```
[DirectWrite]
Contrast=1.8
```

Range:
***

Min: 0.0625

Max: 10.0

***
Default: 1
