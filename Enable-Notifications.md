You can send your users notifications via [_OneSignal_](https://onesignal.com/) and [_Firebase_](https://firebase.google.com/).

> **Note**  
> Do not sync, clean, or rebuild your project while setting up notifications in code.

> **Note**  
> OneSignal collects some data, and this should be reflected in the “Data safety” section of your app’s Play Store listing. In the Play Console, declare that your app collects data of the “Device or other IDs” type. See [the OneSignal documentation](https://documentation.onesignal.com/docs/google-play-data-safety-requirements) and [the Play Console documentation](https://support.google.com/googleplay/android-developer/answer/10787469) for more information.

## Configure Platforms

Follow [this tutorial](https://documentation.onesignal.com/docs/generate-a-google-server-api-key) to create a _Firebase_ Project and set up _OneSignal_. Note down the _Firebase_ Sender ID and _OneSignal_ App ID.

## Uncomment Code

Uncomment the following code by removing the comment marks (`/*`, `*/`, and `//`).

- _app/build.gradle_:
  ```gradle
  /*
  buildscript {
      repositories {
          google()
          mavenCentral()
          gradlePluginPortal()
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
- _NotificationServiceExtension.kt_ (in package directory):

  ```kt
    /* TODO: Remove comment marks to enable
    import android.content.Context
    import androidx.core.app.NotificationCompat
    import com.onesignal.OSNotificationReceivedEvent
    import com.onesignal.OneSignal.OSRemoteNotificationReceivedHandler
    import dev.jahir.frames.extensions.context.color
    import dev.jahir.frames.extensions.context.drawable
    import dev.jahir.frames.extensions.context.preferences

    class NotificationServiceExtension : OSRemoteNotificationReceivedHandler {
        override fun remoteNotificationReceived(
            context: Context,
            notificationReceivedEvent: OSNotificationReceivedEvent
        ) {
            if(!context.preferences.notificationsEnabled) {
                notificationReceivedEvent.complete(null)
                return
            }

            val notification = notificationReceivedEvent.notification
            val mutableNotification = notification.mutableCopy()
            mutableNotification.setExtender { builder: NotificationCompat.Builder ->
                builder.color = context.color(R.color.accent)
                builder.setSmallIcon(R.drawable.ic_notification)
            }
            notificationReceivedEvent.complete(mutableNotification)
        }
    }
    */
  ```

- _MyApplication.kt_ (in package directory):

  ```kt
  // import com.onesignal.OneSignal
  // import com.onesignal.OSNotificationReceivedEvent
  // import dev.jahir.frames.extensions.context.preferences
  ```

  ```kt
  /*
  OneSignal.initWithContext(this);
  OneSignal.setAppId(BuildConfig.ONESIGNAL_APP_ID);
  OneSignal.setNotificationWillShowInForegroundHandler { notificationReceivedEvent: OSNotificationReceivedEvent ->
      notificationReceivedEvent.complete(
          if (preferences.notificationsEnabled)
              notificationReceivedEvent.notification
          else null
      )
  }
  OneSignal.unsubscribeWhenNotificationsAreDisabled(true)
  OneSignal.pauseInAppMessages(true)
  OneSignal.setLocationShared(false)
  */
  ```

In file `app/src/main/AndroidManifest.xml` and remove the comment marks at lines `97`, `98` and `100`.

## Link APIs

In _buildSrc/src/main/java/OneSignal.kt_, replace the value of `appId` with your _OneSignal_ App ID, and the value of `googleProjectNumber` with your _Firebase_ Sender ID. Clean and rebuild the project.

```kt
object OneSignal {
    const val appId = "965921b5-91a2-45b8-a960-a9f28948a781"
    const val googleProjectNumber = "191533712411"
}
```

## Set Notification Icon

To set the notification icon, place a vector drawable called _ic_notification.xml_ in _app/src/main/res/drawable_.
