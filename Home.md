# Zigbee模块
树莓派等具备USB或串口的设备都可以作为主机，实现zigbee的上层应用。zigbee模块负责底层通信。
![image](https://user-images.githubusercontent.com/78364027/233961577-55f0c643-74b9-44d0-97fd-ff0a9d15d3a8.png)

## 程序
使用Z-Stack中的程序`Projects\zstack\ZNP\CC253x`作为zigbee模块的固件。
## 文档
Z-Stack中的`Documents\API\Z-Stack ZNP Interface Specification.pdf`是ZNP固件的说明文档。

## 参数
### 引脚
![image](https://user-images.githubusercontent.com/78364027/233995187-0e10e62c-f02d-4999-8456-2b77ebd15759.png)

### 串口
![image](https://user-images.githubusercontent.com/78364027/233962137-9f1ac1da-2433-45dc-9930-7dcbc77201d9.png)

### 主机示例
主机的示例参考TI官方的开源示例[[znp-host-framework/znp-host-framework - This project contains a host framework and examples for the ZStack ZigBee Network Processor. (ti.com)](https://git.ti.com/cgit/znp-host-framework/znp-host-framework/)](https://git.ti.com/cgit/znp-host-framework/znp-host-framework/)。里面包含了znp主从机间的协议帧解析和命令行、数据接收等示例。
