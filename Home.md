Welcome to the ProjectXodeon wiki!

Project Xodeon is a portable terminal for Windows x64. You can run commands from local OSL libraries and combine them in OSC scripts. The Windows ZIP includes the English terminal, ten libraries, a sample script and the documentation.

**[Download the Windows ZIP](https://github.com/XodeonLabsBE/ProjectXodeon/releases/latest/download/ProjectXodeon-Windows-x64.zip)** · [Release notes](https://github.com/XodeonLabsBE/ProjectXodeon/releases/latest) · [Website](https://project.xodeonlabs.be/)

## Your first minute

1. Extract the entire ZIP into a writable folder.
2. Open **ProjectXodeon.exe**. The welcome screen lists the available libraries.
3. Enter these commands one line at a time.

```text
osl.list
import echo
echo.echo text["Hello from Project Xodeon"]
```

The last command prints **Hello from Project Xodeon**. Type `oscrun welcome` to see three libraries working together.

## Guides

| I want to… | Read |
| --- | --- |
| Install or upgrade Project Xodeon | [Getting started](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/Getting-started) |
| Find a command or use one of the ten libraries | [OSL libraries](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/OSL-libraries) |
| Run a sequence of commands | [OSC scripts](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/OSC-scripts) |
| Change folders, fix imports or understand errors | [Troubleshooting](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/Troubleshooting) |

If you are building a library, see the [OSL and OSC maker guide](https://github.com/XodeonLabsBE/ProjectXodeon/blob/main/ProjectXodeon/ProjectXodeon/README/OSL-OSC-MAKER-GUIDE.md).
