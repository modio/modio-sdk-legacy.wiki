# modio::Instance

```c++
Instance(u32 environment, u32 id, const std::string& guid);
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| environment | `u32` | Server [[Environment]]. |
| game_id     | `u32` | Your game unique identifier. |
| api_key     | const std::string& | Your game unique API key, grab this from the [mod.io](https://mod.io/apikey) website. |

Initializes mod.io SDK on your project to access API functionality. This will setup a `.modio/` directory as mod.io working directory in your project's path.

**Example:**

```c++
modio::Instance modio_instance(MODIO_ENVIRONMENT_TEST, 7, "e91c01b8882f4affeddd56c96111977b");
```

# modio::process

```c++
Instance::process();
```

Processes callbacks and downloads. You should call this
Additionally does the following work behinds the scenes:
* Reinstalls modfiles if updated regardless if the user is logged in
* Redownloads installed mods cache regardless if the user is logged in. Mod cache information is accessible through getIntalledMods function.
* Installs the mod if the logged when user subscribed.
* Uninstalls the mod if the logged when user unsubscribed.

This functionality is achieved by polling the API Events endpoints. Polling occur every 15s by default so it should take about that amount of time to reflect the changes.

```c++
modio_instance.process();
```