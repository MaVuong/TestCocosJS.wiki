1. tải file **GoogleService-Info.plist** xuống và kéo vào project xcode

File **GoogleService-Info.plist** đã được tải về và đặt trong thư mục: **/NativeLib/firebase**

2. làm theo hướng dẫn sau

<img width="664" alt="setup_firebase" src="https://cloud.githubusercontent.com/assets/6611502/25026533/00040512-20d1-11e7-9c5b-427fae908981.png">

3. tắt xcode và mở project từ file **TestCocosJS.xcworkspace**

![open](https://cloud.githubusercontent.com/assets/6611502/25026621/76170e7a-20d1-11e7-800b-b4521b24b463.png)

4. fix các vấn đề sau trước khi build

```
[!] The `TestCocosJS-mobile [Debug]` target overrides the `LIBRARY_SEARCH_PATHS`
[!] The `TestCocosJS-mobile [Debug]` target overrides the `HEADER_SEARCH_PATHS`
[!] The `TestCocosJS-mobile [Debug]` target overrides the `OTHER_LDFLAGS`
[!] The `TestCocosJS-mobile [Release]` target overrides the `LIBRARY_SEARCH_PATHS` 

-- Use the `$(inherited)` flag
```

5. code

mở file **AppController.mm**

import filebase vào project 

```
#import <FirebaseCore/FIRApp.h>
```

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    ....
    //thêm dòng này vào nữa là xong
    [FIRApp configure];
    return YES;
}
```

## Notification

để sử dụng notification cho ios cần phải add thêm **UserNotifications.framework** vào project

xem thêm cách setup notification for ios tại đây: https://firebase.google.com/docs/notifications/ios/console-audience

## Podfile mẫu
```
# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

target 'TestCocosJS-desktop' do
  # Uncomment the next line if you're using Swift or would like to use dynamic frameworks
  # use_frameworks!

  # Pods for TestCocosJS-desktop

end

target 'TestCocosJS-mobile' do
  # Uncomment the next line if you're using Swift or would like to use dynamic frameworks
  # use_frameworks!

  # Pods for TestCocosJS-mobile
  pod 'Firebase/Core'
  pod 'Firebase/Messaging'
end

```