## OSC script grammar

A script is a sequence of lines in UTF-8 with or without a byte order mark. The runner ignores blank lines and lines beginning with `#` after whitespace is stripped. Save scripts with a `.osc` extension. Use a relative filename inside the configured OSC directory. Subfolders are supported. Absolute paths and parent directory references are invalid.

### Declarations and execution

Put `requires library@version` declarations before commands. Declare every library you call, once, even if it is already loaded. A matching loaded version is reused. Temporary dependencies loaded by the script are released when it ends. The runner reports missing or conflicting versions without downloading anything.

A serial step uses the same `library.command key[value]` grammar as the prompt. The runner checks dependency declarations, command names, arguments, parallel capabilities and task structure before invoking commands. Runtime errors are still possible after those checks.

### Parallel tasks

A batch consists of adjacent `parallel id = library.command ...` lines followed by one `join`. Use unique IDs beginning with a lowercase letter, followed by lowercase letters, digits or underscores. Every participating OSL must declare `parallel`. A missing, extra or misplaced `join`, a duplicate ID or a reference to an unknown task stops validation before commands start. Commands and their argument schemas are checked before execution too.

Place `on_error collect` or `on_error stop` before the tasks. Collect is the default and records batch results. Stop requests cancellation of remaining work after the first task error. A task already running may finish. This setting does not roll back side effects or guarantee that later script steps are skipped.

### Assertions

Use one assertion directly after a serial command. After a batch, use `expect task_id.equals value[...]` or the corresponding assertion with the task’s ID.

| Assertion | Checks |
| --- | --- |
| `expect.equals value[...]` | The successful terminal result matches exactly, including case and number formatting. |
| `expect.contains value[...]` | The successful terminal result contains the given substring. |
| `expect.not_empty` | A successful result contains non-whitespace text. |
| `expect.error code[...]` | The result reports the given error code. |

An unhandled serial command error stops the script. A failed assertion contributes to the final summary. Use `expect.error` to check for a deliberate error. This decision uses the OSL result status. Ordinary text beginning with `ERROR` can still pass a text assertion.
