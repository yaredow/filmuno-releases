# Glimpse Android builds

Official Android packages for Glimpse, published automatically from the private
source repository. This repository holds release binaries only.

## Download

[Latest APK](https://github.com/yaredow/glimpse-releases/releases/latest/download/glimpse.apk)

Each release includes `glimpse.apk` and `glimpse.apk.sha256`. To check the file
before installing:

```bash
sha256sum glimpse.apk
```

## Install

1. Open the APK on your Android phone.
2. When Android asks, allow installs from your browser or file manager.
3. If Play Protect warns about an unknown app, choose **Install anyway**.

Glimpse is free and requires Android 10 or newer. Every build is signed with the
same key, so new versions install straight over the old one.
