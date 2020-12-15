[Android](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Getting-started#android)

[iOS](https://github.com/audioburst-labs/AudioburstMobileLibrary/wiki/Getting-started#ios)

# Audioburst API key
The library requires an application key that can be obtained via [Audioburst Publishers](https://publishers.audioburst.com/).

# Android
This guide is a quick walkthrough to add AudioburstMobileLibrary to an Android app. We recommend Android Studio as the development environment for building an app with the AudioburstMobileLibrary.

## Add AudioburstMobileLibrary to your app

### Step 1. Add AudioburstMobileLibrary dependency
[ ![Download Android](https://api.bintray.com/packages/audioburst/maven/mobile-library/images/download.svg) ](https://bintray.com/audioburst/maven/mobile-library/_latestVersion)

Add AudioburstMobileLibrary Android SDK to your project. To do this, add the following dependency in your app level `build.gradle` file:
```gradle
implementation 'com.audioburst:mobile-library:{latest-version}'
```

The library is built in Kotlin language and is using `Coroutines`, so to be able to support it you need to add the following configurations to your `android` script in the app level `build.config` file:

```gradle
android {
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}
```

In the event you are getting a "Duplicate class" on Kotlin Coroutines dependencies, you need to exclude those from the AudioburstPlayer library in the following way:
```gradle
implementation ("com.audioburst:mobile-library:{latest-version}") {
    exclude group: "org.jetbrains.kotlinx", module: "kotlinx-coroutines-core-jvm"
}
```

### Step 2. Initialize `AudioburstLibrary` object
```kotlin
val audioburstLibrary: AudioburstLibrary = AudioburstLibrary("YOUR_API_KEY_HERE")
```
You can use this class by instantiating its instance every time you need this or as a singleton.

## Legacy support
Use the library's 'setAudioburstUserID' function to keep a pre-existing Audioburst API User ID.
```kotlin
audioburstLibrary.setAudioburstUserID("EXISTING_AUDIOBURST_API_USER_ID")
    .onData { isSuccess ->
        // If isSuccess is true, then you are ready to use existing Audioburst API User ID
    }
    .onError { error -> 
        // Handle error 
    }
```


# iOS

This guide is a quick walkthrough to add AudioburstMobileLibrary to an iOS app. We recommend XCode as the development environment for building an app with the AudioburstMobileLibrary.

## Requirements

- iOS 12.0+
- Xcode 11

## Add AudioburstMobileLibrary to your app

### Step 1. Add AudioburstMobileLibrary dependency
[![CocoaPods Compatible](https://img.shields.io/cocoapods/v/AudioburstMobileLibrary.svg)](https://img.shields.io/cocoapods/v/AudioburstMobileLibrary.svg)

You can use [CocoaPods](http://cocoapods.org/) to install [AudioburstPlayer](https://cocoapods.org/pods/AudioburstMobileLibrary) by adding it to your `Podfile`:

```ruby
platform :ios, '12.0'
use_frameworks!

target 'MyApp' do
    pod 'AudioburstMobileLibrary', '~> {latest-version}'
end
```

### Step 2. Initialize `AudioburstLibrary` object
```swift
let audioburstLibrary = AudioburstLibrary(applicationKey: "YOUR_API_KEY_HERE")
```
You can use this class by instantiating its instance every time you need this or as a singleton.

## Legacy support
Use the library's 'setAudioburstUserID' function to keep a pre-existing Audioburst API User ID.
```swift
audioburstLibrary.setAudioburstUserID(userId: "EXISTING_AUDIOBURST_API_USER_ID") { isSucces in
    // If isSuccess is true, then you are ready to use existing Audioburst API User ID
} onError: { error in
    // Handle error 
}
```