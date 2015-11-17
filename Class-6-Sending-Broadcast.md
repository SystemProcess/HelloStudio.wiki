## Sending Broadcasts

### Sending broadcast by ADB

http://developer.android.com/intl/zh-tw/tools/help/shell.html#am

```
[-a <ACTION>]
[-d <DATA_URI>]
[-t <MIME_TYPE>] 
[-c <CATEGORY> [-c <CATEGORY>] ...] 
[-e|--es <EXTRA_KEY> <EXTRA_STRING_VALUE> ...] 
[--ez <EXTRA_KEY> <EXTRA_BOOLEAN_VALUE> ...] 
[-e|--ei <EXTRA_KEY> <EXTRA_INT_VALUE> ...] 
[-n <COMPONENT>]
[-f <FLAGS>] [<URI>]
```

    $ adb shell am broadcast -a android.intent.action.BOOT_COMPLETED

    $ adb shell am broadcast -a com.example.CUSTOM_INTENT --es TestString "this is test string" --ez TestBoolean true --ei TestInt 100


### Sending broadcast by JAVA

There are two major classes of broadcasts that can be received:

**Normal broadcasts** (sent with Context.sendBroadcast) are completely asynchronous. All receivers of the broadcast are run in an undefined order, often at the same time. This is more efficient, but means that receivers cannot use the result or abort APIs included here.

**Ordered broadcasts** (sent with Context.sendOrderedBroadcast) are delivered to one receiver at a time. As each receiver executes in turn, it can propagate a result to the next receiver, or it can completely abort the broadcast so that it won't be passed to other receivers. The order receivers run in can be controlled with the **android:priority** attribute of the matching intent-filter; receivers with the same priority will be run in an arbitrary order.


### Normal broadcasts

```java
public void broadcastIntent(View view)
{
   Intent intent = new Intent();
   intent.setAction("com.example.CUSTOM_INTENT");
   sendBroadcast(intent);
}
```

### Ordered broadcasts

#### Sending broadcast and receive data back from the broadcast

[sendOrderedBroadcast](http://developer.android.com/intl/zh-tw/reference/android/content/Context.html#sendOrderedBroadcast(android.content.Intent, java.lang.String, android.content.BroadcastReceiver, android.os.Handler, int, java.lang.String, android.os.Bundle))

```java
public class DemoOrderedBroadcast extends Activity {
    private static String SOMETHING_HAPPENED = "com.example.somethinghappened";
    private static String EXTRA_INTEGER = "extra integer";

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);

        IntentFilter filter = new IntentFilter(SOMETHING_HAPPENED);

        registerReceiver(new BroadcastReceiver() {
            @Override
            public void onReceive(Context context, Intent intent) {
                Bundle results = getResultExtras(true);
                results.putInt(EXTRA_INTEGER, 100);
                Log.d("DemoOrderedBroadcast",
                        "In Initial Receiver: Put 'extra integer' = 100");
            }
        }, filter);

        Intent intent = new Intent(SOMETHING_HAPPENED);
        sendOrderedBroadcast(intent, null, new BroadcastReceiver() {
            @Override
            public void onReceive(Context context, Intent intent) {
                Bundle results = getResultExtras(true);
                Log.d("DemoOrderedBroadcast",
                        "In Result Receiver: Got 'extra integer' = "
                                + results.getInt(EXTRA_INTEGER, -1));
            }
        }, null, Activity.RESULT_OK, null, null);
    }
}
```

#### BroadcastReceiver with priority

```xml
    <receiver android:name = ".MyBroadcastReceiver">
        <intent-filter android:priority = "900">
            <action android:name = "com.example.somethinghappened"/>
        </intent-filter>
    </receiver>
```

**android:priority**
The value must be an integer, such as "100". Higher numbers have a higher priority. The default value is 0. The value must be greater than -1000 and less than 1000.

1. 该广播的级别有级别之分，级别数值是在 -1000 到 1000 之间 , 值越大 , 优先级越高；
2. 同级别接收是先后是随机的，再到级别低的收到广播；
3. 同级别接收是先后是随机的，如果先接收到的把广播截断了，同级别的例外的接收者是无法收到该广播的。（ abortBroadcast() ）
4. 能截断广播的继续传播，高级别的广播收到该广播后，可以决定把该钟广播是否截断掉。
5. 实验现象，在这个方法发来的广播中，代码注册方式中，收到广播先后次序为：注明优先级的、代码注册的、没有优先级的；如果都没有优先级，代码注册收到为最先。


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