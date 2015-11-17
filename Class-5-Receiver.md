## Receiver

http://developer.android.com/intl/zh-tw/reference/android/content/BroadcastReceiver.html

### Dynamic BroadcastReceiver Registration

下面例子在 Activity 中動態註冊 BroadcastReceiver 來接收音量改變事件 android.media.VOLUME_CHANGED_ACTION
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
