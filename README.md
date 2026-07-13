# MicroPython — 個人獨立分支版

此儲存庫是 [MicroPython](https://github.com/micropython/micropython) v1.28.0（2026-04-06）的一個 fork，目標是作為獨立維護的版本。

MicroPython 是 Python 3.x 在微控制器與嵌入式系統上的精實實作，完整支援 Python 3.4 語法及 `async`/`await` 等進階功能，並提供 GPIO、I2C、SPI、PWM、藍牙、USB 等硬體操控模組。

支援超過 20 種平台，包含 ESP32、RP2040、STM32 等主流微控制器，以及 Unix、Windows 桌面環境。

## 如何使用

```bash
# 1. 編譯跨平台編譯器
cd mpy-cross && make -j$(nproc)

# 2. 以 Unix 埠為例，編譯 MicroPython
cd ../ports/unix && make submodules && make -j$(nproc)

# 3. 執行程式
./build-standard/micropython
```

執行後會進入 MicroPython 的 REPL 互動環境，可直接輸入 Python 指令：

```
MicroPython v1.28.0 on 2026-04-06; linux [GCC 14.2.1] version
Use Ctrl-D to exit, Ctrl-E for paste mode
>>> print("Hello MicroPython!")
Hello MicroPython!
>>> import machine
>>> machine.Pin(0, machine.Pin.OUT).value(1)
```

也可直接執行 Python 腳本：

```bash
./build-standard/micropython your_script.py
```

其他微控制器埠（如 ESP32、RP2040）需額外安裝對應工具鏈並燒錄至開發板，詳見上游文件。

## 原始 README

原始上游 README（含中文翻譯）請參閱 [`README_original.md`](README_original.md)。
