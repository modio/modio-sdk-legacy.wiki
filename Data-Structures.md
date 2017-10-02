# struct CurrentDownloadInfo

| Name | Type | Description |
| ---- | ---- | ----------- |
| url | string |  |
| download_total | int |  |
| download_progress | int |  |

# class Image

| Name | Type | Description |
| ---- | ---- | ----------- |
| full | string |  |
| thumbnail | string |  |
| filename | string |  |

# class Media

| Name | Type | Description |
| ---- | ---- | ----------- |
| youtube | std::vector<string> |  |
| sketchfab | std::vector<string> |  |
| images | std::vector<Image*> |  |

# class Mod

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

# class Modfile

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

# class Ratings

| Name | Type | Description |
| ---- | ---- | ----------- |
| total | int |  |
| positive | int |  |
| negative | int |  |
| weighted | double |  |
| percentage | int |  |
| stars | int |  |
| text | string |  |

# class Tag

| Name | Type | Description |
| ---- | ---- | ----------- |
| game | int |  |
| mod | int |  |
| date | int |  |
| member | int |  |
| tag | string |  |