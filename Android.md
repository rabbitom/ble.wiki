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
## 添加权限
    //允许程序连接到已配对的蓝牙设备
    <uses-permission android:name="android.permission.BLUETOOTH"/>
    
    //允许程序扫描发现和配对蓝牙设备
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN"/>
    
    //位置权限（Android 6.0需要动态申请）
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" /> 


在代码内部判断设备是否支持BLE

    if (!getPackageManager().hasSystemFeature(PackageManager.FEATURE_BLUETOOTH_LE)) {
        //TODO:设备不支持BLE
        Toast.makeText(this, "该设备不支持BLE", Toast.LENGTH_SHORT).show(); 
        finish();
    }
## 获取BluetoothAdapter   
BluetoothAdapter表示本地蓝牙适配器（蓝牙无线装置）。 BluetoothAdapter 是所有蓝牙交互的入口点。 利用它可以发现其他蓝牙设备，查询绑定（配对）设备的列表，使用已知的 MAC 地址实例化。 
获取方法：

	BluetoothManager bluetoothManager =(BluetoothManager) getSystemService(Context.BLUETOOTH_SERVICE); 
	
	BluetoothAdapter bluetoothAdapter = bluetoothManager.getAdapter();
## 判断设备蓝牙是否开启
蓝牙未开启则弹框请求，在onActivityResult回调内处理之后逻辑

    if (mBluetoothAdapter == null || !mBluetoothAdapter.isEnabled()) {
    
        Intent enableBtIntent = new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE);
        startActivityForResult(enableBtIntent, REQUEST_ENABLE_BT);
     }else{
        scanLeDevice();//扫描设备
     }
## 扫描外设

	private void scanLeDevice() {
		//申请权限
		if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_COARSE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
    	ActivityCompat.requestPermissions(this, new String[]{Manifest.permission.ACCESS_COARSE_LOCATION}, 1);
       } else {
       //扫描比较耗电，这里设置10S超时时间
        mHandler.postDelayed(new Runnable() {
        @Override
        public void run() {
            mScanning = false;
            mBluetoothAdapter.stopLeScan(mLeScanCallback);//停止扫描
                }
            }, 10000);
       		mScanning = true;
        	mBluetoothAdapter.startLeScan(mLeScanCallback);//开始扫描
    	}
    }
    
    // BLE扫描结果的回调
    mLeScanCallback = new BluetoothAdapter.LeScanCallback() {
    	@Override
    	public void onLeScan(final BluetoothDevice device, int rssi,byte[] scanRecord) {
    			//TODO:
    			//每次扫描到设备后回调一次。参数device表示扫描到的设备，参数scanRecord表示外设传递过来的数据，可以以此判断设备是否是自己所寻找的
    			}
    	};

## 连接外设
扫描获取到相应设备后，即可以在主设备与从设备之间建立连接。返回一个BluetoothGatt对象，此对象用来对主设进行一些操作，比如断开连接

    //三个参数：(Context，autoConnect，BluetoothGattCallback)；
    mBluetoothGatt = device.connectGatt(this, false, mGattCallback);
     
```
BluetoothGattCallback mGattCallback = new BluetoothGattCallback() {
    @Override
    public void onConnectionStateChange(BluetoothGatt gatt, int status, int newState) {
        if (newState == BluetoothProfile.STATE_CONNECTED) {
            Log.i(TAG, "Connected to GATT server.");
            Log.i(TAG, "Attempting to start service discovery:" +
                    mBluetoothGatt.discoverServices());

        } else if (newState == BluetoothProfile.STATE_DISCONNECTED) {

            Log.i(TAG, "Disconnected from GATT server.");
        }
    }

    @Override
    public void onServicesDiscovered(BluetoothGatt gatt, int status) {
        if (status == BluetoothGatt.GATT_SUCCESS) {
            //TODO:发现服务和特征
            displayGattServices(gatt.getServices());

        } else {
            Log.w(TAG, "onServicesDiscovered received: " + status);
        }
    }

};


```    

## 发现服务和特征
```
private void displayGattServices(List<BluetoothGattService> gattServices) {
	for (BluetoothGattService gattService : gattServices) {
		//TODO:
	}
}
```


## 接收通知
以下代码是打开特征的通知，当从设备有数据产生时主动发给主设备。
```
private BluetoothGatt mBluetoothGatt;
BluetoothGattCharacteristic characteristic;
boolean enabled;
...
mBluetoothGatt.setCharacteristicNotification(characteristic, enabled);
...
BluetoothGattDescriptor descriptor = characteristic.getDescriptor(
        UUID.fromString(SampleGattAttributes.CLIENT_CHARACTERISTIC_CONFIG));
descriptor.setValue(BluetoothGattDescriptor.ENABLE_NOTIFICATION_VALUE);
mBluetoothGatt.writeDescriptor(descriptor);

```
接收回调：
```
@Override
// Characteristic notification
public void onCharacteristicChanged(BluetoothGatt gatt,
        BluetoothGattCharacteristic characteristic) {
    	//TODO:
    }
```

## 释放资源
使用完BLE设备后记得释放相应资源
```
public void close() {
    if (mBluetoothGatt == null) {
        return;
    }
    mBluetoothGatt.close();
    mBluetoothGatt = null;
}
```


