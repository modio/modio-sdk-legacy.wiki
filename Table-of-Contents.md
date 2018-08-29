* [[Home]]
* [[Getting Started]]: Setup mod.io SDK into your game or modding tool.
* **SDK Methods:**
  * [[Initialization and process]]: Initialize the SDK before accessing the functionality.
  * [[User Authentication]]: Login using our simple email authentication flow.
  * [[Mods]]: Browse, Download, create, update and delete mods.
  * [[Modfiles]]: Upload and edit modfiles.
  * [[Images and Media]]: Upload, edit and download images and media in mod.io.
  * [[Tags]]: Manage mod's tags.
  * [[Events]]: Query and listen to game and mod events.
  * [[Me]]: Query games and mods related to the authenticated user.
  * [[Downloads]]: Install, uninstall and manage the mod download queue.
  * [[Dependencies]]: Manage mod's soft dependencies.
  * [[Comments]]: Get and delete comments.
  * [[Reports]]: Report content violating the terms of use.
* **Creators:** Customizables that help us creating filters and objects.
  * [[modio::FilterCreator]]
  * [[modio::ModCreator]]
  * [[modio::ModfileCreator]]
* **Editors:** Customizables that help us editing objects.
  * [[modio::ModEditor]]
  * [[modio::ModfileEditor]]
* **Schemas:** List of all C++ classes representing mod.io schemas.
  * [[modio::Avatar]]
  * [[modio::Dependency]]
  * [[modio::Comment]]
  * [[modio::Download]]
  * [[modio::Error]]
  * [[modio::Filehash]]
  * [[modio::Game]]
  * [[modio::GameTagOption]]
  * [[modio::Header]]
  * [[modio::Icon]]
  * [[modio::Image]]
  * [[modio::InstalledMod]]
  * [[modio::Logo]]
  * [[modio::Media]]
  * [[modio::MetadataKVP]]
  * [[modio::Mod]]
  * [[modio::Event]]
  * [[modio::Modfile]]
  * [[modio::RatingSummary]]
  * [[modio::Response]]
  * [[modio::Tag]]
  * [[modio::User]]
* **Constants:** Learn about the constant definitions values expected as parameters or returned by the SDK.
  * [[Mod visibility]]
  * [[Status]]
  * [[Mod states]]
  * [[Debug level]]
  * [[Environment]]
  * [[Event type]]
  * [[Presentation option]]
  * [[Submission option]]
  * [[Curation option]]
  * [[Community options]]
  * [[Revenue options]]
  * [[API Access options]]
  * [[Report type]]
* **C Compatibility:** The mod.io SDK has multilanguage support using the C interface.
  * **Methods:**
    * [[Initialization, Process and Shutdown (C compatible)]]
    * [[User Authentication (C compatible)]]
    * [[Mods (C compatible)]]
    * [[Modfiles (C compatible)]]
    * [[Images and Media (C compatible)]]
    * [[Subscriptions (C compatible)]]
    * [[Ratings (C compatible)]]
    * [[Tags (C compatible)]]
    * [[Logs (C compatible)]]
    * [[Events (C compatible)]]
    * [[Me (C compatible)]]
    * [[Downloads (C compatible)]]
    * [[Dependencies (C compatible)]]
    * [[Comments (C compatible)]]
    * [[Reports (C compatible)]]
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
    * [[ModioComment]]
    * [[ModioDownload]]
    * [[ModioError]]
    * [[ModioFilehash]]
    * [[ModioGame]]
    * [[ModioGameTagOption]]
    * [[ModioHeader]]
    * [[ModioIcon]]
    * [[ModioFilehash]]
    * [[ModioImage]]
    * [[ModioInstalledMod]]
    * [[ModioListNode]]
    * [[ModioLogo]]
    * [[ModioMedia]]
    * [[ModioMetadataKVP]]
    * [[ModioMod]]
    * [[ModioEvent]]
    * [[ModioModfile]]
    * [[ModioRatingSummary]]
    * [[ModioResponse]]
    * [[ModioTag]]
    * [[ModioUser]]
* [[Building]]: Learn how to build mod.io dynamic libraries in different platforms.