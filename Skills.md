1)To capture screen from different display id

   adb shell screencap -d 2 /data_extra/map/xxx.png

2）recognize args

buildscript {
    ext.navigationVersion = '2.3.0'
    dependencies {
        classpath "androidx.navigation:navigation-safe-args-gradle-plugin:$navigationVersion"
    }
}

   plugins {
    id 'com.android.library'
    id 'kotlin-android'
    id 'kotlin-kapt'
    **id 'androidx.navigation.safeargs'**
}

after:
set args in xml
        <argument
            android:name="searchAnchor"
            android:defaultValue="@null"
            app:argType="android.location.Location"
            app:nullable="true" />
        <argument
            android:name="searchType"
            android:defaultValue=""
            app:argType="string" />