In some cases, mod files can get quite large. We recommend to implement the following functions to offer a better user experience.

# getCurrentDownloadInfo TODO

```c++
CurrentDownloadInfo modio::getCurrentDownloadInfo();
```

Returns a [[CurrentDownloadInfo|Data Structures#struct-currentdownloadinfo]] object that contains information about the current download such as progress and url target.

# pauseCurrentDownload TODO

```c++
void modio::pauseCurrentDownload();
```

Pauses the current download. In order to resume, just make the same download call you did before pausing and the download will be resumed automatically. Progress is stored persistently so it's safe to pause, close the game and resume later. This function is called by modio::shutdown().