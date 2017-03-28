# 概览
官方文档：  
* [Bluetooth Low Energy API Guide](https://developer.android.google.cn/guide/topics/connectivity/bluetooth-le.html)
* [android.bluetooth Package Reference](https://developer.android.google.cn/reference/android/bluetooth/package-summary.html)
* [android.bluetooth.le Package Reference](https://developer.android.google.cn/reference/android/bluetooth/le/package-summary.html)

相关的类：
* BluetoothAdapter：手机上的蓝牙适配器，只有一个实例
  * 方法：isEnabled(), startLeScan(LeScanCallback), stopLeScan(LeScanCallback)
  * 接口：LeScanCallback
* BluetoothManager：用于获取BluetoothAdapter的实例
  * 方法：getAdapter()
* BluetoothDevice：与设备建立连接，查询基本信息
  * 方法：connectGatt(BluetoothGattCallback )
* BluetoothGatt：基于GATT规范的操作（连接，断开连接，获取服务，读写特性，读写描述）
* BluetoothGattCallback：GATT功能的实现，Profile中对于数据结构的定义应用于此处
* BluetoothGattService：GATT服务，包含特性与被引用服务集合
  * 方法：getCharacteristic(UUID), getCharacteristics()
* BluetoothGattCharacteristic：特征
* BluetoothGattDescriptor：描述符，通过写描述符使能特征通知，通过（BluetoothGattCallback）回调函数接收特征改变通知
# 使用步骤和方法