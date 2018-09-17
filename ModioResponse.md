The ModioResponse object is a struct containing the response code, errors and cursor data form mod.io. This object is returned on every callback that interacts with mod.io and you can use it to check if your request was successful and to browse objects properly using the cursor filters.

```c++
struct ModioResponse
{
  u32 code;
  u32 result_count;
  u32 result_limit;
  i32 result_offset;
  u32 result_total;
  ModioError error;
};
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| code          | `u32` | Http code returned by mod.io. |
| result_count  | `u32` | Number of results returned in the current request. |
| result_limit  | `u32` | Maximum number of results returned. Defaults to 100 unless overridden by _limit. |
| result_offset | `i32` | Number of results skipped over. Defaults to 1 unless overridden by _offset. |
| result_total  | `i32` | Total number of results found. |
| error         | `ModioError` | [[ModioError]] object containing the errors description in case  |

See also: [API Errors](https://docs.mod.io/#errors), [API Response Codes](https://docs.mod.io/#response-codes), [Response formats](https://docs.mod.io/#response-formats), [API cursors and objects](https://docs.mod.io/#cursors-and-offsets)