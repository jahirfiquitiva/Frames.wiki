[_MainActivity.kt_](https://github.com/jahirfiquitiva/Frames/blob/sample/app/src/main/kotlin/dev/jahir/blueprint/app/MainActivity.kt) defines store and license settings:

```kotlin
override val billingEnabled = true
    
override fun amazonInstallsEnabled():Boolean = false
override fun checkLPF():Boolean = true
override fun checkStores():Boolean = true

...

override fun getLicKey():String? = "MIIBIjANBgkqhkiGgKglYGYGihLuihUuhhuBlouBkuiuBIyvYV"

...

override fun getLicenseChecker():PiracyChecker? {
    destroyChecker() ...
    return if (BuildConfig.DEBUG) null else super.getLicenseChecker()
}
```

## Set Boolean Values
Booleans accept `true` and `false` as values. Find the following:

```kotlin
override fun amazonInstallsEnabled():Boolean = false
override fun checkLPF():Boolean = true
override fun checkStores():Boolean = true
```

This outlines the functions of the booleans:

| Boolean Name | Function (when `true`) |
|---|---|
| `amazonInstallsEnabled` | Allow installs from _Amazon Appstore_. |
| `checkLPF` | Disable app if _Lucky Patcher_ installed. |
| `checkStores` | Disable app if third-party app store(s) installed. |

## Use the License Checker
The license checker disables your app if it’s been pirated. In _Google Play Console_, go to _Development Tools_ → _Services and APIs_. Copy the license key and replace the default string (_MIIBI . . ._) with your API key in the following:

```kotlin
override fun getLicKey():String? = "MIIBIjANBgkqhkiGgKglYGYGihLuihUuhhuBlouBkuiuBIyvYV"
```

### Disable License Checker
By default, the license checker is disabled in `debug` builds. To turn it off entirely, find the following:

```kotlin
override fun getLicenseChecker():PiracyChecker? {
    destroyChecker() ...
    return if (BuildConfig.DEBUG) null else super.getLicenseChecker()
}
```
Replace the third line with `return null`:

```kotlin
override fun getLicenseChecker():PiracyChecker? {
    destroyChecker() ...
    return null
}
```