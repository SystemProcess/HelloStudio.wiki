> Author: [Eaway Lu](https://www.google.com.tw/search?q=Eaway+Lu&oq=Eaway+Lu&aqs=chrome..69i57.287j0j7&sourceid=chrome&es_sm=122&ie=UTF-8)

## Intent

http://developer.android.com/intl/zh-tw/guide/components/intents-filters.html#PendingIntent

### 明確意圖
可依名稱 (完整類別名稱) 指定要啟動的元件。 一般情況下，您會使用明確意圖啟動您應用程式中的元件，這是因為您知道 Activity 的類別名稱或您想要啟動的服務。 例如，為回應使用者動作而啟動新的 Activity，或啟動服務以在背景下載檔案。

```java
// Executed in an Activity, so 'this' is the Context
// The fileUrl is a string URL, such as "http://www.example.com/image.png"
Intent downloadIntent = new Intent(this, DownloadService.class);
downloadIntent.setData(Uri.parse(fileUrl));
startService(downloadIntent);
```

#### Settings
http://developer.android.com/intl/zh-tw/reference/android/provider/Settings.html
```java
startActivity(new Intent(Settings.ACTION_AIRPLANE_MODE_SETTINGS));
startActivity(new Intent(Settings.ACTION_BLUETOOTH_SETTINGS));
startActivity(new Intent(Settings.ACTION_DISPLAY_SETTINGS));
startActivity(new Intent(Settings.ACTION_NETWORK_OPERATOR_SETTINGS));
```

### 隱含意圖
不會指定特定元件，而會宣告要執行的一般動作，讓另一個應用程式的元件來處理它。 例如，如果您想要向使用者顯示地圖上的某個位置，可以使用隱含意圖，要求另一個支援應用程式在地圖上顯示指定的位置。

```java
//Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.asus.com/"));
//Intent intent = new Intent(Intent.ACTION_DIAL, Uri.parse("tel:0955038039"));
//Intent intent = new Intent(Intent.ACTION_SENDTO, Uri.parse("mailto:eaway_lu@asus.com"));
//Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse("content://contacts/people/1"));
//Intent intent = new Intent(Intent.ACTION_EDIT, Uri.parse("content://contacts/people/1"));
Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse("geo:23.5646155,119.5641291"));
startActivity(intent);
```
#### 強制顯示應用程式選擇器
```java
Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.asus.com/"));
// 如果只有一個選擇，則不會跳出Chooser
Intent chooser = Intent.createChooser(intent, "Please choose an app");
startActivity(chooser);
```

```java
// Create the text message with a string
Intent sendIntent = new Intent();
sendIntent.setAction(Intent.ACTION_SEND);
sendIntent.putExtra(Intent.EXTRA_TEXT, textMessage);
sendIntent.setType("text/plain");

// Verify that the intent will resolve to an activity
if (sendIntent.resolveActivity(getPackageManager()) != null) {
    startActivity(sendIntent);
}
```

### Sending a Start Activity Intent by ADB

http://developer.android.com/intl/zh-tw/tools/help/shell.html#am

```
adb shell am start -a android.intent.action.SENDTO -d sms:CCXXXXXXXXXX --es sms_body "Hi There" --ez exit_on_sent true
```