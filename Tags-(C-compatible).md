# modioGetTags

```c++
void modioGetTags(void* object, int mod_id, void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size));
```

Wrapped by: [[Tags#modiogettags]]

API endpoint used: [Get All Mod Tags](https://docs.mod.io/#get-all-mod-tags)

Returns all the tags corresponding a mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context paramter. |
| mod_id   | `int` | Mod's unique identifier. |
| callback | `void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object          | `void*` | Context paramter. |
| response        | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_id          | `int` | Mod's unique identifier. |
| tags_array      | `ModioTag*` | Array containing the [[ModioTag]] objects returned. |
| tags_array_size | `int` | Tags array size. |

## Example

```c++
void onGetTags(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size)
{
  if(response.code == 200)
  {
    //Tags retrieved successfully
  }
}

[...]

modioGetTags(NULL, mod.id, &onGetTags);
```

# modioAddTags

```c++
void modioAddTags(void* object, int mod_id, char** tags_array, int tags_array_size, void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size));
```

Wrapped by: [[Tags#modioaddtags]]

API endpoint used: [Add Mod Tag](https://docs.mod.io/#add-mod-tag)

Adds one or more tags to a mod. Tags are supplied as a char* array.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object     | `void*` | Context paramter. |
| mod_id     | `int` | Mod's unique identifier. |
| tags_array | `char**` | Array containing the tags to be added. |
| tags_array_size | `int` | Tags array size. |
| callback   | `void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object     | `void*` | Context paramter. |
| response   | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_id     | `int` | Mod's unique identifier. |
| tags_array      | `ModioTag*` | Array containing the resulting [[ModioTag]] objects. |
| tags_array_size | `int` | Tags array size. |

## Example

```c++
void onAddTags(void* object, ModioResponse response, int mod_id)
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

modioAddTags(NULL, mod.id, (char**)tags_array, 1, &onAddTags);
```

# modioDeleteTags

```c++
void modioDeleteTags(void* object, int mod_id, char** tags_array, int tags_array_size, void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size));
```

Wrapped by: [[Tags#modiodeletetags]]

API endpoint used: [Delete Mod Tag](https://docs.mod.io/#delete-mod-tag)

Deletes one or more tags to a mod. Tags are supplied as a char* array.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object          | `void*` | Context paramter. |
| mod_id          | `int` | Mod's unique identifier. |
| tags_array      | `char**` | Array containing the tags to be deleted. |
| tags_array_size | `int` | Tags array size. |
| callback        | `void (*callback)(void* object, ModioResponse response, int mod_id, ModioTag* tags_array, int tags_array_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object          | `void*` | Context paramter. |
| response        | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_id          | `int` | Mod's unique identifier. |
| tags_array      | `ModioTag*` | Array containing the resulting [[ModioTag]] objects. |
| tags_array_size | `int` | Tags array size. |

## Example

```c++

void onDeleteTags(void* object, ModioResponse response, int mod_id)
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

modioDeleteTags(NULL, mod.id, (char**)tags_array, 1, &onDeleteTags);
```