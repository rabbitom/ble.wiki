# 简介
这里我们使用了一个python库[bluepy](https://github.com/IanHarvey/bluepy),目前该库只支持Linux系统。关于bluepy的使用官方有详细的[文档介绍](http://ianharvey.github.io/bluepy-doc/)
# 使用方法和步骤
## 添加bluepy库
```
$ sudo apt-get install python-pip libglib2.0-dev
$ sudo pip install bluepy
```
## 扫描外设
```
from bluepy.btle import Scanner, DefaultDelegate

class ScanDelegate(DefaultDelegate):
    def __init__(self):
        DefaultDelegate.__init__(self)

    def handleDiscovery(self, dev, isNewDev, isNewData):
        if isNewDev:
            print "Discovered device", dev.addr
        elif isNewData:
            print "Received new data from", dev.addr

scanner = Scanner().withDelegate(ScanDelegate())
devices = scanner.scan(10.0)

for dev in devices:
    print "Device %s (%s), RSSI=%d dB" % (dev.addr, dev.addrType, dev.rssi)
    for (adtype, desc, value) in dev.getScanData():
        print "  %s = %s" % (desc, value)
```
## 连接指定外设
```
devAddr = 'xx:xx:xx:xx:xx:xx'
if not devAddr is None:
    peri = Peripheral(devAddr)
```
## 发现服务和特征
```
service = peri.getServiceByUUID(svcUUID) 
characteristic = service.getCharacteristics(uuid=UUID)[0]
```
## 写和读数据
```
characteristic.write(struct.pack('B',0x01),True) # 0x01转化为1字节整数
data = struct.unpack('<h',characteristic.read())[0] # 字节流转化为2字节整数
```
## 释放连接
```
peri.disconnect();
```
## 注意事项
该库目前没有提供关于Descriptor的任何操作。

## 其他
尝试过其它python库[Adafruit_Python_BluefruitLE](https://github.com/adafruit/Adafruit_Python_BluefruitLE)，该库同时支持Linux和Mac OSX系统，不过这个库只支持Bluefruit LE类型的ble设备，对于TI SensorTag等设备无法扫描出来。另外在MAC下测试，在python3.6下运行会报错，python2.7运行是可以的。