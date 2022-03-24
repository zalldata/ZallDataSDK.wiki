# iOS SDK

在使用前，请先阅读数据模型的介绍。更多参数接口信息介绍可前往 [iOS SDK 使用说明](#ios_sdk)。

## 事件设计表



事件设计表一般是你们对接的同事，针对具体业务需求一起梳理的需要做埋点的 Excel 表。 数据分析工作台分析系统宏观上有两张表，事件表（events）用于记录用户的行为事件，比如 App 启动，App 浏览页面；用户表（users）用于保存用户相关的一些信息，比如个人资料。

| 事件和用户属性设计(示例)                      |                        |             |
| ---------------------------------- | ---------------------- | ----------- |
| 事件表（events）                        | 用户表（users）             |             |
| 事件名（带 $ 符号的为数据分析工作台预置事件，开启全埋点自动采集） | 事件属性                   | 用户属性        |
| App 启动事件( $AppStart )              | 预置事件属性                 | 邮箱( email ) |
| App 退出事件( $AppEnd )                | 预置事件属性                 |             |
| App 浏览页面事件( $AppViewScreen )       | 预置事件属性                 |             |
| App 元素点击事件( $AppClick )            | 预置事件属性                 |             |
| 搜索事件( search )                     | 搜索关键词( searchKeyWord ) |             |

## 集成 SDK

数据分析工作台 SDK 提供了**全埋点**的功能，可以帮您采集四类事件：

| 事件显示名      | 事件名            | 事件描述                          |
| ---------- | -------------- | ----------------------------- |
| App 启动事件   | $AppStart      | App 启动时触发                     |
| App 退出事件   | $AppEnd        | App 退到后台时触发                   |
| App 浏览页面事件 | $AppViewScreen | Controller viewViewAppear 时触发 |
| App 元素点击事件 | $AppClick      | 控件被点击时触发                      |

### 配置工程
1. 要使用[CocoaPods](https://guides.cocoapods.org/using/pod-install-vs-update.html)将ZallDataSDK集成到你的Xcode项目中，请在`Podfile`中指定它:
```ruby
pod 'ZallDataSDK' #默认基础支持
# or
pod 'ZallDataSDK/All' #加载所有模块
```
2. [Carthage](https://github.com/Carthage/Carthage)是一个分散的依赖管理器，它构建你的依赖，并为你提供二进制框架。要集成ZallDataSDK，请将以下内容添加到您的`Cartfile`中。但是`Carthage`并不支持模块化。
```ogdl 
github "zalldata/ZallDataSDK"
```

3. 手动配置工程
    1. 下载[github](https://github.com/zalldata/ZallDataSDK)对应`release` 版本的 `ZallDataSDK.framework` 拖拽到 Xcode 工程内Tarets->General->Frameworks... 中即可
    2. 下载[github](https://github.com/zalldata/ZallDataSDK)对应`release` 版本的源代码自己编译

<a id=ios_sdk></a>
## SDK 基本配置
在程序的入口 AppDelegate.m 中引入 `<ZallDataSDK/ZallDataSDK.h>`，并在 `- application:didFinishLaunchingWithOptions:launchOptions` 中调用 `startWithConfigOptions:` 在主线程中初始化 SDK。

```Objective-C
#import <ZallDataSDK/ZallDataSDK.h>
 ​
#ifdef DEBUG
#define Za_Default_ServerURL @"<#【测试项目】数据接收地址#>"
#else
#define Za_Default_ServerURL @"<#【正式项目】数据接收地址#>"
#endif
 ​
 - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
 ​
    [self initZallDataWithLaunchOptions:launchOptions];
    return YES;
 }
 ​
 - (void)initZallDataWithLaunchOptions:(NSDictionary *)launchOptions {
     // 初始化 SDK，并指定追踪哪些 AutoTrack 事件
    ZAConfigOptions *options = [ZAConfigOptions configWithServerURL:Za_Default_ServerURL launchOptions:launchOptions];

    // 全埋点策略
    options.autoTrackEventType = ZAAutoTrackEventTypeALL;
    
    // 网络策略
    options.sendNetworkPolicy = ZANetworkTypeALL;
    
    // 开启H5交互
    options.enableJavaScriptBridge = YES;
    
    // 开启log
    options.enableLog = YES;
    
    // 设置触发间隔，默认 15 * 1000 毫秒
    options.sendInterval = 10 * 1000;
    
    // 设置触发条数，默认 100 条
    options.sendMaxSize = 50;
    
    // 开启Crash 信息采集
    options.enableTrackAppCrash = YES;
    
    // 设置最大缓存量，默认 10000 条
    options.cacheMaxSize = 20000;
    
    // 开启页面浏览时长事件采集
    options.enableTrackPageLeave = YES;
    
    // 自定义埋点事件中自动添加渠道匹配信息
    options.enableAutoAddChannelCallbackEvent = YES;

    // 添加配置
    [ZallDataSDK completeConfigOption:options];
    
    // 用于在 App 首次启动时追踪渠道来源
    [ZallDataSharedSDK() trackInstallation:@"AppInstall"];

    // 设置每个事件都带有的一些公共属性
    [ZallDataSharedSDK() registerSuperProperties:@{@"AAA":UIDevice.currentDevice.identifierForVendor.UUIDString}];
    
    // 设置事件的动态公共属性
    [ZallDataSharedSDK() registerDynamicSuperProperties:^NSDictionary * _Nonnull{
        __block UIApplicationState appState;
        if (NSThread.isMainThread) {
            appState = UIApplication.sharedApplication.applicationState;
        }else {
            dispatch_sync(dispatch_get_main_queue(), ^{
                appState = UIApplication.sharedApplication.applicationState;
            });
        }
        return @{@"__APPState__":@(appState)};
    }];
  
 }
```


## 埋点示例

### 追踪事件

初始化 SDK 之后，可以在相应业务逻辑处通过 track: 方法追踪用户行为事件，并为事件添加自定义属性（触发的事件会存储到数据分析工作台分析系统的 events 表中）。

```Objective-C
// 记录搜索（search ）事件
[ZallDataSharedSDK() track:@"ViewProduct"
                                  withProperties:@{@"searchKeyWord" : @"数据分析工作台"}];

```

### 设置用户属性

为了更准确地提供针对人群的分析服务，可以使用数据分析工作台分析 SDK 的 `set:` `setOnce:` `increment:` `append:` `unset:`等方法设置用户属性，如年龄、性别等。用户可以在留存分析、分布分析等功能中，使用用户属性作为过滤条件，精确分析特定人群的指标。 （设置的用户属性会存储到数据分析工作台分析系统的 users 表中）

```Objective-C
// 设置用户的 email
[ZallDataSharedSDK() set:@{@"email": @"xxx@xxx.xx"}];
 
// 设定用户 AdSource 渠道为为 "App Store"
[ZallDataSharedSDK() setOnce:@"AdSource" to:@"App Store"];

// 再次设定用户 AdSource 渠道，设定无效，AdSource 属性值仍然是 "App Store"
[ZallDataSharedSDK() setOnce:@"AdSource" to:@"Email"];

// 将用户游戏次数属性增加一次
// increment:by: 对一个属性进行累加
[ZallDataSharedSDK() increment:@"GamePlayed" by:[NSNumber numberWithInt:1]];

// 增加用户付费次数和积分
// increment: 对一个或多个属性进行累加
[ZallDataSharedSDK() increment:@{@"UserPaid" : [NSNumber numberWithInt:1],
												  @"PointEarned" : [NSNumber numberWithFloat:12.5]}];
												  
												  
// 设定用户观影列表属性，设定后属性 "Movies" 为: [@"Sicario", @"Love Letter"]
[ZallDataSharedSDK() append:@"Movies" by:[NSSet setWithArray:@[@"Sicario", @"Love Letter"]]];


// 取消设置 gender 属性
[ZallDataSharedSDK() unset:@"Gender"];

```

### 匿名 ID 和登录 ID 关联

#### **如何准确的标识用户**

成功关联设备 ID 和登录 ID 之后，用户在该设备 ID 上或该登录 ID 下的行为就会贯通，被认为是一个数据分析工作台 ID 发生的。在进行事件、漏斗、留存等用户相关分析时也会算作一个用户。

关联设备 ID 和登录 ID 的方法虽然实现了更准确的用户追踪，但是也会增加埋点接入的复杂度。所以一般来说，我们建议只有当同时满足以下条件时，才考虑进行 ID 关联：

1. 需要贯通一个用户在一个设备上注册前后的行为。

2. 需要贯通一个注册用户在不同设备上登录之后的行为


用户在登录前 ，SDK 会分配一个匿名 ID 来标识游客。当用户注册成功或登录成功时调用 login 方法，传入对应的登录 ID ；匿名 ID 会与对应的登录 ID 进行关联，关联成功之后视为同一个用户。 调用时机：注册成功、登录成功 、初始化 SDK（如果能获取到登录 ID）都需要调用 login 方法传入登录 ID。

* 注意：登录 ID 是指可以唯一标识一个用户的 ID，通常是业务数据库里的主键或其它唯一标识

```Objective-C 
//注册成功、登录成功、初始化SDK后 调用 login 传入登录 ID
[ZallDataSharedSDK() login:@"你们服务端分配给用户具体的登录 ID"];

```

* 注意: 如果服务端做了埋点，需在用户注册/登录的时候将匿名 ID 传给服务端做用户 ID 关联。 可以通过 `anonymousId` 方法可获取数据分析工作台分析 iOS SDK 分配的 匿名 ID

```Objective-C
//在用户注册或登录时，获取当前用户的匿名 ID 传给服务端
NSString *anonymousId = [ZallDataSharedSDK() anonymousId];
```

#### **调试查看埋点数据**

**1.3.4.1 查看本地日志**

开启调试模式后，也可以通过 Xcode 控制台查看输出的日志。过滤日志关键字为：`ZALog`，一个事件有两条日志。 日志中如果出现 `【track event】` 字段， 说明此事件已触发，如果出现 `【valid message】` 字段，说明数据已同步到服务端。

## iOS SDK AutoTrack 使用说明

01. [自定义页面信息](#ios_sdk_autoTrack1)
02. [通过代码 track 浏览页面事件](#ios_sdk_autoTrack2)
03. [通过代码 track 控件点击事件](#ios_sdk_autoTrack3)
04. [忽略某个页面或某些页面的浏览事件](#ios_sdk_autoTrack4)
05. [忽略某个类的控件点击事件](#ios_sdk_autoTrack5)
06. [忽略某个View的点击事件](#ios_sdk_autoTrack6)
07. [设置元素ID](#ios_sdk_autoTrack7)
08. [自定义元素属性](#ios_sdk_autoTrack8)
09. [部分可视化全埋点](#ios_sdk_autoTrack9)

<a id="ios_sdk_autoTrack1"></a>
### 自定义页面信息(`$AppViewScreen`)

对于 App 中的核心页面（ViewController），我们提供了一个 `Protocol`：

```Objective-C
 /** * @abstract * 自动追踪(AutoTrack)中，实现该 Protocal 的 Controller 对象可以通过接口向自动采集的事件中加入属性 * * @discussion * 属性的约束请参考 <code>track:withProperties:</code> */
 @protocol ZAAutoTrackProperties
 @required
 -(NSDictionary *)getTrackProperties;
 @end
 ​
 @protocol ZAScreenAutoTrackProperties<ZAAutoTrackProperties>
 @required
 -(NSString *) getScreenUrl;
 @end
```

当开发者的 Class 继承自 `UIViewController` 并且实现 `Protocol ` 时，SDK 会将 `getTrackProperties:`返回的属性（NSDictionary*类型）加入对应页面的`$AppViewScreen`事件的属性中，作为用户访问该页面时的事件属性。例如，用户可以在`getTrackProperties:` 中返回页面的中文名称:

```Objective-C
 // 定义 ProductDetailController 实现 Protocol <ZAScreenAutoTrackProperties>
 @interface ProductDetailController : UITableViewController<ZAScreenAutoTrackProperties>
 @end
 ​
 // 实现 ProductDetailController
 @implementation ProductDetailController
 ​
 // 在页面属性中，增加页面名称(PageName)和商品ID(ProductId)
 - (NSDictionary *)getTrackProperties {
     return @{@"PageName" : @"商品详情页", @"ProductId" : @12345};
 }
 ​
 // 返回页面 UrlSchema
 - (NSString *)getScreenUrl {
     return @"samall://page/product_detail";
 }
 ​
 @end
```

同样地，SDK 会将 `getScreenUrl:` 返回的字符串作为页面的 `Url Schema`，记录在 `$AppViewScreen` 事件的 `$url` 属性中，并且当用户切换页面时，将前一个页面中的 `Url Schema` 作为当前页面的 `$AppViewScreen` 事件的 `$referrer` 属性。如前文中样例，用户访问 `ProductDetailController` 对应页面时，事件的 `$url` 属性的值为 `@"samall://page/product_detail"`，记录页面的 Url；当用户离开 `ProductDetailController` 进入下一个页面时，会在新页面的事件属性 `$referrer` 中记录前序页面的 Url `@"samall://page/product_detail"`。
<a id="ios_sdk_autoTrack2"></a>
### 通过代码 track 浏览页面事件(`$AppViewScreen`)

开启 AutoTrack 后，SDK 默认会采集 `$AppViewScreen` 事件，如果想自己手动添加该事件，可通过忽略一个或多个默认采集的事件方式忽略该事件，然后调用 `-trackViewScreen:` 接口手动添加。例如：

```Objective-C
[ZallDataSharedSDK() trackViewScreen:self.childViewControllers[0]];
```
<a id="ios_sdk_autoTrack3"></a>
### 通过代码 track 控件点击事件(`$AppClick`)

开启 AutoTrack 后，SDK 默认会采集 `$AppClick` 事件，如果想自己手动添加该事件，可以调用 `-trackViewAppClick:` 接口手动添加。例如：

```Objective-C
- (void)buttonAction:(UIButton *)sender {
    [ZallDataSharedSDK() trackViewAppClick:sender];
}
```
<a id="ios_sdk_autoTrack4"></a>
### 忽略某个页面或某些页面的事件

如果想忽略某个或某些页面的事件（`$AppClick`、`$AppViewScreen`），可以使用如下方法：

```Objective-C
NSMutableArray *array = [[NSMutableArray alloc] init];
[array addObject:@"TestViewController"];
[ZallDataSharedSDK() ignoreAutoTrackViewControllers:array];
```
<a id="ios_sdk_autoTrack5"></a>
### 忽略某个类型控件的点击事件

如果想忽略某个控件类型及其子类控件的点击事件(`$AppClick`)，可以使用如果方法：

```Objective-C
[ZallDataSharedSDK() ignoreViewType:[UIButton class]];
```

viewType 可以是 iOS 常见的控件类型及自定义类型，如：`UISwitch`、`UISegmentedControl`、`UIButton`、`UISlider` `UITabBar` 、`UITableView` 、`UICollectionView` 等。
<a id="ios_sdk_autoTrack6"></a>
### 忽略某个View的点击事件

如果要忽略某个 view 的点击事件（`$AppClick`），可以使用如下的方法：

```Objective-C
// UIView+ZallData.h

#import <UIKit/UIKit.h>

@interface UIImage (ZallData)
@property (nonatomic, copy) NSString* za_imageName;
@end

@interface UIView (ZallData)
/// viewID
@property (nonatomic, copy) NSString* za_viewPropertyID;

/// AutoTrack 时，是否忽略该 View
@property (nonatomic, assign) BOOL za_viewPropertyIgnore;

/// AutoTrack 发生在 SendAction 之前还是之后，默认是 SendAction 之前
@property (nonatomic, assign) BOOL za_viewPropertyAutoTrackAfterSendAction;

/// AutoTrack 时，View 的扩展属性
@property (nonatomic, strong) NSDictionary* za_viewProperties;

@property (nonatomic, weak, nullable) id<ZAUIViewPropertyDelegate> za_viewPropertyDelegate;

@end

self.button1.ZallDataIgnoreView = YES;
```
<a id="ios_sdk_autoTrack7"></a>
### 设置元素ID

为了有效的区分页面元素(view)，建议使用如下方法设置元素 ID：

```Objective-C
self.button1.ZallDataViewID = @"gotoPayButton";
```
<a id="ios_sdk_autoTrack8"></a>
### 自定义元素属性

#### **基本控件添加自定义属性**

点击view时，如果在发送 `$AppClick` 事件时还需要添加其它属性，可以通过如下方法进行扩展：

```Objective-C
NSMutableDictionary* p = [[NSMutableDictionary alloc] init];
    [p setValue:@"testValue" forKey:@"testKey"];
    self.button1.ZallDataViewProperties = p;
```

当点击 view 后，发送 `$AppClick` 事件时，会把 properties 的内容带上。

#### **其他控件添加自定义属性**

对于一些特殊的控件，如 `UITableView` 、`UICollectionView` 我们提供了一个  `Protocol`：

```Objective-C
@protocol ZAUIViewPropertyDelegate <NSObject>

//UITableView
@optional
- (NSDictionary *)za_tableView:(UITableView *)tableView autoTrackPropertiesAtIndexPath:(NSIndexPath *)indexPath;

//UICollectionView
@optional
- (NSDictionary *)za_collectionView:(UICollectionView *)collectionView autoTrackPropertiesAtIndexPath:(NSIndexPath *)indexPath;
@end
```

当开发者的 Class 继承自 `UIViewController` 并且添加 `Protocol ` 后，设置控件的代理 `ZallDataDelegate`,并实现对应的代理方法。当发送`$AppClick` 事件时，会把方法中传入的自定义属性添加上。

以 `UITableView` 为例，添加自定义属性

```Objective-C
#import "DHPHomeViewController.h"


@interface DHPHomeViewController ()<ZAUIViewPropertyDelegate,UITableViewDelegate,UITableViewDataSource>
@property (nonatomic) UITableView *myTableView;
@end

@implementation DHPHomeViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.

    self.myTableView = [[UITableView alloc]initWithFrame:CGRectMake(0, 0, CGRectGetWidth(self.view.frame), CGRectGetHeight(self.view.frame)) style:UITableViewStylePlain];
    self.myTableView.dataSource = self;
    self.myTableView.delegate = self;
    self.myTableView.za_viewPropertyDelegate = self; //设置代理
    [self.view addSubview:self.myTableView];

}
//实现协议中的方法
- (NSDictionary *)za_tableView:(UITableView *)tableView autoTrackPropertiesAtIndexPath:(NSIndexPath *)indexPath{
    return @{@"customProperty":@"ceshi"};
}

 
```

为了防止内存泄漏，请在 `viewWillDisappear`方法中将 `ZallDataDelegate` 设置为 `nil`,代码示例如下：

```Objective-C
-(void)viewWillDisappear:(BOOL)animated
{
    [super viewWillDisappear:animated];
    self.myTableView.za_viewPropertyDelegate = nil;
}
```

设置成功之后，当点击 `UITableView` 中的 `cell` 时，会触发 `$AppClick` 事件，并且会将对应的自定义属性 `customProperty` 添加上。
<a id=ios_sdk_autoTrack9></a>


## API 简介
### 屏幕方向
事件记录在$screen_orientation
```Objective-C
[ZallDataSharedSDK() enableTrackScreenOrientation:YES]; 
```

### 位置采集
事件记录在 $longitude、$latitude
配置对应的info.plist `NSLocationWhenInUseUsageDescription` 
```Objective-C
// CoreLocation 采集 GPS 信息
[ZallDataSharedSDK() enableTrackGPSLocation:YES];
```

### 统计时长事件
记录在event_duration
```Objective-C
// 开始播放视频时
[ZallDataSharedSDK() trackTimerStart:@"WatchVideo"];

// 暂停播放时
[ZallDataSharedSDK() trackTimerPause:@"WatchVideo"];

// 恢复播放时
[ZallDataSharedSDK() trackTimerResume:@"WatchVideo"];

// 停止或者结束播放时
[ZallDataSharedSDK() trackTimerEnd:@"WatchVideo" withProperties:@{@"VideoType": @"film"}];

```

### 自定义匿名ID
```Objective-C
[ZallDataSharedSDK() identify:<#自定义匿名 ID#>];
```

### 存储前调用
```Objective-C
[ZallDataSharedSDK() trackEventCallback:^BOOL(NSString *eventName,
                                                               NSMutableDictionary<NSString *,id> *properties) {
    // BuyProduct 事件不进行入库
    if ([eventName isEqualToString:@"BuyProduct"]) {
        return NO;
    }
    
    // 删除 ViewProduct 事件 category 属性
    if ([eventName isEqualToString:@"ViewProduct"]) {
        [properties removeObjectForKey:@"category"];
    }
        
    return YES;
}];

```
### 清空本地缓存
```Objective-C
[ZallDataSharedSDK() trackDeleteAll];
```

### 同步上报
```Objective-C
// 立即同步上报
[ZallDataSharedSDK() trackForceSendAll];
```

### 设置元素属性
```Objective-C
// 设置物品类型为 food 且物品 ID 为 2 的物品设置物品属性 @"name": @"玉米", @"flavour": @"甜"
[ZallDataSharedSDK() itemSetWithType:@"food" itemId:@"2" properties:@{@"name": @"玉米", @"flavour": @"甜"}];

```
### 删除物品属性
```Objective-C
// 删除物品类型为 food 且物品 ID 为 2 的物品
[ZallDataSharedSDK() itemDeleteWithType:@"food" itemId:@"2"];
```





