# modioGetAuthenticatedUser

```c++
void modioGetAuthenticatedUser(void* object, void (*callback)(void* object, ModioResponse response, ModioUser user));
```

Wrapped by: [[Me#getauthenticateduser]]

API endpoint used: [Get Authenticated User](https://docs.mod.io/#get-authenticated-user)

Get the authenticated user details. Successful request will return a [[User]] Object.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| callback | `void (*callback)(void* object, ModioResponse response, ModioUser user)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| response | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| user     | `ModioUser` | [[ModioUser]] object returned. |

## Example

```c++
void onGetAuthenticatedUser(void* object, ModioResponse response, ModioUser user)
{
  if(response.code == 200)
  {
    //User retrieved successfully
  }
}

[...]

modioGetAuthenticatedUser(NULL, &onGetAuthenticatedUser);
```

# modioGetUserSubscriptions

```c++
void modioGetUserSubscriptions(void* object, ModioFilterCreator filter, void (*callback)(void* object, ModioResponse response, ModioMod mods[], u32 mods_size));
```

Wrapped by: [[Me#getusersubscriptions]]

API endpoint used: [Get All Mods](https://docs.mod.io/#get-all-mods)

Browse mods on mod.io, can be filtered using the [[ModioFilterCreator]].

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| filter   | `ModioFilterCreator*` | [[ModioFilterCreator]] object to be customized. |
| callback | `void (*callback)(void* object, ModioResponse response, ModioMod mods[], u32 mods_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object    | `void*` | Context parameter. |
| response  | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mods      | `ModioMod[]` | [[ModioMod]] array containing the returned mods. |
| mods_size | `u32` | Mod array size. |

## Example

```c++
void onGetUserSubscriptions(void* object, ModioResponse response, ModioMod* mods, u32 mods_size)
{
  if(response.code == 200)
  {
    //User subscriptions retrieved successfully
  }
}

[...]

ModioFilterCreator filter;
modioInitFilter(&filter);
modioSetFilterLimit(&filter,3);

modioGetUserSubscriptions(NULL, filter, &onGetUserSubscriptions);
```

# modioGetUserEvents

```c++
void modioGetUserEvents(void* object, ModioFilterCreator filter, void (*callback)(void* object, ModioResponse response, ModioEvent* events_array, u32 events_array_size));

```

Wrapped by: [[Events#getuserevents]]

API endpoint used: [Get User Events](https://docs.mod.io/#get-user-events)

Get events that have been fired specific to the user. The result can be filtered using the [[ModioFilterCreator]].

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context paramter. |
| filter   | `ModioFilterCreator*` | [[ModioFilterCreator]] object to be customized. |
| callback | `void (*callback)(void* object, ModioResponse response, ModioEvent* mod_events_array, u32 mod_events_array_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object                | `void*` | Context paramter. |
| response              | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mod_events_array      | `ModioEvent*` | Array containing the [[ModioEvent]] objects returned. |
| mod_events_array_size | `u32` | Mod events array size. |

## Example

```c++
void onGetAllModEvents(void* object, ModioResponse response, ModioEvent* mod_events_array, u32 mod_events_array_size)
{
  if(response.code == 200)
  {
    //Mod events retrieved successfully
  }
}

[...]

ModioFilterCreator filter_creator;
modioInitFilter(&filter_creator);
modioSetFilterLimit(&filter_creator,3);

modioGetModEvents(NULL, filter, &onGetAllModEvents);
```

# modioGetUserGames

```c++
void modioGetUserGames(void* object, ModioFilterCreator filter, void (*callback)(void* object, ModioResponse response, ModioGame games[], u32 games_size));
```

Wrapped by: [[Me#getusergames]]

API endpoint used: [Get User Games](https://docs.mod.io/#get-user-games)

Browse mods on mod.io, can be filtered using the [[ModioFilterCreator]].

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| filter   | `ModioFilterCreator*` | [[ModioFilterCreator]] object to be customized. |
| callback | `void (*callback)(void* object, ModioResponse response, ModioGame games[], u32 games_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object     | `void*` | Context parameter. |
| response   | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| games      | `ModioGame[]` | [[ModioGame]] array. |
| games_size | `u32` | Games array size. |

## Example

```c++
void onGetUserGames(void* object, ModioResponse response, ModioGame* games, u32 games_size)
{
  if(response.code == 200)
  {
    //User games retrieved successfully
  }
}

[...]

ModioFilterCreator filter;
modioInitFilter(&filter);
modioSetFilterLimit(&filter,3);

modioGetUserGames(NULL, filter, &onGetUserGames);
```

# modioGetUserMods

```c++
void modioGetUserMods(void* object, ModioFilterCreator filter, void (*callback)(void* object, ModioResponse response, ModioMod mods[], u32 mods_size));
```

Wrapped by: [[Me#getusermods]]

API endpoint used: [Get User Mods](https://docs.mod.io/#get-user-mods)

Get all mods the authenticated user added or is a team member of. Successful request will return an array of [[ModioMod]] Objects.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| filter   | `ModioFilterCreator*` | [[ModioFilterCreator]] object to be customized. |
| callback | `void (*callback)(void* object, ModioResponse response, ModioMod mods[], u32 mods_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object    | `void*` | Context parameter. |
| response  | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| mods      | `ModioMod[]` | [[ModioMod]] array. |
| mods_size | `u32` | Mods array size. |

## Example

```c++
void onGetUserMods(void* object, ModioResponse response, ModioMod* mods, u32 mods_size)
{
  if(response.code == 200)
  {
    //User mods retrieved successfully
  }
}

[...]

ModioFilterCreator filter;
modioInitFilter(&filter);
modioSetFilterLimit(&filter,3);

modioGetUserMods(NULL, filter, &onGetUserMods);
```

# modioGetUserModfiles

```c++
void modioGetUserModfiles(void* object, ModioFilterCreator filter, void (*callback)(void* object, ModioResponse response, ModioModfile modfiles[], u32 modfiles_size));
```

Wrapped by: [[Me#getusermodfiles]]

API endpoint used: [Get User Modfiles](https://docs.mod.io/#get-user-modfiles)

Get all modfiles the authenticated user uploaded. Successful request will return an array of [[ModioModfile]] Objects.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object   | `void*` | Context parameter. |
| filter   | `ModioFilterCreator*` | [[ModioFilterCreator]] object to be customized. |
| callback | `void (*callback)(void* object, ModioResponse response, ModioModfile modfiles[], u32 modfiles_size)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| object        | `void*` | Context parameter. |
| response      | `ModioResponse` | [[ModioResponse]] object that contains the mod.io response status. |
| modfiles      | `ModioMofile[]` | [[ModioModfile]] array. |
| modfiles_size | `u32` | Modfile array size. |

## Example

```c++
void onGetUserModfiles(void* object, ModioResponse response, ModioModfile* modfiles, u32 modfiles_size)
{
  if(response.code == 200)
  {
    //User modfiles retrieved successfully
  }
}

[...]

ModioFilterCreator filter;
modioInitFilter(&filter);
modioSetFilterLimit(&filter,3);

modioGetUserModfiles(NULL, filter, &onGetUserModfiles);
```