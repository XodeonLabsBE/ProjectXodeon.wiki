## Before you start

The OSC folder starts empty. For the script below, [download the optional echo and text libraries](https://github.com/XodeonLabsBE/ProjectXodeon/tree/main/ProjectXodeon/ProjectXodeon/osl) into `osl/`.

## Write a script

Save this as **greeting.osc** in the configured `osc` folder, using UTF-8. Make sure your editor does not append `.txt`.

```text
requires echo@1.0.0
requires text@1.0.0

echo.echo text["Hello from an OSC script"]
text.upper text["Project Xodeon"]
```

Enter `oscrun greeting` in the terminal. Use `path` to find the script folder if the file is missing.

## How dependencies work

- Put one `requires library@version` line per library before the commands.
- Project Xodeon checks the requested versions, commands and arguments before starting the script.
- A library that the script loads temporarily is released when the script finishes.
- Use paths relative to the OSC folder. For example, `oscrun demos/greeting` opens `osc/demos/greeting.osc` with the default folder layout.

The [maker guide](https://github.com/XodeonLabsBE/ProjectXodeon/blob/main/ProjectXodeon/ProjectXodeon/README/OSL-OSC-MAKER-GUIDE.md#7-write-an-osc-script) covers parallel tasks, error handling and result checks.
