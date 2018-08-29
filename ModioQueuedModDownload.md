The ModioQueuedModDownload structure is handled by the [[Downloads (C compatible)]] functions. They represent mods to be locally installed.

```c++
struct ModioQueuedModDownload
{
  u32 state;
  u32 mod_id;
  double current_progress;
  double total_size;
  char* url;
  char* path;
  ModioMod mod;
};
```

API schema: n/a

C++ Wrapper: [[modio::QueuedModDownload]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| state            | `u32` | See [[Mod States]] constants. |
| mod_id           | `u32` | Unique mod identifier. |
| current_progress | `double` | Number of bytes downloaded. |
| total_size       | `double` | Total number of bytes. |
| url              | `char*` | Mod's binary URL. |
| path             | `char*` | Local path where the mod will be installed. |
| mod              | `ModioMod` | [[ModioMod]] object. |