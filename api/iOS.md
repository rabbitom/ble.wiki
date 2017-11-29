# 概览
iOS系统的BLE API存在于CoreBluetooth Framework当中，相关的类都以“CB”开头，官方文档：  
* [Core Bluetooth Programming Guide](https://developer.apple.com/library/content/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/AboutCoreBluetooth/Introduction.html#//apple_ref/doc/uid/TP40013257)
* [CoreBluetooth API Reference](https://developer.apple.com/reference/corebluetooth)
 
手机通常作为主设备连接其他蓝牙设备，也可以作为从设备发送广播、被其他设备搜索和连接，本文只讨论作主设备的情况，主要用到以下几个类：

* CBCentralManager 本机（主设备）
  * 属性
     * state 当前蓝牙状态（开、关、不支持等）
  * 方法
     * initWithDelegate:queue:options 初始化
     * scanForPeriperalsWithServices:options: 扫描外设
     * connectPeripheral:options: 连接外设
     * cancelPeripheralConnection:peripheral: 断开连接
  * 委托方法（CBCentralManagerDelegate）
     * didDiscoverPeripheral:advertisementData:RSSI: 扫描到外设
     * didConnectPeripheral: 连接到外设
     * didDisconnectPeripheral:error: 与外设的连接断开

* CBPeripheral 外设（从设备）
  * 方法
     * discoverServices: 发现服务
     * discoverCharacteristics:forService: 发现服务下的特征
     * writeValue:forCharacteristic:type: 写特征
     * readValueForCharacteristic: 读特征
     * setNotifyValue:forCharacteristic 打开或关闭特征通知
  * 委托方法（CBPeripheralDelegate）
     * didUpdateValueForCharacteristic:error: 接收到了特征的值
     * didDiscoverServices:error: 发现了服务
     * didDiscoverCharacteristicsForService:error: 发现了服务下的特征
  * 属性：
     * Indentifier 系统分配的唯一ID
     * (NSArray*)services 包含的服务

* CBUUID 用于识别服务和特征
  * +UUIDWithString: 用字符串生成UUID
  * +UUIDWithData: 用字节数组生成UUID

* CBService 服务
  * 属性：
     * UUID
     * peripheral 所归属的外设
     * characteristics 包含的特征

* CBCharacteristic 特征
  * 属性
     * UUID
     * service 所归属的服务
     * value 值
     * properties 属性，即支持的操作
     * isNotifying 是否开启了通知

# 使用步骤和方法

## 添加隐私声明
在Info.plist里添加“Privacy - Bluetooth Peripheral Usage Description”，用于向用户显示使用蓝牙的提示，内容可以自己填，比如“使用蓝牙连接您的设备”。这一点是必要的，否则在iOS10上运行时会崩溃，构建版本上传到iTunesConnect时将无法通过二进制检查。  
**提示的显示时机**  

## 引用CoreBluetooth
```
#import <CoreBluetooth/CoreBluetooth.h>
```

## 初始化CBCentralManager
```
centralManager = [[CBCentralManager alloc] initWithDelegate:self queue:nil options:@{CBCentralManagerOptionShowPowerAlertKey:@YES}];
```

* 代码片段：[init-cbcentralmanager.m](http://git.oschina.net/erabbit/codes/mvhnygs03kj9pz1el72t498)
* `delegate`是实现了CBCentralManagerDelegate协议的对象，用于接收回调，必选方法只有一个：
  
  ```
  - (void)centralManagerDidUpdateState:(CBCentralManager *)central {
      if(centra.state == CBManagerStatePoweredOn) {
          //蓝牙已准备好
      }
  }
  ```
  系统回调此方法时，程序应当检查central的state属性，如果是PoweredOn表示蓝牙已经打开并准备好，可以执行后续操作。  
  如果应用程序需要在启动后自动执行蓝牙操作，比如开始扫描设备，那么应当先检查CBCentralManager对象的state，或在此回调中触发，否则可能因蓝牙没有准备好而失败。
* `options`是选项字典，将CBCentralManagerOptionShowPowerAlertKey设置为YES（默认是NO）可以在手机蓝牙没有打开的情况下触发系统提示，用户点击“设置”就可以直达蓝牙开关界面（开关打开后没有办法自动返回应用，只能退出设置，手动回到APP）。  
  ![iOS系统打开蓝牙的提示](https://github.com/rabbitom/ble/wiki/images/ios-enable-ble.png "打开蓝牙来允许APP连接到配件")

## 扫描外设
* 开始扫描

  ```
  [centralManager scanForPeripheralsWithServices:nil, options: nil];
  ```
  * `services`参数是一个包含服务UUID的数组，若不为nil则只扫描包含指定服务的设备。
  * `options` 参数是一个字典，如果设置
CBCentral​Manager​Scan​Option​Allow​Duplicates​Key为YES，则可以在每次接收到从设备的广播后都回调，默认为NO，每个从设备只回调一次。
* 停止扫描

  ```
  [centralManager stopScan];
  ```
  扫描不会自动停止，应用程序应当自己设置一个定时器，扫描一段时间后调用停止方法，或通过用户取消触发停止。
* 回调

  ```
  - (void)centralManager:(CBCentralManager *)central didDiscoverPeripheral:(CBPeripheral *)peripheral advertisementData:(NSDictionary<NSString *, id> *)advertisementData RSSI:(NSNumber *)RSSI {

  }
  ```
  当扫描到从设备以后，CBCentralManager会调用delegate对象的这个方法。  
  参数advertisementData是一个字典，保存从设备发送的广播，其中
CBAdvertisement​Data​Local​Name​Key是名称，CBAdvertisement​Data​Service​UUIDs​Key是服务UUID，这两项一般都有，此外可能还包含[其他一些信息](https://developer.apple.com/reference/corebluetooth/cbcentralmanagerdelegate/advertisement_data_retrieval_keys?language=objc)。

## 连接外设
* 连接
  
  ```
  [centralManager connectPeripheral:peripheral options:nil];
  ```
  * 代码片段：[iOS-BLE-ConnectPeripheral.m](https://gitee.com/erabbit/codes/czg12tmuornyxpqwve8l510) 
  * `peripheral`是扫描时返回的CBPeripheral对象，代表一个从设备。
  * `options`是选项字典，可以设置在APP退出后当与设备连接上、断开连接或收到设备发来的通知时由系统显示弹框以提示用户打开APP，默认不显示。但如果应用启用了蓝牙后台模式，则此设置无效。

  如果在didDiscoverPeripheral回调函数中连接设备，应当用performSelectorOnMainThread从主线程中调用，否则没有反应（connectPeripheral正常执行未出错，但实际连接不上，连接成功和连接失败的回调都没有被调用，在iOS9.3中测试发现）。  
* 断开连接
  
  ```
  [centralManager cancelPeripheralConnection:peripheral];
  ```
* 回调
  
  ```
  #pragma mark - CBCentralManagerDelegate

  - (void)centralManager:(CBCentralManager *)central didConnectPeripheral:(CBPeripheral *)peripheral {
    //连接成功
  }

  - (void)centralManager:(CBCentralManager *)central didDisconnectPeripheral:(CBPeripheral *)peripheral error:(NSError *)error {
    //连接失败
  }

  - (void)centralManager:(CBCentralManager *)central didDisconnectPeripheral:(CBPeripheral *)peripheral error:(NSError *)error {
    //连接断开
  }

  ```

## 发现服务和特征
* 发现服务
  
  ```
  peripheral.delegate = self;

  [peripheral discoverServices: nil];
  ```
  与设备连接成功后，应当发现设备提供的服务，`services`是一个服务UUID数组，可以只发现指定的服务。  
  服务发现的结果通过回调方法返回，因此要提前设置好peripheral的委托对象。
* 接收回调并发现特征
  
  ```
  #pragma mark - CBPeripheralDelegate
  
  //发现服务的结果
  - (void)peripheral:(CBPeripheral *)peripheral didDiscoverServices:(nullable NSError *)error {
    //发现的服务保存在peripheral.services数组中
    for(CBService *service in peripheral.services) {
      //遍历服务，发现每项服务下的特征
      [peripheral discoverCharacteristics: nil forService: service];
    }
  }

  //发现特征的结果
  - (void)peripheral:(CBPeripheral *)peripheral didDiscoverCharacteristicsForService:(CBService *)service error:(nullable NSError *)error {
    //发现的特征保存在service.characteristics数组中
    for(CBCharacteristic *characteristic in service.characteristics) {
      //特征的properties属性用枚举定义了其支持的操作
      NSMutableArray *properties = [NSMutableArray array];
      if(characteristic.properties & CBCharacteristic​Property​Read != 0)
        [properties addObject:@"read"];
      if(characteristic.properties & CBCharacteristic​Property​Write != 0)
        [properties addObject:@"write"];
      if(characteristic.properties & CBCharacteristic​Property​WriteWithoutResponse != 0)
        [properties addObject:@"writeWithoutResponse"];
      if(characteristic.properties & CBCharacteristic​Property​Notify != 0)
        [properties addObject:@"notify"];
      NSLog(@"Characteristic UUID: %@, properties: %@", characteristic.UUID, [properties componentsJoinedByString:@"|"]);
    }
  }
  ```

## 数据收发
* 发送数据

  主设备通过写特征值向从设备发送数据，因此发送数据之前要确定数据发往哪个特征（characteristic）。
  
  ```
  Byte bytes[] = {1, 2 ,3};
  NSData *data = [NSData dataWithBytes: bytes];
  [peripheral writeValue: data forCharactristic: charactristic type: CBCharacteristic​Write​With​Response];
  ```
  通过peripheral的委托接收操作结果的回调：
  
  ```
  #pragma mark - CBPeripheralDelegate

  - (void)peripheral:(CBPeripheral *)peripheral didWriteValueForCharacteristic:(CBCharacteristic *)characteristic error:(nullable NSError *)error {
    if(error != nil) 
      NSLog('write characteristic failed with error: %@', error);
  }
  ```
* 接收数据

  有两种方式可以获取从设备的数据：一是主动读特征值；二是打开特征的通知，当从设备有数据产生时主动发给主设备。
  * 读特征值
    
    ```
    [peripheral readValueForCharacteristic:characteristic];
    ```
  * 开启和关闭通知
    
    ```
    [peripheral setNotifyValue:enabled forCharacteristic:characteristic];
    ```
    `enabled`：`YES`开启通知，`NO`关闭通知。
  * 接收回调

    读特征值和接收通知通过同一个回调方法返回数据：
    
    ```
    #pragma mark - CBPeripheralDelegate

    - (void)peripheral:(CBPeripheral *)peripheral didUpdateValueForCharacteristic:(CBCharacteristic *)characteristic error:(nullable NSError *)error {
      NSLog(@"received data: %@", characteristic.value);
    }
    ```

## 后台模式
应用可打开蓝牙后台模式（在Info.plist中添加UIBackgroundModes键，值为bluetooth-central），这样APP退出后可在后台继续运行，有事件发生时，CBCentralManagerDelegate或CBPeripheralDelegate对应的回调函数将被执行。  
应用还可以利用蓝牙状态保存和恢复机制，在后台进程被关闭时，由系统接替APP执行未完成的操作，当有事件发生时，再将应用加载回后台，并恢复CBCentralManager和相应的CBPeripheral对象。详见官方文档：[Core Bluetooth Background Processing for iOS Apps](https://developer.apple.com/library/content/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/CoreBluetoothBackgroundProcessingForIOSApps/PerformingTasksWhileYourAppIsInTheBackground.html#//apple_ref/doc/uid/TP40013257-CH7-SW1)