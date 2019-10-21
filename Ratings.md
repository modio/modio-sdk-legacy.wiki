# addModRating

```c++
void Instance::addModRating(u32 mod_id, bool vote_up, const std::function<void(const modio::Response& response)>& callback);

```

API endpoint used: [Add Mod Rating](https://docs.mod.io/#add-mod-rating)

Submit a positive or negative rating for a mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `u32` | Mod's unique identifier. |
| vote_up  | `u32` | `true` represents a positive vote and `false` a negative one. |
| callback | `const std::function<void(const modio::Response& response)>&` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `const modio::Response&` | [[modio::Response]] object that contains the mod.io response status. |

## Example

```c++
modio_instance.addModRating(mod_id, vote, [&](const modio::Response& response)
{
  if(response.code == 201)
  {
    //Rating submitted successfully
  }
});
```

# getCurrentUserModRating

```c++
u32 Instance::getCurrentUserModRating(u32 mod_id);
```

API endpoint used: [Get User Ratings](https://docs.mod.io/#get-user-ratings)

Get a mod rating submitted by the authenticated user by providing the mod id. It returns an `u32`: `-1` means negative rating, `1` positive and `0` no rating.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `u32` | Id if the corresponding mod |

## Example

```c++
int rating_result = getCurrentUserModRating(mod_id);
```