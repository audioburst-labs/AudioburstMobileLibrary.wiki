# Android
```kotlin
audioburstLibrary.getPlaylist(playlistInfo)
    .onData { playlist ->
        // Build your playback queue by using list of Bursts
    }
    .onError { error -> 
        // Handle error
    }
```

# iOS
```swift
audioburstLibrary.getPlaylist(playlistInfo: playlistInfo) { playlist in
    // Build your playback queue by using list of Bursts
} onError: { errorType in
    // Handle error
}
```

## References
[Learn more about PlaylistInfo object](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#playlistinfo)

[Learn more about Playlist object](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#playlist)