# getMods

```c++
void modworks::getMods(Filter* filter, function< void(int, vector<Mod*>) > callback);
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | [[Filter handle|Filtering]] |
| callback | function< void(int, vector<Mod*>) > | Function called once the process finished |

**Example:**

```c++
void onModsGet(int response_code, vector<modworks::Mod*> mods)
{
  if(response_code == 200)
  {
    //Mod data retrieved on the mods std::vector
  }
}

[...]

modworks::Filter* filter = new modworks::Filter;
modworks::addFilterLikeField(filter, "name", "The world of *");
modworks::setFilterLimit(filter, 5);
modworks::getMods(filter, &onModsGet);
```