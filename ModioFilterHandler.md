The [[ModioFilterHandler]] is passed to [[Mods (C compatible)]] functions to filter the results.

Filtering API documentation: [Filtering](https://docs.mod.io/#filtering)

# modioSetFilterSort

```c++
void modioSetFilterSort(ModioFilterHandler* filter, char* field, bool ascending);
```

API filtering parameter: [_sort (Sort)](https://docs.mod.io/#_sort-sort)

Sort by a column, on ascending or descending order.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| field | char* | Column where the sorting is applied |
| ascending | bool | If set to true the result will be sorted on ascending order, otherwise on descending order |

# modioSetFilterLimit

```c++
void modioSetFilterLimit(ModioFilterHandler* filter, int limit)
```

API filtering parameter: [_limit (Limit)](https://docs.mod.io/#_limit-limit)

Limit the number of results for a request.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| limit | int | Number of results |

# modioSetFilterOffset

```c++
void modioSetFilterOffset(ModioFilterHandler* filter, int offset)
```

API filtering parameter: [_offset](https://docs.mod.io/#offset)

Excludes a given amount of registers ordered by id. Use this to paginate your results combined with [modioSetFilterLimit](#modiosetfilterlimit). Alternatively, use [modioSetFilterCursor](#modiosetfiltercursor) which offers a better performance.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| offset | int | Amount to registers to be excluded from the result ordered by id |

# modioSetFilterCursor

```c++
void modioSetFilterCursor(ModioFilterHandler* filter, int cursor)
```

API filtering parameter: [_cursor](https://docs.mod.io/#cursor)

Excludes registers with an id lesser that the cursor value. Use this to paginate your results combined with [modioSetFilterLimit](#modiosetfilterlimit). Alternatively, use [modioSetFilterOffset](#modiosetfilteroffset) which offers a simpler interface.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| cursor | int | Cursor value |

# modioSetFilterFullTextSearch

```c++
void modioSetFilterFullTextSearch(ModioFilterHandler* filter, char* text)
```

API filtering parameter: [_q (Full text search)](https://docs.mod.io/#_q-full-text-search)

Full-text search is a lenient search filter that is only available if the object you are querying contains a name column.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| text | char* | Searched text |

# modioAddFilterLikeField

```c++
void modioAddFilterLikeField(ModioFilterHandler* filter, char* field, char* value)
```

API filtering parameter: [_lk (Like)](https://docs.mod.io/#lk-like)

Where the string supplied matches the preceding column value. This is the equivalent to SQL's LIKE. The * wildcard is supported e.g. `addFilterLikeField(filter, "name", "The world of *")`.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| field | char* | Filtered column |
| value | char* | String filter value. Supports the * wildcard. |

# modioAddFilterNotLikeField

```c++
void modioAddFilterNotLikeField(ModioFilterHandler* filter, char* field, char* value)
```

API filtering parameter: [-not-lk (Not like)](https://docs.mod.io/#not-lk-not-like)

Where the string supplied does not match the preceding column value. This is the equivalent to SQL's NOT LIKE. The * wildcard is supported e.g. `addFilterNotLikeField(filter, "name", "The world of *")`.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| field | char* | Filtered column |
| value | char* | String filter value. Supports the * wildcard. |

# modioAddFilterInField

```c++
void modioAddFilterInField(ModioFilterHandler* filter, char* field, char* value)
```

API filtering parameter: [-in (In)](https://docs.mod.io/#in-in)

Where the supplied list of values appears in the preceding column value. This is the equivalent to SQL's IN.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| field | char* | Filtered column |
| value | char* | Filter value |

# modioAddFilterNotInField

```c++
void modioAddFilterNotInField(ModioFilterHandler* filter, char* field, char* value)
```

API filtering parameter: [-not-in (Not In)](https://docs.mod.io/#not-in-not-in)

Where the supplied list of values does not in the preceding column value. This is the equivalent to SQL's NOT IN

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| field | char* | Filtered column |
| value | char* | Filter value |

# modioAddFilterMinField

```c++
void modioAddFilterMinField(ModioFilterHandler* filter, char* field, double value)
```

API filtering parameter: [-min (Min)](https://docs.mod.io/#min-min)

Where the preceding column value is greater than or equal to the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| field | char* | Filtered column |
| value | double | Filter value |

# modioAddFilterMaxField

```c++
void modioAddFilterMaxField(ModioFilterHandler* filter, char* field, double value)
```

API filtering parameter: [-max (Max)](https://docs.mod.io/#max-max)

Where the preceding column value is smaller than or equal to the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| field | char* | Filtered column |
| value | double | Filter value |

# modioAddFilterSmallerThanField

```c++
void modioAddFilterSmallerThanField(ModioFilterHandler* filter, char* field, double value)
```

API filtering parameter: [-st (Smaller Than)](https://docs.mod.io/#st-smaller-than)

Where the preceding column value is smaller than the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| field | char* | Filtered column |
| value | double | Filter value |

# modioAddFilterGreaterThanField

```c++
void modioAddFilterGreaterThanField(ModioFilterHandler* filter, char* field, double value)
```

API filtering parameter: [-gt (Greater Than)](https://docs.mod.io/#gt-greater-than)

Where the preceding column value is greater than the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| field | char* | Filtered column |
| value | double | Filter value |

# modioAddFilterNotEqualField

```c++
void modioAddFilterNotEqualField(ModioFilterHandler* filter, char* field, char* value)
```

API filtering parameter: [-not (Not Equal To)](https://docs.mod.io/#not-not-equal-to)

Where the preceding column value does not equal the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | ModioFilterHandler* | [[ModioFilterHandler]] object to be customized |
| field | char* | Filtered column |
| value | char* | Filter value |