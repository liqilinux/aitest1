# GD32L233R-EVAL SLCD 显示使用说明

## 功能
本示例实现了在 GD32L233R-EVAL 评估板板载 SLCD 上循环显示数字 `1` 到 `10`。

## 工作方式
- 使用 SLCD 外设驱动板载液晶显示
- 使用 SysTick 定时器产生 1ms 时基
- 通过中断驱动状态机，每 1 秒更新一次显示内容
- 避免阻塞式 `while(1)` 死循环，主循环采用 `__WFI()` 进入低功耗等待

## 关键文件
- `src/main.c`：应用入口，负责初始化和状态机调度
- `src/slcd_seg.c` / `src/slcd_seg.h`：SLCD 段显示驱动，实现数字字符写入
- `src/systick.c` / `src/systick.h`：SysTick 定时器配置

## 显示效果
每秒一次，循环显示：
```
1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8 -> 9 -> 10 -> 1 -> ...
```

## 构建说明
请使用 `Makefile` 编译，需提供 GD32L23x 标准固件库头文件和链接脚本路径。

示例：
```bash
make SDK_PATH=/path/to/GD32L23x_StdPeriph_Driver
```
