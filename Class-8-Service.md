
Download: [Android Service and AIDL.pptx](https://github.com/SystemProcess/HelloStudio/files/39822/Android.Service.and.AIDL.pptx)

Reference: http://developer.android.com/reference/android/app/Service.html

# Service

## Local Service

**HelloService.java**
```java
package com.asus.amax.helloeaway;

import android.app.Service;
import android.content.Intent;
import android.os.IBinder;
import android.support.annotation.Nullable;
import android.util.Log;
import android.widget.Toast;

public class HelloService extends Service {
    public HelloService() {
    }

    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        Toast.makeText(this, "Service.onStartCommand", Toast.LENGTH_SHORT).show();
        return super.onStartCommand(intent, flags, startId);
    }

    @Nullable
    @Override
    public IBinder onBind(Intent intent) {
        Toast.makeText(this, "Service.onBind", Toast.LENGTH_SHORT).show();
        return null;
    }

    @Override
    public void onDestroy() {
        Toast.makeText(this, "Service.onDestroy", Toast.LENGTH_SHORT).show();
        super.onDestroy();
    }
}
```


**MainActivity.java**
```java
        Button main_btn_startservice = (Button) findViewById(R.id.button_startservice);
        main_btn_startservice.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                startService(new Intent(MainActivity.this, HelloService.class));
            }
        });

        Button main_btn_stoptservice = (Button) findViewById(R.id.button_stopservice);
        main_btn_stoptservice.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                stopService(new Intent(MainActivity.this, HelloService.class));
            }
        });
```