Mod rating submitted by a mod.io user.

```c++
struct ModioRating
{
  u32 game_id;
  u32 mod_id;
  u32 rating;
  u32 date_added;
};
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| GameId    | `int32` | Unique game id. | 
| ModId     | `int32` | Unique mod id. |
| Rating    | `int32` | Is it a positive or negative rating. |
| DateAdded | `int32` | Unix timestamp of date rating was submitted. |

See also: [API](https://docs.mod.io/#rating-object), [[modio::Rating]]