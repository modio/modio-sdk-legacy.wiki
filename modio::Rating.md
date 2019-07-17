Mod rating submitted by a mod.io user.

```c++
class Rating
{
public:
  u32 game_id;
  u32 mod_id;
  u32 rating;
  u32 date_added;

  void initialize(ModioRating rating);
  nlohmann::json toJson();
};
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| game_id    | `u32` | Unique game id. | 
| mod_id     | `u32` | Unique mod id. |
| rating     | `u32` | Is it a positive or negative rating. |
| date_added | `u32` | Unix timestamp of date rating was submitted. |

See also: [API](https://docs.mod.io/#rating-object), [[ModioRating]]