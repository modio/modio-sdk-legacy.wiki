# modioSetDownloadListener

```c++
void modioSetUploadListener(void (*callback)(u32 response_code, u32 mod_id)); 
```

C++ wrapper: [[Downloads#setuploadlistener]]

Registers a function to be called every time a modfile upload finishes.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | `void (*callback)(u32 response_code, u32 mod_id)` | Function to be called every time a modfile upload finishes. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response_code | `u32` | Response code from mod.io backend. See [[Response Codes]]. |
| mod_id        | `u32` | Id of the mod that was just uploaded. |

## Examples

```c++
void onAddModfile(u32 response_code, u32 mod_id)
{
  if (response_code == 201)
  {
    //Modfile uploaded successfully
  }
}

[...]

modioSetUploadListener(&onAddModfile);
```

