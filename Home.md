Welcome to the easemob-kefu-android wiki!

- [环信-访客端SDK](https://www.easemob.com/download/cs)
- [环信-更新日志](http://docs.easemob.com/cs/releasenote/androidsdk)

环信客服SDK 未提供 gradle 依赖方式，此项目仅同步更新环信官网提供的SDK源码并使用 [jitpack.io](https://jitpack.io/) 构建，支持远程引用。

[![](https://jitpack.io/v/wlmxenl/easemob-kefu-android.svg)](https://jitpack.io/#wlmxenl/easemob-kefu-android)
```gradle
    // v1.2.7
    def kefu_sdk_version = "V1.2.7.1"
    api ("com.github.wlmxenl.easemob-kefu-android:player:$kefu_sdk_version")
    // lite版本(不含实时音视频) av版本（含有实时音视频）
    // api 'com.easemob:kefu-sdk-lite:1.2.7.1'
    api ("com.github.wlmxenl.easemob-kefu-android:kefu-easeui:$kefu_sdk_version") {
        // 移除掉默认依赖 kefu-sdk, 使用 kefu-sdk-lite
        // exclude group: 'com.easemob', module: 'kefu-sdk'
    }
```

[kefu-sdk-lite 版本](https://mvnrepository.com/artifact/com.easemob/kefu-sdk-lite)