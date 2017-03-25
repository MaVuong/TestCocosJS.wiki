1. kéo toàn bộ thư mục **NativeLib/iOSLib** và **Common** vào project
<img width="258" alt="ios" src="https://cloud.githubusercontent.com/assets/6611502/24273308/2dbf90bc-1054-11e7-9cf0-44bcc88b9ba0.png">


2. add thư viện cần thiết

    Để chơi video cần add thêm thư viện **AVKit.framework**

3. add Compiler flags cho 2 file IPAHelper.m và IPAShare.m
<img width="794" alt="compiler_flag" src="https://cloud.githubusercontent.com/assets/6611502/24272832/a4b6681a-1051-11e7-87f6-60edd57beef0.png">


4. link file **/NativeLib/cocos2d-x/ios/AppController.mm** vào đường dẫn sau
/build/jsb-binary/frameworks/runtime-src/proj.ios_mac/ios/AppController.mm

thực hiện

cd tới thư mục /build/jsb-binary/frameworks/runtime-src/proj.ios_mac/ trên termial và gõ các lệnh sau
```
1. rm -f AppController.mm
2. ln -s /build/jsb-binary/frameworks/runtime-src/proj.ios_mac/ios/AppController.mm
```

5. cài đặt nội dung video cho card A - D đi theo file build luôn

download file **videocard.zip** tại đây 

https://drive.google.com/file/d/0B8oTcxPdvyigaFdHSVVwdFZ0Ums/view?usp=sharing

kéo vào project để đâu cũng được

<img width="261" alt="videocard" src="https://cloud.githubusercontent.com/assets/6611502/24321611/15a7e850-1183-11e7-99c4-d4a9a8523102.png">


6. mở file **/build/jsb-binary/main.js** thêm dòng sau vào cuối file

var NativeMobile = require('NativeMobile');

phần này phục vụ cho việc callback download