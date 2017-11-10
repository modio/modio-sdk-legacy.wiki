```c++
struct ModioRatings
{
  int total;
  int positive;
  int negative;
  double weighted;
  int percentage;
  int stars;
  char* text;
};
```

API schema: [Mod Object](https://docs.mod.io/#mod-object)

The ModioMod structure is returned by the [[Mods]] functions. They represent mods created by the mod.io users.

| Name | Type | Description |
| ---- | ---- | ----------- |
| total | int | Total ratings
| positive | int | Positive ratings |
| negative | int | Negative ratings |
| weighted | float | Weighted ratings |
| percentage | int | Rating percentage |
| stars | int | Rating stars |
| text | char* | Text representation of the rating total |