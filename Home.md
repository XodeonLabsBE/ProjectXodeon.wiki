# Project Xodeon v0.3.1

The Windows ZIP contains the English terminal, documentation and three empty folders. No libraries, scripts, tests or saved settings are included.

**[Download the Windows ZIP](https://github.com/XodeonLabsBE/ProjectXodeon/releases/latest/download/ProjectXodeon-Windows-x64.zip)** · [Release notes](https://github.com/XodeonLabsBE/ProjectXodeon/releases/latest) · [Website](https://project.xodeonlabs.be/)

Extract **Project Xodeon v0.3.1** into a new writable folder and open **ProjectXodeon.exe**. Type `help` for built-in commands and `path` to see the selected folders. An empty `plugin.available` is expected on first launch.

| Folder | What to add |
| --- | --- |
| `osl/` | Trusted OSL library archives |
| `osc/` | Your OSC scripts |
| `filesystem/` | Data used by your libraries |

You can [download optional libraries](https://github.com/XodeonLabsBE/ProjectXodeon/tree/main/ProjectXodeon/ProjectXodeon/osl) separately. Save an archive in `osl/`, run `plugin.available` and use `import <name>` without the file extension. Only load packages you trust.

## Guides

| I want to… | Read |
| --- | --- |
| Install or upgrade Project Xodeon | [Getting started](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/Getting-started) |
| Find a command or use one of the ten libraries | [OSL libraries](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/OSL-libraries) |
| Run a sequence of commands | [OSC scripts](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/OSC-scripts) |
| Change folders, fix imports or understand errors | [Troubleshooting](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/Troubleshooting) |

If you are building a library, see the [OSL and OSC maker guide](https://github.com/XodeonLabsBE/ProjectXodeon/blob/main/ProjectXodeon/ProjectXodeon/README/OSL-OSC-MAKER-GUIDE.md).
