The ModioMod structure is returned by the [[Mods]] functions. They represent mods created by the mod.io users.

```c++
class Mod
{
public:
  u32 id;
  u32 game_id;
  long date_added;
  long date_live;
  long date_updated;
  std::string homepage;
  std::string name;
  std::string name_id;
  std::string summary;
  std::string description;
  std::string metadata_blob;
  std::string profile_url;
  modio::Logo logo;
  modio::User submitted_by;
  modio::Media media;
  modio::Modfile modfile;
  modio::RatingSummary rating_summary;
  std::vector<modio::Tag> tags;
};
```

API schema: [Mod Object](https://docs.mod.io/#mod-object)

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | `u32` | Unique mod identifier |
| game_id | `u32` | Unique game identifier |
| date_added | `long` | Unix timestamp of date registered |
| date_live | `long` | Unix timestamp of date when set live |
| date_updated | `long` | Unix timestamp of date last updated |
| homepage | `std::string` | Mod homepage URL |
| name | `std::string` | Name of the mod |
| nameid | `std::string` | Unique SEO-friendly mod uri |
| summary | `std::string` | Brief summary of the mod |
| description | `std::string` | Description of the mod |
| metadata_blob | `std::string` | Metadata for the mod |
| profile_url | `std::string` | Official website url for the mod |
| logo | `Image` | [[Image]] object containing logo data |
| submitted_by | `User` | [[User]] object containing user data |
| media | `Media` | [[Media]] object containing media data |
| modfile | `Modfile` | [[Modfile]] object containing file data |
| rating_summary | `RatingSummary` | [[RatingSummary]] object containing rating data |
| tags | `std::vector<Tag>` | [[Tag]] object containing tags data |