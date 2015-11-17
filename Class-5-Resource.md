> Author: [Roger](https://github.com/RogerWu888), [Rammus Xu](https://github.com/RammusXu)


### Create ResourceActivity


### resource.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="com.system_process.hellostudio.layout.ResourceActivity">

    <TextView
        android:id="@+id/lblResult"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="@string/resultMsg" />

    <TextView
        android:id="@+id/lblMy"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="30dp"
        android:text="@string/myMsg" />
</LinearLayout>
```

### MainActivity

```java
    public void clickClass5(View view){
        startActivity(new Intent(MainActivity.this, ResourceActivity.class));
    }
```

### string.xml
```
    <string name="resultMsg">你的得分為: %1$d 分</string>
    <string name="myMsg">%1$s 擁有 %2$s</string>
```