### 开发工具
- **IDEA**
- **AndroidStudio**

### 使用插件
- **FlutterJsonBeanFactory**
    - JSON解析插件，自动生成代码，与网络库搭配使用 
    - 注意：开发工具升级最新版本。
    - [英文教程](https://plugins.jetbrains.com/plugin/11415-flutterjsonbeanfactory/versions)
    - [中文教程](https://www.jianshu.com/p/14cbcbaa74b7?tdsourcetag=s_pcqq_aiomsg)

### 三方库
- **flutter_swiper: ^1.1.6（轮播库）**
    - https://pub.flutter-io.cn/packages/flutter_swiper
- **provide: ^1.0.2（状态管理**）
    - https://pub.flutter-io.cn/packages/provide
- **common_utils: ^1.1.3（工具类）**
    - https://github.com/Sky24n/common_utils
- **dio: ^2.1.16（网络请求库）**
    - https://github.com/flutterchina/dio
- **oktoast: ^2.3.1（Toast库）**
    - https://github.com/OpenFlutter/flutter_oktoast
- **flutter_easyrefresh: ^2.0.0（下拉刷新库）**
    - https://github.com/xuelongqy/flutter_easyrefresh
- **extended_text_field: ^0.5.0（支持表情输入框）**
    - https://pub.dev/packages/extended_text_field
- **sliding_up_panel: ^1.0.0（底部抽屉库）**
    - https://pub.flutter-io.cn/packages/sliding_up_panel
- **cached_network_image: ^2.0.0（网络图片缓存库）**
    - https://pub.flutter-io.cn/packages/cached_network_image
- **crypto: ^2.1.3（签名算法库）**
    - https://pub.flutter-io.cn/packages/crypto#-installing-tab-
### 待加入的三方库

- 路由组件
- 本地存储组件
- 数据上报组件
- 异常上报组件
- Webview

  
### 分包结构
![](images/01.png)

### 网络框架
网络框架的封装使用，如图：

![](images/02.png)

正常开发只需要在api里面写请求即可，如图：

![](images/03.png)

调用方式，如图：

![](images/04.png)
