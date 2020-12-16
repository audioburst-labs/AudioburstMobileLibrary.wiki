You can also play advertisements before playlist items (bursts).
To do so, check if a specific `Burst` has an ad by calling `Burst.isAdAvailable`. 
If an ad is available then before playing the `Burst` content call `getAdUrl` which allows a Burst to be played with an ad.

# Android
```kotlin
audioburstLibrary.getAdUrl(burst)
    .onData { adUrl ->
        // Play ad
    }
    .onError { error -> 
        // Handle error
    }
```

# iOS
```swift
audioburstLibrary.getAdUrl(burst: burst) { adUrl in
    // Play ad
} onError: { errorType in
    // Handle error
}
```

# References
[Learn more about Burst object](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#burst)