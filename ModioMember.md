```c++
struct ModioMember
{
  int id;
  char* username;
  int online;
  ModioImage* avatar;
  char* timezone;
  char* language;
};
```

API schema: [Member Object](https://docs.mod.io/#member-object)

The ModioMember object represent mod.io users associated with [[Mods]].

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | `int` | Unique member identifier |
| username | `char*` | Non-unique username of the user |
| online | `int` | Last online date time |
| avatar | `ModioImage*` | [[ModioImage]] object containing avatar data |
| timezone | `char*` | The Timezone of the user, shown in {Country}/{City} format |
| language | `char` | The users language preference, limited to two characters |