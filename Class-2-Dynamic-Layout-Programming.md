> Author: [Eaway Lu](https://www.google.com.tw/search?q=Eaway+Lu&oq=Eaway+Lu&aqs=chrome..69i57.287j0j7&sourceid=chrome&es_sm=122&ie=UTF-8)

### Dynamic Layout Programming without XML

Try to create all widgets by code instead of layout XML.

```java
import android.app.Activity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TableLayout;
import android.widget.TableRow;

public class DynamicActivity extends Activity implements View.OnClickListener {
    EditText edit;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Create a TableLayout and set it as main content view of this Activity
        TableLayout table = new TableLayout(this);
        super.setContentView(table);

        // Create a EditText and clean it to TableLayout
        edit = new EditText(this);
        edit.setText("EditText");
        table.addView(edit);

        // Create a Button with onClick event and clean it to TableLayout
        Button clean = new Button(this);
        clean.setText("C");
        clean.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edit.setText("");
            }
        });
        table.addView(clean);
    }

    // Activity can implement onClick event as well, 
    // the same onClick callback can be used for a couple of Buttons
    public void onClick(View view) {
        Button button = (Button) view;
        edit.append(button.getText());
    }
}
```
Add more Buttons into TableLayout
```java
        // More Buttons
        int i = 1;
        for (int row = 0; row <= 2; row++) {
            TableRow tr = new TableRow(this);
            for (int col = 0; col <= 2; col++) {
                Button button = new Button(this);
                button.setText("" + i++);
                button.setOnClickListener(this);
                tr.addView(button);
            }
            table.addView(tr);
        }
```

### Adding existing layout XML by programming.

First, create a operator.xml layout file under /res/layout/

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal" android:layout_width="match_parent"
    android:layout_height="match_parent">

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="+"
        android:id="@+id/button_add"
        android:onClick="onClick" />

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="-"
        android:id="@+id/button_sub"
        android:onClick="onClick" />

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="x"
        android:id="@+id/button_x"
        android:onClick="onClick" />

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="/"
        android:id="@+id/button_div"
        android:onClick="onClick" />
</LinearLayout>

```

Instantiates the operator.xml layout file into its corresponding View objects, then we are able to control it.
Let's copy the following code to Activity's onCreate().
```java
// Instantiates the operator.xml layout file into its corresponding View objects.
View operators = getLayoutInflater().inflate(R.layout.operator, null);
// Now we can add it to a ViewGroup
table.addView(operators);

```

### Put it all together

DynamicActivity.java

```java
package com.asus.amax.helloeaway;

import android.app.Activity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.RelativeLayout;
import android.widget.TableLayout;
import android.widget.TableRow;

public class DynamicActivity extends Activity implements View.OnClickListener {
    EditText edit;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Create a TableLayout and set it as main content view of this Activity
        TableLayout table = new TableLayout(this);
        super.setContentView(table);

        // Create a EditText and clean it to TableLayout
        edit = new EditText(this);
        table.addView(edit);

        // Create a Button with onClick event and clean it to TableLayout
        Button clean = new Button(this);
        clean.setText("C");
        clean.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                edit.setText("");
            }
        });
        table.addView(clean);

        // More Buttons
        int i = 1;
        for (int row = 0; row <= 2; row++) {
            TableRow tr = new TableRow(this);
            for (int col = 0; col <= 2; col++) {
                Button button = new Button(this);
                button.setText("" + i++);
                button.setOnClickListener(this);
                tr.addView(button);
            }
            table.addView(tr);
        }

        View operators = getLayoutInflater().inflate(R.layout.operator, null);
        table.addView(operators);
    }

    // Activity can implement onClick event as well, and we use it to handle a couple of Buttons
    public void onClick(View view) {
        Button button = (Button) view;
        edit.append(button.getText());
    }
}

```