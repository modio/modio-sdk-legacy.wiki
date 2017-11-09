```c++
struct ModioModHandler
{
  char* logo;
  char* name;
  char* homepage;
  char* summary;
  char* price;
  char* stock;
  char* description;
  char* metadata;
  char* nameid;
  char* modfile;
  Node* tags;
};
```

# modioInitModHandler

```c++
void modioInitModHandler(ModioModHandler* mod_handler)
```

# modioSetLogoPath

```c++
void modioSetLogoPath(ModioModHandler* mod_handler, char* logo_path)
```

# modioSetName

```c++
void modioSetName(ModioModHandler* mod_handler, char* name)
```

# modioSetHomepage

```c++
void modioSetHomepage(ModioModHandler* mod_handler, char* homepage)
```

# modioSetSummary

```c++
void modioSetSummary(ModioModHandler* mod_handler, char* summary)
```

# modioSetPrice

```c++
void modioSetPrice(ModioModHandler* mod_handler, double price)
```

# modioSetStock

```c++
void modioSetStock(ModioModHandler* mod_handler, int stock)
```

# modioSetDescription

```c++
void modioSetDescription(ModioModHandler* mod_handler, char* description)
```

# modioSetMetadata

```c++
void modioSetMetadata(ModioModHandler* mod_handler, char* metadata)
```

# modioSetNameid

```c++
void modioSetNameid(ModioModHandler* mod_handler, char* nameid)
```

# modioSetModfile

```c++
void MODIO_DLL modioSetModfile(ModioModHandler* mod_handler, int modfile)
```

# modioAddTag

```c++
void modioAddTag(ModioModHandler* mod_handler, char* tag)
```

# modioFreeModHandler

```c++
void modioFreeModHandler(ModioModHandler* mod_handler)
```