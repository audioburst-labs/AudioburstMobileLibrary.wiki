# Android

All the functions that requests some Audioburst content are `suspending`, which means that you need to call them in a `CoroutineScope`. 
Additionally, they return the `Result` object which can be either `Data` or `Error`.
The library offers a few handy extension functions that make it easier to work with this type. Check the [Result](https://github.com/audioburst-labs/AudioburstMobileLibrary/blob/master/src/commonMain/kotlin/com/audioburst/library/models/Result.kt) class to learn more about it.

# iOS

All the functions that requests some Audioburst content are using two closures. `onData` is called when call was successful and you can access requested data. `onError` is informing you that something went wrong.

## LibraryError
`LibraryError` is an enum that represents one of the errors that may happen when requesting some Audioburst content. 
* Network - returned when there was some Internet connection problem. Most likely your device wasn't connected to the network.
* Server - returned when there was something wrong on the server side.
* Unexpected - returned when something unexpected happened.
* WrongApplicationKey - returned when you provided a wron ApplicationKey
* AdUrlNotFound - returned when trying to get advertisement object for a Burst that doesn't have advertisement.

