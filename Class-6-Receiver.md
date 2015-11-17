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
            android:name=".MyReceiver"
            android:enabled="true"
            android:exported="true" >
            <intent-filter>
                <action android:name="android.media.VOLUME_CHANGED_ACTION">
                </action>
            </intent-filter>
        </receiver>
```
#### MyReceiver.java
```java
package com.asus.amax.helloeaway;

import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.widget.Toast;

public class MyReceiver extends BroadcastReceiver {
    public MyReceiver() {
    }

    @Override
    public void onReceive(Context context, Intent intent) {
        Toast.makeText(context, "MyReceiver.onReceive", Toast.LENGTH_SHORT).show();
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
另外請記住, Android 所有的 UI 操作都必須要在 main UI thread 中完成

public abstract void [onReceive](http://developer.android.com/reference/android/content/BroadcastReceiver.html#onReceive(android.content.Context, android.content.Intent))(Context context, Intent intent)

This method is called when the BroadcastReceiver is receiving an Intent broadcast. During this time you can use the other methods on BroadcastReceiver to view/modify the current result values. **This method is always called within the main thread of its process**, unless you explicitly asked for it to be scheduled on a different thread using registerReceiver(BroadcastReceiver, IntentFilter, String, android.os.Handler). When it runs on the main thread you should never perform long-running operations in it (there is a timeout of **10 seconds** that the system allows before considering the receiver to be blocked and a candidate to be killed). You cannot launch a popup dialog in your implementation of onReceive().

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

## Sending Broadcasts

There are two major classes of broadcasts that can be received:

**Normal broadcasts** (sent with Context.sendBroadcast) are completely asynchronous. All receivers of the broadcast are run in an undefined order, often at the same time. This is more efficient, but means that receivers cannot use the result or abort APIs included here.

**Ordered broadcasts** (sent with Context.sendOrderedBroadcast) are delivered to one receiver at a time. As each receiver executes in turn, it can propagate a result to the next receiver, or it can completely abort the broadcast so that it won't be passed to other receivers. The order receivers run in can be controlled with the android:priority attribute of the matching intent-filter; receivers with the same priority will be run in an arbitrary order.