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