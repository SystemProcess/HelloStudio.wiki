Reference: http://developer.android.com/intl/zh-tw/guide/components/aidl.html


# Android Interface Definition Language (AIDL)

### Create AIDL file

Android Studio > app 按右鍵 > New > AIDL

**MyAidl.aidl**
```java
// MyAidl.aidl
package com.asus.amax.helloeaway;

// Declare any non-default types here with import statements

interface MyAidl {
    /**
     * Demonstrates some basic types that you can use as parameters
     * and return values in AIDL.
     */
    void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat,
            double aDouble, String aString);
}
```

### AIDL Service

Create new Service MyAidlService.java

**MyAidlService.java**
```java
package com.asus.amax.helloeaway;

import com.asus.amax.helloeaway.MyAidl;

import android.app.Service;
import android.content.Intent;
import android.os.IBinder;
import android.widget.Toast;

import static android.widget.Toast.LENGTH_SHORT;

public class MyAidlService extends Service {
    public MyAidlService() {
    }

    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        return super.onStartCommand(intent, flags, startId);
    }

    @Override
    public IBinder onBind(Intent intent) {
        return mBinder;
    }

    private final MyAidl.Stub mBinder = new MyAidl.Stub() {
        public void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat,
                               double aDouble, String aString) {
            Toast.makeText(MyAidlService.this, "MyAidl.basicTypes: " + aString, LENGTH_SHORT).show();
        }
    };
}
```

### AIDL Client

1. Create a new button named "Bind Service" with id "button_bindservice".
2. Add following code to your MainActivity.java

**MainActivity.java**
```java

public class MainActivity extends AppCompatActivity {
    ....
    private MyAidl mMyAidl;
    private ServiceConnection mConnection = new ServiceConnection() {
        @Override
        public void onServiceConnected(ComponentName name, IBinder service) {
            mMyAidl = MyAidl.Stub.asInterface(service);
            try {
                mMyAidl.basicTypes(1, 2, true, 3.0f, 4.0f, "test");
            } catch (RemoteException e) {
                e.printStackTrace();
            }
        }
        @Override
        public void onServiceDisconnected(ComponentName name) {

        }
    };

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        ...
        Button main_btn_bindtservice = (Button) findViewById(R.id.button_bindservice);
        main_btn_bindtservice.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent intent = new Intent(MainActivity.this, MyAidlService.class);
                bindService(intent, mConnection, Context.BIND_AUTO_CREATE);
            }
        });
    }
```