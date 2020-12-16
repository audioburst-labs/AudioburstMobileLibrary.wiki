The library also includes the capability to manage (get and update) user preferences.

# Android
```kotlin
audioburstLibrary.getUserPreferences()
    .onData { userPreferences ->
        // Use user preferences
    }
    .onError { error -> 
        // Handle error
    }
```

```kotlin
audioburstLibrary.setUserPreferences(userPreferences)
    .onData { userPreferences ->
        // Use updated user preferences
    }
    .onError { error -> 
        // Handle error
    }
```


# iOS
```swift
audioburstLibrary.getUserPreferences { userPreferences in
    // Use user preferences
} onError: { error in
    // Handle error
}
```

```swift
audioburstLibrary.postUserPreferences(userPreferences: userPreferences) { userPreferences in
    // Use updated user preferences
} onError: { error in
    // Handle error
}
```

## References
[Learn more about UserPreferences object](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Objects#userpreferences)
