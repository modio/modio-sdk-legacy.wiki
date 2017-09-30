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