# 概览
官方文档：[Core Bluetooth Programming Guide](https://developer.apple.com/library/content/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/AboutCoreBluetooth/Introduction.html#//apple_ref/doc/uid/TP40013257)  
iOS系统的BLE API存在于CoreBluetooth Framework当中，相关的类都以“CB”开头。手机通常作为主设备连接其他蓝牙设备，也可以作为从设备发送广播、被其他设备搜索和连接，本文只讨论作主设备的情况，有关的类和方法如下：

* CBCentralManager 本机（主设备）
  * 属性
     * state 当前蓝牙状态（开、关、不支持等）
  * 方法
     * initWithDelegate:queue: 初始化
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

## 添加隐私声明（iOS10以上）
在Info.plist里添加“Privacy - Bluetooth Peripheral Usage Description”，用于向用户显示使用蓝牙的提示，内容可以自己填，比如“使用蓝牙连接您的设备”。这一点是必要的，否则应用上传到iTunesConnect时会出错。  
**提示的显示时机**  
**在iOS10系统上运行时的问题**

## 引用CoreBluetooth
```
#import <CoreBluetooth/CoreBluetooth.h>
```

## 初始化CBCentralManager
```
centralManager = [[CBCentralManager alloc] initWithDelegate:self queue:nil options:@{CBCentralManagerOptionShowPowerAlertKey:@YES}];
```

* 参数：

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
  * `options`是参数字典，将CBCentralManagerOptionShowPowerAlertKey设置为YES（默认是NO）可以在手机蓝牙没有打开的情况下触发系统提示，用户点击“设置”就可以直达蓝牙开关界面（开关打开后没有办法自动返回应用，只能退出设置，手动回到APP）。  
  ![iOS系统打开蓝牙的提示](https://github.com/rabbitom/ble/wiki/images/ios-enable-ble.png "打开蓝牙来允许APP连接到配件")

* 代码片段：[init-cbcentralmanager.m](http://git.oschina.net/erabbit/codes/mvhnygs03kj9pz1el72t498)

## 扫描外设
* 开始扫描
  ```
  [centralManager scanForPeripheralsWithServices:nil, options: nil];
  ```
  可以提供一个services参数（CBUUID的数组），只扫描包含指定服务的设备。
* 停止扫描
  ```
  [centralManager stopScan];
  ```
  扫描不会自动停止，应用程序应当自己设置一个定时器，扫描一段时间后调用停止方法，或通过用户取消触发停止。
* 接收回调
  ```
  - (void)centralManager:(CBCentralManager *)central didDiscoverPeripheral:(CBPeripheral *)peripheral advertisementData:(NSDictionary<NSString *, id> *)advertisementData RSSI:(NSNumber *)RSSI {

  }
  ```
  当扫描到从设备以后，CBCentralManager会调用delegate对象的这个方法。  
  参数advertisementData是一个字典，保存从设备发送的广播，其中
CBAdvertisement​Data​Local​Name​Key是名称，CBAdvertisement​Data​Service​UUIDs​Key是服务UUID，这两项一般都有，此外可能还包括[其他一些信息](https://developer.apple.com/reference/corebluetooth/cbcentralmanagerdelegate/advertisement_data_retrieval_keys?language=objc)。

## 连接外设(CBCentralManagerDelegate)
* 连接外设- (void)connectPeripheral:(CBPeripheral *)peripheral options:(nullable NSDictionary<NSString *, id> *)options
* -(void)centralManager:(CBCentralManager *)central didConnectPeripheral:(CBPeripheral *)peripheral
* 断开外设- (void)cancelPeripheralConnection:(CBPeripheral *)peripheral

## 发现服务
* 回调方法(CBPeripheralDelegate) - (void)peripheral:(CBPeripheral *)peripheral didDiscoverServices:(nullable NSError *)error 返回连接的外设上相关服务

##发现特征
* 回调方法(CBPeripheralDelegate) - (void)peripheral:(CBPeripheral *)peripheral didDiscoverCharacteristicsForService:(CBService *)service error:(nullable NSError *)error 发现特性

##与外设交互
1. 【读】
* characteristic(外设的服务)
  - (void)readValueForCharacteristic:(CBCharacteristic *)characteristic

2. 【写】
* data(写入外设的数据)         characteristic(指定写入的服务) 
  - (void)writeValue:(NSData *)data forCharacteristic:(CBCharacteristic *)characteristic type:(CBCharacteristicWriteType)type

3. 【通知】
* enabled(是否打开通知，YES开 NO关)      characteristic(指定写入的服务)
  - (void)setNotifyValue:(BOOL)enabled forCharacteristic:(CBCharacteristic *)characteristic

4. 【读/通知  回调方法】
* -(void)peripheral:(CBPeripheral *)peripheral didUpdateValueForCharacteristic:(CBCharacteristic *)characteristic error:(nullable NSError *)error

5. 【写 回调】
* -(void)peripheral:(CBPeripheral *)peripheral didWriteValueForCharacteristic:(CBCharacteristic *)characteristic error:(nullable NSError *)error
