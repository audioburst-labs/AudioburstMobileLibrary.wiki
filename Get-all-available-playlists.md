# Android
```kotlin
audioburstLibrary.getPlaylists()
    .onData { playlistInfos ->
        // Display available playlists
    }
    .onError { error -> 
        // Handle error
    }
```

# iOS
## Get all available playlists
```swift
audioburstLibrary.getPlaylists { playlistInfos in
    // Display available playlists
} onError: { errorType in
    // Handle error
}
```

## References
[Learn more about PlaylistInfo object](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#playlistinfo)