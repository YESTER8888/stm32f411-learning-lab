# 单课学习流程

每节课都完成“目标 → 复做 → 验证 → 记录 → 提交”的闭环。

## 1. 定义目标

先建立学习 Issue，写明章节、硬件、目标和可以观察的验收结果。不要只写“看完视频”。

## 2. 观看与记录

第一次观看只记录关键配置、不理解的概念，以及教程硬件和自己硬件的差异。

## 3. 脱离视频复做

优先自己配置 CubeMX 和编写代码，卡住时再回看或与上游例程比较。不要直接复制完整工程。

## 4. 验证

至少保留一种证据：串口日志、调试截图、示波器/逻辑分析仪结果、屏幕照片或短视频。

## 5. 整理

实验目录至少包含 README，说明目标、硬件、配置、关键代码、运行结果和踩坑。`.ioc`、源码和工程配置应提交，编译缓存不提交。

## 6. Git 记录

验证完成后检查变更、更新 `PROGRESS.md`，再提交。例如：

```text
feat(gpio): complete LED and key input lab
feat(usart): add interrupt-driven echo demo
docs(timer): record PWM frequency calculation
```

