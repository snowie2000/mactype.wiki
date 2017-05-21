# HintingMode

***
Determine the way freetype handles the hinting of fonts.

possible values:
1. 0: use embedded hinting of the font. (ClearType style)
2. 1: no hinting will be applied (unless hintsmallfont is set)
3. 2: use freetype autohinter to generate hinting for all fonts
4. 3: use freetype light autohinter to generate hinting. This options must be used together with "AntiAliasMode" light mode, or it will behave the same as normal autohinter.
