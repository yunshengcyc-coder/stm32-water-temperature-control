# STM32 水温闭环控制系统

基于 STM32F103C8T6 的 1 L 水温闭环：DS18B20 测温、前馈 + PID 控制、10 s 时间比例驱动 100 W 加热管，带 LCD1602、TM1637、三按键和 USART1 遥测。

这个仓库放的是 **STM32 代码和项目资料**，不是网页代码。完整 Keil 工程在 `project/STM32F103_WaterTemp_KeilProject.zip`，应用层代码在 `firmware/user_app.c`。

项目页面：https://yunshengcyc-coder.github.io/water-temperature-control/

![水温控制板](photos/board.png)

## 下载与打开

```text
project/STM32F103_WaterTemp_KeilProject.zip   完整 Keil 工程（约 17 MB）
firmware/user_app.c                          应用层代码（470 行）
firmware/main.c                              初始化与主循环
firmware/user_app.h
firmware/WaterTemp_Test.hex                  已编译固件
data/water-temp-test.csv                     1 s/条实测数据，2615 行
hardware/BOM.csv                             元件清单
hardware/schematic.png / pcb-layout.png / pcb-3d.png
docs/test-curve.svg                          40→60 ℃ 实测曲线
```

### 用 Keil 编译

1. 下载并解压 `project/STM32F103_WaterTemp_KeilProject.zip`；
2. 用 Keil uVision5 打开 `MDK-ARM/WaterTemp_Test.uvprojx`；
3. 按 `F7` 编译；接好 ST-Link 后按 `F8` 下载；
4. 也可以直接用 `firmware/WaterTemp_Test.hex` 烧录。

工程配置：STM32F103C8T6、HSE 8 MHz × 9 = 72 MHz、USART1 115200-8-N-1、Use MicroLIB。`main.c` 里只调用 `APP_Init()` 和 `APP_Loop()`，具体外设在 `user_app.c` 的 `gpio_setup()` 中初始化。

> 注意：`C:\STM32_Work\WaterTemp` 是仿真工程（`SIMULATION 1`），不是这个硬件工程；这个仓库对应的是最终硬件版 `WaterTemp_Test`。

## 引脚

| 功能 | 引脚 | 说明 |
| --- | --- | --- |
| DS18B20 | PA0 | 单总线，4.7 kΩ 上拉到 3.3 V |
| 继电器 | PA1 | H 档高电平触发；复位默认低电平 |
| 按键 | PA2 / PA3 / PA4 | 温度 + / − / 确认，内部上拉，20 ms 消抖 |
| LCD1602 | PB11 RS、PB10 E、PB0/PB1/PA6/PA7 = D4–D7 | 4 位模式，RW 接地 |
| TM1637 | PB6 CLK、PB7 DIO | 四位数码管，1 位小数 |
| 串口 | PA9 TX、PA10 RX | USART1，115200-8-N-1 |
| SWD | PA13 / PA14 | 下载调试 |

## 控制

- 采样：DS18B20 12 位，1 s/次；DWT 周期计数器做微秒延时。
- 前馈：`d_ff = U·A × (T_set − T_amb) / P_max`，取 `U·A = 0.9 W/K`、`P_max = 100 W`、`T_amb = 25 ℃`；60 ℃ 时约 31.5%。
- PID：`Kp = 0.35`、`Ki = 0.0006`、`Kd = 2.0`，dt = 1 s；输出限幅 0–1，饱和时冻结积分。
- 执行：10 s 时间比例窗口，`导通时间 = duty × 10 s`，功率分辨率 10%。
- 遥测：`t=... T=... Set=... duty=...`，1 s/行。

## 实测结果

![40→60 ℃ 实测曲线](docs/test-curve.svg)

测试对象为 1 L 净水 + 100 W 无温控加热管，USART1 以 1 s 记录，共 2615 条，其中有效 1924 条、无效 691 条（26.4%）。无效数据主要是探头误触加热管（603–1200 s，598 s）和异常跳变；CSV 里保留了原始值。

| 阶段 | 最大值 / 超调 | 最后 5 min 范围 | 均值 / 偏差 |
| --- | --- | --- | --- |
| 40 ℃ 段 | 40.6 ℃ / +0.6 ℃ | 40.1–40.6 ℃（0.5 ℃ 峰峰值） | 40.44 ℃ / +0.44 ℃ |
| 60 ℃ 段 | 60.7 ℃ / +0.7 ℃ | 59.3–60.7 ℃（1.4 ℃ 峰峰值） | 59.4 ℃ / −0.6 ℃（末段 65 s） |

基本要求（≤1 ℃）满足；发挥部分（≤0.2 ℃）没有在 5 min 窗口内完全达到。60 ℃ 段最后 65 s 收窄到 59.3–59.5 ℃（0.2 ℃ 峰峰值），但 5 min 窗口是 1.4 ℃。原因：继电器 10 s 量化、DS18B20 探头滞后、无搅拌导致热分层、积分偏保守、加热管余热。

仿真（一阶热模型）报告记录超调约 0.39 ℃、稳态误差约 0.08 ℃，只能验证控制方向，不能当成实测。

## 测试视频

`media/water-temp-demo.mp4`：24 s 节选，七段管显示在 60 ℃ 附近。

## 照片

| 成品板 | 测试现场 |
| --- | --- |
| ![成品板](photos/board.png) | ![测试现场](photos/test-setup.jpg) |

| 面包板：继电器吸合/释放 | 面包板：继电器 |
| --- | --- |
| ![面包板联调](photos/breadboard-work-stop.png) | ![继电器](photos/breadboard-relay.png) |

## 硬件资料

| 原理图 | PCB 布线 |
| --- | --- |
| ![原理图](hardware/schematic.png) | ![PCB 布线](hardware/pcb-layout.png) |

- `hardware/pcb-3d.png`：PCB 3D 预览
- `hardware/BOM.csv`：元件清单

## 文件说明

- `firmware/user_app.c`：DS18B20、LCD1602、TM1637、按键、PID/前馈、时间比例、串口。
- `firmware/main.c`：CubeMX 生成的主程序，调用 `APP_Init()` / `APP_Loop()`。
- `docs/integration.md`：把 `user_app.c` 集成到 CubeMX 工程的步骤（备用说明；完整工程已包含）。
- `project/STM32F103_WaterTemp_KeilProject.zip`：完整 Keil 工程，含 Drivers、Src、Inc、MDK-ARM 工程和 `.ioc`。

## 说明

- 测试平台是 1 L 水 + 100 W 加热管；换水量、容器或环境温度后需要重新整定。
- 220 V 只在继电器端子侧；调试时必须有人值守、带漏电保护；不要干烧。
- 这个项目的代码、数据和照片由本人完成；没有包含队友姓名、学号或联系方式。

---

项目页面：https://yunshengcyc-coder.github.io/water-temperature-control/  
作品集：https://yunshengcyc-coder.github.io/
