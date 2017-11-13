Welcome to the mod.io SDK wiki. This wiki explains how to setup, use and build [mod.io SDK](https://sdk.mod.io) in your game or modding tool.

![](https://static.mod.io/v1/images/home/sdk.png)

# Contents

# Contents

* [[Getting Started]]: Setup mod.io SDK into your game or modding tool.
* [[Initialization and Shutdown]]: Initialize the SDK before accessing the functionality.
* **SDK Methods**
  * [[User Authentication]]: Login using our simple email authentication flow.
  * [[Mods]]: Browse, Download, create, update and delete mods.
  * [[Modfiles]]: Download, upload and edit modfiles.
  * [[Media]]: Download images from mod.io.
  * [[Tags]]: Manage mod's tags.
* [[ModioFilter]] Customizable object that will help you filter your queries.
* **Handlers:** Customizable handlers used to create and update objects.
  * [[ModioModfileHandler]]
  * [[ModioModHandler]]
* **Data Structures** List of all structs representing mod.io schemas.
  * [[ModioResponse]]
  * [[ModioMod]]
  * [[ModioTag]]
  * [[ModioError]]
  * [[ModioMedia]]
  * [[ModioMember]]
  * [[ModioImage]]
  * [[ModioRatings]]
* **Debugging**
  * [[Response Codes]]: Learn about the different server reponses to ensure your requests were successful.
  * [[Logs]]: In case of errors, enable the logs to keep track of the mod.io internal processes.
* [[Root Directory]]: Mod.io SDK handles all the data under a `mod.io/` directory.
* [[Building]]: Learn how to build mod.io dynamic libraries in different platforms.