# DZDramaSDK Android

Android 短剧内容 SDK 二进制分发仓库，通过 JitPack 提供 Maven 依赖接入。

## 快速接入

### 1. 添加 Maven 仓库

在项目根目录 `settings.gradle` 中添加 JitPack 与阿里云 Maven 仓库：

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://maven.aliyun.com/repository/releases/' }
        maven { url 'https://jitpack.io' }
    }
}
```

### 2. 添加 SDK 依赖

在应用模块 `app/build.gradle` 中添加依赖：

```groovy
dependencies {
    implementation 'com.github.aboutwin:DZDramaSDK_Android:1.0.0.26122901'
}
```

### 3. 初始化 SDK

在宿主 `Application.onCreate()` 中完成初始化：

```kotlin
DramaSDK.init(application, appKey, oaid)
```

- `appKey`：平台分配的应用标识。
- `oaid`：设备 OAID（可选，未传时默认使用临时设备标识）。
- 播放器需要配置对应的 `ali_player_license_key` 与匹配的包名及签名证书。
