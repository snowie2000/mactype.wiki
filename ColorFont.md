To your profile, simply append:
```
[experimental]
Colorfont=1
[experimental@chrome.exe]
invertcolor=1
```
The chrome.exe setting is optional—if you don't use chrome or you use it with DirectWrite enabled.

Then, download any color font (e.g. [Segoe UI Emoji](https://www.wfonts.com/font/segoe-ui-emoji) as it's made by Microsoft and known to comply with Microsoft layered color font standard).

Now, you can try to run the charmap application and check symbols of Segoe UI Emoji, you should able to see color emojis.

You can also copy&paste those emojis to notepad or any text editor as long as their support custom font. 
This is what you normally see:
![222](https://user-images.githubusercontent.com/11767189/47262581-fd49af80-d51e-11e8-8abc-ae42ff64d4e4.png)

And this is what you're expected to see:
![default](https://user-images.githubusercontent.com/11767189/47262579-d55a4c00-d51e-11e8-8e5d-5d321670d54d.png)

Try the following emojis yourself: 
😫 😩 😤 😮 😱 😨 😰 😯 😦 😧 😢 😥 😪 😓 😭 😵 😲

It should work across all supported Windows versions.

PS: Currently, only the Microsoft layered color font format is supported (by FreeType); the OpenType-SVG color font which is introduced by Adobe and widely used in its products is not supported. If you want to urge the FreeType team to make it happen, check [this bug thread](https://savannah.nongnu.org/bugs/?46141). 

PS2: Chrome/Chromium grays all the color fonts after a certain size for an unknown reason.