You will find the `AndroidManifest.xml` file under `app/src/main`. Here are the lines that you will need to edit:

## Package Name

```kotlin
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          xmlns:tools="http://schemas.android.com/tools"
          package="jahirfiquitiva.apps.frames.sample">
````
In `AndroidManifest.xml`, find the lines shown above. In the last line of this block, replace `jahirfiquitiva.apps.frames.sample` with your app's package name. This is crucial for everything to function properly.

## Firebase Service (Optional)

```kotlin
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