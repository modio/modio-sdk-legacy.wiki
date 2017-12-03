The [[FilterHandler]] is passed to [[Mods]] functions to filter the results.

Filtering API documentation: [Filtering](https://docs.mod.io/#filtering)

# FilterHandler::setFilterSort

```c++
void FilterHandler::setFilterSort(const std::string& field, bool ascending);
```

API filtering parameter: [_sort (Sort)](https://docs.mod.io/#_sort-sort)

Sort by a column, on ascending or descending order.

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | `const std::string&` | Column where the sorting is applied |
| ascending | `bool` | If set to true the result will be sorted on ascending order, otherwise on descending order |

# FilterHandler::setFilterLimit

```c++
void FilterHandler::setFilterLimit(u32 limit)
```

API filtering parameter: [_limit (Limit)](https://docs.mod.io/#_limit-limit)

Limit the number of results for a request.

| Name | Type | Description |
| ---- | ---- | ----------- |
| limit | `u32` | Number of results |

# FilterHandler::setFilterOffset

```c++
void FilterHandler::setFilterOffset(`u32` offset)
```

API filtering parameter: [_offset](https://docs.mod.io/#offset)

Excludes a given amount of registers ordered by id. Use this to paginate your results combined with [modioSetFilterLimit](#modiosetfilterlimit). Alternatively, use [modioSetFilterCursor](#modiosetfiltercursor) which offers a better performance.

| Name | Type | Description |
| ---- | ---- | ----------- |
| offset | `u32` | Amount to registers to be excluded from the result ordered by id |

# FilterHandler::setFilterCursor

```c++
void FilterHandler::setFilterCursor(`u32` cursor)
```

API filtering parameter: [_cursor](https://docs.mod.io/#cursor)

Excludes registers with an id lesser that the cursor value. Use this to paginate your results combined with [modioSetFilterLimit](#modiosetfilterlimit). Alternatively, use [modioSetFilterOffset](#modiosetfilteroffset) which offers a simpler interface.

| Name | Type | Description |
| ---- | ---- | ----------- |
| cursor | `u32` | Cursor value |

# FilterHandler::setFilterFullTextSearch

```c++
void FilterHandler::setFilterFullTextSearch(`const std::string&` text)
```

API filtering parameter: [_q (Full text search)](https://docs.mod.io/#_q-full-text-search)

Full-text search is a lenient search filter that is only available if the object you are querying contains a name column.

| Name | Type | Description |
| ---- | ---- | ----------- |
| text | `const std::string&` | Searched text |

# FilterHandler::addFilterFieldValue

```c++
void FilterHandler::addFilterFieldValue(const std::string& field, const std::string& value)
```

Filters to the exact field's value match.

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | `const std::string&` | Filtered column |
| value | `const std::string&` | String filter value. Supports the * wildcard. |

# FilterHandler::addFilterLikeField

```c++
void FilterHandler::addFilterLikeField(const std::string& field, const std::string& value)
```

API filtering parameter: [_lk (Like)](https://docs.mod.io/#lk-like)

Where the string supplied matches the preceding column value. This is the equivalent to SQL's LIKE. The * wildcard is supported e.g. `addFilterLikeField(filter, "name", "The world of *")`.

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | `const std::string&` | Filtered column |
| value | `const std::string&` | String filter value. Supports the * wildcard. |

# FilterHandler::addFilterNotLikeField

```c++
void FilterHandler::addFilterNotLikeField(const std::string& field, const std::string& value)
```

API filtering parameter: [-not-lk (Not like)](https://docs.mod.io/#not-lk-not-like)

Where the string supplied does not match the preceding column value. This is the equivalent to SQL's NOT LIKE. The * wildcard is supported e.g. `addFilterNotLikeField(filter, "name", "The world of *")`.

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | `char*` | Filtered column |
| value | `char*` | String filter value. Supports the * wildcard. |

# FilterHandler::addFilterInField

```c++
void FilterHandler::addFilterInField(`const std::string&` field, `const std::string&` value)
```

API filtering parameter: [-in (In)](https://docs.mod.io/#in-in)

Where the supplied list of values appears in the preceding column value. This is the equivalent to SQL's IN.

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | `const std::string&` | Filtered column |
| value | `const std::string&` | Filter value |

# FilterHandler::addFilterNotInField

```c++
void FilterHandler::addFilterNotInField(const std::string& field, const std::string& value)
```

API filtering parameter: [-not-in (Not In)](https://docs.mod.io/#not-in-not-in)

Where the supplied list of values does not in the preceding column value. This is the equivalent to SQL's NOT IN

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | `const std::string&` | Filtered column |
| value | `const std::string&` | Filter value |

# FilterHandler::addFilterMinField

```c++
void FilterHandler::addFilterMinField(const std::string& field, double value)
```

API filtering parameter: [-min (Min)](https://docs.mod.io/#min-min)

Where the preceding column value is greater than or equal to the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | `const std::string&` | Filtered column |
| value | double | Filter value |

# FilterHandler::addFilterMaxField

```c++
void FilterHandler::addFilterMaxField(const std::string& field, double value)
```

API filtering parameter: [-max (Max)](https://docs.mod.io/#max-max)

Where the preceding column value is smaller than or equal to the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | `const std::string&` | Filtered column |
| value | double | Filter value |

# FilterHandler::addFilterSmallerThanField

```c++
void FilterHandler::addFilterSmallerThanField(const std::string& field, double value)
```

API filtering parameter: [-st (Smaller Than)](https://docs.mod.io/#st-smaller-than)

Where the preceding column value is smaller than the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | `const std::string&` | Filtered column |
| value | `double` | Filter value |

# FilterHandler::addFilterGreaterThanField

```c++
void FilterHandler::addFilterGreaterThanField(const std::string& field, double value)
```

API filtering parameter: [-gt (Greater Than)](https://docs.mod.io/#gt-greater-than)

Where the preceding column value is greater than the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | `const std::string&` | Filtered column |
| value | `double` | Filter value |

# FilterHandler::addFilterNotEqualField

```c++
void FilterHandler::addFilterNotEqualField(const std::string& field, const std::string& value)
```

API filtering parameter: [-not (Not Equal To)](https://docs.mod.io/#not-not-equal-to)

Where the preceding column value does not equal the value specified.

| Name | Type | Description |
| ---- | ---- | ----------- |
| field | `const std::string&` | Filtered column |
| value | `const std::string&` | Filter value |