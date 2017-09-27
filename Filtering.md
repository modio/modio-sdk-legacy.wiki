# setFilterSort

```c++
void setFilterSort(Filter* filter, string field, bool ascending)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| field | string |  |
| ascending | bool |  |


# setFilterLimit

```c++
void setFilterLimit(Filter* filter, int limit)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| limit | int |  |

# setFilterOffset

```c++
void setFilterOffset(Filter* filter, int offset)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| offset | int |  |

# setFilterCursor

```c++
void setFilterCursor(Filter* filter, int cursor)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| cursor | int |  |

# setFilterFullTextSearch

```c++
void setFilterFullTextSearch(Filter* filter, string text)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| text | string |  |

# addFilterLikeField

```c++
void addFilterLikeField(Filter* filter, string field, string value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| field | string |  |
| value | string |  |

# addFilterNotLikeField

```c++
void addFilterNotLikeField(Filter* filter, string field, string value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| field | string |  |
| value | string |  |

# addFilterInField

```c++
void addFilterInField(Filter* filter, string field, string value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| field | string |  |
| value | string |  |

# addFilterNotInField

```c++
void addFilterNotInField(Filter* filter, string field, string value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| field | string |  |
| value | string |  |

# addFilterMinField

```c++
void addFilterMinField(Filter* filter, string field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| field | string |  |
| value | double |  |

# addFilterMaxField

```c++
void addFilterMaxField(Filter* filter, string field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| field | string |  |
| value | double |  |

# addFilterSmallerThanField

```c++
void addFilterSmallerThanField(Filter* filter, string field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| field | string |  |
| value | double |  |

# addFilterGreaterThanField

```c++
void addFilterGreaterThanField(Filter* filter, string field, double value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| field | string |  |
| value | double |  |

# addFilterNotEqualField

```c++
void addFilterNotEqualField(Filter* filter, string field, string value)
```

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter | Filter* |  |
| field | string |  |
| value | string |  |