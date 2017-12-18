Logs let you track the progress and output from the core libraries used by mod.io SDK. They are written in the `log` file located in the mod.io [[root directory|root directory]]. You can use the `setDebugMode` to set the debug level to `verbose` or `error`.

## setDebugMode

```c++
void modioSetDebugLevel(unsigned int debug_level)
```

Sets the logs debug level written on the `log` file located at the mod.io SDK root directory. The default level is set to `error`.

| Name | Type | Description |
| ---- | ---- | ----------- |
| debug_mode | DebugMode | Log level. |

## Possible debug mods

| Name | Value | Description |
| ---- | ---- | ----------- |
| `MODIO_DEBUGLEVEL_LOG` | 2 | Log debug level |
| `MODIO_DEBUGLEVEL_WARNING` | 1 | Warning debug level |
| `MODIO_DEBUGLEVEL_ERROR` | 0 | Error debug level |