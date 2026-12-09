# agent-lib — 通用工程框架与 AI Agent 协作库

个人跨项目工程架构模板与 AI Agent 协作规范库。每次开启新项目（嵌入式、机器人、上位机工具、硬件测试工装等），直接从对应目录拷贝 `README.md`、`AGENTS.md` 和 `templates/`，即可获得统一的分层架构、安全红线、自动化验收流水线和跨会话交接规范。

## 目录结构

| 目录 | 适用场景 | 包含内容 |
|---|---|---|
| [`embedded/`](embedded/) | AT32 / STM32 / GD32 等 Cortex-M 单板与主从双板嵌入式项目 | 4 层硬件无关架构模板、5 大工程模式、PC 回放 + Keil 一键验收规范、嵌入式 `AGENTS.md` 模板 |
| [`robot/`](robot/) | 机器人上下位机协同、ROS2 / 运控 / 导航 / 感知项目 | 感知-决策-规划-控制-硬件桥分层架构、仿真先行与实机安全红线、机器人 `AGENTS.md` 模板 |
| [`host-tools/`](host-tools/) | 上位机监控、串口/Modbus/CAN 调试脚本、自动化测试与报表生成 | PC 回放与测试脚手架规范、日志留存规范、上位机 `AGENTS.md` 模板 |
| [`hardware/`](hardware/) | 原理图设计、4 层紧凑 PCB 制作、嘉立创官方 CLI 自动化绘图、BOM 归一与实板联调 | 硬件 `AGENTS.md`（原理图/PCB/CLI 分块）、原理图与 PCB 排版模版、`lceda-pro` CLI 避坑手册、联调与工装核对清单 |
| [`templates/`](templates/) | 任意工程项目通用过程文档 | `HANDOFF.template.md`（交接）、`ACCEPTANCE.template.md`（验收清单）、`DEBUG_POSTMORTEM.template.md`（排障复盘） |

## 新项目快速套用（3 步）

1. **选定领域模板**：按项目类型复制 `embedded/AGENTS.md` 或 `robot/AGENTS.md` 到新项目根目录，改名为 `AGENTS.md`，填好具体板型、接口与验证命令。
2. **拷贝过程文档**：从 `templates/` 复制 `HANDOFF.template.md`、`ACCEPTANCE.template.md` 到新项目根目录（重命名为 `HANDOFF.md`、`开发与验收清单.md`）。
3. **按分层建工程**：参照对应 `README.md` 的目录结构搭建 `core/`、`board/`、`host/`、`tests/`，优先跑通宿主机回归再上实板/实机。
