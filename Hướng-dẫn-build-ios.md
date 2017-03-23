1. kéo toàn bộ thư mục **NativeLib/iOSLib** và **Common** vào project
<img width="258" alt="ios" src="https://cloud.githubusercontent.com/assets/6611502/24273308/2dbf90bc-1054-11e7-9cf0-44bcc88b9ba0.png">

2. add thư viện cần thiết

    Để chơi video cần add thêm thư viện **AVKit.framework**

3. add Compiler flags cho 2 file IPAHelper.m và IPAShare.m
<img width="794" alt="compiler_flag" src="https://cloud.githubusercontent.com/assets/6611502/24272832/a4b6681a-1051-11e7-87f6-60edd57beef0.png">


4. mở file **/build/jsb-binary/main.js** thêm dòng sau vào cuối file

var NativeMobile = require('NativeMobile');

phần này phục vụ cho việc callback download