# modioGetModTags

```c++
void modioGetModTags(void* object, u32 mod_id, void (*callback)(void* object, ModioResponse response, u32 mod_id, ModioTag* tags_array, u32 tags_array_size));
```

Wrapped by: [[Tags#getmodtags]]

API endpoint used: [Get Mod Tags](https://docs.mod.io/#get-mod-tags)

Returns all the tags corresponding a mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context paramter. |
| mod_id   | `u32` | Mod's unique identifier. |
| callback | `void (*callback)(void* object, ModioResponse response, u32 mod_id, ModioTag* tags_array, u32 tags_array_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object          | `void*` | Context paramter. |
| response        | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_id          | `u32` | Mod's unique identifier. |
| tags_array      | `ModioTag*` | Array containing the [[ModioTag]] objects returned. |
| tags_array_size | `u32` | Tags array size. |

## Example

```c++
void onGetModTags(void* object, ModioResponse response, u32 mod_id, ModioTag* tags_array, u32 tags_array_size)
{
  if(response.code == 200)
  {
    //Tags retrieved successfully
  }
}

[...]

modioGetModTags(NULL, mod.id, &onGetModTags);
```

# modioAddModTags

```c++
void modioAddModTags(void* object, u32 mod_id, char** tags_array, u32 tags_array_size, void (*callback)(void* object, ModioResponse response, u32 mod_id, ModioTag* tags_array, u32 tags_array_size));
```

Wrapped by: [[Tags#addmodtags]]

API endpoint used: [Add Mod Tag](https://docs.mod.io/#add-mod-tag)

Adds one or more tags to a mod. Tags are supplied as a char* array.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object     | `void*` | Context paramter. |
| mod_id     | `u32` | Mod's unique identifier. |
| tags_array | `char**` | Array containing the tags to be added. |
| tags_array_size | `u32` | Tags array size. |
| callback   | `void (*callback)(void* object, ModioResponse response, u32 mod_id, ModioTag* tags_array, u32 tags_array_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object     | `void*` | Context paramter. |
| response   | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_id     | `u32` | Mod's unique identifier. |
| tags_array      | `ModioTag*` | Array containing the resulting [[ModioTag]] objects. |
| tags_array_size | `u32` | Tags array size. |

## Example

```c++
void onAddModTags(void* object, ModioResponse response, u32 mod_id)
{
  if(response.code == 201)
  {
    //Tags added successfully
  }
}

[...]

char** tags_array = (char**) malloc(1);
tags_array[0] = (char*) malloc(50);
strcpy(tags_array[0], "Hard\0");

modioAddModTags(NULL, mod.id, (char**)tags_array, 1, &onAddModTags);
```

# modioDeleteModTags

```c++
void modioDeleteModTags(void* object, u32 mod_id, char** tags_array, u32 tags_array_size, void (*callback)(void* object, ModioResponse response, u32 mod_id, ModioTag* tags_array, u32 tags_array_size));
```

Wrapped by: [[Tags#deletemodtags]]

API endpoint used: [Delete Mod Tag](https://docs.mod.io/#delete-mod-tag)

Deletes one or more tags to a mod. Tags are supplied as a char* array.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object          | `void*` | Context paramter. |
| mod_id          | `u32` | Mod's unique identifier. |
| tags_array      | `char**` | Array containing the tags to be deleted. |
| tags_array_size | `u32` | Tags array size. |
| callback        | `void (*callback)(void* object, ModioResponse response, u32 mod_id, ModioTag* tags_array, u32 tags_array_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object          | `void*` | Context paramter. |
| response        | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_id          | `u32` | Mod's unique identifier. |
| tags_array      | `ModioTag*` | Array containing the resulting [[ModioTag]] objects. |
| tags_array_size | `u32` | Tags array size. |

## Example

```c++

void onDeleteModTags(void* object, ModioResponse response, u32 mod_id)
{
  if(response.code == 201)
  {
    //Tags deleted successfully
  }
}

[...]

char** tags_array = (char**) malloc(1);
tags_array[0] = (char*) malloc(50);
strcpy(tags_array[0], "Hard\0");

modioDeleteModTags(NULL, mod.id, (char**)tags_array, 1, &onDeleteModTags);
```