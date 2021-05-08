You can send your users notifications via [_OneSignal_](https://onesignal.com/) and [_Firebase_](https://firebase.google.com/).

> **Note**  
> Do not sync, clean, or rebuild your project while setting up notifications in code.

## Configure Platforms

Follow [this tutorial](https://documentation.onesignal.com/docs/generate-a-google-server-api-key) to create a _Firebase_ Project and set up _OneSignal_. Note down the _Firebase_ Sender ID and _OneSignal_ App ID.

## Uncomment Code

Uncomment the following code by removing the comment marks (`/*`, `*/`, and `//`).

- _app/build.gradle_:
  ```gradle
  /*
  buildscript {
      repositories {
          maven { url 'https://plugins.gradle.org/m2/' }
      }
      dependencies {
          classpath Plugins.oneSignal
      }
  }
  apply plugin: 'com.onesignal.androidsdk.onesignal-gradle-plugin'
  */

  ...

  dependencies {
      implementation(Libs.frames) {
          transitive = true
      }
      // TODO: Remove comment marks to enable
      // implementation Libs.oneSignal
  }

  ```
- _NotificationService.kt_ (in package directory):

  ```kt
  /* TODO: Remove comment marks to enable
  import com.onesignal.NotificationExtenderService
  import com.onesignal.OSNotificationReceivedResult
  import dev.jahir.frames.extensions.context.preferences
  class NotificationService : NotificationExtenderService() {
      override fun onNotificationProcessing(notification: OSNotificationReceivedResult?): Boolean =
          !preferences.notificationsEnabled
  }
  */
  ```

- _MyApplication.kt_ (in package directory):

  ```kt
  // import com.onesignal.OneSignal
  ```

  ```kt
  /*
  OneSignal.startInit(this)
      .inFocusDisplaying(OneSignal.OSInFocusDisplayOption.Notification)
      .unsubscribeWhenNotificationsAreDisabled(true)
      .init()
  */
  ```

## Link APIs

In _buildSrc/src/main/java/OneSignal.kt_, replace the value of `appId` with your _OneSignal_ App ID, and the value of `googleProjectNumber` with your _Firebase_ Sender ID. Clean and rebuild the project.

```kt
object OneSignal {
    const val appId = "965921b5-91a2-45b8-a960-a9f28948a781"
    const val googleProjectNumber = "191533712411"
}
```

## Set Notification Icon

To set the notification icon, place a vector drawable called _ic_notifications.xml_ in _app/src/main/res/drawable_.
