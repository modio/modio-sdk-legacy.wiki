# setModEventsPollInterval

```c++
void instance::setModEventsPollInterval(u32 interval_in_seconds);
```

Mod events triggers automatic updates to local mod profile data and modfiles. By default, it occurs every 30s, but you can override that interval using this function.

**Example:**

```c++
modio_instance.setModEventsPollInterval(interval_in_seconds);
```

# setUserEventsPollInterval

```c++
void instance::setUserEventsPollInterval(u32 interval_in_seconds);
```

User events triggers automatic installs and uninstalls when a user subscribes. By default, it occurs every 15s, but you can override that interval using this function.

**Example:**

```c++
modio_instance.setUserEventsPollInterval(interval_in_seconds);
```