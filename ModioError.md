```c++
struct ModioError
{
  int code;
  char* message;
  char** errors_array;
  int errors_array_size;
};
```