thao khảm link: http://stackoverflow.com/questions/39449665/xcode-8-cant-archive-command-usr-bin-codesign-failed-with-exit-code-1

cd tới thư mục chứa file ảnh mới được thay thế
```
find . -type f -name '*.png' -exec xattr -c {} \;
```