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

The ModioResponse object is a struct containing the response code, errors and cursor data form mod.io. This object is returned on every callback and you can use it to check if your request was successful and to browse objects properly using the cursor filters.

See also: [API Errors](https://docs.mod.io/#errors), [API Response Codes](https://docs.mod.io/#response-codes), [Response formats](https://docs.mod.io/#response-formats), [API cursors and objects](https://docs.mod.io/#cursors-and-offsets)