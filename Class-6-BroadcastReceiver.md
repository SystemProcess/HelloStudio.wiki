# Receiver

http://developer.android.com/intl/zh-tw/reference/android/content/BroadcastReceiver.html
http://www.vogella.com/tutorials/AndroidBroadcastReceiver/article.html

A broadcast receiver (short receiver) is an Android component which allows you to register for system or application events. All registered receivers for an event are notified by the Android runtime once this event happens.

For example, applications can register for the ACTION_BOOT_COMPLETED system event which is fired once the Android system has completed the boot process.

### Standard Broadcast Actions

http://developer.android.com/intl/zh-tw/reference/android/content/Intent.html

* ACTION_TIME_TICK
* ACTION_TIME_CHANGED
* ACTION_TIMEZONE_CHANGED
* ACTION_BOOT_COMPLETED
* ACTION_PACKAGE_ADDED
* ACTION_PACKAGE_CHANGED
* ACTION_PACKAGE_REMOVED
* ACTION_PACKAGE_RESTARTED
* ACTION_PACKAGE_DATA_CLEARED
* ACTION_UID_REMOVED
* ACTION_BATTERY_CHANGED
* ACTION_POWER_CONNECTED
* ACTION_POWER_DISCONNECTED
* ACTION_SHUTDOWN

**More**
```
<Android-Sdk>\platforms\<android-23>\data\broadcast_actions.txt
```

## Implementing BroadcastReceiver

You can either dynamically register an instance of this class with Context.registerReceiver() or statically publish an implementation through the <receiver> tag in your AndroidManifest.xml.

### Dynamic BroadcastReceiver Registration

下面例子在 Activity 中動態註冊 BroadcastReceiver 來接收音量改變事件 android.media.VOLUME_CHANGED_ACTION, 這樣只有在需要 BroadcastReceiver 時才有作用, 可以減少系統 overhead

    Activity.onCreate() -> registerReceiver()
    Activity.onDestory() -> unregisterReceiver()

    Activity.onResume() -> registerReceiver()
    Activity.onPause() -> unregisterReceiver()

#### ReceiverActivity.java
```java
package com.asus.amax.helloeaway;

import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.content.IntentFilter;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.KeyEvent;
import android.widget.Toast;

public class ReceiverActivity extends AppCompatActivity {
    private BroadcastReceiver receiver;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_receiver);

        IntentFilter filter = new IntentFilter();
        filter.addAction("android.media.VOLUME_CHANGED_ACTION");
        receiver = new BroadcastReceiver() {
            @Override
            public void onReceive(Context context, Intent intent) {
                Toast.makeText(context, "VOLUME CHANGED", Toast.LENGTH_SHORT).show();
            }
        };
        registerReceiver(receiver, filter);
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        unregisterReceiver(receiver);
    }
}
```

### Static BroadcastReceiver Registration

在 AndroidManifest 中宣告, 這樣即使程式從未執行過也能收到

#### AndroidManifest.xml
```xml
        <receiver
            android:name=".HelloReceiver"
            android:enabled="true"
            android:exported="true" >
            <intent-filter>
                <action android:name="android.media.VOLUME_CHANGED_ACTION">
                </action>
            </intent-filter>
        </receiver>
```
#### HelloReceiver.java
```java
package com.asus.amax.helloeaway;

import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.widget.Toast;

public class HelloReceiver extends BroadcastReceiver {
    public HelloReceiver () {
    }

    @Override
    public void onReceive(Context context, Intent intent) {
        Toast.makeText(context, "HelloReceiver.onReceive", Toast.LENGTH_SHORT).show();
    }
}
```

#### Restrictions for defining broadcast receiver

As of **Android 3.1** the Android system excludes all receiver from receiving intents by default if the corresponding application has never been started by the user or if the user explicitly stopped the application via the Android menu (in Manage → Application).

This is an additional security feature as the user can be sure that only the applications he started will receive broadcast intents.

    Tip This does not mean the user has to start the application again after a reboot.
    The Android system remembers that the user already started it.
    Only one start is required without a forced stop by the user.


#### Avoiding Application Not Responding (ANR)

Activity, Service, Receiver 預設都是使用 main UI thread, 因此在 Receiver callback 中長時間運作都會發生 ANR

public abstract void [onReceive](http://developer.android.com/reference/android/content/BroadcastReceiver.html#onReceive(android.content.Context, android.content.Intent))(Context context, Intent intent)

This method is called when the BroadcastReceiver is receiving an Intent broadcast. During this time you can use the other methods on BroadcastReceiver to view/modify the current result values. **This method is always called within the main thread of its process**, unless you explicitly asked for it to be scheduled on a different thread using registerReceiver(BroadcastReceiver, IntentFilter, String, android.os.Handler). When it runs on the main thread you should never perform long-running operations in it (there is a timeout of **10 seconds** that the system allows before considering the receiver to be blocked and a candidate to be killed). You cannot launch a popup dialog in your implementation of onReceive().

#### ANR in Receiver.onReceive()
```java
    @Override
    public void onReceive(Context context, Intent intent) {
        Toast.makeText(context, "MyReceiver.onReceive()", Toast.LENGTH_SHORT).show();
        // ANR
        try {
            Thread.sleep(60*1000);
        } catch (InterruptedException e) {
        }
    }
```

#### Create a thread to avoid ANR, but usually you should use a Service instead.
```java
    @Override
    public void onReceive(final Context context, Intent intent) {
        Toast.makeText(context, "HelloReceiver.onReceive()", Toast.LENGTH_SHORT).show();

        // Create thread to avoid ANR
        Thread thread = new Thread() {
            @Override
            public void run() {
                try {
                    int i = 0;
                    while (true) {
                        Log.d("HelloReceiver", "second: " + i++);
                        sleep(1000);
                    }
                } catch (InterruptedException e) {
                }
            }
        };
        thread.start();
    }
```

#### Android 所有的 UI 操作都必須要在 main UI thread 中完成

### Receiver Lifecycle

A BroadcastReceiver object is only valid for the duration of the call to **onReceive()**. Once your code returns from this function, the system considers the object to be finished and no longer active.

This has important repercussions to what you can do in an onReceive() implementation: **anything that requires asynchronous operation is not available**, because you will need to return from the function to handle the asynchronous operation, but at that point the BroadcastReceiver is no longer active and thus the system is free to kill its process before the asynchronous operation completes.

In particular, you may not show a dialog or bind to a service from within a BroadcastReceiver. For the former, you should instead use the NotificationManager API. For the latter, you can use **Context.startService()** to send a command to the service.

### [Process Lifecycle](http://developer.android.com/intl/zh-tw/guide/topics/processes/process-lifecycle.html)

A process that is currently executing a BroadcastReceiver (that is, currently running the code in its **onReceive()** method) is considered to be a **foreground process** and will be kept running by the system except under cases of extreme memory pressure.

Once you return from **onReceive()**, the BroadcastReceiver is no longer active, and its hosting process is only as important as any other application components that are running in it. 

This means that for longer-running operations you will often use a **Service** in conjunction with a BroadcastReceiver to keep the containing process active for the entire time of your operation.


## Next: [Sending Broadcast](https://github.com/SystemProcess/HelloStudio/wiki/Class%206%20Sending%20Broadcast)