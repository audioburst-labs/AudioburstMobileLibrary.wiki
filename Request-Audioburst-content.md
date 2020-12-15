# Android

All the functions below are `suspending`, which means that you need to call them using a `CoroutineScope`. 
Additionally, they return the `Result` object which can be either `Data` or `Error`.
The library offers a few handy extension functions that make it easier to work with this type. Check the [Result](https://github.com/audioburst-labs/AudioburstMobileLibrary/blob/master/src/commonMain/kotlin/com/audioburst/library/models/Result.kt) class to learn more about it.

## Get all available playlists
```kotlin
audioburstLibrary.getPlaylists()
    .onData { playlists ->
        // Display available playlists
    }
    .onError { error -> 
        // Handle error
    }
```
Learn more about Playlist object.

## Get playlist information
```kotlin
audioburstLibrary.getPlaylist(playlistItem)
    .onData { playlist ->
        // Build your playback queue by using list of Bursts
    }
    .onError { error -> 
        // Handle error
    }
```
Learn more about PlaylistItem object.

