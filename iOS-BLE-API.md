# 概览
官方文档：[Core Bluetooth Programming Guide](https://developer.apple.com/library/content/documentation/NetworkingInternetWeb/Conceptual/CoreBluetooth_concepts/AboutCoreBluetooth/Introduction.html#//apple_ref/doc/uid/TP40013257)  
iOS系统的BLE API存在于CoreBluetooth Framework当中，相关的类都以“CB”开头，其中主要的类和方法如下：

* CBCentralManager 本机（主设备角色）
  * 方法
    * initWithDelegate:queue: 初始化
    * scanForPeriperalsWithServices:options: 扫描外设
    * connectPeripheral:options: 连接外设
    * cancelPeripheralConnection:peripheral: 断开连接
  * 委托方法（CBCentralManagerDelegate）
    * didDiscoverPeripheral:advertisementData:RSSI: 扫描到外设
    * didConnectPeripheral: 连接到外设
    * didDisconnectPeripheral:error: 与外设的连接断开

* CBPeripheral 外设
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
