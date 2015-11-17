> Author: [Eaway Lu](https://www.google.com.tw/search?q=Eaway+Lu&oq=Eaway+Lu&aqs=chrome..69i57.287j0j7&sourceid=chrome&es_sm=122&ie=UTF-8)

## Activity & Intent

http://developer.android.com/intl/zh-tw/training/basics/firstapp/starting-activity.html

### 從 A 傳遞資料到 B

#### A.class (傳送資料)
```java
// new一個intent物件，並指定Activity切換的class
Intent intent = new Intent();
intent.setClass(A.this, B.class);
 
//可放所有基本類別
intent.putExtra("name", "Eaway"); // String
intent.putExtra("age", 18); // int
 
// 切換Activity
startActivity(intent);

// 結束目前 Activity
//finish();
```

#### B.class (接收資料)
```java
// 取得傳遞過來的資料
Intent intent = this.getIntent();
String name = intent.getStringExtra("name");
int age = intent.getIntExtra("age", 36); // 預設值為36
edit.setText(name + " is " + age + " years old");
```

### 從 A 跳到 B，再從 B 傳參數回去
http://developer.android.com/intl/zh-tw/training/basics/intents/result.html

#### A.class (傳送資料)
```java
Intent intent = new Intent(A.this, B.class);
startActivityForResult(intent, 567); // 567 為 requestCode(識別碼)
```
然後要在 A.class 裡複寫 onActivityResult 來接收 B 傳回的值
```java
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        switch (requestCode) {
            case 567:
                if (resultCode == RESULT_OK) {
                    String result = data.getExtras().getString("fullname");
                    Toast.makeText(this, result, Toast.LENGTH_SHORT).show();
                }
                break;
        }
    }

```

#### B.class (回送資料)
```java
    // 回送資料
    Intent intentResult = getIntent();
    Bundle bundle = new Bundle();
    bundle.putString("fullname", "Eaway Lu");
    intentResult .putExtras(bundle);
    setResult(RESULT_OK, intentResult );
    finish();

```



## Launch other App by Intent

Launch other package by Intent.

```java
public void launchApp(String targetPackage) {
        final Intent intent = getPackageManager().getLaunchIntentForPackage(targetPackage);
        if (intent != null) {
            intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK); // Make sure each launch is a new task
            startActivity(intent);
        } else {
            Toast.makeText(this, "package is not recognized or does not has a launchable activity", Toast.LENGTH_SHORT).show();
        }
    }
```

Launch a package.

```java
// Asus App
launchApp("com.asus.calculator");
launchApp("com.asus.browser");
launchApp("com.asus.zencircle");

// Android App
launchApp("com.google.android.apps.maps");
launchApp("com.android.settings");

// 3rd party App
launchApp("com.skysoft.kkbox.android");
launchApp("com.zinio.mobile.android.reader");

...

```

adb command to list Preload packages.
```
$ adb shell pm list package -s
```

adb command to list Download packages.
```
$ adb shell pm list package -3
```