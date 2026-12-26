# Slowly · Android 放松练习

[English](README.md) · **简体中文**

一款面向大学生的 Android 放松应用，提供呼吸练习、专注和睡眠相关功能。

[下载 v1.0 APK](https://github.com/zhaoyiming/Slowly/releases/download/1.0/slowly-release.apk)　·　[发布页](https://github.com/zhaoyiming/Slowly/releases)　·　[应用源码](app/)

## 访客体验

在登录界面选择**游客登录**即可体验练习。原账号服务已不可用，注册、账号登录和数据记录功能无法使用。

## Android 项目

用 Android Studio 打开仓库根目录。[模块配置](app/build.gradle)的目标为 API 28，最低要求 API 26。可从[主界面](app/src/main/java/com/ming/slowly/MainActivity.java)、[页面布局](app/src/main/res/layout/)和[图片资源](app/src/main/res/drawable-xxhdpi/)开始阅读。

## 构建历史版本

使用 JDK 8、Gradle 4.6、Android Gradle Plugin 3.2.1 和 Android SDK 28。
在项目根目录执行 `sh gradlew :app:assembleDebug`，Windows 使用 `gradlew.bat :app:assembleDebug`。
调试构建无需发布密钥。旧仓库下线后可能需要使用已有的 Gradle 缓存。
