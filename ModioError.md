The ModioError object is part of the [[ModioResponse]] object returned on every callback that interacts with mod.io. It contains all the information provided by mod.io in case your requests wasn't successful.

```c++
struct ModioError
{
  u32 code;
  char* message;
  char** errors_array;
  u32 errors_array_size;
};
```

API schema: [Error Object](https://docs.mod.io/#error-object)

C++ wrapper: [[modio::Error]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| code | `u32` | Http response code returned by mod.io. See [[Response Codes]] |
| message | `char*` | General error message |
| errors_array_size | `char**` | Error details |
| errors_array_size | `u32` | Error array size |