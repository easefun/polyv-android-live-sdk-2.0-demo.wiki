# SDK更新说明
### 2020-09-04 polyv-android-live-sdk-2.0-demo v2.8.0
### 设置学员唯一标识
__请调用[PolyvLiveSDKClient.setViewerInfo(PolyvLiveViewerInfo viewerInfo)](http://repo.polyv.net/android/live/sdk/2.8.0/api/com/easefun/polyvsdk/live/PolyvLiveSDKClient.html#setViewerInfo-com.easefun.polyvsdk.live.po.PolyvLiveViewerInfo-)方法设置学员唯一标识。可以获得Polyv更好的技术支持服务，设置学员唯一标识的[意义点这里](https://github.com/easefun/polyv-android-live-sdk-2.0-demo/wiki/7.设置学员唯一标识的意义)__。

### 功能完善&bug修复
* 聊天室完善登录鉴权

### 必要修改
* [PolyvLiveSDKClient.initSetting(android.content.Context context, java.lang.String appId, java.lang.String appSecret)](
http://repo.polyv.net/android/live/sdk/2.7.1/api/com/easefun/polyvsdk/live/PolyvLiveSDKClient.html#initSetting-android.content.Context-java.lang.String-java.lang.String-)方法必须设置才能正常使用SDK。
* [2.5.5](https://github.com/easefun/polyv-android-live-sdk-2.0-demo/releases/tag/v2.5.5)版本播放器的渲染控件由SurfaceView更改为TextureView，由于渲染控件间的层级问题，如果是使用demo中的弹幕功能，那么弹幕的view需要更改为DanmakuView才能正常使用。如果是点播SDK和直播SDK同时集成，那么点播sdk的弹幕渲染控件也需要改为DanmakuView。

### 更新依赖
直播SDK中依赖了[点播SDK v2.8.2](https://github.com/easefun/polyv-android-sdk-2.0-demo/releases/tag/v2.8.2)，如果项目中同时集成了点播SDK，点播SDK必须要升级到[v2.8.2](https://github.com/easefun/polyv-android-sdk-2.0-demo/releases/tag/v2.8.2)或以上版本。
```Groovy
//compile 'com.easefun.polyv:polyvLivePlayer:2.7.1'//SDK核心包
compile 'com.easefun.polyv:polyvLivePlayer:2.8.0'//SDK核心包
```

__jar和so都由maven仓库统一管理，通过依赖自动引入。__<br/>

API文档请看[v2.8.0 API](http://repo.polyv.net/android/live/sdk/2.8.0/api/index.html)

### 2020-08-04 polyv-android-live-sdk-2.0-demo v2.7.1
### 设置学员唯一标识
__请调用[PolyvLiveSDKClient.setViewerInfo(PolyvLiveViewerInfo viewerInfo)](http://repo.polyv.net/android/live/sdk/2.7.1/api/com/easefun/polyvsdk/live/PolyvLiveSDKClient.html#setViewerInfo-com.easefun.polyvsdk.live.po.PolyvLiveViewerInfo-)方法设置学员唯一标识。可以获得Polyv更好的技术支持服务，设置学员唯一标识的[意义点这里](https://github.com/easefun/polyv-android-live-sdk-2.0-demo/wiki/7.设置学员唯一标识的意义)__。

### 功能完善&bug修复
* 修复发送的直播统计数据可能会不正确的问题

### 必要修改
* [PolyvLiveSDKClient.initSetting(android.content.Context context, java.lang.String appId, java.lang.String appSecret)](
http://repo.polyv.net/android/live/sdk/2.7.1/api/com/easefun/polyvsdk/live/PolyvLiveSDKClient.html#initSetting-android.content.Context-java.lang.String-java.lang.String-)方法必须设置才能正常使用SDK。
* [2.5.5](https://github.com/easefun/polyv-android-live-sdk-2.0-demo/releases/tag/v2.5.5)版本播放器的渲染控件由SurfaceView更改为TextureView，由于渲染控件间的层级问题，如果是使用demo中的弹幕功能，那么弹幕的view需要更改为DanmakuView才能正常使用。如果是点播SDK和直播SDK同时集成，那么点播sdk的弹幕渲染控件也需要改为DanmakuView。

### 更新依赖
直播SDK中依赖了[点播SDK v2.8.2](https://github.com/easefun/polyv-android-sdk-2.0-demo/releases/tag/v2.8.2)，如果项目中同时集成了点播SDK，点播SDK必须要升级到[v2.8.2](https://github.com/easefun/polyv-android-sdk-2.0-demo/releases/tag/v2.8.2)或以上版本。
```Groovy
//compile 'com.easefun.polyv:polyvLivePlayer:2.7.0'//SDK核心包
compile 'com.easefun.polyv:polyvLivePlayer:2.7.1'//SDK核心包
```

__jar和so都由maven仓库统一管理，通过依赖自动引入。__<br/>

API文档请看[v2.7.1 API](http://repo.polyv.net/android/live/sdk/2.7.1/api/index.html)

### 2020-02-19 polyv-android-live-sdk-2.0-demo v2.7.0
### 设置学员唯一标识
__请调用[PolyvLiveSDKClient.setViewerInfo(PolyvLiveViewerInfo viewerInfo)](http://repo.polyv.net/android/live/sdk/2.7.0/api/com/easefun/polyvsdk/live/PolyvLiveSDKClient.html#setViewerInfo-com.easefun.polyvsdk.live.po.PolyvLiveViewerInfo-)方法设置学员唯一标识。可以获得Polyv更好的技术支持服务，设置学员唯一标识的[意义点这里](https://github.com/easefun/polyv-android-live-sdk-2.0-demo/wiki/7.设置学员唯一标识的意义)__。

### 功能完善&bug修复
* 优化聊天室重连逻辑
* 支持聊天室域名切换

### 必要修改
* [PolyvLiveSDKClient.initSetting(android.content.Context context, java.lang.String appId, java.lang.String appSecret)](
http://repo.polyv.net/android/live/sdk/2.7.0/api/com/easefun/polyvsdk/live/PolyvLiveSDKClient.html#initSetting-android.content.Context-java.lang.String-java.lang.String-)方法必须设置才能正常使用SDK。
* [2.5.5](https://github.com/easefun/polyv-android-live-sdk-2.0-demo/releases/tag/v2.5.5)版本播放器的渲染控件由SurfaceView更改为TextureView，由于渲染控件间的层级问题，如果是使用demo中的弹幕功能，那么弹幕的view需要更改为DanmakuView才能正常使用。如果是点播SDK和直播SDK同时集成，那么点播sdk的弹幕渲染控件也需要改为DanmakuView。

### 更新依赖
直播SDK中依赖了[点播SDK v2.8.2](https://github.com/easefun/polyv-android-sdk-2.0-demo/releases/tag/v2.8.2)，如果项目中同时集成了点播SDK，点播SDK必须要升级到[v2.8.2](https://github.com/easefun/polyv-android-sdk-2.0-demo/releases/tag/v2.8.2)或以上版本。
```Groovy
//compile 'com.easefun.polyv:polyvLivePlayer:2.6.0'//SDK核心包
compile 'com.easefun.polyv:polyvLivePlayer:2.7.0'//SDK核心包
```

__jar和so都由maven仓库统一管理，通过依赖自动引入。__<br/>

API文档请看[v2.7.0 API](http://repo.polyv.net/android/live/sdk/2.7.0/api/index.html)

### 2019-06-10 polyv-android-live-sdk-2.0-demo v2.6.0
### 设置学员唯一标识
__请调用[PolyvLiveSDKClient.setViewerInfo(PolyvLiveViewerInfo viewerInfo)](http://repo.polyv.net/android/live/sdk/2.6.0/api/com/easefun/polyvsdk/live/PolyvLiveSDKClient.html#setViewerInfo-com.easefun.polyvsdk.live.po.PolyvLiveViewerInfo-)方法设置学员唯一标识。可以获得Polyv更好的技术支持服务，设置学员唯一标识的[意义点这里](https://github.com/easefun/polyv-android-live-sdk-2.0-demo/wiki/7.设置学员唯一标识的意义)__。

### 新增接口
* 新增初始化接口。[PolyvLiveSDKClient.initSetting(android.content.Context context, java.lang.String appId, java.lang.String appSecret)](
http://repo.polyv.net/android/live/sdk/2.6.0/api/com/easefun/polyvsdk/live/PolyvLiveSDKClient.html#initSetting-android.content.Context-java.lang.String-java.lang.String-)方法。
* 新增设置学员唯一标识接口。[PolyvLiveSDKClient.setViewerInfo(PolyvLiveViewerInfo viewerInfo)](http://repo.polyv.net/android/live/sdk/2.6.0/api/com/easefun/polyvsdk/live/PolyvLiveSDKClient.html#setViewerInfo-com.easefun.polyvsdk.live.po.PolyvLiveViewerInfo-)方法。
* 新增错误类型，[APP_ID_EMPTY](http://repo.polyv.net/android/live/sdk/2.6.0/api/com/easefun/polyvsdk/live/video/PolyvLivePlayErrorReason.ErrorType.html#APP_ID_EMPTY)、[APP_SECRET_EMPTY](http://repo.polyv.net/android/live/sdk/2.6.0/api/com/easefun/polyvsdk/live/video/PolyvLivePlayErrorReason.ErrorType.html#APP_SECRET_EMPTY)。见`PolyvLiveErrorMessageUtils`。

### 功能完善&bug修复
* 播放视频增加HTTPDNS功能。提升播放体验。
* 优化日志上报机制。提升SDK排查错误能力。
* 优化了视频播放失败的错误交互逻辑。为了提升用户体验，见`PolyvPlayerPlayErrorView`，demo中的观看类型是直播助手直播。

### 必要修改
* [PolyvLiveSDKClient.initSetting(android.content.Context context, java.lang.String appId, java.lang.String appSecret)](
http://repo.polyv.net/android/live/sdk/2.6.0/api/com/easefun/polyvsdk/live/PolyvLiveSDKClient.html#initSetting-android.content.Context-java.lang.String-java.lang.String-)方法必须设置才能正常使用SDK。
* [2.5.5](https://github.com/easefun/polyv-android-live-sdk-2.0-demo/releases/tag/v2.5.5)版本播放器的渲染控件由SurfaceView更改为TextureView，由于渲染控件间的层级问题，如果是使用demo中的弹幕功能，那么弹幕的view需要更改为DanmakuView才能正常使用。如果是点播SDK和直播SDK同时集成，那么点播sdk的弹幕渲染控件也需要改为DanmakuView。

### 更新依赖
直播SDK中依赖了[点播SDK v2.8.2](https://github.com/easefun/polyv-android-sdk-2.0-demo/releases/tag/v2.8.2)，如果项目中同时集成了点播SDK，点播SDK必须要升级到[v2.8.2](https://github.com/easefun/polyv-android-sdk-2.0-demo/releases/tag/v2.8.2)或以上版本。
```Groovy
//compile 'com.easefun.polyv:polyvLivePlayer:2.5.5'//SDK核心包
compile 'com.easefun.polyv:polyvLivePlayer:2.6.0'//SDK核心包
```

__jar和so都由maven仓库统一管理，通过依赖自动引入。__<br/>

API文档请看[v2.6.0 API](http://repo.polyv.net/android/live/sdk/2.6.0/api/index.html)

### 2019-05-24 polyv-android-live-sdk-2.0-demo v2.5.5
### 功能完善&bug修复
- 修复x86架构机型连麦报错的问题
- 修复回放播放类型不正确的问题
- 弹幕库版本升级

### 必要修改
该版本播放器的渲染控件由SurfaceView更改为TextureView，由于渲染控件间的层级问题，如果是使用demo中的弹幕功能，那么弹幕的view需要更改为DanmakuView才能正常使用。如果是点播sdk和直播sdk同时集成，那么点播sdk的弹幕渲染控件也需要改为DanmakuView。

### 更新依赖
```Groovy
//compile 'com.easefun.polyv:polyvLivePlayer:2.5.4'//SDK核心包
compile 'com.easefun.polyv:polyvLivePlayer:2.5.5'//SDK核心包
//compile 'com.easefun.polyv:polyvPlayerABI:1.6.1'//SDK核心包
compile 'com.easefun.polyv:polyvPlayerABI:1.8.0'//SDK核心包
//jniLibs/libagora-rtc-sdk-jni.so
jniLibs目录下的libagora-rtc-sdk-jni.so需要覆盖更新
```

API文档请看[v2.5.5 API](http://repo.polyv.net/android/live/sdk/2.5.5/api/index.html)

### 2018-12-14 polyv-android-live-sdk-2.0-demo v2.5.4

### 功能完善&bug修复

- 修复点赞动画在横屏下出现会崩溃的问题
- 优化聊天室的重连逻辑

### 更新依赖
```Groovy
//compile 'com.easefun.polyv:polyvLivePlayer:2.5.3'//SDK核心包
compile 'com.easefun.polyv:polyvLivePlayer:2.5.4'//SDK核心包
//compile 'com.easefun.polyv:polyvPlayerABI:1.6.0'//SDK核心包
compile 'com.easefun.polyv:polyvPlayerABI:1.6.1'//SDK核心包
```

API文档请看[v2.5.4 API](http://repo.polyv.net/android/live/sdk/2.5.4/api/index.html)

### 2018-10-18 polyv-android-live-sdk-2.0-demo v2.5.3

### 新增功能

- 添加设置聊天室登录用户的头衔功能`PolyvChatManager.login()`

### 功能完善&bug修复

- 修复播放器由于MediaController为null发生崩溃的问题
- 修复ppt直播的ppt画笔数据可能会显示不正确的问题

### 更新依赖

compile 'com.easefun.polyv:polyvLivePlayer:2.5.3'//SDK核心包

API文档请看[v2.5.3 API](http://repo.polyv.net/android/live/sdk/2.5.3/api/index.html)

### 2018-10-15 polyv-android-live-sdk-2.0-demo v2.5.2

### 新增功能

- 添加显示聊天室用户的头衔功能

### 更新依赖

compile 'com.easefun.polyv:polyvLivePlayer:2.5.2'//SDK核心包

API文档请看[v2.5.2 API](http://repo.polyv.net/android/live/sdk/2.5.2/api/index.html)

### 2018-09-25 polyv-android-live-sdk-2.0-demo v2.5.1

### 新增功能&bug修复

- 添加获取聊天室在线人数接口`PolyvChatManager.getOnlineCount()`
- 添加聊天室用户被踢会退出当前频道的观看页
- 添加聊天室的点赞功能
- 添加区分聊天室公告与管理员的最后一次发言
- 修复连麦成功没有收到回调的问题

### 功能完善
- 连接聊天室的地址更新，提高稳定性

### 更新依赖

compile 'com.easefun.polyv:polyvLivePlayer:2.5.1'//SDK核心包

API文档请看[v2.5.1 API](http://repo.polyv.net/android/live/sdk/2.5.1/api/index.html)

### 2018-09-05 polyv-android-live-sdk-2.0-demo v2.5.0

### 新增功能

- SDK增加自定义TAB功能 
- 观看直播后，后台日志记录终端为unknown 
- 增加多码率功能 

### 更新依赖

compile 'com.easefun.polyv:polyvLivePlayer:2.5.0'//SDK核心包

compile 'com.easefun.polyv:polyvPlayerABI:1.6.0'//SDK核心包

API文档请看[v2.5.0 API](http://repo.polyv.net/android/live/sdk/2.5.0/api/index.html)



### 2018-06-12 polyv-android-live-sdk-2.0-demo v2.3.1
### 新增功能
* 聊天室添加接收自定义信息

### 更新依赖
compile 'com.easefun.polyv:polyvLivePlayer:2.3.1'//SDK核心包

API文档请看[v2.3.1 API](http://repo.polyv.net/android/live/sdk/2.3.1/api/index.html)

### 2018-03-21 polyv-android-live-sdk-2.0-demo v2.3.0
### 新增功能
* 增加自定义参数传参，使用videoView.setViewLogParam方法
* 直播暂停时显示20%透明度的覆盖层

### 功能完善&bug修复
* 暂存视频播放模式更改，参考PolyvPbPlayerActivity/PolyvPPTPbPlayerActivity.addPlaybackParam方法
* 直播暂停后再次开始的黑屏效果优化，参考PolyvPlayerMediaController.playOrPause方法

### 更新依赖
compile 'com.easefun.polyv:polyvLivePlayer:2.3.0'//SDK核心包

API文档请看[v2.3.0 API](http://repo.polyv.net/android/live/sdk/2.3.0/api/index.html)

### 2017-1-16 polyv-android-live-sdk-2.0-demo v2.2.1
### 新增功能
* SDK包上传到JCenter。

### 功能完善&bug修复
* 修复demo中拒绝连麦所申请的权限时，提示不正确的问题。参考`PolyvOnlineListFragment`的`PermissionManager`的`setPermissionsListener`方法。
* 修复解析聊天表情信息失败时会崩溃的问题。参考`PolyvTextImageLoader`的`displayTextImage`方法。

### 新增仓库
```Groovy
allprojects {
    repositories {
        jcenter()
        maven {url 'http://maven.aliyun.com/nexus/content/repositories/releases/'}
        maven {url 'https://dl.bintray.com/polyv/android'}
    }
}
```

### 新增依赖
```Groovy
compile 'com.easefun.polyv:polyvLivePlayer:2.2.1'//SDK核心包
compile 'com.easefun.polyv:polyvPlayerABI:1.3.0'//SDK核心包
compile 'com.nostra13.universalimageloader:universal-image-loader:1.9.5'//demo中图片使用
compile 'com.easefun.polyv:polyvGif:2.2.1'//demo中课程讨论区显示的内容里用到的包。
```

### 移除jar包
* agora-rtc-sdk.jar
* alicloud-android-sdk-httpdns-1.1.0.jar
* alicloud-android-utils-1.0.2.jar
* bugly_crash_release.jar
* polyvLivePlayer2.x.x.jar
* polyvPlayer2.x.x.jar
* polyvWidget1.x.x.jar
* relinker-1.2.2.jar
* universal-image-loader-1.9.3-SNAPSHOT.jar
* utdid4all-1.1.5.3_proguard.jar

### 移除so库
* libijkffmpeg.so
* libijkplayer.so
* libijksdl.so
* libpolyvModule.so

### 升级源码包
* polyvLivePlayerSources2.0.8.jar -> polyvLivePlayerSources2.2.1.jar

__SDK中主要jar和so都由JCenter统一管理，通过依赖自动引入。__
API文档请看[v2.2.1 API](http://repo.polyv.net/android/live/sdk/2.2.1/api/index.html)

### 2017-12-11 polyv-android-live-sdk-2.0-demo v2.0.8
### 新增功能
* 播放暖场视频/图片
* 播放回放视频(使用点播sdk的播放器)
* 跑马灯
* 连麦
* 聊天室提问
* 聊天室历史信息
* 聊天室严禁词

### 新增接口
* 添加发送原始字符的聊天信息方法，PolyvChatManager.sendChatMessage。
* 添加获取直播状态及类型的接口
* 添加获取提问功能开关的接口
* 添加获取回放列表接口
* 添加获取播放限制接口
* 添加获取聊天室严禁词接口
* 添加获取聊天室历史信息接口
* 添加获取聊天室在线列表接口

### 功能完善&bug修复
* 完善聊天室接收的事件类型
* 竖屏下的播放器比例更改为16:9
* 设置系统亮度改为设置当前窗口的亮度
* 完善部分接口的文档注释

### 添加&升级jar包
* agora-rtc-sdk.jar(连麦)
* alicloud-android-sdk-httpdns-1.1.0.jar(回放)
* alicloud-android-utils-1.0.2.jar(回放)
* polyvPlayer2.1.0.jar(回放,必须加入)
* relinker-1.2.2.jar(回放)
* utdid4all-1.1.5.3_proguard.jar(回放)
* polyvLivePlayer2.0.7.jar->polyvLivePlayer2.0.8.jar
* polyvWidget0.5.1.6.jar->polyvWidget1.0.2.jar

### 添加&升级so库
* libagora-rtc-sdk-jni.so(连麦)
* libagora-crypto.so(连麦)
* libijkffmpeg.so
* libijkplayer.so
* libijksdl.so
* libpolyvLiveModule.so->libpolyvModule.so

### 添加&升级源码包
* polyvPlayerSources2.1.0.jar
* polyvLivePlayerSources2.0.7.jar -> polyvLivePlayerSources2.0.8.jar

### 新增配置
* 新增MultiDex配置
* proguard-rules.pro中添加了混淆所需的配置
* PolyvApplication.java中添加了回放、连麦的配置
* AndroidManifest.xml中添加了回放、连麦所需的权限配置

API文档请看[v2.0.8 API](http://repo.polyv.net/android/live/sdk/2.0.8/api/index.html)

### 2017-10-13 polyv-android-live-sdk-2.0-demo v2.0.7
### 功能完善&bug修复
* 修复获取网络数据为空的问题。
* 修复播放视频或广告release并发引起的崩溃问题。
* 修复第二次播放广告时画面不动的问题。
* 修复播放器Activity初始横屏时，控制栏的切换横竖屏按钮不正确的问题。
* 添加控制栏显示时每隔一秒根据当前的播放状态去更新开始/暂停按钮。

### 升级jar包
* polyvLivePlayer2.0.6.jar -> polyvLivePlayer2.0.7.jar
* polyvWidget0.5.1.4.jar -> polyvWidget0.5.1.6.jar
* compile 'tv.danmaku.ijk.media:ijkplayer-java:0.7.7.1' -> tv.danmaku.ijk.media:ijkplayer-java:0.8.0
* compile 'tv.danmaku.ijk.media:ijkplayer-exo:0.7.7.1' -> tv.danmaku.ijk.media:ijkplayer-exo:0.8.0

### 升级so库
* libijkffmpeg.so
* libijkplayer.so
* libijksdl.so

### 升级源码包
* polyvLivePlayerSources2.0.6.jar -> polyvLivePlayerSources2.0.7.jar

API文档请看[v2.0.7 API](http://repo.polyv.net/android/live/sdk/2.0.7/api/index.html)

### 2017-5-27 polyv-android-live-sdk-2.0-demo v2.0.6
### 功能完善&bug修复
* 修复ppt直播使用预加载功能，ppt和播放器不会在开始播放时交换的问题。
* 添加播放片头广告时，隐藏ppt和摄像头窗口。
* 修复Android 4.2版本双击任务栏切换键回来，弹幕层级被覆盖的问题。
* 修复重连聊天室成功/开始下一次直播，ppt可能无法绘制的问题。
* 修复手势图标在显示状态，锁屏再回来，手势图标不会隐藏的问题。
* 修复聊天室中一个可能引发空指针异常的问题。
* 修复在播放失败重试过程中loading图标没有显示的问题。

### 更新接口
* `IPolyvLivePPTView`的`void setFirstLive(@NonNull PolyvChatManager chatManager, @NonNull PolyvLiveVideoView videoView)`过时，由`void initParams(@NonNull PolyvChatManager chatManager, @NonNull PolyvLiveVideoView videoView)`和`void setFirstLive()`代替

### 新增接口
* `IPolyvLivePPTView`添加`void hideView(@VisibilityViewType int visibilityViewType)`和`void showView(@VisibilityViewType int visibilityViewType)`接口

### 升级jar包
* polyvLivePlayer2.0.5.jar -> polyvLivePlayer2.0.6.jar
* polyvWidget0.5.1.3.jar -> polyvWidget0.5.1.4.jar

### 升级源码包
* polyvLivePlayerSources2.0.5.jar -> polyvLivePlayerSources2.0.6.jar

API文档请看[v2.0.6 API](http://repo.polyv.net/android/live/sdk/2.0.6/api/index.html)

### 2017-5-15 polyv-android-live-sdk-2.0-demo v2.0.5
### 新增功能
* PPT直播功能

### 升级jar包
* polyvLivePlayer2.0.4.jar -> polyvLivePlayer2.0.5.jar
* polyvWidget0.5.1.2.jar -> polyvWidget0.5.1.3.jar

### 升级源码包
* polyvLivePlayerSources2.0.4.jar -> polyvLivePlayerSources2.0.5.jar

API文档请看[v2.0.5 API](http://repo.polyv.net/android/live/sdk/2.0.5/api/index.html)

### 2017-4-14 polyv-android-live-sdk-2.0-demo v2.0.4
### 功能完善&bug修复
* 升级防盗链功能。
* 直播增加限制观看的逻辑，并增加两个错误类型。可在PolyvPlayerActivity类中查看。
* 修复聊天室表情图片出现的黑/白/灰色背景问题。
* 聊天室添加验证userid，channelid，nickname，imageurl，如果为空/imageurl不合法则登录失败并返回失败的信息。
* 修复弱网环境下聊天室可能会卡住的问题。PolyvChatManager.getInstance() 改为使用new PolyvChatManager()获取实例。
* 优化PolyvPlayerActivity类中错误提示的内容。

### 升级jar包
* polyvLivePlayer2.0.3.jar -> polyvLivePlayer2.0.4.jar

### 新增so包
* libpolyvLiveModule.so

### 升级源码包
* polyvLivePlayerSources2.0.3.jar -> polyvLivePlayerSources2.0.4.jar

API文档请看[v2.0.4 API](http://repo.polyv.net/android/live/sdk/2.0.4/api/index.html)

### 2017-3-13 polyv-android-live-sdk-2.0-demo v2.0.3
### 功能完善&bug修复
* 增加新防盗链的支持。
* 聊天室现在需要appId和appSecret才能登陆（在`PolyvApplication`里配置）
* 添加返回登录失败时的信息（参考`PolyvChatFragment`）

### 升级jar包
* polyvLivePlayer2.0.2.jar -> polyvLivePlayer2.0.3.jar	
* polyvWidget0.5.1.1.jar -> polyvWidget0.5.1.2.jar

### 升级源码包
* polyvLivePlayerSources2.0.2.jar -> polyvLivePlayerSources2.0.3.jar

API文档请看[v2.0.3 API](http://repo.polyv.net/android/live/sdk/2.0.3/api/index.html)

### 2017-2-28 polyv-android-live-sdk-2.0-demo v2.0.2
### 新增接口
* `PolyvChatManager` 增加 `login(String userId, String roomId, String nickName, String imageUrl)`多态接口，设置用户的头像地址。

### 功能完善&bug修复
* 更新UI资源。
* 添加竖屏且表情布局可见时，按返回键会先隐藏表情布局。
* 登录聊天室添加可以自定义用户的头像地址功能。
* 添加可以接收到连接聊天室失败，用户被踢，用户被禁言，聊天室开启或关闭，系统公告等信息，`PolyvDanmuFragment`中有示例。

### 更新依赖配置
* `compile 'tv.danmaku.ijk.media:ijkplayer-java:0.5.1'` -> `compile 'tv.danmaku.ijk.media:ijkplayer-java:0.7.7.1'`
* `compile 'tv.danmaku.ijk.media:ijkplayer-exo:0.5.1'` -> `compile 'tv.danmaku.ijk.media:ijkplayer-exo:0.7.7.1'`

### 增加依赖配置
* `compile 'com.github.ctiao:DanmakuFlameMaster:0.6.2'`

### 升级jar包
* polyvLivePlayer2.0.1.jar -> polyvLivePlayer2.0.2.jar

### 删除jar包
* master-flame-danmaku0.6.2.jar

### 升级so库
* libijkffmpeg.so
* libijkplayer.so
* libijksdl.so

### 升级源码包
* polyvLivePlayerSources2.0.1.jar -> polyvLivePlayerSources2.0.2.jar

API文档请看[v2.0.2 API](http://repo.polyv.net/android/live/sdk/2.0.2/api/index.html)


欢迎
===
##### 欢迎来到Polyv-android-live-sdk-2.0-demo的Wiki。
##### 文档内容中的代码都可以从项目中找到。
##### 如果本内容与代码不符，以代码为准。
##### 如果发现内容不符，请好心的提醒我们，我们将马上修改，thanks。