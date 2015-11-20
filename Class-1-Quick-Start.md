> Author: [Rammus Xu](https://github.com/RammusXu)

### 開新專案
介紹目錄結構、Gradle、AndroidManifest、XML

https://kesenhoo.gitbooks.io/android-training-course-in-chinese/content/basics/firstapp/creating-project.html

### Run
需要先下載模擬器image，或準備手機

https://kesenhoo.gitbooks.io/android-training-course-in-chinese/content/basics/firstapp/running-app.html

### 簡單UI: Textview, Button
會提到id, width, height, weight

https://kesenhoo.gitbooks.io/android-training-course-in-chinese/content/basics/firstapp/building-ui.html

### 切換Activity
開新的Activity、簡單Intent、finish()

https://kesenhoo.gitbooks.io/android-training-course-in-chinese/content/basics/firstapp/starting-activity.html



####檢查log
```java
//Toast.LENGTH_LONG表示顯示時間較長，Toast.LENGTH_SHORT則表示顯示時間較短
Toast.makeText(view.getContext(), "這是一個Toast......",Toast.LENGTH_LONG).show();
```

```java
    public void clickClass6(View view){
        startActivity(new Intent(MainActivity.this, ReceiverActivity.class));
    }
```