``` xml
<?xml version="1.0" encoding="utf-8"?>

<inset xmlns:android="http://schemas.android.com/apk/res/android"
       android:insetLeft="0dp"
       android:insetTop="0dp"
       android:insetRight="0dp"
       android:insetBottom="0dp">
    <shape android:shape="rectangle">
        <solid android:color="#F7F7F7" />
        <stroke
        android:width="1.5px"
        android:color="#d9d9d9"/>
        <size android:width="40dp" android:height="10dp"/>
        <corners android:radius="40dp"/>

        <padding android:left="0dp"
                 android:top="0dp"
                 android:right="0dp"
                 android:bottom="0dp" />
    </shape>
</inset>

```

``` xml
<?xml version="1.0" encoding="utf-8"?>
<ripple xmlns:android="http://schemas.android.com/apk/res/android"
        android:color="#1f000000">
    <item android:drawable="@drawable/btn_alert_shape" />
</ripple>
```