Simply add
```
[Experimental]
InvertColor=1
```
to your profile to enable this feature.

This is a walkaround for chromium based browsers because chromium is known to be rendered with its own blending function.
This function has a strange behavior that it will invert color with an unknown formula. MacType will invert the color in a similar but reversed way to force chrome to display the correct font color.

This option is only valid when [[colorfont]] support is on.