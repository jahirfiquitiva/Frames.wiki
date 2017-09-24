**This feature is completely optional. If you don't want to implement this, you can just ignore the content of this page**

## Firebase Service (Optional)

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
````
If you are planning to enable Firebase notifications in your app, you'll need to remove the comment marks from this section of the code. You'll know that you've done it right once the block turns from greyed out to normal colour.

You will also need to remove the comment marks in `/app/src/main/kotlin/your/package/name/FirebaseService.kt`. Find a couple `TODO`s there for guidance.

**Don't forget to get your very own and unique `google-services.json` from [Firebase](https://firebase.google.com/). Replace it in `app` folder. Otherwise Firebase won't work.**

**Warning**: Additional `build.gradle` files setup is required. Just open the `build.gradle` in root project folder, and also the one under `app` folder. There you will find useful comments to finish Firebase setup.

**Advice:**
Use `new_walls` key when sending Firebase notifications for new wallpapers as it will be translated ;)