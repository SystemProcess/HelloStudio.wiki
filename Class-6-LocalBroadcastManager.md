## [LocalBroadcastManager](http://developer.android.com/intl/zh-tw/reference/android/support/v4/content/LocalBroadcastManager.html)

Helper to register for and send broadcasts of Intents to local objects **within your process**. This is has a number of advantages over sending global broadcasts with sendBroadcast(Intent):

* You know that the data you are broadcasting won't leave your app, so don't need to worry about leaking private data.
* It is not possible for other applications to send these broadcasts to your app, so you don't need to worry about having security holes they can exploit.
* It is more efficient than sending a global broadcast through the system.

### Sending a Local Broadcast

```java
    Intent intent = new Intent("speedExceeded");
    LocalBroadcastManager.getInstance(this).sendBroadcast(intent);
}
```

### Listening for a Local Broadcast

```java
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
 
    LocalBroadcastManager.getInstance(this).registerReceiver(
            mMessageReceiver, new IntentFilter("speedExceeded"));
}

private BroadcastReceiver mMessageReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        // react to local broadcast message
    }
};
```