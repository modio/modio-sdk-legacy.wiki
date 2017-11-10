```c++
struct ModioTag
{
  int game;
  int mod;
  int date;
  char* tag;
};
```

API schema: [Mod Tag Object](https://docs.mod.io/#mod-tag-object)

The ModioTag object is returned by the [[Mods]] and [[Tags]] functions. They represent tags corresponding to the mods.

| Name | Type | Description |
| ---- | ---- | ----------- |
| game |  | TODO remove this |
| mod |  | TODO remove this |
| date | `int` | Unix timestamp of when tag was applied |
| tag | `char*` | The contents of the tag |