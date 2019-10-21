# modioSetModEventsPollInterval

```c++
void modioSetModEventsPollInterval(u32 interval_in_seconds);
```

Wrapped by: [[Configuration#setmodeventspollinterval]]

Mod events triggers automatic updates to local mod profile data and modfiles. By default, it occurs every 30s, but you can override that interval using this function.

**Example:**

```c++
modioSetModEventsPollInterval(interval_in_seconds);
```

# modioSetUserEventsPollInterval

```c++
void modioSetUserEventsPollInterval(u32 interval_in_seconds);
```

Wrapped by: [[Configuration#setusereventspollinterval]]

User events triggers automatic installs and uninstalls when a user subscribes. By default, it occurs every 15s, but you can override that interval using this function.

**Example:**

```c++
modioSetUserEventsPollInterval(interval_in_seconds);
```