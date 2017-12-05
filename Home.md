Welcome to the mod.io SDK wiki. This wiki explains how to setup, use and build [mod.io SDK](https://sdk.mod.io) in your game or modding tool.

![](https://static.mod.io/v1/images/home/sdk.png)

# Contents

* [[Getting Started]]: Setup mod.io SDK into your game or modding tool.
* **SDK Methods**
  * [[Initialization]]: Initialize the SDK before accessing the functionality.
  * [[User Authentication]]: Login using our simple email authentication flow.
  * [[Mods]]: Browse, Download, create, update and delete mods.
  * [[Modfiles]]: Download, upload and edit modfiles.
  * [[Images]]: Download images from mod.io.
  * [[Tags]]: Manage mod's tags.
* **Handlers**: Customizable handlers used to filter, create or update objects.
  * [[FilterHandler]]
  * [[ModfileHandler]]
  * [[ModHandler]]
* **Schemas:** List of all C++ classes representing mod.io schemas.
  * [[Response]]
  * [[Mod]]
  * [[Modfile]]
  * [[Tag]]
  * [[Error]]
  * [[Media]]
  * [[User]]
  * [[Image]]
  * [[RatingSummary]]
  * [[Filehash]]
* **Debugging**
  * [[Response Codes]]: Learn about the different server responses to ensure your requests were successful.
  * [[Logs]]: In case of errors, enable the logs to keep track of the mod.io internal processes.
* **C Compatibility:** The mod.io SDK has multilanguage support using the C interface.
  * **Methods**
    * [[Initialization and Shutdown (C compatible)]]: Initialize the SDK before accessing the functionality.
    * [[User Authentication (C compatible)]]: Login using our simple email authentication flow.
    * [[Mods (C compatible)]]: Browse, Download, create, update and delete mods.
    * [[Modfiles (C compatible)]]: Download, upload and edit modfiles.
    * [[Images (C compatible)]]: Download images from mod.io.
    * [[Tags (C compatible)]]: Manage mod's tags.
  * **Handlers**
    * [[ModioFilterHandler]]
    * [[ModioModfileHandler]]
    * [[ModioModHandler]]
  * **Schemas:** List of all C structs representing mod.io schemas.
    * [[ModioResponse]]
    * [[ModioMod]]
    * [[ModioModfile]]
    * [[ModioTag]]
    * [[ModioError]]
    * [[ModioMedia]]
    * [[ModioUser]]
    * [[ModioImage]]
    * [[ModioRatingSummary]]
    * [[ModioFilehash]]
* [[Building]]: Learn how to build mod.io dynamic libraries in different platforms.