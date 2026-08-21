# 01 - CubeMX 最小工程

## 目标

不复制完整例程，自己使用 STM32CubeMX 创建 STM32F411RET6 HAL 工程，并理解生成工程的最小组成。

## 配置检查

- MCU 选择 `STM32F411RET6`
- 根据实际原理图选择外部或内部时钟源，不凭教程截图猜测
- 启用 Serial Wire 调试，保留 PA13 / PA14
- 裸机阶段可以使用 SysTick 作为 HAL timebase
- 如果使用 FryPi，按对应版本原理图确认用户 LED 引脚
- 生成 Keil MDK-ARM 工程
- 保持生成代码时保留用户代码的选项

## 需要理解

- `HAL_Init()` 做了什么
- `SystemClock_Config()` 如何产生系统时钟
- `MX_GPIO_Init()` 在哪里开启端口时钟、设置模式和初始电平
- `while (1)` 与中断回调各自适合处理什么
- 哪些位置属于 CubeMX 用户代码区

## 验收

- [ ] 工程可从 `.ioc` 重新生成
- [ ] Keil 编译无错误
- [ ] ST-Link 可下载并进入 `main()`
- [ ] 修改一个可观察行为后重新编译、下载、运行成功

