## Receiver

http://developer.android.com/intl/zh-tw/reference/android/content/BroadcastReceiver.html

### Dynamic BroadcastReceiver Registration

下面例子在 Activity 中動態註冊 BroadcastReceiver 來接收音量改變事件 android.media.VOLUME_CHANGED_ACTION, 這樣只有在需要 BroadcastReceiver 時才有作用, 可以減少系統負擔

    Activity.onCreate() -> registerReceiver()
    Activity.onDestory() -> unregisterReceiver()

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

### AndroidManifest BroadcastReceiver Registration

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

#### Application Not Responding (ANR)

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