# STM32F411 Learning Lab

这是我的 STM32F411RET6 学习仓库。

学习路径以 FryPi 的 STM32F411 基础教程为主线，以 OV-Watch 为后续综合项目参考：先完成开发板验证、CubeMX、GPIO、串口、定时器、PWM、ADC、SPI 和 LCD，再学习 FreeRTOS、LVGL，最后阅读和拆解 OV-Watch 的工程架构。

> 当前重点是 STM32F411RET6 基础，不直接从 FreeRTOS 或 LVGL 开始。

## 当前进度

| 阶段 | 状态 |
| --- | --- |
| 建立仓库和学习路线 | 已完成 |
| 开发环境与开发板上机测试 | 待开始 |
| CubeMX 最小工程 | 待开始 |
| GPIO | 待开始 |
| USART / TIMER / PWM / ADC / SPI / LCD | 待开始 |
| FreeRTOS | 基础阶段完成后开始 |
| LVGL 与 OV-Watch | FreeRTOS 阶段完成后开始 |

## 仓库结构

```text
.
├── labs/                    # 按顺序保存独立实验
│   ├── 00-board-test/       # 开发环境与上机测试
│   ├── 01-cubemx-template/  # CubeMX 最小工程
│   └── 02-gpio-exti/        # GPIO 与外部中断
├── projects/ov-watch/       # 后续综合项目
├── references/              # 上游资料与来源记录
├── docs/                    # 路线、学习流程和记录模板
├── PROGRESS.md              # 可验收的学习进度
└── README.md
```

每个实验目录最终应包含：

- 可重新生成的 `.ioc` 文件
- Keil 工程文件与源码
- 实验说明、关键配置和运行现象
- 遇到的问题、原因和解决办法

构建产物不提交到仓库。

## 学习原则

1. 每次只学习一个新概念，确保现象可观察。
2. 先理解 CubeMX 生成的初始化代码，再修改用户代码区。
3. 每个实验保持独立可编译，避免后面的复杂工程污染基础实验。
4. 提交信息记录“完成了什么”和“验证结果”，不只记录文件变化。
5. 参考上游代码时注明来源，并遵守对应仓库的许可证。

## 下一步

从 [00 开发环境与上机测试](labs/00-board-test/README.md) 开始。硬件确认无误后，再创建 [01 CubeMX 最小工程](labs/01-cubemx-template/README.md)。

完整路线见 [学习路线](docs/roadmap.md)，资料入口见 [上游资料](references/sources.md)，完成情况记录在 [学习进度](PROGRESS.md)。
