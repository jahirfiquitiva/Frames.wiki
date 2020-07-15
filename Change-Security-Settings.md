_MainActivity.kt_ (in package directory) contains security settings.

## _Amazon AppStore_

You can allow installs from _Amazon AppStore_ via `amazonInstallsEnabled`.

- `true` allows installs from _Amazon AppStore_.
- `false` disables the app if it has been obtained from _Amazon AppStore_. ![](https://img.shields.io/badge/-Default-informational)

```kotlin
override fun amazonInstallsEnabled():Boolean = true | false
```

## _Lucky Patcher_

`checkLPF` defines whether to disable the app on devices with _Lucky Patcher_ installed.

- `true` disables your app if _Lucky Patcher_ is detected. ![](https://img.shields.io/badge/-Default-informational)
- `false` ignores _Lucky Patcher_.

```kotlin
override fun checkLPF():Boolean = true | false
```

## Third-Party Stores

`checkStores` can disable your app on devices with third-party stores installed.

- `true` disables your app if third-party stores are detected. ![](https://img.shields.io/badge/-Default-informational)
- `false` ignores third-party stores.

```kotlin
override fun checkStores():Boolean = true
```

## Set up the License Checker

The license checker disables your app if it’s been pirated. In _Google Play Console_, go to _Development Tools_ → _Services and APIs_. Copy the license key and set it as an argument for `getLicKey`.

```kotlin
override fun getLicKey():String? = "MIIBIjANBgkqhkiGgKglYGYGihLuihUuhhuBlouBkuiuBIyvYV"
```

## Customise or Turn Off the License Checker

By default, the license checker is only turned on for _release_ builds. You can customise this behaviour by editing the `return` statement of `getLicenseChecker`. Common configurations include:

- `return null` to disable the license checker.
- `return super.getLicenseChecker()` to enable the license checker in all builds.

```kotlin
override fun getLicenseChecker():PiracyChecker? {
    destroyChecker() ...
    return if (BuildConfig.DEBUG) null else super.getLicenseChecker()
}
```
