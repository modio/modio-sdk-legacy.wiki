# modioSetFilterSort

```c++
void modioSetFilterSort(Filter* filter, char* field, bool ascending)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | char* | Column where the sorting is applied |
| ascending | bool | If set to true the result will be sorted on ascending order, otherwise on descending order |

Sort by a column, on ascending or descending order.

# setFilterLimit

```c++
void modioSetFilterLimit(Filter* filter, int limit)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| limit | int | Number of results |

Limit the number of results for a request.

# setFilterOffset

```c++
void modioSetFilterOffset(Filter* filter, int offset)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| offset | int | Amount to registers to be excluded from the result ordered by id |

Excludes a given amount of registers ordered by id. Use this to paginate your results combined with [setFilterLimit](#setfilterlimit). Alternatively, use [setFilterCursor](#setfiltercursor) which offers a better performance.

# setFilterCursor

```c++
void modioSetFilterCursor(Filter* filter, int cursor)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| cursor | int | Cursor value |

Excludes registers with an id lesser that the cursor value. Use this to paginate your results combined with [setFilterLimit](#setfilterlimit). Alternatively, use [setFilterOffset](#setfilteroffset) which offers a simpler interface.

# setFilterFullTextSearch

```c++
void modioSetFilterFullTextSearch(Filter* filter, char* text)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| text | char* | Searched text |

Full-text search is a lenient search filter that is only available if the object you are querying contains a name column.

# addFilterLikeField

```c++
void modioAddFilterLikeField(Filter* filter, char* field, char* value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | char* | Filtered column |
| value | char* | String filter value. Supports the * wildcard. |

Where the string supplied matches the preceding column value. This is the equivalent to SQL's LIKE. The * wildcard is supported e.g. `addFilterLikeField(filter, "name", "The world of *")`.

# addFilterNotLikeField

```c++
void modioAddFilterNotLikeField(Filter* filter, char* field, char* value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | char* | Filtered column |
| value | char* | String filter value. Supports the * wildcard. |

Where the string supplied does not match the preceding column value. This is the equivalent to SQL's NOT LIKE. The * wildcard is supported e.g. `addFilterNotLikeField(filter, "name", "The world of *")`.

# addFilterInField

```c++
void modioAddFilterInField(Filter* filter, char* field, char* value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | char* | Filtered column |
| value | char* | Filter value |

Where the supplied list of values appears in the preceding column value. This is the equivalent to SQL's IN.

# addFilterNotInField

```c++
void modioAddFilterNotInField(Filter* filter, char* field, char* value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | char* | Filtered column |
| value | char* | Filter value |

Where the supplied list of values does not in the preceding column value. This is the equivalent to SQL's NOT IN

# addFilterMinField

```c++
void modioAddFilterMinField(Filter* filter, char* field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | char* | Filtered column |
| value | double | Filter value |

Where the preceding column value is greater than or equal to the value specified.

# addFilterMaxField

```c++
void modioAddFilterMaxField(Filter* filter, char* field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | char* | Filtered column |
| value | double | Filter value |

Where the preceding column value is smaller than or equal to the value specified.

# addFilterSmallerThanField

```c++
void modioAddFilterSmallerThanField(Filter* filter, char* field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | char* | Filtered column |
| value | double | Filter value |

Where the preceding column value is smaller than the value specified.

# addFilterGreaterThanField

```c++
void modioAddFilterGreaterThanField(Filter* filter, char* field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | char* | Filtered column |
| value | double | Filter value |

Where the preceding column value is greater than the value specified.

# addFilterNotEqualField

```c++
void modioAddFilterNotEqualField(Filter* filter, char* field, char* value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | char* | Filtered column |
| value | char* | Filter value |

Where the preceding column value does not equal the value specified.