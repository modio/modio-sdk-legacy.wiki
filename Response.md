```c++
struct ModioResponse
{
  int code;
  ModioError* error;
  int cursor_id;
  int prev_id;
  int next_id;
  int result_count;
};
```

The ModioResponse object is a struct containing the response code, errors and cursor data form mod.io. This object is returned on every callback that interacts with mod.io and you can use it to check if your request was successful and to browse objects properly using the cursor filters.

| Name | Type | Description |
| ---- | ---- | ----------- |
| code | int | Http code returned by mod.io. |
| error | ModioError* | [[ModioError]] object containing the errors description in case  |
| cursor_id | int | Cursor id supplied via the [[Filtering]] methods. Defaults to -1 in case it was not supplied. See the [API cursor documentation](https://docs.mod.io/#cursor)  |
| prev_id | int | Previous cursor id supplied via the [[Filtering]] methods. Defaults to -1 in case it was not supplied. See the [API prev cursor documentation](https://docs.mod.io/#prev-cursors-only) |
| next_id | int | Next cursor id to be supplied based on the current cursor supplied via the [[Filtering]] methods. Defaults to -1 in case a cursor was not was not supplied. See the [API cursor documentation](https://docs.mod.io/#cursor) |
| result_count | int | The number of results returned. |

See also: [API Errors](https://docs.mod.io/#errors), [API Response Codes](https://docs.mod.io/#response-codes), [Response formats](https://docs.mod.io/#response-formats), [API cursors and objects](https://docs.mod.io/#cursors-and-offsets)