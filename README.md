# KeilSingleChipProject

基于 STM32F407VETx、HAL 与 FreeRTOS 的 Wheeltec 底盘固件工程，包含底盘控制、串口通信、传感器与手柄相关代码。

## 内容导航

- [MDK-ARM/WHEELTEC.uvprojx](./MDK-ARM/WHEELTEC.uvprojx)：Keil 工程入口
- [WHEELTEC.ioc](./WHEELTEC.ioc)：STM32CubeMX 配置
- [Core](./Core)：初始化、外设与 RTOS 配置
- [WHEELTEC_APP](./WHEELTEC_APP)：应用任务
- [WHEELTEC_BSP](./WHEELTEC_BSP)：板级支持
- [USB_HOST](./USB_HOST)：USB 主机与手柄支持
- [更新记录.txt](./%E6%9B%B4%E6%96%B0%E8%AE%B0%E5%BD%95.txt)：历史更新记录

## 开发入口

使用安装了 STM32F4 设备支持包的 Keil MDK 打开 `MDK-ARM/WHEELTEC.uvprojx`，核对目标芯片、编译器和调试器设置后构建。

需要调整外设时，可参考 `WHEELTEC.ioc`。烧录前应核对实际硬件版本、引脚与底盘参数；本仓库未提供统一命令行构建脚本。
