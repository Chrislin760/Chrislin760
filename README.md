# 马玉林 · 嵌入式软件开发

西安 · 2026 届 · 求职方向为嵌入式 Linux 应用、设备驱动与 MCU 固件开发

我用 C 写 Linux 驱动和 STM32 固件，用 C++ 和 Qt 做上位机。下面两个项目都可以先在电脑上体验，接上开发板后再验证硬件部分。

## 嵌入式项目

### [RK3506 动态环境监测系统](https://github.com/Chrislin760/rk3506-environment-monitor)

STM32 采集温湿度，RK3506 接收串口数据、处理触摸输入和告警，并将采样与操作记录写入 SQLite。

- **触摸驱动** · [TSC2046 SPI 字符设备](https://github.com/Chrislin760/rk3506-environment-monitor/blob/main/kernel/tsc2046_spi.c) 用延迟工作定时采样，通过 Z1 读数判断按下和抬起。
- **串口协议** · [接收与分帧](https://github.com/Chrislin760/rk3506-environment-monitor/blob/main/src/rx_path.c) 处理半帧、连续帧和 CRC 错误。在 Linux 上运行 `make proto-test` 即可执行 [六组测试](https://github.com/Chrislin760/rk3506-environment-monitor/tree/main/test)。

### [STM32 车载仪表与行车记录模拟系统](https://github.com/Chrislin760/stm32-dvr-cockpit)

Qt 测试台生成车辆状态，服务端通过 TCP 接收并转发给只读仪表盘。可用鼠标演示，也可以接入 STM32F103，用开发板倾角控制方向盘。

- **设备掉线** · [测试台](https://github.com/Chrislin760/stm32-dvr-cockpit/blob/master/DVRTestTool/widget.cpp) 超过 800 ms 没收到有效上行帧时恢复手动输入。[固件](https://github.com/Chrislin760/stm32-dvr-cockpit/blob/master/stm32_projects/drv_board/drv_board/Core/Src/main.c) 在下行指令中断超过 1 秒后关闭灯光和蜂鸣器。
- **数据记录** · [服务端](https://github.com/Chrislin760/stm32-dvr-cockpit/blob/master/GameServer/widget.cpp) 逐帧转发，状态变化时请求写库，状态不变时每 10 秒补记一次。

[查看测试台](https://github.com/Chrislin760/stm32-dvr-cockpit/blob/master/docs/screenshots/testbench.png) · [查看仪表盘](https://github.com/Chrislin760/stm32-dvr-cockpit/blob/master/docs/screenshots/dashboard.png)

## 其他作品

[电离层 foF2 临界频率预测](https://github.com/Chrislin760/ionosphere-fof2-lstm-forecast) · 本科毕业设计，使用 MATLAB 完成时间序列预处理、LSTM 训练与基准模型对比。

## 联系方式

[99247412@qq.com](mailto:99247412@qq.com)
