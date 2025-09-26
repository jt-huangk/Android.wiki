 in theme, could use following setting:        
        
        <item name="android:statusBarColor">@android:color/transparent</item>
        <item name="android:windowTranslucentNavigation">false</item>
        <item name="android:navigationBarColor">@android:color/transparent</item>
        <item name="android:enforceNavigationBarContrast">false</item>
        <item name="android:fitsSystemWindows">false</item>

should notice:

if want to statusBarColor， the value of windowTranslucentStatus should not be true
these 2 item have conflict.