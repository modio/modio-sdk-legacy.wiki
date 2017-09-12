# Initialization

```c++
modworks::SDK::SDK(int game_id, string api_key)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| game_id | int | Your game unique identifier |
| api_key | string | Your game unique API key, grab this from your game edition form on the [mod.works](http://mod.works) website |

SDK constructor, initializes a modworks::SDK object to access API functionality.

**Example:**

```c++
modworks::SDK* mworks = new modworks::SDK(7, "e91c01b8882f4affeddd56c96111977b");
```

# Mods

## Add

```c++
void SDK::addMod(string name, string homepage, string summary, string logo_path,
                 string directory_path, string version, string changelog,
                 function<void(int, Mod*)> callback)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | string |  |
| homepage | string |  |
| summary | string |  |
| logo_path | string |  |
| directory_path | string |  |
| version | string |  |
| changelog | string |  |
| callback | string |  |

**Example:**

```c++
void onModAdded(int result, modworks::Mod* mod)
{
  if(result == 200)
  {
    cout<<"Mod added with id: "<<mod->id<<endl;
  }
}

[...]

mworks->addMod( "test22",
                "http://hello.com",
                "test test test test test test test test test test test test test test test",
                "logo.png",
                "dir/moddir",
                "0.0.1",
                "This is a changelog text",
                &onModAdded);
```