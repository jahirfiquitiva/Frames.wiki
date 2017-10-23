**This feature is completely optional. If you don't want to implement this, you can just ignore the content of this page**

## Firebase Service (Optional)

1. Set up your application in [Firebase](https://firebase.google.com/)
2. Download the provided `google-services.json`. Replace it in `app` folder.
3. Enable the required libraries in `build.gradle` files. **Remember there are 2**: one in the root project folder and one inside `app` folder.
Find these lines and remove them: `// TODO: Remove comment marks if you plan on implementing Firebase Notifications` as well as the comment marks: `//`
4. Sync gradle and rebuild your project.
5. Open the `FirebaseService.kt` file inside `app/src/main/kotlin/your/package/name/` folder.
6. Again, check for the lines with `TODO: Remove comment marks to enable`, remove them and also the comment marks (`//`, `/*` and `*/`)

At the end, the content below the package line must look like this:
```kotlin
import com.google.firebase.messaging.FirebaseMessagingService
import com.google.firebase.messaging.RemoteMessage
import jahirfiquitiva.libs.frames.data.services.FramesNotificationPublisher

class FirebaseService:FirebaseMessagingService() {
    override fun onMessageReceived(remoteMessage:RemoteMessage) {
        remoteMessage.notification?.let {
            FramesNotificationPublisher.publish {
                id = 0 // Put any number here
                from = this@FirebaseService
                launch = MainActivity::class.java
                channel = "MyNotificationChannel" // Put any channel name here
                content = it.body ?: ""
                data = remoteMessage.data
            }
        }
    }
}
```

7. Check the lines that say `// Put any number here` and `// Put any channel name here` ... and do what they say 😛 

8. Enable the service in `AndroidManifest.xml`

```xml
<!-- FirebaseService -->
<!-- TODO: Remove comment marks to enable
<service
	android:name=".FirebaseService"
	tools:ignore="ExportedService">
	<intent-filter>
		<action android:name="com.google.firebase.MESSAGING_EVENT"/>
	</intent-filter>
</service>
<meta-data
	android:name="com.google.firebase.messaging.default_notification_icon"
	android:resource="@drawable/ic_notifications"/>
<meta-data
	android:name="com.google.firebase.messaging.default_notification_color"
	android:resource="@color/notification_color"/>
-->
```

Again, you will need to remove the comment marks (`<!-- -->`) from this section of the code. You'll know that you've done it right once the block turns from greyed out to normal color.

You will also need to remove the comment marks in `/app/src/main/kotlin/your/package/name/FirebaseService.kt`. Find a couple `TODO`s there for guidance.


### Advice 
Use `new_walls` key when sending Firebase notifications for new wallpapers as it will be translated ;)

### Change notifications icon.
To change the notifications icon, you must create a [`VectorDrawable`](https://developer.android.com/guide/topics/graphics/vector-drawable-resources.html) and name it `ic_notifications.xml`

The name is important. Otherwise it won't work.

To achieve that, you can create you icon as svg, and then convert it to `VectorDrawable` using [this tool](https://inloop.github.io/svg2android/).

Once you have the xml file ready, just go to this folder: `app/src/main/res` create a folder with name `drawable` and put the xml file there. (Folder name is important too).

A project rebuild might be required after doing this change.