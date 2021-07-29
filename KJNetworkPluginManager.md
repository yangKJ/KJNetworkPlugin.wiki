# KJNetworkPluginManager

- 熟悉swift的朋友应该都知道一款优秀的三方库[Moya](https://github.com/Moya/Moya)，插件版网络请求是真香，于是乎借鉴思路制作一款纯oc版本的插件网络请求库
- 熟悉oc的朋友又应该都知道一款优秀的三方库[YTKNetwork](https://github.com/yuantiku/YTKNetwork)，基于对象的协议版网络请求，然后他的批量网络请求和链式网络请求也超级香
- 结合一下两者优点，制作一款`批量`和`链式`插件版网络请求库

### 功能清单
插件版网络请求可以更方便快捷的定制专属网络请求，并且支持批量操作，链式操作

**主要功能清单如下：**

- 支持基本的网络请求，下载上传文件
- 支持配置通用请求跟路径，通用参数等
- 支持设置加载和提示框插件
- 支持解析结果插件
- 支持网络缓存插件
- 支持配置自建证书插件
- 支持修改请求体和获取响应结果插件
- 支持批量操作
- 支持链式网络请求

### 模块组成
**KJNetworkPlugin**是一款基于面向协议的网络抽象层的插件版网络请求库，基于[AFNetworking](https://github.com/AFNetworking/AFNetworking)的基础上再次封装使用。简单讲应该分为这么几大板块：

- **Chain**：链式插件版网络请求
- **Batch**：批量插件版网络请求
- **Network**：插件管理器和网络请求基类
- **Plugins**：插件集合，目前已有5款插件供使用
  - Loading：加载错误提示插件
  - Anslysis：数据解析插件
  - Cache：缓存插件
  - Certificate：自建证书插件
  - Thief：修改器插件

### Network版块
- **KJBaseNetworking**：网络请求基类，基于 AFNetworking 封装使用

这里也提供两个入口，设置通用的根路径和通用参数，类似：userID，token等

```
/// 根路径地址
@property (nonatomic, strong, class) NSString *baseURL;
/// 基本参数，类似：userID，token等
@property (nonatomic, strong, class) NSDictionary *baseParameters;

```

封装的有基本的网络请求，上传下载文件等方法

- **KJNetworkingRequest**：请求体，设置网络请求相关参数，其中包含参数，请求方式，插件等等

- **KJNetworkingResponse**：响应请求结果，获取插件之间产生的数据等等

- **KJNetworkingType**：汇总所有枚举和回调声明

- **KJNetworkingDelegate**：插件协议，目前抽离出以下5条协议方法，其中大致分为开始时刻、网络请求时刻、网络成功、网络失败、最终返回

```
/// 开始准备网络请求
/// @param request 请求相关数据
/// @param endRequest 是否结束下面的网络请求
/// @return 返回准备插件处理后的数据
- (KJNetworkingResponse *)prepareWithRequest:(KJNetworkingRequest *)request endRequest:(BOOL *)endRequest;

/// 网络请求开始时刻请求
/// @param request 请求相关数据
/// @param stopRequest 是否停止网络请求
/// @return 返回网络请求开始时刻插件处理后的数据
- (KJNetworkingResponse *)willSendWithRequest:(KJNetworkingRequest *)request stopRequest:(BOOL *)stopRequest;

/// 成功接收数据
/// @param request  接收成功数据
/// @param againRequest 是否需要再次请求该网络
/// @return 返回成功插件处理后的数据
- (KJNetworkingResponse *)succeedWithRequest:(KJNetworkingRequest *)request againRequest:(BOOL *)againRequest;

/// 失败处理
/// @param request  失败的网络活动
/// @param againRequest 是否需要再次请求该网络
/// @return 返回失败插件处理后的数据
- (KJNetworkingResponse *)failureWithRequest:(KJNetworkingRequest *)request againRequest:(BOOL *)againRequest;

/// 准备返回给业务逻辑时刻调用
/// @param request 请求相关数据
/// @param error 错误信息
/// @return 返回最终加工之后的数据
- (KJNetworkingResponse *)processSuccessResponseWithRequest:(KJNetworkingRequest *)request error:(NSError **)error;

```

- **KJNetworkBasePlugin**：插件基类，插件父类

- **KJNetworkPluginManager**：插件管理器，中枢神经

```
/// 插件版网络请求
/// @param request 请求体
/// @param success 成功回调
/// @param failure 失败回调
+ (void)HTTPPluginRequest:(KJNetworkingRequest *)request success:(KJNetworkPluginSuccess)success failure:(KJNetworkPluginFailure)failure;
```

### Plugins插件集合

目前已有5款插件供使用：

- **KJNetworkLoadingPlugin**：基于MBProgressHUD封装的加载框和错误提示框插件

- **KJNetworkAnslysisPlugin**：基于MJExtension封装的解析数据插件

- **KJNetworkCachePlugin**：基于YYCache封装的网络缓存插件

- **KJNetworkCertificatePlugin**：配置自建证书插件

- **KJNetworkThiefPlugin**：修改`KJNetworkingRequest`和获取 `KJNetworkingResponse`插件

### Chain链式插件网络
链式网络请求，关于如何使用后面再写文章，期待您的持续关注

这边目前封装两套使用链式插件方案，

- 方案1：采用自定义参数方式处理

```
/// 链式网络请求
/// @param request 请求体系
/// @param success 全部成功回调，存放请求所有结果数据
/// @param failure 失败回调，只要一个失败就会响应
/// @param chain 链式回调，返回下个网络请求体，为空时即可结束后续请求，responseObject上个网络请求响应数据
+ (void)HTTPChainRequest:(__kindof KJNetworkingRequest *)request
                 success:(KJNetworkChainSuccess)success
                 failure:(KJNetworkChainFailure)failure
                   chain:(KJNetworkNextChainRequest)chain,...;
```

- 方案2：采用链式闭包方式处理

```
/// 链式网络请求，需 `chain` 和 `lastchain` 配合使用
/// @param request 请求体系
/// @param failure 失败回调，只要一个失败就会响应
/// @return 返回自身对象
+ (instancetype)HTTPChainRequest:(__kindof KJNetworkingRequest *)request failure:(KJNetworkChainFailure)failure;
/// 请求体传递载体，回调返回上一个网络请求结果
@property (nonatomic, copy, readonly) KJNetworkChainManager * (^chain)(KJNetworkNextChainRequest);
/// 最后链数据回调，回调最后一个网络请求结果
@property (nonatomic, copy, readonly) void(^lastChain)(void(^)(id responseObject));
```

- **Pod安装使用：**`pod 'KJNetworkPlugin/Chain'`

### Batch批量插件网络
批量插件网络请求，这里提供设置最大并发数量，失败调用次数，错误重连时机等配置信息

```
/// 批量网络请求
/// @param configuration 批量请求配置信息
/// @param reconnect 网络请求失败时候回调，返回YES再次继续批量处理
/// @param complete 最终结果回调，返回成功和失败数据数组
+ (void)HTTPBatchRequestConfiguration:(KJBatchConfiguration *)configuration
                            reconnect:(KJNetworkBatchReconnect)reconnect
                             complete:(KJNetworkBatchComplete)complete;
```

- **Pod安装使用：**`pod 'KJNetworkPlugin/Batch'`

### Pod安装使用

你可以在 Podfile 中加入下面一行代码来使用 KJNetworkPlugin

```
pod 'KJNetworkPlugin'
pod 'KJNetworkPlugin/Thief'
pod 'KJNetworkPlugin/Loading' # 加载插件
pod 'KJNetworkPlugin/Anslysis' # 解析插件
pod 'KJNetworkPlugin/Cache' # 缓存插件
pod 'KJNetworkPlugin/Certificate' # 自建证书插件
pod 'KJNetworkPlugin/Batch' # 批量插件版网络请求
pod 'KJNetworkPlugin/Chain' # 链式插件版网络请求
```

### 相关插件使用教程
- **[KJNetworkThiefPlugin插件使用技巧](https://github.com/yangKJ/KJNetworkPlugin/wiki/KJNetworkThiefPlugin)**

-----
