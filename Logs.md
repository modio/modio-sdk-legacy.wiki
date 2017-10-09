Logs let you track the progress and output from the core libraries used by mod.io SDK. They are written in the `log` file located in the mod.io [[root directory|root directory]]. You can use the `setDebugMode` to set the debug level to `verbose` or `error`.

## setDebugMode

```c++
void modio::setDebugMode(DebugMode debug_mode)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| debug_mode | DebugMode | Accepts the `modio::error` or `modio::verbose` filter |

Sets the logs debug level written on the `log` file located at the mod.io SDK root directory. The default level is set to `error`.

**Example:**

```c++
modio::setDebugMode(modio::verbose);
```