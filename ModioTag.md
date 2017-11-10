```c++
struct ModioTag
{
  int game;
  int mod;
  int date;
  char* tag;
};
```

API schema: [Mod Object](https://docs.mod.io/#mod-object)

The ModioMod structure is returned by the [[Mods]] functions. They represent mods created by the mod.io users.

| Name | Type | Description |
| ---- | ---- | ----------- |
| game |  | TODO remove this |
| mod |  | TODO remove this |
| date | `int` | Unix timestamp of when tag was applied |
| tag | `char*` | The contents of the tag |