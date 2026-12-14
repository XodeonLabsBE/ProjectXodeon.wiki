## The terminal still opens in Dutch

Download the [current Windows ZIP](https://github.com/XodeonLabsBE/ProjectXodeon/releases/latest/download/ProjectXodeon-Windows-x64.zip) and extract it to a new folder. Open **ProjectXodeon.exe** from that folder. Update any shortcut that still points to the older runner.

## The library list is empty

This is normal on first launch. [Download optional OSL files](https://github.com/XodeonLabsBE/ProjectXodeon/tree/main/ProjectXodeon/ProjectXodeon/osl) and place them in the selected folder.

1. Enter `plugin.available` to see available archives. `plugin.list` only shows permanent installations.
2. Enter `path` and find `path_OSL`. The selected folder should contain files such as `echo.osl` and `math.osl`.
3. If you copied the executable alone, extract the entire ZIP. If a saved setting points elsewhere, set the path explicitly.

```text
path path_OSL path["C:/ProjectXodeon/osl"]
path path_OSC path["C:/ProjectXodeon/osc"]
path path_filesystem path["C:/ProjectXodeon/filesystem"]
```

Use the actual locations on your computer. The app saves your choices in `paths.json`. An empty `path[]` disables the selection until you set it again.

## Common messages

| Message | What to do |
| --- | --- |
| `path_not_configured` | Set the folder identified in the message. |
| `unknown_library` | Check the name in `plugin.available` and run `import` before using its commands. |
| `duplicate_library` | Use the already loaded library. To change from a temporary import to a permanent install, start a new session and use `pimport`. |
| `unknown_command` | Use `help.echo` or the matching library name to see available commands. |
| `missing_argument` | Use command help, for example `help.math.add`, to find the required inputs. |
| `unknown_osc` | Check the OSC folder and the filename, including hidden extensions. |

If the problem persists, [open an issue](https://github.com/XodeonLabsBE/ProjectXodeon/issues/new) with your version, the command and the error message. Remove personal data from any examples.
