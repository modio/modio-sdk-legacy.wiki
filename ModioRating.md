The ModioRating structure is returned by the `modioGetUserRatings` functions as part of the [[Me (C compatible)]] methods. They indicate the rating a user applied to a mod.

```c++
struct ModioRating
{
  u32 game_id;
  u32 mod_id;
  u32 rating;
  u32 date_added;
};
```

API schema: [Rating Object](https://docs.mod.io/#rating-object)

C++ wrapper: [[modio::Rating]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| game_id    | `u32` | Unique game id. | 
| mod_id     | `u32` | Unique mod id. |
| rating     | `u32` | Is it a positive or negative rating. |
| date_added | `u32` | Unix timestamp of date rating was submitted. |