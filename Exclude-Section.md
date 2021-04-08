MacType can ignore fonts in a list and work for all others

To use this feature, add the font name(s) under the [Enclude] section and those specified font(s) will be ignored.
- If a font is both "Included" and "Excluded", it will be excluded
- Bitmap fonts will be automatically detected and ignored. (e.g. System, Fixedsys and etc.)

Example usage:
```
[Exclude]
Courier New
SimSun
```