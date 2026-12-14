## Download and extract

Get [ProjectXodeon-Windows-x64.zip](https://github.com/XodeonLabsBE/ProjectXodeon/releases/latest/download/ProjectXodeon-Windows-x64.zip) from the [latest release](https://github.com/XodeonLabsBE/ProjectXodeon/releases/latest). On Windows 10 or 11 x64, right-click the ZIP, select **Extract All** and open the extracted **ProjectXodeon** folder. You do not need a separate Python installation.

| Item | Purpose |
| --- | --- |
| `ProjectXodeon.exe` | Starts the English terminal |
| `osl/` | Contains ten importable library archives |
| `osc/welcome.osc` | Demonstrates a script with three libraries |
| `filesystem/` | Data directory passed to library commands |
| `fast_start.md` and `README/` | Offline guides |

## First launch

Start **ProjectXodeon.exe**. Enter each line at the prompt.

```text
path
osl.list
import math
help.math.add
math.add left[20] right[22]
```

`path` shows the folders in use. `osl.list` shows available archives. The final command adds two numbers and returns 42. Type `help` for the terminal commands and `exit` to close it.

## Upgrade from the earlier runner

Extract the new ZIP in a fresh folder. Keep your personal scripts and data from the old copy. Use `path` to check the selected folders before reusing a previous `paths.json`. Saved paths override the folders beside the executable.

Continue to [OSL libraries](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/OSL-libraries) or [troubleshoot a missing folder](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/Troubleshooting).
