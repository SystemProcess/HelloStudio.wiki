## Receiver

http://developer.android.com/intl/zh-tw/reference/android/content/BroadcastReceiver.html

### Dynamic BroadcastReceiver Registration

下面例子在 Activity 中動態註冊 BroadcastReceiver 來接收音量改變事件 android.media.VOLUME_CHANGED_ACTION

Activity.onCreate() -> registerReceiver()
Activity.onDestory() -> unregisterReceiver()

這樣只有在需要 BroadcastReceiver 時才有作用, 能減少系統負擔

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

在 AndroidManifest 中宣告, 即使程式不在執行中也能收到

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
