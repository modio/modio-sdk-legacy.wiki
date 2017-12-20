The ModioMod structure is returned by the [[Mods]] functions. They represent mods created by the mod.io users.

```c++
class RatingSummary
{
public:
  u32 total_ratings;
  u32 positive_ratings;
  u32 negative_ratings;
  u32 percentage_positive;
  double weighted_aggregate;
  std::string display_text;

  void initialize(ModioRatings ratings);
};
```

API schema: [Mod Object](https://docs.mod.io/#mod-object)

C compatible base object: [[ModioRatingSummary]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| total_ratings | `u32` | Number of times the item has been rated |
| positive_ratings | `u32` | Number of positive ratings |
| negative_ratings | `u32` | Number of negative ratings |
| percentage_positive | `u32` | Rating percentage score |
| weighted_aggregate | `double` | The overall rating of the item |
| display_text | `std::string` | Text representation of the rating total |