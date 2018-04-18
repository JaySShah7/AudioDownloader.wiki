Welcome to the AudioDownloader wiki!
This software gets audio files based on name or from a Spotify playlist.


## Quick Start
Songs will be stored in the /DownloadedSongs folder.
To get started, simply install AudioDownloader, create a MusicDownloader object and call methods:

```
downloader=MusicDownloader()
downloader.SearchPlaylist()
downloader.DownloadSong("Lost Stories - Paradise")
downloader.FixAllTags()

downloader.Exit()