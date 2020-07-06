## Enable Billing Permission
This requires editing two files.

### Enable `com.android.vending.BILLING`

In [_/app/src/main/AndroidManifest.xml_](https://github.com/jahirfiquitiva/Frames/blob/sample/app/src/main/AndroidManifest.xml), find the following:
```xml
<!-- <uses-permission android:name="com.android.vending.BILLING" /> -->
```

Remove the comment marks (_\<!--_ and _\-->_).

### Set `billingEnabled` to `true`
Navigate to [_MainActivity.kt_](https://github.com/jahirfiquitiva/Frames/blob/sample/app/src/main/kotlin/dev/jahir/frames/app/MainActivity.kt), located in your package directory. Find the following:

```kotlin
override val billingEnabled = false
```
Replace `false` with `true`.


## Add Products
> **New to Products?**  
[See the documentation](https://developer.android.com/google/play/billing/billing_overview#in-app-product-configuration-options) to get started.

In [_/app/src/main/res/values/dashboard_setup.xml_](https://github.com/jahirfiquitiva/Frames/blob/sample/app/src/main/res/values/dashboard_setup.xml), find the following:

```xml
<string-array name="donation_items">
    <item></item>
</string-array>
```

Add Product IDs, defined in _Google Play Console_, to `string-array`—each as `item`. For example:

```xml
<string-array name="donation_items">
    <item>small-donation</item>
    <item>standard-donation</item>
    <item>large-donation</item>
</string-array>
```