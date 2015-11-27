> Author: [Rammus Xu](https://github.com/RammusXu)


Declare the document provider class MyCloudProvider to the system.  The MANAGE_DOCUMENTS
permission belongs only to the Android system, ensuring this provider will never be used
directly by another app.  The provider must grant URI permissions in order to expose the
specific documents(s) chosen, while not sharing all of its data by default.  It must be
exported to be visible outside the application, and it must include a filter with the intent
"android.content.action.DOCUMENTS_PROVIDER" in order to be shown in the system document
picker UI.
```xml
        <provider
            android:name="com.example.android.storageprovider.MyCloudProvider"
            android:authorities="com.example.android.storageprovider.documents"
            android:grantUriPermissions="true"
            android:exported="true"
            android:permission="android.permission.MANAGE_DOCUMENTS">
            <intent-filter>
                <action android:name="android.content.action.DOCUMENTS_PROVIDER"/>
            </intent-filter>
        </provider>
```

Create **app_strings.xml**
```xml
<resources>
    <string name="log_in">Log in</string>
    <string name="log_out">Log out</string>
    <string name="logged_in_info">You are currently logged in, which means the documents in MyCloud are visible to other applications.</string>
    <string name="logged_out_info">You are currently logged out, so MyCloud is not visible as a document provider.</string>
    <string name="root_summary">cloudy with a chance of &#8230;</string>
    <string name="key_logged_in">logged_in</string>
</resources>
```