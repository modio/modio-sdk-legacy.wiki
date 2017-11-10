```c++
struct ModioMod
{
  int id;
  int game;
  ModioMember* member;
  double price;
  int datereg;
  int dateup;
  ModioImage* logo;
  char* homepage;
  char* name;
  char* nameid;
  char* summary;
  char* description;
  char* metadata;
  ModioMedia* media;
  ModioModfile* modfile;
  ModioRatings* ratings;
  ModioTag* tags_array;
  int tags_array_size;
};
```

API schema: [Mod Object](https://docs.mod.io/#mod-object)

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | `int` |  |
| game | `int` |  |
| member | `ModioMember*` | [[ModioMember]] |
| price | `double` |  |
| datereg | `int` |  |
| dateup | `int` |  |
| logo | `ModioImage*` | [[ModioImage]] |
| homepage | `char*` |  |
| name | `char*` |  |
| nameid | `char*` |  |
| summary | `char*` |  |
| description | `char*` |  |
| metadata | `char*` |  |
| media | `ModioMedia*` | [[ModioMedia]] |
| modfile | `ModioModfile*` | [[ModioModfile]] |
| ratings | `ModioRatings*` | [[ModioRatings]] |
| tags_array | `ModioTag*` | [[ModioTag]] |
| tags_array_size | `int` |  |