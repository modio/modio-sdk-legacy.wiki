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