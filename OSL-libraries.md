## Find and load a library

First [download the libraries you need](https://github.com/XodeonLabsBE/ProjectXodeon/tree/main/ProjectXodeon/ProjectXodeon/osl) and put them in the empty `osl` folder. Use `plugin.available` to see archives available in the selected OSL folder. Use `import` to load one for the current session. Then ask for help with a library or one of its commands.

```text
import text
help.text
help.text.upper
text.upper text["Project Xodeon"]
```

The last command returns `PROJECT XODEON`. Arguments use `name[value]` pairs separated by spaces.

## Optional libraries

Import the library in the first column before running its example.

| Library | Example command | Purpose |
| --- | --- | --- |
| `collections` | `collections.split text["red,green,blue"]` | Split a list of items |
| `convert` | `convert.celsius_to_fahrenheit value[20]` | Convert temperatures |
| `echo` | `echo.echo text["Hello"]` | Return supplied text |
| `json` | `json.pretty text[{"key":42}]` | Format a JSON object |
| `math` | `math.multiply left[6] right[7]` | Multiply numbers |
| `random` | `random.integer minimum[1] maximum[6]` | Roll a six-sided die |
| `system` | `system.info` | Show local runtime information |
| `text` | `text.reverse text[hello]` | Reverse a string |
| `time` | `time.now` | Show the UTC time |
| `validate` | `validate.integer text[42]` | Check whether a string represents an integer |

## Keep a library installed

In a fresh session, run the following commands.

```text
pimport echo
plugin.list
plugin.inspect name[echo]
```

`pimport` runs a command to check the package before registering it. Only import libraries you trust. To turn the installed version off or back on, use `plugin.disable name[echo]` and `plugin.enable name[echo] version[1.0.0]`.

An empty `plugin.list` is normal before your first permanent installation. The files listed by `plugin.available` are still available.

[Run multiple commands in an OSC script](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/OSC-scripts) · [Troubleshooting](https://github.com/XodeonLabsBE/ProjectXodeon/wiki/Troubleshooting)
