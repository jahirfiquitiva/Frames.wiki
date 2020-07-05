[_/buildSrc/src/main/java/MyApp.kt_](https://github.com/jahirfiquitiva/Blueprint/blob/sample/buildSrc/src/main/java/MyApp.kt) defines the ID and version information for your app:

```kotlin
const val appId = "dev.jahir.blueprint.app"
const val version = 206
const val versionName = "2.0.6"
```

# Set the App ID
Every Android app has a unique identifier like _com.example.app_. This is used by Android and Google Play and must remain unchanged between app releases. The naming rules are as follows:

+ IDs must comprise at least two segments, separated by full stops.
+ All segments of an ID must start with a letter.
+ In segments, only alphanumeric characters and underscores are allowed.

> **Note**   
The app ID and package name are independent, but you would usually name them the same.

To set the app ID, edit the following:

```kotlin
const val appId = "dev.jahir.blueprint.app"
```

# Set Version Information
Two versioning settings are available.

### `version`
> **Note**  
This is used as `versionCode`.

This is an internal version number governed by two rules:

+ `version` must be a positive integer no larger than 2100000000.
+ The value must increase with each new release of your app.

To set `version`, edit the following:
```kotlin
const val version = 206
```

### `versionName`
This is a user-facing string, such as _1.2_ or _1.2 Beta 1_. To set `versionName`, edit the following:

```kotlin
const val versionName = "2.0.6"
```

# Notes
+ [‘Set the application ID,’ _Android Developers_](https://developer.android.com/studio/build/application-id).
+ [‘Version your app,’ _Android Developers_](https://developer.android.com/studio/publish/versioning).