## How to update?

Updating is pretty easy. You just need to upgrade Frames library version.

To do it, go to the `buildSrc/src/main/java/Versions.kt` file.

Then look for these lines:
```kotlin
const val frames = "x.x.x"
```

Update the version code with the latest from [![JitPack](https://jitpack.io/v/dev.jahir/Frames.svg)](https://jitpack.io/#dev.jahir/Frames)

Continue reading just in case bigger changes are required ;)


------


### Release Notes:
Whenever a new release is available **and** it requires extra changes for your setup, this is the section where they will be mentioned.

Check if you have done the required changes for the newest versions and do them if you haven't.

#### v 3.3.1:
Check the changes in [this commit](https://github.com/jahirfiquitiva/Frames/commit/132b7a02ecacc0208dc33c8ee497377616eca79e)

#### v 3.2.6:
You can now change [snackbars](https://material.io/components/snackbars) colors. Be sure to set them up in [`colors.xml` file](https://github.com/jahirfiquitiva/Frames/blob/sample/app/src/main/res/values/colors.xml)

#### v 3.2.1:
If you want to customize your app even more that you already can, you might want to apply the changes in [this commit](https://github.com/jahirfiquitiva/Frames/commit/38add46116a4cc5208cfd7afcfdb083036b53f28)

#### v 3.1.3:
Check the changes in [this commit](https://github.com/jahirfiquitiva/Frames/commit/f0a83268112b5c3f51f6fb47eddfc83fc9c9dff1)

#### v 3.1.2:
The `frames_setup.xml` file was split in 2 and the new `dashboard_setup.xml` has been created. Be sure to set them up.

#### v 3.0.4:
Apply the changes in these commits:
- [Update versions](https://github.com/jahirfiquitiva/Frames/commit/53f144241f147d080e3b0c1cccedfdd44fda062d)
- [Update proguard rules](https://github.com/jahirfiquitiva/Frames/commit/cbd286fc5f33509b175abbcbb7985e3a10d5e270)
- [Enable multidex](https://github.com/jahirfiquitiva/Frames/commit/af03c028124fb02678f425c152cdfba647c58b0a)

#### v 2.7.8+:
The dashboard was rewritten from scratch. Read the wiki for any changes.

#### v 2.7.4:
Add [this line](https://github.com/jahirfiquitiva/Frames/blob/sample/app/src/main/AndroidManifest.xml#L34) to the app's `AndroidManifest.xml`

#### v 2.7.3:
Check the changes in [this commit](https://github.com/jahirfiquitiva/Frames/commit/878fb2f2396a84d22f0cf3630f299f6e1e44f1ff)

#### v 2.7.0:
Update the [`dependencies.gradle` file](https://github.com/jahirfiquitiva/Frames/blob/sample/dependencies.gradle)


#### v 2.6.3:
Check the changes in [this commit](https://github.com/jahirfiquitiva/Frames/commit/898f7632c93748a62e1a721490581243871989d3)

#### v 2.6 and newer:
Update the following files:
- [`gradle/wrapper/gradle-wrapper.properties`](https://github.com/jahirfiquitiva/Frames/blob/sample/gradle/wrapper/gradle-wrapper.properties)
- [`gradle.properties`](https://github.com/jahirfiquitiva/Frames/blob/sample/gradle.properties)
- [`dependencies.gradle`](https://github.com/jahirfiquitiva/Frames/blob/sample/dependencies.gradle)
- [`build.gradle`](https://github.com/jahirfiquitiva/Frames/blob/sample/build.gradle)
- [`app/build.gradle`](https://github.com/jahirfiquitiva/Frames/blob/sample/app/build.gradle)
- [`app/proguard-rules.pro`](https://github.com/jahirfiquitiva/Frames/blob/sample/app/proguard-rules.pro)
- [`app/src/main/AndroidManifest.xml`](https://github.com/jahirfiquitiva/Frames/blob/sample/app/src/main/AndroidManifest.xml)
- [`MuzeiService.kt`](https://github.com/jahirfiquitiva/Frames/blob/sample/app/src/main/kotlin/jahirfiquitiva/apps/frames/sample/MuzeiService.kt)

Then delete the folder `.idea/libraries/` and all `build` folders, and then restart Android Studio using the `Invalidate Caches and Restart` option.

#### v 2.5.2:
Check the changes in [this commit](https://github.com/jahirfiquitiva/Frames/commit/1ce5f037224408da829b5ed26d1548e068bb8575)

#### v 2.5.1:
Update the [`dependencies.gradle`](https://github.com/jahirfiquitiva/Frames/blob/sample/dependencies.gradle) file.

#### v 2.4.9:
Update the [`app/build.gradle`](https://github.com/jahirfiquitiva/Frames/blob/sample/app/build.gradle) and [`dependencies.gradle`](https://github.com/jahirfiquitiva/Frames/blob/sample/dependencies.gradle) files.

#### v 2.4.7:
Easy as doing the same changes in the files that [this commit](https://github.com/jahirfiquitiva/Frames/commit/2bf9ea2596e720d258d26fda638f0309fd9b6ac7) shows.

#### v 2.4.3:
Easy as doing the same changes in the files that [this commit](https://github.com/jahirfiquitiva/Frames/commit/2ab4b07ae89b70b946394797f750339d4b6acf76) shows.

#### v 2.4.1:
Easy as doing the same changes in the files that [this commit](https://github.com/jahirfiquitiva/Frames/commit/ee1aeb6995c8c37d30d07e426c5eceb53787a546) shows.

#### v 2.3.5 ~ v 2.3.8:
Easy as doing the same changes in the files that [this comparison](https://github.com/jahirfiquitiva/Frames/compare/be4d016...sample) shows. Basically just some minor version updates.

#### v 2.2.9:
1. Update your build.gradle to match the new [`app/build.gradle` file](https://github.com/jahirfiquitiva/Frames/blob/sample/app/build.gradle)
2. Update the proguard files:
    * [`proguard-android-optimize.txt`](https://github.com/jahirfiquitiva/Frames/blob/sample/app/proguard-android-optimize.txt)
    * [`proguard-rules.pro`](https://github.com/jahirfiquitiva/Frames/blob/sample/app/proguard-rules.pro)
3. Changelog support has been added. Check how to set it up [here](https://github.com/jahirfiquitiva/Frames/wiki/Setting-app's-changelog).

#### v 2.1.8:

1. OneSignal plugin version is now explicitly defined due to some issues. Check the new `app/build.gradle` file [here](https://github.com/jahirfiquitiva/Frames/blob/sample/app/build.gradle#L19).

2. Notifications are enabled by default now, if you don't want them to be enabled you can easily set this config to `false` in `app/src/main/res/values/frames_configs.xml`:

```xml
<!-- Do you want notifications to be enabled for all your users?
-       True means yes
-       False means no
-->
<bool name="notifications_enabled_by_default">true</bool>
```

#### v 2.1.5 and up:
1. Many things in the project changed, but it's all for good. Please kindly [check my last commit](https://github.com/jahirfiquitiva/Frames/commit/5ce5639f176dffc7b31d9102a6d21ed2632f9c0e) and apply these changes to your project :)

2. A new `collection` view style was added:

<p align="center">
<img src="https://github.com/jahirfiquitiva/Frames/raw/master/art/15.png" height="300"/>
</p>

  Enable it using this value in `frames_configs.xml`:

```xml
        <!--    Choose whether you want filled collection preview by default -->
        <bool name="enable_filled_collection_preview">false</bool>
```

3. Firebase is *not* used for notifications anymore. Start using OneSignal which is easier to setup. [Tutorial available in wiki.](https://github.com/jahirfiquitiva/Frames/wiki/Enabling-notifications)

#### v 2.1.3:
Check what I did in [this commit](https://github.com/jahirfiquitiva/Frames/commit/39fb76d977719ce21ecd54e5f8085dc28a45e91a) 😅 

#### v 2.1.2:
Basically do what I did in [this commit](https://github.com/jahirfiquitiva/Frames/commit/d0f65dda07ebb60d45cf05f21d570a1dbd3a8e2e) 😅 

#### v 2.1.1:
These files have been modified, so please update them:
- `dependencies.gradle`

#### v 2.1.0:
Update Android Studio to 3.0.0
And these files have been modified, so please update them:
- `dependencies.gradle`
- `app/build.gradle`
- `gradle/wrapper/gradle-wrapper.properties`

#### v 2.0.9:
The `build.gradle` files have been modified to improve their readability.
There's a new file: `dependencies.gradle`
And these files have been modified, so please update them:
- `build.gradle`
- `app/build.gradle`
- `app/firebase.gradle`

#### v 2.0.8:
If you don't want to use collections for your wallpapers, you must let the app know it by configuring this `bool` in `app/src/main/res/values/frames_configs.xml` file:
```xml
    <!--    Show collections tab?
    -       If you have collections in your JSON, set this to true
    -       Otherwise, set it to false (is the price you pay for not doing so :P )
    -->
    <bool name="show_collections_tab">true</bool>
```
Otherwise you can just ignore this.

Additionally, Firebase lib has been updated to version `11.4.2`, Kotlin plugin to version `1.1.51` and build tools to version `26.0.2`.

Check these changes in `build.gradle` file in root folder, and also in `app/firebase.gradle` file.