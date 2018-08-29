The ModioGameTagOption structure contained by the [[ModioGame]] object.

```c++
struct ModioGameTagOption
{
  u32 hidden;
  char* name;
  char* type;
  char** tags_array;
  u32 tags_array_size;
};
```
API schemas: [Game Tag Option Object](https://docs.mod.io/#game-tag-option-object)

C++ wrapper: [[modio::GameTagOption]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| hidden          | `u32` | Groups of tags flagged as 'admin only' should only be used for filtering, and should not be displayed to users. |
| name            | `char*` | Name of the tag group. |
| type            | `char*` | Can multiple tags be selected via 'checkboxes' or should only a single tag be selected via a 'dropdown'. |
| tags_array      | `char**` | Array of tags in this group. |
| tags_array_size | `u32` | Tags array size. |