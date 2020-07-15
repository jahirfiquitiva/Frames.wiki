## Enable Billing

- In _/app/src/main/AndroidManifest.xml_, uncomment the following.
  ```xml
  <!-- <uses-permission android:name="com.android.vending.BILLING" /> -->
  ```
- In _MainActivity.kt_, set `billingEnabled` to `true`.
  ```kotlin
  override val billingEnabled = false
  ```

## Add Products

In _/app/src/main/res/values/dashboard_setup.xml_, `donation-items` houses Product IDs, as defined in _Google Play Console_. Add each as `item`.

```xml
<string-array name="donation_items">
    <item></item>
</string-array>
```
