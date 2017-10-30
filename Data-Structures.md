# struct ModioResponse

| Name | Type | Description |
| ---- | ---- | ----------- |
| code | int |  |
| error | <a href="/DBolical/modioSDK/wiki/Data-Structures#struct-modioerror">ModioError</a> |  |
| cursor_id | int |  |
| prev_id | int |  |
| next_id | int |  |
| result_count | int |  |

# struct ModioError

| Name | Type | Description |
| ---- | ---- | ----------- |
| code | int | Error code returned by the server. See TODO. |
| message | char\* | Error message returned by the server. |
| errors_array | char\*\* | String array containing the error messages returned by the server. |
| errors_array_size | int | Size of the errors array. |

# struct CurrentDownloadInfo TODO

| Name | Type | Description |
| ---- | ---- | ----------- |
| url | string |  |
| download_total | int |  |
| download_progress | int |  |

# class Image TODO

| Name | Type | Description |
| ---- | ---- | ----------- |
| full | string |  |
| thumbnail | string |  |
| filename | string |  |

# class Media TODO

| Name | Type | Description |
| ---- | ---- | ----------- |
| youtube | std::vector<string> |  |
| sketchfab | std::vector<string> |  |
| images | std::vector<Image*> |  |

# class ModioMod

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | int | Unique mod identifier. |
| game | int | Game identifier that is associated with this mod. |
| member | int | User identifier that is associated with this mod. |
| price | double | Mod price. TODO |
| datereg | int | Date where this mod was created. |
| dateup | int | Date where this mod was last updated. |
| logo | ModioImage* | Mod's logo |
| homepage | string | Mod official website. |
| name | string | Mod's name |
| nameid | string | Mod's unique string identifier. Can be choosen by the mod creator. |
| summary | string |  |
| description | string |  |
| metadata | string |  |
| media | Media* |  |
| modfile | Modfile* |  |
| ratings | Ratings* |  |
| tag | Tag* |  |

# class Modfile TODO

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | int |  |
| mod | int |  |
| member | int |  |
| datevirus | int |  |
| virusstatus | int |  |
| viruspositive | int |  |
| filesize | long |  |
| filehash | string |  |
| filename | string |  |
| version | string |  |
| virustotal | string |  |
| changelog | string |  |
| download | string |  |

# class Ratings TODO

| Name | Type | Description |
| ---- | ---- | ----------- |
| total | int |  |
| positive | int |  |
| negative | int |  |
| weighted | double |  |
| percentage | int |  |
| stars | int |  |
| text | string |  |

# class Tag TODO

| Name | Type | Description |
| ---- | ---- | ----------- |
| game | int |  |
| mod | int |  |
| date | int |  |
| member | int |  |
| tag | string |  |