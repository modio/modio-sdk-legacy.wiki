The Rating structure is returned by the `getUserRatings` functions as part of the [[Me]] methods. They indicate the rating a user applied to a mod.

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

API schema: [Rating Object](https://docs.mod.io/#rating-object)

C compatible base object: [[ModioRating]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| game_id    | `u32` | Unique game id. | 
| mod_id     | `u32` | Unique mod id. |
| rating     | `u32` | Is it a positive or negative rating. |
| date_added | `u32` | Unix timestamp of date rating was submitted. |