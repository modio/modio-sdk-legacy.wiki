The FileHash structure is returned by the [[Modfiles]] functions as a field of the [[modio::Modfile]] object. They help us verifying data integrity.

```c++
class Filehash
{
public:
  std::string md5;
};
```

API schema: [Filehash Object](https://docs.mod.io/#filehash-object)

C compatible base object: [[ModioFilehash]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| md5 | `std::string` | MD5 filehash of the parent file. |