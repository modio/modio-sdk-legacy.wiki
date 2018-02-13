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
  * [[Events]]: Query and listen to game and mod events.
  * [[Me]]: Query games and mods related to the authenticated user.
* **Creators:** Customizables that help us creating filters and objects.
  * [[FilterCreator]]
  * [[ModCreator]]
  * [[ModfileCreator]]
* **Editors:** Customizables that help us editing objects.
  * [[ModEditor]]
  * [[ModfileEditor]]
* **Schemas:** List of all C++ classes representing mod.io schemas.
  * [[Avatar]]
  * [[Download]]
  * [[Error]]
  * [[Filehash]]
  * [[Game]]
  * [[GameTagOption]]
  * [[Header]]
  * [[Icon]]
  * [[Image]]
  * [[Logo]]
  * [[Media]]
  * [[MetadataKVP]]
  * [[Mod]]
  * [[ModEvent]]
  * [[Modfile]]
  * [[RatingSummary]]
  * [[Response]]
  * [[Tag]]
  * [[User]]
* **Constants:** Learn about the constant definitions values expected as parameters or returned by the SDK.
  * [[Mod visibility]]
  * [[Status]]
  * [[Modfile states]]
  * [[Debug level]]
  * [[Environment]]
  * [[Event type]]
  * [[Presentation option]]
  * [[Submission option]]
  * [[Curation option]]
  * [[Community options]]
  * [[Revenue options]]
  * [[API Access options]]
* **C Compatibility:** The mod.io SDK has multilanguage support using the C interface.
  * **Methods:**
    * [[Initialization and Shutdown (C compatible)]]
    * [[User Authentication (C compatible)]]
    * [[Mods (C compatible)]]
    * [[Modfiles (C compatible)]]
    * [[Images (C compatible)]]
    * [[Subscriptions (C compatible)]]
    * [[Ratings (C compatible)]]
    * [[Tags (C compatible)]]
    * [[Logs (C compatible)]]
    * [[Events (C compatible)]]
    * [[Me (C compatible)]]
  * **Creators:** Customizables that help us creating filters and objects.
    * [[ModioFilterCreator]]
    * [[ModioModCreator]]
    * [[ModioModfileCreator]]
  * **Editors:** Customizables that help us editing objects.
    * [[ModioModEditor]]
    * [[ModioModfileEditor]]
  * **Schemas:** List of all C structs representing mod.io schemas.
    * [[ModioAvatar]]
    * [[ModioDependency]]
    * [[ModioDownload]]
    * [[ModioError]]
    * [[ModioFilehash]]
    * [[ModioGame]]
    * [[ModioGameTagOption]]
    * [[ModioHeader]]
    * [[ModioIcon]]
    * [[ModioFilehash]]
    * [[ModioImage]]
    * [[ModioListNode]]
    * [[ModioLogo]]
    * [[ModioMedia]]
    * [[ModioMetadataKVP]]
    * [[ModioMod]]
    * [[ModioModEvent]]
    * [[ModioModfile]]
    * [[ModioRatingSummary]]
    * [[ModioResponse]]
    * [[ModioTag]]
    * [[ModioUser]]
* [[Building]]: Learn how to build mod.io dynamic libraries in different platforms.