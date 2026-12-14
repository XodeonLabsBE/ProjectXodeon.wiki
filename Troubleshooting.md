## Troubleshooting

| Symptom or code | What to check |
| --- | --- |
| No OSL archives found | Normal with the clean ZIP. Run `path`, add a trusted file to the selected OSL directory and run `plugin.available`. Check for an extra `.zip` extension. |
| `plugin.list` is empty | No permanent installations exist. Use `plugin.available` for files or `help` for temporary imports. |
| `unknown_library` | Import the library by its filename stem. If you replaced its file, import the new copy. |
| `unknown_command` or `unknown_help` | Check `help` and the loaded library’s own help. Use `plugin.available` to list archives. |
| `unknown_argument`, `missing_argument` or `wrong_argument_type` | Match the command’s argument schema. Check the spelling and type of every key. |
| `malformed_argument` or `duplicate_argument` | Check quoting and brackets. Supply each named input once. |
| `path_not_configured` or `configured_path_missing` | Run `path` and set the missing location to an existing writable directory. |
| `unknown_osc` or `invalid_osc` | Check the selected OSC directory, actual extension, encoding and indicated line. Save as UTF-8. Pair each adjacent parallel batch with one `join`. |
| `missing_dependency`, `undeclared_dependency` or `dependency_version_mismatch` | Check `requires` declarations, loaded versions and the OSL folder. Use exact versions. |
| `duplicate_task` or `capability_denied` | Give every task a unique ID and check the package’s capabilities. |
| `duplicate_library` or `duplicate_library_version` | Check `help` and `plugin.list`. Start a fresh session for a temporary conflict or select an installed version. |
| `unknown_plugin`, `unknown_plugin_version` or `active_plugin` | Inspect the registry, check the exact version and disable an active plugin before removal. |
| `invalid_archive` or `invalid_osl` | Check the archive root, filename, runtime, manifest and matching help schema. Do not unpack the OSL in the library folder. |
| `v2_manifest` or `protocol_mismatch` | Obtain a protocol v3 package. Changing a version field alone cannot migrate an old runtime. |
| `invalid_handshake` or `invalid_protocol` | Compare the runtime’s ready message with the manifest. Remove non-protocol output from stdout. |
| `osl_start_failed`, `startup_timeout` or `heartbeat_timeout` | Verify that the runtime and entry point are present and work on Windows x64. Inspect the library in its own development environment. |
| `pimport_probe_failed` | The library rejected the probe. Check the command’s input requirements and the optional manifest probe. |
| Registry or startup warnings | Back up the folder, stop competing sessions and check write access. Try a fresh extraction before restoring trusted libraries. |

When [reporting a problem](https://github.com/XodeonLabsBE/ProjectXodeon/issues), include your Windows version, package source, OSL version, command and exact error. Remove personal paths, private data and credentials.

## Folder settings

`path` reports the paths in use. The defaults are `osl/` for library archives, `osc/` for scripts and `filesystem/` for data. Without a saved configuration the Windows starter creates missing default folders beside the EXE. This matters when a Git client omits empty folders.

To use another location, substitute your own paths in these commands.

```text
path path_OSL path["C:/Xodeon/osl"]
path path_OSC path["C:/Xodeon/osc"]
path path_filesystem path["C:/Xodeon/filesystem"]
path
```

The runner creates missing directories and saves your choices in `paths.json` beside the EXE. Relative inputs resolve from the working directory. Use forward slashes or double each backslash inside quotes. Saved settings override the defaults.

`path path_OSL path[]` disables the OSL location. To re-enable it, set an explicit path. The same syntax works for `path_OSC` and `path_filesystem`. After moving a USB drive, check for old drive letters.

## Upgrading an existing copy

Close the terminal and keep a backup of your archives, scripts and data. Extract v0.3.1 into a fresh writable folder. Open it, check `path`, then bring over the files you need. Reinstall permanent libraries from trusted archives. Avoid copying old session, lock or staging files.
