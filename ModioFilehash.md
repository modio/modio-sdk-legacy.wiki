The FileHash structure is returned by the [[Modfiles (C compatible)]] functions as a field of the [[ModioModfile]] object. They help us verifying data integrity.

```c++
struct ModioFilehash
{
  char* md5;
};

```

API schema: [Filehash Object](https://docs.mod.io/#filehash-object)

C++ wrapper: [[modio::Filehash]]

| Name | Type | Description |
| ---- | ---- | ----------- |
| md5 | `char*` | MD5 filehash of the parent file. |