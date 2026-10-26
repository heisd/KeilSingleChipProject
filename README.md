# Wheeltec STM32F407 底盘固件

基于 STM32F407VETx、STM32 HAL 和 FreeRTOS 的底盘下位机工程，包含速度控制、串口协议、CAN 驱动、传感器、手柄、显示与自动回充相关任务。工程入口为 Keil MDK，外设配置保存在 STM32CubeMX 工程中。

## 系统分层

```text
ROS 主机 / 串口控制 / 蓝牙 / 手柄
             │ 接收与解析
             ▼
     控制指令队列
             ▼
 RobotControl_task（运动学与控制处理）
             ▼
       驱动器接口 / CAN
             ▼
           轮组
```

核心 [RobotControl_task.c](./WHEELTEC_APP/RobotControl_task.c) 从控制队列读取速度指令，进行运动学解算并下发轮速；源码中该任务的目标控制频率为 100 Hz。

## 工程结构

| 目录 / 文件 | 职责 |
| --- | --- |
| [MDK-ARM/WHEELTEC.uvprojx](./MDK-ARM/WHEELTEC.uvprojx) | Keil 工程入口 |
| [WHEELTEC.ioc](./WHEELTEC.ioc) | CubeMX 芯片与外设配置 |
| [Core/Src/main.c](./Core/Src/main.c) | HAL、时钟、外设初始化与启动流程 |
| [Core/Src/freertos.c](./Core/Src/freertos.c) | RTOS 初始化、任务创建与初始化任务 |
| [Core/Inc/FreeRTOSConfig.h](./Core/Inc/FreeRTOSConfig.h) | FreeRTOS 配置 |
| [WHEELTEC_APP](./WHEELTEC_APP) | 机器人控制、通信、传感器、显示等应用任务 |
| [WHEELTEC_BSP](./WHEELTEC_BSP) | 舵机驱动器、CAN、IMU、OLED、ADC 等板级接口 |
| [Drivers](./Drivers) | 芯片与 HAL 驱动 |
| [Middlewares](./Middlewares) | 中间件 |
| [USB_HOST](./USB_HOST) | USB 主机与手柄相关实现 |
| [更新记录.txt](./更新记录.txt) | 历史修改说明 |

## 主要任务

[freertos.c](./Core/Src/freertos.c) 创建的应用任务包括：

| 任务 | 作用 |
| --- | --- |
| RobotControl_task | 读取控制指令、运动学与轮速控制 |
| SerialControlTask | 串口数据解析 |
| BlueToothControlTask | 蓝牙控制 |
| RobotDataTransmitTask | 数据回传 |
| ImuTask / ultrasonic_task | IMU 与超声波 |
| show_task / APPshow_task | 屏幕和应用相关显示 |
| AutoRechargeTask | 自动回充 |
| RGBControl_task | RGB 灯带 |
| HeartbeatTask / ReportErrTask | 心跳与错误处理 |

初始化任务还涉及 USB Host、CAN 滤波器、驱动器就绪等待和驱动器配置。改变任务顺序、队列或优先级前，应检查它们之间的初始化依赖。

## 开发环境与构建

需要 Keil MDK、STM32F4 设备支持包，以及实际硬件对应的调试器。仓库未提供统一命令行构建脚本，也未锁定所有 Keil 组件版本。

1. 克隆 `wheeltec` 分支。
2. 打开 `MDK-ARM/WHEELTEC.uvprojx`。
3. 检查目标设备是否为实际使用的 STM32F407VETx。
4. 核对工程使用的 ARM 编译器、Pack 和运行库。
5. 执行 Build/Rebuild，优先解决编译和链接错误。
6. 配置实际调试器及下载选项，再进行烧录与调试。

```bash
git clone --branch wheeltec https://github.com/heisd/KeilSingleChipProject.git
```

重新生成 CubeMX 代码前应保存当前版本，核对用户代码区与自定义任务，避免覆盖已有应用配置。

## 串口协议入口

详细处理见 [SerialControl_task.c](./WHEELTEC_APP/SerialControl_task.c)。源码以 11 字节帧解析控制数据，并检查帧尾与 BCC：

| 字节 | 含义 |
| --- | --- |
| 0 | 帧头 0x7B |
| 1–2 | 命令/子命令 |
| 3–8 | 速度或命令负载 |
| 9 | 前 9 字节的异或 BCC |
| 10 | 帧尾 0x7D |

速度控制注释按 X/Y/Z 三组高低字节描述，线速度字段的注释单位为 mm/s。对于角速度缩放、符号及各命令语义，应继续核对实际解析和上位机编码，不能只按通用帧结构推断。

同文件还包含灯带、回充和 IP 帧处理等逻辑。串口波特率与端口对应关系应以工程外设初始化和实际接线为准。

## 板级适配检查

| 检查项 | 对应位置 |
| --- | --- |
| 车型、驱动器数量与运动学参数 | `WHEELTEC_APP/robot_select_init.c` 及其头文件 |
| 串口引脚、初始化 | `Core/Src/usart.c` |
| CAN 初始化与回调 | `Core/Src/can.c`、`WHEELTEC_APP/can_callback.c` |
| IMU、OLED、电压采样 | `WHEELTEC_BSP/` |
| 任务与队列 | `Core/Src/freertos.c` |

相同芯片型号不代表板卡引脚、驱动器和电机参数相同，应使用配套底盘资料核对。

## 排障顺序

- **缺少设备/编译器**：先检查 Keil 的 Pack 与工具链设置。
- **启动后无通信**：检查时钟、串口/CAN 配置、接线及中断队列。
- **收到数据但不运动**：继续检查帧校验、控制队列、当前控制来源与驱动器状态。
- **运行后复位或卡死**：结合调试信息检查任务栈、堆和初始化流程；代码包含可选 CPU/栈/堆调试任务。
- **显示或车型异常**：核对硬件版本和车型配置，不要只修改显示代码掩盖底层参数问题。

[更新记录](./更新记录.txt) 记录了 HAL 迁移、手柄支持、IP 显示及部分修复，日期和描述保留原始历史，不作为完整发布版本清单。
