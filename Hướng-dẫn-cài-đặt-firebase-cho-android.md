để cài đặt firebase cho android đơn giản hơn bên ios rất nhiều
làm theo các bước sau chắc chắn thành công 

File google-services.json được đặt trong thư mục: **/NativeLib/firebase**

## Step 1
<img width="682" alt="1" src="https://cloud.githubusercontent.com/assets/6611502/25027358/386d8bda-20d6-11e7-88ed-30f5c6ac3da6.png">

## Step 2
<img width="672" alt="2" src="https://cloud.githubusercontent.com/assets/6611502/25027359/387051e4-20d6-11e7-8243-bd56b3eecf0f.png">

## Step 3
<img width="667" alt="3" src="https://cloud.githubusercontent.com/assets/6611502/25027360/387096a4-20d6-11e7-9434-ba5de491fc97.png">

# Notifications

thêm 2 package này để sử dụng notification
```
dependencies {
    compile 'com.google.firebase:firebase-core:10.2.1'
    compile 'com.google.firebase:firebase-messaging:10.2.1'
}
```
chi tiết hướng dẫn tích hợp notification for android tại đây:
https://firebase.google.com/docs/notifications/android/console-audience