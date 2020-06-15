You can send your users notifications via [_OneSignal_](https://onesignal.com/) and [_Firebase_](https://firebase.google.com/).

> **Note**  
Do not sync, clean, or rebuild your project while setting up notifications in code.

## Configure Platforms
Follow [this tutorial](https://documentation.onesignal.com/docs/generate-a-google-server-api-key) to create a _Firebase_ project and configure _OneSignal_. Note down the _Firebase_ project ID and _OneSignal_ App ID.

## Uncomment Code
### _app/build.gradle_
Find the following and remove the comment marks (`/*` and `*/`).
```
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
```

### _NotificationService.kt_ (in Package Directory) 
Uncomment the following:

```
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
### _MyApplication.kt_ (in Package Directory)
Uncomment the following. The first snippet uses a single-line comment mark (`//`).

```
// import com.onesignal.OneSignal
```

```
/*
OneSignal.startInit(this)
    .inFocusDisplaying(OneSignal.OSInFocusDisplayOption.Notification)
    .unsubscribeWhenNotificationsAreDisabled(true)
    .init()
*/
```

## Link APIs
Go to _buildSrc/src/main/java/OneSignal.kt_ and find the following:

```
object OneSignal {
    const val appId = "965921b5-91a2-45b8-a960-a9f28948a781"
    const val googleProjectNumber = "191533712411"
}
```

Replace the value of `appId` with your _OneSignal_ App ID, and the value of `googleProjectNumber` with your _Firebase_ project ID.  

Clean and rebuild the project.

## Set Notification Icon
To set the notification icon, place a vector drawable called _ic_notifications.xml_ in _app/src/main/res/drawable_.