# struct ModioResponse TODO

| Name | Type | Description |
| ---- | ---- | ----------- |
| code | int |  |
| error | <a href="/DBolical/modioSDK/wiki/Data-Structures#struct-modioerror-todo">ModioError</a> |  |
| cursor_id | int |  |
| prev_id | int |  |
| next_id | int |  |
| result_count | int |  |

[[ModioError|Data-Structures#struct-modioerror-todo]]

# struct ModioError TODO

| Name | Type | Description |
| ---- | ---- | ----------- |
| code | int |  |
| message | char* |  |
| errors_array | char** |  |
| errors_array_size | int |  |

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
| id | int |  |
| game | int |  |
| member | int |  |
| price | double |  |
| datereg | int |  |
| dateup | int |  |
| logo | Image* |  |
| homepage | string |  |
| name | string |  |
| nameid | string |  |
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