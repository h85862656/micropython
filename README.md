# MicroPython — 個人獨立分支版

## 背景與動機

我一直對 MicroPython 有興趣，但上游官方版本迭代快速，且文件以英文為主。我希望擁有一個屬於自己的獨立分支，鎖定在 v1.28.0 這個穩定版本上，並以中文為主進行文件整理與後續修改，方便自己與其他中文開發者閱讀與使用。

## 做法

1. **克隆指定的上游版本** — 將 MicroPython v1.28.0（2026-04-06）完整 clone 至本地。
2. **建立備份** — 將原始英文 README 保留為 [`README_original.md`](README_original.md)，並逐段附上中文翻譯，便於對照。
3. **改寫中文 README** — 重新編寫 `README.md`，加入使用說明、建置步驟、REPL 操作範例，以及本份背景說明。
4. **推送至 GitHub** — 上傳至個人遠端儲存库 `h85862656/micropython`，作為後續開發的起點。

## 目標

- 鎖定 v1.28.0 為基礎，不盲目追上新版。
- 以中文文件為核心，降低閱讀門檻。
- 保留完整上游歷史與備份，可隨時回溯。

## 什麼是 MicroPython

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
