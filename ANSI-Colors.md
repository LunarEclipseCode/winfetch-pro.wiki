Winfetch uses [ANSI](https://en.wikipedia.org/wiki/ANSI_escape_code) escape sequences to display colors.

The new Windows [Terminal](https://github.com/microsoft/terminal) supports ANSI colors out-of-the-box.

Windows 10 version 1909 onwards, the ANSI colors are supported by default in the default terminal (called conhost) too.

For Windows 10 versions 1511 through to 1903 this has to be enabled in the registry at:

```
[HKEY_CURRENT_USER\Console]
"VirtualTerminalLevel"=dword:00000001
```

For all Windows versions less than 10, like 2000, XP, Vista and 7, you'll have to use a little tool called [ANSICON](https://github.com/adoxa/ansicon) to enable colors.