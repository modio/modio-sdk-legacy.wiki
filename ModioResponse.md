**Wrapped by:** modio::[[Response]] class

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

**See also:** [[ModioError]]