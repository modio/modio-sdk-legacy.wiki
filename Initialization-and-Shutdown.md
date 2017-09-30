# Initialization

```c++
void modworks::init(int game_id, string api_key)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| game_id | int | Your game unique identifier |
| api_key | string | Your game unique API key, grab this from the [mod.works](http://mod.works) website |

Initializes mod.works SDK on your project to access API functionality. This will setup a `.modworks/` [[Root Directory]] as mod.works working directory. This must be called before any other mod.works function.

**Example:**

```c++
modworks::SDK* mworks = new modworks::SDK(7, "e91c01b8882f4affeddd56c96111977b");
```

# Shutdown

```c++
modworks::shutdown()
```

Call this to close and release mod.works SDK resources. No further SDK calls should be made after this.