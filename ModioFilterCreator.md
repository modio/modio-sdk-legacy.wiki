The [[ModioFilterCreator]] is passed to [[Mods (C compatible)]] functions to filter the results. Instead of editing the struct directly, we recommend you to customize it using the ModioFilterCreator [functions](#functions).

Filtering API documentation: [Filtering](https://docs.mod.io/#filtering)

# modioSetFilterSort

```c++
void modioSetFilterSort(ModioFilterCreator* filter, char* field, bool ascending);
```

API filtering parameter: [_sort (Sort)](https://docs.mod.io/#_sort-sort)

Sort by a column, on ascending or descending order.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| field | char* | Column where the sorting is applied |
| ascending | bool | If set to true the result will be sorted on ascending order, otherwise on descending order |

# modioSetFilterLimit

```c++
void modioSetFilterLimit(ModioFilterCreator* filter, u32 limit)
```

API filtering parameter: [_limit (Limit)](https://docs.mod.io/#_limit-limit)

Limit the number of results for a request.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| limit | u32 | Number of results |

# modioSetFilterOffset

```c++
void modioSetFilterOffset(ModioFilterCreator* filter, u32 offset)
```

API filtering parameter: [_offset](https://docs.mod.io/#offset)

Excludes a given amount of registers ordered by id. Use this to paginate your results combined with [modioSetFilterLimit](#modiosetfilterlimit).

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| offset | u32 | Amount to registers to be excluded from the result ordered by id |

# modioSetFilterFullTextSearch

```c++
void modioSetFilterFullTextSearch(ModioFilterCreator* filter, char* text)
```

API filtering parameter: [_q (Full text search)](https://docs.mod.io/#_q-full-text-search)

Full-text search is a lenient search filter that is only available if the object you are querying contains a name column.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| text | char* | Searched text |

# modioSetFilterCacheMaxAgeSeconds

```c++
void modioSetFilterCacheMaxAgeSeconds(ModioFilterCreator* filter, u32 max_age_seconds)
```

API filtering parameter: N/A

Maximum time in seconds that a fetched response will be allowed to be reused from the local cache.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter          | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| max_age_seconds | u32 | Maximum cache age allowed. |

# modioAddFilterLikeField

```c++
void modioAddFilterLikeField(ModioFilterCreator* filter, char* field, char* value)
```

API filtering parameter: [_lk (Like)](https://docs.mod.io/#lk-like)

Where the string supplied matches the preceding column value. This is the equivalent to SQL's LIKE. The * wildcard is supported e.g. `addFilterLikeField(filter, "name", "The world of *")`.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| field | char* | Filtered column |
| value | char* | String filter value. Supports the * wildcard. |

# modioAddFilterNotLikeField

```c++
void modioAddFilterNotLikeField(ModioFilterCreator* filter, char* field, char* value)
```

API filtering parameter: [-not-lk (Not like)](https://docs.mod.io/#not-lk-not-like)

Where the string supplied does not match the preceding column value. This is the equivalent to SQL's NOT LIKE. The * wildcard is supported e.g. `addFilterNotLikeField(filter, "name", "The world of *")`.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| field | char* | Filtered column |
| value | char* | String filter value. Supports the * wildcard. |

# modioAddFilterInField

```c++
void modioAddFilterInField(ModioFilterCreator* filter, char* field, char* value)
```

API filtering parameter: [-in (In)](https://docs.mod.io/#in-in)

Where the supplied list of values appears in the preceding column value. This is the equivalent to SQL's IN.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| field | char* | Filtered column |
| value | char* | Filter value |

# modioAddFilterNotInField

```c++
void modioAddFilterNotInField(ModioFilterCreator* filter, char* field, char* value)
```

API filtering parameter: [-not-in (Not In)](https://docs.mod.io/#not-in-not-in)

Where the supplied list of values does not in the preceding column value. This is the equivalent to SQL's NOT IN

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| field | char* | Filtered column |
| value | char* | Filter value |

# modioAddFilterMinField

```c++
void modioAddFilterMinField(ModioFilterCreator* filter, char* field, double value)
```

API filtering parameter: [-min (Min)](https://docs.mod.io/#min-min)

Where the preceding column value is greater than or equal to the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| field | char* | Filtered column |
| value | double | Filter value |

# modioAddFilterMaxField

```c++
void modioAddFilterMaxField(ModioFilterCreator* filter, char* field, double value)
```

API filtering parameter: [-max (Max)](https://docs.mod.io/#max-max)

Where the preceding column value is smaller than or equal to the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| field | char* | Filtered column |
| value | double | Filter value |

# modioAddFilterSmallerThanField

```c++
void modioAddFilterSmallerThanField(ModioFilterCreator* filter, char* field, double value)
```

API filtering parameter: [-st (Smaller Than)](https://docs.mod.io/#st-smaller-than)

Where the preceding column value is smaller than the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| field | char* | Filtered column |
| value | double | Filter value |

# modioAddFilterGreaterThanField

```c++
void modioAddFilterGreaterThanField(ModioFilterCreator* filter, char* field, double value)
```

API filtering parameter: [-gt (Greater Than)](https://docs.mod.io/#gt-greater-than)

Where the preceding column value is greater than the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| field | char* | Filtered column |
| value | double | Filter value |

# modioAddFilterNotEqualField

```c++
void modioAddFilterNotEqualField(ModioFilterCreator* filter, char* field, char* value)
```

API filtering parameter: [-not (Not Equal To)](https://docs.mod.io/#not-not-equal-to)

Where the preceding column value does not equal the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterCreator* | [[ModioFilterCreator]] object to be customized |
| field | char* | Filtered column |
| value | char* | Filter value |