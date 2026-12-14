## Download and extract

Get [ProjectXodeon-Windows-x64.zip](https://github.com/XodeonLabsBE/ProjectXodeon/releases/latest/download/ProjectXodeon-Windows-x64.zip) from the [latest release](https://github.com/XodeonLabsBE/ProjectXodeon/releases/latest).

Extract **Project Xodeon v0.3.1** into a new writable folder and open **ProjectXodeon.exe**. Type `help` for built-in commands and `path` to see the selected folders. An empty `plugin.available` is expected on first launch.

| Folder | What to add |
| --- | --- |
| `osl/` | Trusted OSL library archives |
| `osc/` | Your OSC scripts |
| `filesystem/` | Data used by your libraries |

You can [download optional libraries](https://github.com/XodeonLabsBE/ProjectXodeon/tree/main/ProjectXodeon/ProjectXodeon/osl) separately. Save an archive in `osl/`, run `plugin.available` and use `import <name>` without the file extension. Only load packages you trust.

## Upgrade from the earlier runner

Extract the new ZIP in a fresh folder. Keep your personal scripts and data from the old copy. Use `path` to check the selected folders before reusing a previous `paths.json`. Saved paths override the folders beside the executable.

Continue to [OSL libraries](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/OSL-libraries) or [troubleshoot a missing folder](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/Troubleshooting).
