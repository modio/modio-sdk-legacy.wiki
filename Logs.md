Logs let you track the progress and output from the core libraries used by mod.works SDK. They are written in the `log` file located in the mod.works [[root directory|root directory]]. You can use the `setDebugMode` to set the debug level to `verbose` or `error`.

## setDebugMode

```c++
void modworks::setDebugMode(DebugMode debug_mode)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| debug_mode | DebugMode | Accepts the `modworks::error` or `modworks::verbose` filter |

Sets the logs debug level written on the `log` file located at the mod.works SDK root directory. The default level is set to `error`.

**Example:**

```c++
modworks::setDebugMode(modworks::verbose);
```