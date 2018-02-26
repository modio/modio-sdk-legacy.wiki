The Dependency structure is returned by the [[Dependencies]] functions. They represent soft mod dependencies.

```c++
class Dependency
{
public:
  u32 mod_id;
  u32 date_added;
};
```

API schema: [Dependency Object](https://docs.mod.io/#mod-dependencies-object)

C compatible base object: [[ModioDependency]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id     | `u32` | Unique id of the mod that is the dependency. |
| date_added | `u32` | Unix timestamp of date the dependency was added. |