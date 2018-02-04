Event types are returned from the [[Events]] methods under the [[Mod Event]] schema.

| Name | Value | Description |
| ---- | ---- | ----------- |
| `EVENT_UNDEFINED`       | 0 | An error occurred, if you see this message check your logs for details. |
| `EVENT_MODFILE_CHANGED` | 1 | Primary file changed, the mod should be updated. |
| `EVENT_MOD_AVAILABLE`   | 2 | Mod is marked as accepted and public. |
| `EVENT_MOD_UNAVAILABLE` | 3 | Mod is marked as not accepted, deleted or hidden. |
| `EVENT_MOD_EDITED`      | 4 | The mod was updated (triggered when any column value changes). |