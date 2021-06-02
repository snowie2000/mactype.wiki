# Purpose
This option allows MacType to intercept process creation and downgrade some of the mitigation options in Windows 10 so that they can work with MacType again.

## Possible values
- 0, default, does nothing.
- 1, remove force ms sign requirement. Chrome needs this to be present to work with.
- 2, downgrade dynamic code generation restrictions. ProcessHacker and some other apps need this to work.

## Suggestions
Please enable this option per executable so it does not affect system security too severely.