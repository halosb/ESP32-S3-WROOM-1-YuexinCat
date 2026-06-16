# ESP32-S3 SSD1309 OLED 月薪猫 🐱

一个基于 **ESP32-S3** 微控制器的 **1.54 寸 SSD1309 OLED** 月薪猫 通过 I2C 接口驱动 OLED 屏幕，循环播放 30 帧 64×64 像素的动画，让可爱的猫咪在你的桌面上活起来！

## ✨ 功能特点

- **30 帧动画**：流畅的动画循环播放
- **SSD1309 OLED 驱动**：纯软件实现，无需额外库依赖
- **1.54 寸 128×64 显示屏**：点阵式 OLED，高对比度显示
- **ESP32-S3 主控**：低功耗、高性能，支持 Arduino 框架
- **I2C 高速通信**：1MHz 时钟速率，确保画面流畅
- **免额外库**：仅依赖 Arduino 标准库（Wire.h）

## 🛠️ 硬件接线

| OLED 引脚 | 连接目标 |
|-----------|----------|
| VCC       | 3.3V     |
| GND       | GND      |
| SCL       | GPIO 5   |
| SDA       | GPIO 4   |
| 地址      | 0x3C     |

> 如果使用其他 ESP32 开发板，可自行修改 `OLED_SDA_PIN` 和 `OLED_SCL_PIN` 引脚定义。

## 🔧 开发环境

- **主控芯片**：ESP32-S3
- **开发框架**：Arduino (ESP32 Arduino Core)
- **所需库**：仅 `Wire.h`（Arduino 内置库）
- **OLED 驱动 IC**：SSD1309（兼容 SSD1306 指令集）

### 在 PlatformIO 中使用

1. 创建新项目，选择 `ESP32-S3` 开发板
2. 将 `yxmiao.ino` 重命名为 `main.cpp`，放入 `src/` 目录
3. 修改 `platformio.ini`：
   ```ini
   [env:esp32-s3-devkitc-1]
   platform = espressif32
   board = esp32-s3-devkitc-1
   framework = arduino
   monitor_speed = 115200
   ```
4. 编译上传

### 在 Arduino IDE 中使用

1. 安装 [ESP32 Arduino Core](https://github.com/espressif/arduino-esp32)
2. 打开 `yxmiao.ino`
3. 选择开发板为 `ESP32S3 Dev Module`
4. 编译上传

## 📂 项目结构

```
yxmiao.ino
├── 引脚与屏幕参数定义
├── SSD1309 OLED 驱动层
│   ├── I2C 写回调函数
│   ├── OLED 初始化（寄存器配置）
│   ├── 清屏、光标设置
│   ├── 帧缓冲区发送
│   └── 画笔/画刷/位图绘制函数
├── 猫动画位图数据
│   └── 30 帧 64×64 像素位图数组
└── Arduino 主程序
    ├── setup() — I2C 与 OLED 初始化
    └── loop() — 动画循环刷新
```

## ⚙️ 工作原理

### 驱动层

项目从 STM32 Keil 工程移植而来，OLED 驱动使用 **页寻址模式 + I2C 合并事务** 策略：

- 将不同命令合并到一次 I2C 传输中，减少通信开销
- 每页（8 像素高）分两次传输（各 64 字节），配合页地址命令
- 采用 1MHz I2C 时钟，保证 16ms 帧间隔内完成整屏刷新

### 动画循环

在 `loop()` 中：

1. 清空帧缓冲区
2. 将当前帧的位图绘制到缓冲区
3. 通过 I2C 将缓冲区发送到 OLED
4. 帧序号递增（0 → 29 循环），延时 ~16ms（约 60fps）

> ⚠️ 受 I2C 传输速度限制，实际帧率低于 60fps。可通过提高 I2C 时钟或使用 SPI OLED 来提升。

## 🎨 自定义动画

`cat[]` 数组中存储了 30 帧 64×64 的位图数据（每帧 512 字节）。你可以：

1. **替换帧数据**：使用图像取模工具（如 PCtoLCD2002、Image2Lcd）将你的位图转为 C 数组
2. **修改帧数**：调整 `totalFrames` 的计算方式
3. **改变帧率**：修改 `delay(16)` 的参数
4. **改变位置**：修改 `OLED_SetCursor` 的 X/Y 坐标（当前居中显示在 128×64 屏幕中：X=32, Y=0）

## 🔌 移植说明

本项目最初基于 STM32 平台（Keil MDK）开发，移植到 ESP32-S3 时做了以下调整：

| 项目 | 原版（STM32） | 移植版（ESP32-S3） |
|------|-------------|-------------------|
| MCU | STM32 | ESP32-S3 |
| 框架 | Keil + HAL | Arduino |
| OLED 驱动 | SSD1306 | SSD1309（适配寄存器） |
| I2C 实现 | HAL_I2C | Wire 库 |
| 屏幕尺寸 | 128×64 | 128×64 |

## 📜 开源协议

本项目基于 **MIT 协议** 开源，你可以自由使用、修改和分发。

## 🙏 致谢

- 原项目来自 [哔哩哔哩up主 数学小猫斯开源的STM32 Keil 工程](https://www.bilibili.com/video/BV1ciEr6vEep?vd_source=4af8d213d37bc7c70de690486c925f91)，感谢原作者的开源精神
- ESP32 Arduino Core 贡献者
- 所有开源社区的朋友们

---

**开源让世界更美好** 🌟
