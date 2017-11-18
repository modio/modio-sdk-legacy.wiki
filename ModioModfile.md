```c++
struct ModioModfile
{
  int id;
  int mod;
  int datevirus;
  int virusstatus;
  int viruspositive;
  long filesize;
  char* filehash;
  char* filename;
  char* version;
  char* virustotal;
  char* changelog;
  char* download;
};
```

API schema: [Modfile Object](https://docs.mod.io/#modfile-object)

The ModioModfile structure is returned by the [[Modfiles]] and [[Mods]] functions. They represent modfiles associated to mod.io mods.

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | `int` | Unique modfile identifier |
| mod | `int` | Unique mod identifier |
| datevirus | `int` | Unix timestamp of file virus scan |
| virusstatus | `int` | The status of the virus scan for the file |
| viruspositive | `int` | Has the file been positively flagged as a virus? |
| filesize | `long` | Size of the file in bytes |
| filehash | `char*` | MD5 filehash |
| filename | `char*` | Name of the file including file extension |
| version | `char*` | The release version this file represents |
| virustotal | `char*` | Text output from virustotal scan |
| changelog | `char*` | List of all changes in this file release |
| download | `char*` | Link to download the file from the mod.io CDN |