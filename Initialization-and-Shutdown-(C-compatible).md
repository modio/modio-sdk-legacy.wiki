# Initialization

```c++
void MODIO_DLL modioInit(u32 environment, u32 game_id, char* api_key);
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| environment | `u32` | Server [[Environment]]. |
| game_id     | `u32` | Your game unique identifier |
| api_key | `char*` | Your game unique API key, grab this from the [mod.io](https://mod.io/apikey) website |

Initializes mod.io SDK on your project to access API functionality. This will setup a `.modio/` directory as mod.io working directory in your project path. This must be called before any other mod.io function.

**Example:**

```c++
modioInit(MODIO_ENVIRONMENT_TEST, 7, (char*)"e91c01b8882f4affeddd56c96111977b");
```

# Shutdown

```c++
void modioShutdown()
```

Call this to close and release mod.io SDK resources. No further SDK calls should be made after this.