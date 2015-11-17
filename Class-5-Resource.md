> Author: [Roger](https://github.com/RogerWu888), [Rammus Xu](https://github.com/RammusXu)


### Create ResourceActivity
```java
public class ResourceActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_resource);

        int score = 20;
        String resultMsgFmt = getResources().getString(R.string.resultMsg);
        String resultMsg = String.format(resultMsgFmt, score);
        TextView result = (TextView) findViewById(R.id.aty_resource_tv1);
        result.setText(resultMsg);
        String name = "陳會安";
        String device = "平板電腦";
        String myMsgFmt = getResources().getString(R.string.myMsg);
        String myMsg = String.format(myMsgFmt, name, device);
        TextView my = (TextView) findViewById(R.id.aty_resource_tv2);
        my.setText(myMsg);
    }
}
```
### activity_resource.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="com.system_process.hellostudio.layout.ResourceActivity"
    android:orientation="vertical">

    <TextView
        android:id="@+id/aty_resource_tv1"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="@string/resultMsg" />

    <TextView
        android:id="@+id/aty_resource_tv2"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="30dp"
        android:text="@string/myMsg" />
</LinearLayout>
```

### string.xml
```
    <string name="resultMsg">你的得分為: %1$d 分</string>
    <string name="myMsg">%1$s 擁有 %2$s</string>
```

### MainActivity

```java
    public void clickClass5(View view){
        startActivity(new Intent(MainActivity.this, ResourceActivity.class));
    }
```

### activity_main.xml
```xml
    <Button
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:onClick="clickClass5"
        android:text="Class5 Resource" />
```