1. link toàn bộ thư mục code vào trong project 
để thực hiện được việc link project
mở termial cd tới thư mục build android-studio project
**/build/jsb-binary/frameworks/runtime-src/proj.android-studio/app**

copy paste các lệnh sau
```
1. xoá thư mục src mặc định khi build ra
rm -rf src

2. link thư mục src mới đã được chỉnh sửa và có code native
ln -s <path>NativeLib/AndroidLib/src
```

muốn sửa code gì về native thì sửa ở đây là ok

2. link file cocos2d-x/Cocos2dxDownloader.java
<img width="321" alt="file2" src="https://cloud.githubusercontent.com/assets/6611502/24273072/f0cfb5ca-1052-11e7-8834-6718d25ca54f.png">

cd tới thư mục chứa file Cocos2dxDownloader.java trên của sổ termial và gõ các lệnh sau
```
1. xoá bỏ file hiện tại
rm -f Cocos2dxDownloader.java

2. link file ở thư mục cocos2d-x/Cocos2dxDownloader.java
ln -s cocos2d-x/Cocos2dxDownloader.java
```

3. copy ảnh close.png vào thư mục như hình bên dưới
<img width="320" alt="close" src="https://cloud.githubusercontent.com/assets/6611502/24273161/7c054ba0-1053-11e7-9f15-bfd4fa27dbf6.png">

4. copy 2 file DownloadCPlus.cpp & DownloadCPlus.hpp và thư mục build/jsb-binary/frameworks/runtime-src/Classes

5. sửa file build/jsb-binary/frameworks/runtime-src/proj.android-studio/app/jni/Android.mk add thêm dòng
```
../../../Classes/DownloadCPlus.cpp
```
VD: 
```
LOCAL_SRC_FILES := \
../../../Classes/AppDelegate.cpp \
hellojavascript/main.cpp \
../../../Classes/SDKManager.cpp \
../../../Classes/jsb_anysdk_basic_conversions.cpp \
../../../Classes/manualanysdkbindings.cpp \
../../../Classes/jsb_anysdk_protocols_auto.cpp \
⇒ ../../../Classes/DownloadCPlus.cpp
```

5. sử dụng file keystore sau để build

https://github.com/MaVuong/TestCocosJS/blob/develop/build/keystore.jks

**key**: mykey

**password**: 123123

6. mở file **/build/jsb-binary/main.js** thêm dòng sau vào cuối file

var NativeMobile = require('NativeMobile');

phần này phục vụ cho việc callback download


7. AndroidManifest.xml
```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="org.cocos2d.helloworld"
    android:installLocation="auto">

    <uses-feature android:glEsVersion="0x00020000" />
    
    <application
        android:allowBackup="true"
        android:label="@string/app_name"
        android:icon="@mipmap/ic_launcher">
        
        <!-- Tell Cocos2dxActivity the name of our .so -->
        <meta-data android:name="android.app.lib_name"
                   android:value="cocos2djs" />
        
        <activity
            android:name="org.cocos2dx.javascript.AppActivity"
            android:screenOrientation="sensorLandscape"
            android:configChanges="orientation|keyboardHidden|screenSize"
            android:label="@string/app_name"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
    
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.CHANGE_NETWORK_STATE"/>  
    <uses-permission android:name="android.permission.CHANGE_WIFI_STATE"/>  
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>  
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>  
    
    <uses-permission android:name="android.permission.MOUNT_UNMOUNT_FILESYSTEMS"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.RESTART_PACKAGES" />
    <uses-permission android:name="android.permission.KILL_BACKGROUND_PROCESSES" />
    <uses-permission android:name="com.android.vending.BILLING" />

</manifest>

```