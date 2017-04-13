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

4. link thư mục **/NativeLib/Classes** tới thư mục sau **/build/jsb-binary/frameworks/runtime-src/Classes**

```
cd /build/jsb-binary/frameworks/runtime-src
rm -rf Classes
ln -s /NativeLib/Classes
```
5. sửa file build/jsb-binary/frameworks/runtime-src/proj.android-studio/app/jni/Android.mk add thêm dòng
```
../../../Classes/DownloadCPlus.cpp
../../../Classes/CardData.cpp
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
⇒ ../../../Classes/DownloadCPlus.cpp \
⇒ ../../../Classes/CardData.cpp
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

8. cài đặt nội dung video cho card A - D đi theo file build luôn

download file **videocard.zip** tại đây 

https://drive.google.com/file/d/0B8oTcxPdvyigNlJmQ1dnZWdwMUk/view?usp=sharing

copy vào thư mục **/build/jsb-binary**

<img width="199" alt="screen shot 2017-03-25 at 5 53 23 pm" src="https://cloud.githubusercontent.com/assets/6611502/24321648/fba9c4a4-1183-11e7-8eb7-fee07d7d5f88.png">

để add được file videocard.zip vào file build android phải sửa file **/build/jsb-binary/frameworks/runtime-src/proj.android-studio/build-cfg.json**

thêm đoạn code này vào phần **copy_resources**
```
{
    "from": "../../../videocard.zip",
    "to": ""
}
```
VD: 
```
"copy_resources": [ 
        {
            "from": "../../../src",
            "to": "src"
        },
        {
            "from": "../../../res",
            "to": "res"
        },
        {
            "from": "../../../main.js",
            "to": ""
        },
        {
            "from": "../../../videocard.zip",
            "to": ""
        }
    ],
```

chạy lệnh sau để build 
```
cocos compile -p android -m release --android-studio --no-apk
```

sau khi chạy xong lệnh trên file videocard.zip mới được add vào file build thành công

tham khảo thêm tại link này

http://discuss.cocos2d-x.org/t/android-getdatafromfile-can-resources-be-in-sub-folders-e-g-resources-subfolder-filename/21284/2

9. cấu hình Inapp purchase

Edit file **/NativeLib/AndroidLib/src/org/cocos2dx/javascript/SmIAB.java**
tìm đoạn code sau và thay thế gói mua bán tương ứng
```
static final String product_id = "com.sonman.inappdemo.goi9";
```

tìm đoạn code sau để thay public key của app
```
private static String base64EncodedPublicKey = "MIIBIjANBgkqhkiG9w0...";
```

10. tìm kiếm trong code, xoá hết tất cả những chỗ nào có dính dáng tới **anysdk** và **SDKManager**

thay thế nội dung của file: /proj.android-studio/app/jni/hellojavascript/main.cpp

```
#include "AppDelegate.h"
#include "cocos2d.h"
#include "platform/android/jni/JniHelper.h"
#include <jni.h>
#include <android/log.h>

#define  LOG_TAG    "main"
#define  LOGD(...)  __android_log_print(ANDROID_LOG_DEBUG,LOG_TAG,__VA_ARGS__)

using namespace cocos2d;

void cocos_android_app_init (JNIEnv* env) {
    LOGD("cocos_android_app_init");
    AppDelegate *pAppDelegate = new AppDelegate();
#if PACKAGE_AS
    JavaVM* vm;
    env->GetJavaVM(&vm);
#endif
}
```

# verify inapp

tải thư viện [android-async-http-1.4.9.jar.zip](https://github.com/MaVuong/TestCocosJS/files/874012/android-async-http-1.4.9.jar.zip) xuống, giải nén và copy file jar vào thư mục **/build/jsb-binary/frameworks/runtime-src/proj.android-studio/app/libs**

sửa file: **/build/jsb-binary/frameworks/runtime-src/proj.android-studio/app/build.gradle**

thêm cấu hình multiDexEnabled = true để thì mới build được

```
defaultConfig {
     multiDexEnabled true
}
```

# icon app
copy toàn bộ thư mục ở thư mục: **/icon/android** replace vào thư mục **/build/jsb-binary/frameworks/runtime-src/proj.android-studio/app/res**

# Install firebsae
https://github.com/MaVuong/TestCocosJS/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-c%C3%A0i-%C4%91%E1%BA%B7t-firebase-cho-android