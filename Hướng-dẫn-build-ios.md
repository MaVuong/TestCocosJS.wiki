0. tìm kiếm tất cả trong code, chỗ nào liên quan tới **anysdk** xoá sạch

1. kéo toàn bộ thư mục **NativeLib/iOSLib**, **Common**, và **Classes** vào project
<img width="235" alt="screen shot 2017-04-09 at 3 50 28 pm" src="https://cloud.githubusercontent.com/assets/6611502/24836061/4d717804-1d3c-11e7-80db-96f20f2846a3.png">


2. add thư viện cần thiết

|Framework|mô tả|
|:---|:---|
|AVKit.framework|Để chơi video|
|MessageUI.framework|cho việc gửi mail feedback từ ứng dụng|
|StoreKit.framework|cho việc mua bán|
|UserNotifications.framework|APN for ios|

3. add Compiler flags **-fobjc-arc** cho 2 file IPAHelper.m và IPAShare.m
<img width="794" alt="compiler_flag" src="https://cloud.githubusercontent.com/assets/6611502/24272832/a4b6681a-1051-11e7-87f6-60edd57beef0.png">


4. kéo thả file **/NativeLib/cocos2d-x/ios/AppController.mm** và **/NativeLib/cocos2d-x/ios/AppController.h** vào đường dẫn tương tứng sau
```
/build/jsb-binary/frameworks/runtime-src/proj.ios_mac/ios/AppController.mm
/build/jsb-binary/frameworks/runtime-src/proj.ios_mac/ios/AppController.h

```

5. cài đặt nội dung video cho card A - D đi theo file build luôn

download file **videocard.zip** tại đây 

https://drive.google.com/file/d/0B8oTcxPdvyigNlJmQ1dnZWdwMUk/view?usp=sharing

kéo vào project để đâu cũng được

<img width="261" alt="videocard" src="https://cloud.githubusercontent.com/assets/6611502/24321611/15a7e850-1183-11e7-99c4-d4a9a8523102.png">


6. mở file **/build/jsb-binary/main.js** thêm dòng sau vào cuối file

var NativeMobile = require('NativeMobile');

phần này phục vụ cho việc callback download

7. vào **Project settings** tìm tới **User header search path** add thêm 2 dòng vào đấy

```
/Applications/CocosCreator.app/Contents/Resources/cocos2d-x
/Applications/CocosCreator.app/Contents/Resources/cocos2d-x/GUI
```

Xem hình bên dưới: 

<img width="848" alt="screen shot 2017-04-01 at 1 43 03 pm" src="https://cloud.githubusercontent.com/assets/6611502/24576172/33b47f30-16e1-11e7-8a3c-4020a72f1e34.png">

8. cấu hình Inapp purchase 
edit file: **/NativeLib/iOSLib/inapp_bridge/SmIAB.mm**

trong hàm **+(void)IABInit** tìm tới đoạn code sau và thay thế package mong muốn
```
NSArray *inapps = [NSArray arrayWithObjects:@"com.vkids.abcsong.fullcontent", @"com.vkids.abcsong.fullcontent_original", nil];
```

9. sử dụng splashscene và icon ở thư mục: **/icon/ios**

# Install firebase
https://github.com/MaVuong/TestCocosJS/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-t%C3%ADch-h%E1%BB%A3p-firebase-cho-iOS