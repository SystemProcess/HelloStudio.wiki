# Life Cycle

### 開新專案
加入程式碼
```

    public static final String ACTIVITY_TAG="LogDemo";
    protected void onCreate(Bundle savedInstanceState) {
    ...
        Log.e(ACTIVITY_TAG, "onCreate");
    ...
    }


    @Override
    public void onRestart()
    {
        super.onRestart();
        Log.e(ACTIVITY_TAG,"onReStart");
    }
    @Override
    public void onStart() {
        super.onStart();
        Log.e(ACTIVITY_TAG,"onStarted");
    }

    @Override
    public void onStop() {
        super.onStop();
        ShowMsgDialog("onStopped");
        Log.e(ACTIVITY_TAG, "onStopped");
    }

    @Override
    public void onResume() {
        super.onResume();
        Log.e(ACTIVITY_TAG, "onResumed");
    }

    @Override
    public void onPause() {
        super.onPause();
        Log.e(ACTIVITY_TAG, "onPaused");
    }

    @Override
    public void onDestroy() {
        Log.e(ACTIVITY_TAG, "onDestroyed");
    }


```
###生命週期圖

http://developer.android.com/intl/zh-tw/reference/android/app/Activity.html#ActivityLifecycle

一般啟動
onCreate -> onStart -> onResume

呼叫另一個 Activity
onPause(1) -> onCreate(2) -> onStart(2) - onResume(2) -> onStop(1)

回原 Activity
onPause(2) -> onRestart(1) -> onStart(1) -> onResume(1) -> onStop(2) -> onDestroy(2)

退出結束
onPause -> onStop -> onDestroy

回收後再啟動
    onCreate -> onStart -> onResume