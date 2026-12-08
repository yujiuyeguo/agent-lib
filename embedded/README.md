# 通用嵌入式软件架构模板（Cortex-M 单板 / 主从双板）

适用于 **AT32 / STM32 / GD32 等 Cortex-M 裸机或轻调度嵌入式项目**。核心目标：**核心业务逻辑在 PC 上跑通 100% 边界测试后再上实板；换芯片或改硬件只改最薄适配层，不重写业务代码。**

## 一、标准工程目录结构

```text
firmware/
├── core/               # 【第 1 层】纯 C 硬件无关核心层（严禁包含 MCU 头文件/寄存器）
│   ├── state_machine.* #   主业务状态机、安全联锁、调度器
│   ├── protocol.*      #   Modbus / CAN / 私有帧编解码、CRC、字节超时收发状态机
│   ├── sensor_algo.*   #   计量/ADC 原始码标定、过滤、闭环控制算法
│   └── storage.*       #   掉电安全日志、环形趋势、参数序列化（依赖抽象 NorPort）
│
├── board_ctrl/         # 【第 2 层】测控板硬件适配层（薄 HAL + main 主循环）
│   ├── main.c          #   主循环调度 + 调试观察结构体（Watch / SWD 可读）
│   ├── board_spi.c     #   SPI / I2C / UART / GPIO 真实外设实现
│   ├── board_io.c      #   开入消抖、继电器/输出驱动、极性配置
│   └── board_wdt.c     #   独立硬件看门狗
│
├── board_panel/        # 【第 2 层·可选】人机面板板适配层（双板强弱电解耦时使用）
│   ├── main.c          #   按键扫描、刷屏调度、Flash 挂载、板间同步
│   ├── lcd_view.c      #   行缓冲渲染器（低 RAM、脏行局刷、SPI 16位突发）
│   └── menu.c          #   按键菜单状态机（硬件无关，可在 PC 逐像素验证）
│
├── host/               # 【第 3 层】PC 宿主机回放与导出工具
│   ├── replay.c        #   用 1 ms 虚拟时钟驱动 core/，直接回放 CSV 业务场景
│   └── run.ps1         #   编译运行 C 单测与场景回放
│
├── tests/              # 【第 4 层】自动化回归与一键验收
│   ├── test_*.c        #   针对 core/ 与 HAL Mock 的纯 C 单元测试（GCC -Werror）
│   ├── test_*.py       #   跨进程重启、Flash 断电撕裂、协议断点续传测试
│   └── accept.ps1      #   一键验收：PC 全量回归 + Keil/ARM-GCC 编译校验（0 错误 0 警告）
│
└── *.uvprojx           # IDE 工程（仅引用 core/ + 对应 board_x/）
```

## 二、分层架构与 3 条依赖铁律

```mermaid
flowchart TB
    subgraph L1["core/ 硬件无关业务与算法层（纯标准 C99）"]
        SM["业务状态机 & 安全联锁"]
        ALG["标定换算 & 闭环控制"]
        PRO["协议解析 & 帧收发"]
        STO["掉电安全存储引擎"]
    end

    subgraph PORT["抽象接口层（Port 结构体 + 函数指针）"]
        P_IO["SensorPort / PowerPort / NorPort / RtcBus"]
    end

    subgraph L2_MCU["board_x/ 真实硬件层（MCU 固件）"]
        HAL["GPIO / SPI / UART / WDT / LCD"]
    end

    subgraph L2_PC["host/ + tests/ 虚拟宿主机层（GCC / Python）"]
        MOCK["寄存器 Mock / 1ms虚拟时钟 / 内存模拟Flash"]
    end

    L1 --> PORT
    L2_MCU -.实现接口.-> PORT
    L2_PC -.注入Mock.-> PORT
```

1. **`core/` 零硬件依赖**：严禁 `#include` 任何 MCU 寄存器或厂商 SDK 头文件，严禁 `delay_ms()` 阻塞死等。
2. **单调时基由调用方传入**：所有 `*_step(..., uint32_t now_ms)` 接收单调毫秒计数，超时统一用无符号减法 `(uint32_t)(now - start) >= limit` 免疫 32 位回绕。
3. **外设统一经 `Port` 函数指针注入**：传感器、Flash、RTC、高压/执行器电源均抽象为轻量函数指针结构体，MCU 传真实驱动，PC 传 Mock。

## 三、五大通用工程模式

1. **非阻塞协作式主循环**：所有耗时任务（刷屏、Flash 扫描、传感器复位）拆为按行/按页/按状态步进，单次循环有界，绝不阻塞串口收发与安全联锁。
2. **双板主从解耦**：测控板专注实时采样、联锁与总线（RAM 暂存事件防断线丢数）；面板板专注显示、RTC 与大容量 Flash 持久化，任意单板重启可自动恢复。
3. **掉电安全 Flash 存储**：硬分区 + `写载荷 → 写 CRC → 末字节 Commit 标志`，PC 回归注入逐字节写断电与擦除断电测试。
4. **安全优先的强电/执行器控制**：复位即安全电平；未绑定实物反馈前正式入口闭锁；台架调试入口强制带解锁魔数（`arm_magic`）+ 超时自动关断 + 看门狗保护。
5. **共享总线与外设防御**：被动旁听严格校验帧起始时间戳、CRC 与新鲜度窗口；RS485 须等末字节 TC 置位再释放发送方向；共线 SPI 事务结束后恢复默认帧宽并清溢出标志。

## 四、四步标准验收流程

1. **最小板冒烟**：独立点灯工程验证工具链、SWD 烧录校验与 1 ms SysTick。
2. **PC 全逻辑回归**：`accept.ps1 -HostOnly` 覆盖全部 C/Python 边界用例（GCC `-Wall -Wextra -Werror`）。
3. **目标工程构建**：`accept.ps1` 全量通过 + 目标固件 **0 错误、0 警告**。
4. **实板分级联调**：通用 `Cortex-M4` 只读探测 → 低压外设单测 → 标定固化 → 强电闭环；每次留存原始 `.log` 与镜像 SHA256。
