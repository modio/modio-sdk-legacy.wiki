# modioInit

```c++
void modioInit(u32 environment, u32 game_id, char* api_key);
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

# modioProcess

```c++
void modioProcess();
```

This function handles transfers and callbacks in an non-blocking way. We recommend calling it regularly when performance is not critical, for example in menus or modding tools. Be mindful this function may impact the frame rate and online latency, we recommend not calling it in-game or better yet you could let your players decide.
Additionally does the following work behinds the scenes:
* Installs mods when the logged user subscribed.
* Uninstalls mods when the logged user unsubscribed.
* Reinstalls modfiles when a new version is available regardless if the user is logged in.
* Redownloads installed mods cache regardless if the user is logged in. Mod cache information is accessible through the [getInstalledMods](Downloads#getinstalledmods) function.

This functionality is achieved by polling the [API events](https://docs.mod.io/#events) endpoints. Polling occur every 15s by default so it should take about that amount of time to reflect the changes.

**Example:**

```c++
modioProcess();
```

# modioShutdown

```c++
void modioShutdown()
```

Call this to close and release mod.io SDK resources. No further SDK calls should be made after this.