# setFilterSort

```c++
void setFilterSort(Filter* filter, string field, bool ascending)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | string | Column where the sorting is applied |
| ascending | bool | If set to true the result will be sorted on ascending order, otherwise on descending order |

Sort by a column, and ascending or descending order.

# setFilterLimit

```c++
void setFilterLimit(Filter* filter, int limit)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| limit | int | Number of results |

Limit the number of results for a request.

# setFilterOffset

```c++
void setFilterOffset(Filter* filter, int offset)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| offset | int | Amount to registers to be excluded from the result ordered by id |

Excludes a given amount of registers ordered by id. Use this to paginate your results combined with [setFilterLimit](#setfilterlimit). Alternatively, use [setFilterCursor](#setfiltercursor) which offers a better performance.

# setFilterCursor

```c++
void setFilterCursor(Filter* filter, int cursor)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| cursor | int | Cursor value |

Excludes registers with an id lesser that the cursor value. Use this to paginate your results combined with [setFilterLimit](#setfilterlimit). Alternatively, use [setfilteroffset](#setfilteroffset) which offers a simpler interface.

# setFilterFullTextSearch

```c++
void setFilterFullTextSearch(Filter* filter, string text)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| text | string | Searched text |

Full-text search is a lenient search filter that is only available if the object you are querying contains a name column.

# addFilterLikeField

```c++
void addFilterLikeField(Filter* filter, string field, string value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | string | Filtered column |
| value | string | String filter value. Supports the * wildcard. |

Where the string supplied matches the preceding column value. This is the equivalent to SQL's LIKE. The * wildcard is supported e.g. `addFilterLikeField(filter, "name", "The world of *")`.

# addFilterNotLikeField

```c++
void addFilterNotLikeField(Filter* filter, string field, string value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | string | Filtered column |
| value | string | String filter value. Supports the * wildcard. |

Where the string supplied does not match the preceding column value. This is the equivalent to SQL's NOT LIKE. The * wildcard is supported e.g. `addFilterNotLikeField(filter, "name", "The world of *")`.

# addFilterInField

```c++
void addFilterInField(Filter* filter, string field, string value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | string | Filtered column |
| value | string | Filter value |

Where the supplied list of values appears in the preceding column value. This is the equivalent to SQL's IN.

# addFilterNotInField

```c++
void addFilterNotInField(Filter* filter, string field, string value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | string | Filtered column |
| value | string | Filter value |

Where the supplied list of values does not in the preceding column value. This is the equivalent to SQL's NOT IN

# addFilterMinField

```c++
void addFilterMinField(Filter* filter, string field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | string | Filtered column |
| value | double | Filter value |

Where the preceding column value is greater than or equal to the value specified.

# addFilterMaxField

```c++
void addFilterMaxField(Filter* filter, string field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | string | Filtered column |
| value | double | Filter value |

Where the preceding column value is smaller than or equal to the value specified.

# addFilterSmallerThanField

```c++
void addFilterSmallerThanField(Filter* filter, string field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | string | Filtered column |
| value | double | Filter value |

Where the preceding column value is smaller than the value specified.

# addFilterGreaterThanField

```c++
void addFilterGreaterThanField(Filter* filter, string field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | string | Filtered column |
| value | double | Filter value |

Where the preceding column value is greater than the value specified.

# addFilterNotEqualField

```c++
void addFilterNotEqualField(Filter* filter, string field, string value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* | Filter handler |
| field | string | Filtered column |
| value | string | Filter value |

Where the preceding column value does not equal the value specified.