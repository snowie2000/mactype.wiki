## About Mozilla Firefox and MacType
Currently it's still possible to disable Firefox's Skia and Direct2D rendering, and use GDI and hence MacType. Here's how:

To use GDI (and full MacType) in Firefox:
1. In Firefox navigate to **about:config**
2. Search for **azure**
3. Change both **graphics.canvas.azure.backends** and **graphics.content.azure.backends** to **direct2d1.1,cairo,skia**
![image](https://user-images.githubusercontent.com/3295286/46008323-8b3aa200-c0fb-11e8-808d-2350ffea1bcf.png)
4. Search for **gfx.direct2d.disabled**
5. Double-click to change it to `true`
6. Close and restart Firefox for the changes to take effect. Fonts should now be rendered with MacType