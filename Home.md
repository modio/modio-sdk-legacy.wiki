Welcome to the mod.io SDK wiki. This wiki explains how to setup, use and build [mod.io SDK](https://sdk.mod.io) in your game or modding tool.

![](https://static.mod.io/v1/images/home/sdk.png)

# Contents

* [[Home]]
* [[Getting Started]]: Setup mod.io SDK into your game or modding tool.
* **SDK Methods:**
  * [[Initialization]]: Initialize the SDK before accessing the functionality.
  * [[User Authentication]]: Login using our simple email authentication flow.
  * [[Mods]]: Browse, Download, create, update and delete mods.
  * [[Modfiles]]: Download, upload and edit modfiles.
  * [[Images]]: Download images from mod.io.
  * [[Tags]]: Manage mod's tags.
* **Creators:** Customizables that help us creating filters and objects.
  * [[FilterCreator]]
  * [[ModCreator]]
  * [[ModfileCreator]]
* **Editors:** Customizables that help us editing objects.
  * [[ModEditor]]
  * [[ModfileEditor]]
* **Data Structures:** List of all C++ classes representing mod.io schemas.
  * [[Response]]
  * [[Mod]]
  * [[Modfile]]
  * [[Tag]]
  * [[Error]]
  * [[Media]]
  * [[User]]
  * [[Image]]
  * [[Avatar]]
  * [[Logo]]
  * [[RatingSummary]]
  * [[Filehash]]
* **Constants:** Learn about the constant definitions values expected as parameters or returned by the SDK.
  * [[Mod visibility]]
  * [[Mod status]]
  * [[Modfile states]]
  * [[Debug level]]
  * [[Response Codes]]
* **C Compatibility:** The mod.io SDK has multilanguage support using the C interface.
  * **Methods:**
    * [[Initialization and Shutdown (C compatible)]]: Initialize the SDK before accessing the functionality.
    * [[User Authentication (C compatible)]]: Login using our simple email authentication flow.
    * [[Mods (C compatible)]]: Browse, Download, create, update and delete mods.
    * [[Modfiles (C compatible)]]: Download, upload and edit modfiles.
    * [[Images (C compatible)]]: Download images from mod.io.
    * [[Tags (C compatible)]]: Manage mod's tags.
    * [[Logs (C compatible)]]: Setup the debug level.
  * **Creators:** Customizables that help us creating filters and objects.
    * [[ModioFilterCreator]]
    * [[ModioModCreator]]
    * [[ModioModfileCreator]]
  * **Editors:** Customizables that help us editing objects.
    * [[ModioModEditor]]
    * [[ModioModfileEditor]]
  * **Data Structures:** List of all C structs representing mod.io schemas.
    * [[ModioResponse]]
    * [[ModioMod]]
    * [[ModioModfile]]
    * [[ModioTag]]
    * [[ModioError]]
    * [[ModioMedia]]
    * [[ModioUser]]
    * [[ModioImage]]
    * [[ModioAvatar]]
    * [[ModioLogo]]
    * [[ModioRatingSummary]]
    * [[ModioFilehash]]
* [[Building]]: Learn how to build mod.io dynamic libraries in different platforms.