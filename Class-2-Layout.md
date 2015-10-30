> Author: [George Liao](https://github.com/GeorgeLiao1203), [Rammus Xu](https://github.com/uunchpgney)

# UI Design - Linear(Relative/Frame) Layout / AppWidget / ActionBar

### LinearLayout

A Layout that arranges its children in a single column or a single row.

http://developer.android.com/reference/android/widget/LinearLayout.html 
### RelativeLayout

A Layout where the positions of the children can be described in relation to each other or to the parent.

http://developer.android.com/reference/android/widget/RelativeLayout.html

### FrameLayout

FrameLayout is designed to block out an area on the screen to display a single item.

http://developer.android.com/reference/android/widget/FrameLayout.html 

### App Widget
Declare the AppWidgetProvider class in your application's AndroidManifest.xml file. For example
```xml
<receiver android:name="com.asus.amax.mylayout.LayoutAppWidget" >
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
    </intent-filter>

    <meta-data
        android:name="android.appwidget.provider"
        android:resource="@xml/layout_app_widget_info" />
</receiver>
```
https://developer.android.com/guide/topics/appwidgets/index.html

### ActionBar
#### add menu in java code
```java
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    menu.add(0, 0, 0, "One");
    menu.add(0, 1, 2, "Two");
    menu.add(0, 2, 1, "Three");
    return super.onCreateOptionsMenu(menu);
}
```
### add menu in xml layout
(menu/main_activity_actions.xml)
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:id="@+id/menu1"
        android:title="menu1" />
    <item android:id="@+id/menu2"
        android:title="menu2" />
    <item android:id="@+id/menu3"
        android:title="menu3" />
</menu>
```
```java
 getMenuInflater().inflate(R.menu.main_activity_actions, menu);
```


http://developer.android.com/guide/topics/ui/actionbar.html

### 實作 LinearLayout, RelativeLayout, FrameLayout

方便操作(新增開啟其他 activity)
```
Button main_btn_rl = (Button) findViewById(R.id.main_btn_rl);
main_btn_rl.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        Intent goOtherActivity = new Intent(v.getContext(), RelativeActivity.class);
        startActivity(goOtherActivity);
    }
});
```
#### 圖片連結: [PNG1](https://cloud.githubusercontent.com/assets/4367069/10840104/857073e2-7f16-11e5-8ca0-4ce40d852cbb.png), [PNG2](https://cloud.githubusercontent.com/assets/4367069/10840105/859a56d0-7f16-11e5-80be-6409b0b6a651.png)