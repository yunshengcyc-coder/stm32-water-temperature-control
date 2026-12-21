# 把 user_app.c 集成到 CubeMX 工程

完整工程 `project/STM32F103_WaterTemp_KeilProject.zip` 已经包含 `Src/user_app.c` 和 `Inc/user_app.h`，一般不需要再做下面的步骤。这个文件留给需要从 CubeMX 重新生成工程的情况。

## 文件位置

```text
user_app.c  ->  Src/
user_app.h  ->  Inc/
```

Keil 工程里的分组是 `Application/User`，右键 → Add Existing Files to Group，选择 `Src/user_app.c`。

## main.c 只保留这些调用

```c
/* USER CODE BEGIN Includes */
#include "user_app.h"
#include <stdio.h>
/* USER CODE END Includes */

/* USER CODE BEGIN 2 */
APP_Init();
/* USER CODE END 2 */

/* USER CODE BEGIN 3 */
APP_Loop();
/* USER CODE END 3 */

/* USER CODE BEGIN 4 */
int fputc(int ch, FILE *f)
{
  HAL_UART_Transmit(&huart1, (uint8_t *)&ch, 1, 100);
  return ch;
}
/* USER CODE END 4 */
```

把之前用于分步测试的 DS18B20 / LCD / 数码管 / 继电器循环删掉，避免两套代码同时操作总线。

## CubeMX 配置

- 时钟：HSE 8 MHz 晶振，PLL ×9，HCLK 72 MHz。
- USART1：Asynchronous，115200-8-N-1（printf 和串口曲线用）。
- PC13：GPIO_Output（板载灯，可选）。
- 其它 GPIO 不用在 CubeMX 里配；`user_app.c` 的 `gpio_setup()` 会打开 GPIOA / GPIOB / GPIOC 时钟并配置引脚。

## Keil 选项

- Options for Target → Target → 勾选 **Use MicroLIB**。
- 下载器：ST-Link，SWD；按需设置 Reset and Run。
- 工程目标：STM32F103C8。

## 上电前

1. 5 V / 3.3 V 对地不短路；
2. 继电器跳线在 H 档（高电平触发）；
3. 220 V 部分有人值守、带漏电保护，电热管完全浸入水中；
4. 先只接 LED / 假负载测试，确认继电器逻辑后再接加热管。
