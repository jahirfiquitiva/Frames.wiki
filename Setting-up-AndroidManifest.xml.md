You will find the `AndroidManifest.xml` file under `app/src/main`. Here are the lines that you will need to edit:

## Package Name

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          xmlns:tools="http://schemas.android.com/tools"
          package="jahirfiquitiva.apps.frames.sample">
````
In `AndroidManifest.xml`, find the lines shown above. In the last line of this block, replace `jahirfiquitiva.apps.frames.sample` with your app's package name. This is crucial for everything to function properly.

## Enabling donations
In `AndroidManifest.xml` you can find these lines:
```xml
<!-- Permission required for donations -->
<uses-permission android:name="com.android.vending.BILLING"/>
```
Be sure they are enabled if you plan on enabling donations to you. Otherwise, you are free to remove them.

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