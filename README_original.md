[![Unix CI badge](https://github.com/micropython/micropython/actions/workflows/ports_unix.yml/badge.svg)](https://github.com/micropython/micropython/actions?query=branch%3Amaster+event%3Apush) [![STM32 CI badge](https://github.com/micropython/micropython/actions/workflows/ports_stm32.yml/badge.svg)](https://github.com/micropython/micropython/actions?query=branch%3Amaster+event%3Apush) [![Docs CI badge](https://github.com/micropython/micropython/actions/workflows/docs.yml/badge.svg)](https://docs.micropython.org/) [![codecov](https://codecov.io/gh/micropython/micropython/branch/master/graph/badge.svg?token=I92PfD05sD)](https://codecov.io/gh/micropython/micropython)

The MicroPython project
=======================
MicroPython 專案
===============

<p align="center">
  <img src="https://raw.githubusercontent.com/micropython/micropython/master/logo/upython-with-micro.jpg" alt="MicroPython Logo"/>
</p>

This is the MicroPython project, an implementation of Python 3.x for
microcontrollers, embedded systems and other constrained platforms.
You can find the official website at [micropython.org](http://www.micropython.org).

這是 MicroPython 專案，一套針對微控制器、嵌入式系統及其他受限平台所實作的 Python 3.x。
官方網站：[micropython.org](http://www.micropython.org)。

MicroPython implements the entire Python 3.4 syntax (including exceptions,
`with`, `yield from`, etc., and additionally `async`/`await` keywords from
Python 3.5 and some select features from later versions). The following core
datatypes are provided: `str`(including basic Unicode support), `bytes`,
`bytearray`, `tuple`, `list`, `dict`, `set`, `frozenset`, `array.array`,
`collections.namedtuple`, classes and instances. Builtin modules include
`os`, `sys`, `time`, `re`, and `struct`, etc. Some ports have support for
`_thread` module (multithreading), `socket` and `ssl` for networking, and
`asyncio`. Note that only a subset of Python 3 functionality is implemented
for the data types and modules.

MicroPython 實作了完整的 Python 3.4 語法（包含例外處理、`with`、`yield from` 等），以及 Python 3.5 的 `async`/`await` 關鍵字和後續版本的部份精選功能。提供以下核心資料型別：`str`（含基本 Unicode 支援）、`bytes`、`bytearray`、`tuple`、`list`、`dict`、`set`、`frozenset`、`array.array`、`collections.namedtuple`、類別與實例。內建模組包含 `os`、`sys`、`time`、`re`、`struct` 等。部份移植版本支援 `_thread` 多執行緒模組、`socket` 與 `ssl` 網路功能，以及 `asyncio`。請注意，資料型別與模組僅實作了 Python 3 功能的子集。

MicroPython can execute scripts in textual source form (.py files) or from
precompiled bytecode (.mpy files), in both cases either from an on-device
filesystem or "frozen" into the MicroPython executable.

MicroPython 可以執行文字格式的原始碼腳本（.py 檔案）或預先編譯的位元組碼（.mpy 檔案），兩者均可從裝置上的檔案系統載入，或「冷凍」進 MicroPython 可執行檔中。

MicroPython also provides a set of MicroPython-specific modules to access
hardware-specific functionality and peripherals such as GPIO, Timers, ADC,
DAC, PWM, SPI, I2C, CAN, Bluetooth, and USB.

MicroPython 亦提供一組專屬模組，用於存取硬體特定功能與週邊裝置，例如 GPIO、計時器、ADC、DAC、PWM、SPI、I2C、CAN、藍牙及 USB。

Getting started
---------------
快速入門
--------

See the [online documentation](https://docs.micropython.org/) for the API
reference and information about using MicroPython and information about how
it is implemented.

請參閱[線上文件](https://docs.micropython.org/)以取得 API 參考、使用 MicroPython 的相關資訊，以及其實作方式的說明。

We use [GitHub Discussions](https://github.com/micropython/micropython/discussions)
as our forum, and [Discord](https://discord.gg/RB8HZSAExQ) for chat. These
are great places to ask questions and advice from the community or to discuss your
MicroPython-based projects.

我們使用 [GitHub Discussions](https://github.com/micropython/micropython/discussions) 做為論壇，並使用 [Discord](https://discord.gg/RB8HZSAExQ) 進行即時聊天。這些是向社群提問、尋求建議或討論 MicroPython 專案的絕佳場所。

For bugs and feature requests, please [raise an issue](https://github.com/micropython/micropython/issues/new/choose)
and follow the templates there.

如有錯誤回報或功能請求，請[提交 issue](https://github.com/micropython/micropython/issues/new/choose) 並依照其中的範本填寫。

For information about the [MicroPython pyboard](https://store.micropython.org/pyb-features),
the officially supported board from the
[original Kickstarter campaign](https://www.kickstarter.com/projects/214379695/micro-python-python-for-microcontrollers),
see the [schematics and pinouts](http://github.com/micropython/pyboard) and
[documentation](https://docs.micropython.org/en/latest/pyboard/quickref.html).

關於 [MicroPython pyboard](https://store.micropython.org/pyb-features)（來自[原始 Kickstarter 募資活動](https://www.kickstarter.com/projects/214379695/micro-python-python-for-microcontrollers)的官方支援開發板）的資訊，請參閱[電路圖與接腳定義](http://github.com/micropython/pyboard)及[文件](https://docs.micropython.org/en/latest/pyboard/quickref.html)。

MicroPython design values
-------------------------
MicroPython 設計原則
--------------------

"Perfection is achieved, not when there is nothing more to add, but when there
is nothing left to take away." ―- Antoine de Saint-Exupéry.

「完美並非無可增添，而是無可刪減。」——安東尼·德·聖-修伯里

For its design and implementation, MicroPython aims to follow a set of values.
Although not a strict set of rules, these values and principles serve as a
useful guide for new and seasoned contributors, as well as maintainers.

MicroPython 在設計與實作上遵循一套價值觀。雖然並非嚴格規則，但這些價值與原則為新進與資深貢獻者及維護者提供了有用的指引。

MicroPython is at heart a combination of "Micro" and "Python": it's about
resource constrained systems running the Python programming language.  Both of
these concepts balance off against each other in all parts of MicroPython's
design and implementation.

MicroPython 本質上是「Micro」與「Python」的結合：讓資源受限的系統能夠執行 Python 程式語言。這兩個概念在 MicroPython 的所有設計與實作中相互平衡。

The key concepts that focus the development of MicroPython are:
- Minimalism: do lots with little.
- Efficiency: engineering, build, execution, storage, power consumption.
- Consistency: the whole system feels like it was designed at once.

MicroPython 開發的核心概念如下：
- 極簡：以少量資源完成許多工作。
- 高效：工程、建置、執行、儲存、功耗各方面皆追求效率。
- 一致：整體系統感覺像是一次設計完成的。

When using MicroPython, the Python language is used as the human interface to a
system, giving fine control over the entities attached to that system.
In a hardware setting, MicroPython aims to give the user a bare-metal feeling:
one should feel like they have complete control over the system, with very
little between the programmer and the physical world.

使用 MicroPython 時，Python 語言被用作系統的人機介面，讓使用者能夠精細控制連接到系統的各種實體。在硬體環境中，MicroPython 旨在提供接近底層的操作體驗：讓使用者感覺對系統擁有完全的控制權，程式設計師與物理世界之間幾乎沒有隔閡。

MicroPython recognises that systems can be very complex.  The existing Python
libraries in combination with the MicroPython-specific libraries provide a
user-friendly way to harness the complexity of a system.

MicroPython 認知到系統可能非常複雜。現有的 Python 程式庫與 MicroPython 專屬程式庫相結合，提供了一種使用者友善的方式來駕馭系統的複雜性。

Python language compatibility is very important to MicroPython, and at first
glance MicroPython should look just like regular Python.  In the first instance,
most Python scripts should run unchanged on MicroPython, even on devices with very
tight resources.  Beyond that, there are ways to extend MicroPython if needed to
better match Python.  The provided built-in modules are an efficient subset of
the corresponding Python ones, without duplication of functionality, and allow
extension in Python if needed.

Python 語言相容性對 MicroPython 非常重要，乍看之下 MicroPython 應該與標準 Python 別無二致。大多數 Python 腳本應可在 MicroPython 上直接執行無需修改，即使在資源非常有限的裝置上也是如此。此外，如有需要，還可以擴展 MicroPython 以更好地貼近 Python。所提供的內建模組是對應 Python 模組的高效子集，不重複功能，並允許在必要時以 Python 進行擴展。

Contributing
------------
貢獻
----

MicroPython is an open-source project and welcomes contributions. To be
productive, please be sure to follow the
[Contributors' Guidelines](https://github.com/micropython/micropython/wiki/ContributorGuidelines)
and the [Code Conventions](https://github.com/micropython/micropython/blob/master/CODECONVENTIONS.md).
Note that MicroPython is licenced under the MIT license, and all contributions
should follow this license.

MicroPython 是開源專案，歡迎貢獻。為確保效率，請遵循[貢獻者指南](https://github.com/micropython/micropython/wiki/ContributorGuidelines)與[程式碼規範](https://github.com/micropython/micropython/blob/master/CODECONVENTIONS.md)。請注意 MicroPython 採用 MIT 授權，所有貢獻均應遵循此授權。

About this repository
---------------------
關於此儲存庫
------------

This repository contains the following components:

此儲存庫包含以下元件：

- [py/](py/) -- the core Python implementation, including compiler, runtime, and
  core library.
- [mpy-cross/](mpy-cross/) -- the MicroPython cross-compiler which is used to turn scripts
  into precompiled bytecode.
- [ports/](ports/) -- platform-specific code for the various ports and architectures that MicroPython runs on.
- [lib/](lib/) -- submodules for external dependencies.
- [tests/](tests/) -- test framework and test scripts.
- [docs/](docs/) -- user documentation in Sphinx reStructuredText format. This is used to generate the [online documentation](http://docs.micropython.org).
- [extmod/](extmod/) -- additional (non-core) modules implemented in C.
- [tools/](tools/) -- various tools, including the pyboard.py module.
- [examples/](examples/) -- a few example Python scripts.

- [py/](py/) -- 核心 Python 實作，包含編譯器、執行環境與核心程式庫。
- [mpy-cross/](mpy-cross/) -- MicroPython 交叉編譯器，用於將腳本轉換為預先編譯的位元組碼。
- [ports/](ports/) -- MicroPython 所支援各平台與架構的特定程式碼。
- [lib/](lib/) -- 外部相依性的子模組。
- [tests/](tests/) -- 測試框架與測試腳本。
- [docs/](docs/) -- 以 Sphinx reStructuredText 格式撰寫的使用者文件，用於產生[線上文件](http://docs.micropython.org)。
- [extmod/](extmod/) -- 以 C 實作的額外（非核心）模組。
- [tools/](tools/) -- 各種工具，包含 pyboard.py 模組。
- [examples/](examples/) -- 一些 Python 腳本範例。

"make" is used to build the components, or "gmake" on BSD-based systems.
You will also need bash, gcc, and Python 3.3+ available as the command `python3`.
Some ports (rp2 and esp32) additionally use CMake.

使用 `make` 建置元件（BSD 系統上使用 `gmake`）。同時需要 bash、gcc 以及命令 `python3` 可用的 Python 3.3+。部份移植版本（rp2 與 esp32）額外使用 CMake。

Supported platforms & architectures
-----------------------------------
支援的平台與架構
----------------

MicroPython runs on a wide range of microcontrollers, as well as on Unix-like
(including Linux, BSD, macOS, WSL) and Windows systems.

MicroPython 可在多種微控制器以及 Unix 類比（包含 Linux、BSD、macOS、WSL）與 Windows 系統上執行。

Microcontroller targets can be as small as 256kiB flash + 16kiB RAM, although
devices with at least 512kiB flash + 128kiB RAM allow a much more
full-featured experience.

微控制器目標可小至 256kiB 快閃記憶體 + 16kiB RAM，但具備至少 512kiB 快閃記憶體 + 128kiB RAM 的裝置可提供更完整的功能體驗。

The [Unix](ports/unix) and [Windows](ports/windows) ports allow both
development and testing of MicroPython itself, as well as providing
lightweight alternative to CPython on these platforms (in particular on
embedded Linux systems).

[Unix](ports/unix) 與 [Windows](ports/windows) 移植版本既可用於 MicroPython 本身的開發與測試，也可在此類平台上（特別是在嵌入式 Linux 系統上）提供 CPython 的輕量替代方案。

Over twenty different MicroPython ports are provided in this repository,
split across three
[MicroPython Support Tiers](https://docs.micropython.org/en/latest/develop/support_tiers.html).

此儲存庫提供超過二十種不同的 MicroPython 移植版本，分為三個[支援層級](https://docs.micropython.org/en/latest/develop/support_tiers.html)。

Tier 1 Ports
============
第一層移植版本（Tier 1）
========================

👑 Ports in [Tier 1](https://docs.micropython.org/en/latest/develop/support_tiers.html)
are mature and have the most active development, support and testing:

👑 [第一層](https://docs.micropython.org/en/latest/develop/support_tiers.html)的移植版本成熟穩定，擁有最活躍的開發、支援與測試：

| Port                     | Target                                                                                 | Quick Reference                                                      |
|--------------------------|----------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| [esp32](ports/esp32)*    | Espressif ESP32 SoCs (ESP32, ESP32S2, ESP32S3, ESP32C3, ESP32C6)                       | [here](https://docs.micropython.org/en/latest/esp32/quickref.html)   |
| [mimxrt](ports/mimxrt)   | NXP m.iMX RT                                                                           | [here](https://docs.micropython.org/en/latest/mimxrt/quickref.html)  |
| [rp2](ports/rp2)         | Raspberry Pi RP2040 and RP2350                                                         | [here](https://docs.micropython.org/en/latest/rp2/quickref.html)     |
| [samd](ports/samd)       | Microchip (formerly Atmel) SAMD21 and SAMD51                                           | [here](https://docs.micropython.org/en/latest/samd/quickref.html)    |
| [stm32](ports/stm32)     | STMicroelectronics STM32 MCUs (F0, F4, F7, G0, G4, H5, H7, L0, L1, L4, N6, WB, WL)     | [here](https://docs.micropython.org/en/latest/pyboard/quickref.html) |
| [unix](ports/unix)       | Linux, BSD, macOS, WSL                                                                 | [here](https://docs.micropython.org/en/latest/unix/quickref.html)    |
| [windows](ports/windows) | Microsoft Windows                                                                      | [here](https://docs.micropython.org/en/latest/unix/quickref.html)    |

An asterisk indicates that the port has ongoing financial support from the vendor.

星號表示該移植版本獲得供應商的持續財務支援。

Tier 2 Ports
============
第二層移植版本（Tier 2）
========================

✔ Ports in [Tier 2](https://docs.micropython.org/en/latest/develop/support_tiers.html)
are less mature and less actively developed and tested than Tier 1, but
still fully supported:

✔ [第二層](https://docs.micropython.org/en/latest/develop/support_tiers.html)的移植版本不如第一層成熟，開發與測試活躍度較低，但仍獲得完整支援：

| Port                             | Target                                                      | Quick Reference                                                         |
|----------------------------------|-------------------------------------------------------------|-------------------------------------------------------------------------|
| [alif](ports/alif)               | Alif Semiconductor Ensemble MCUs (E3, E7)                   |                                                                         |
| [embed](ports/embed)             | Generates a set of .c/.h files for embedding into a project |                                                                         |
| [nrf](ports/nrf)                 | Nordic Semiconductor nRF51 and nRF52                        |                                                                         |
| [renesas-ra](ports/renesas-ra)   | Renesas RA family                                           | [here](https://docs.micropython.org/en/latest/renesas-ra/quickref.html) |
| [webassembly](ports/webassembly) | Emscripten port targeting browsers and NodeJS               |                                                                         |
| [zephyr](ports/zephyr)           | Zephyr RTOS                                                 | [here](https://docs.micropython.org/en/latest/zephyr/quickref.html)     |

Tier 3 Ports
============
第三層移植版本（Tier 3）
========================

Ports in [Tier 3](https://docs.micropython.org/en/latest/develop/support_tiers.html)
are built in CI but not regularly tested by the MicroPython maintainers:

[第三層](https://docs.micropython.org/en/latest/develop/support_tiers.html)的移植版本會在 CI 中建置，但 MicroPython 維護者不會定期測試：

| Port                       | Target                                                            | Quick Reference                                                         |
|----------------------------|-------------------------------------------------------------------|-------------------------------------------------------------------------|
| [cc3200](ports/cc3200)     | Texas Instruments CC3200                                          | [For WiPy](https://docs.micropython.org/en/latest/wipy/quickref.html)   |
| [esp8266](ports/esp8266)   | Espressif ESP8266 SoC                                             | [here](https://docs.micropython.org/en/latest/esp8266/quickref.html)    |
| [pic16bit](ports/pic16bit) | Microchip PIC 16-bit                                              |                                                                         |
| [powerpc](ports/powerpc)   | IBM PowerPC (including Microwatt)                                 |                                                                         |

Additional Ports
================
額外移植版本
============

In addition to the above there is a Tier M containing ports that are used
primarily for maintenance, development and testing:

除了上述層級之外，還有一個 Tier M 層級，包含主要用於維護、開發與測試的移植版本：

- The ["bare-arm"](ports/bare-arm) port is an example of the absolute minimum
  configuration that still includes the compiler, and is used to keep track
  of the code size of the core runtime and VM.

- ["bare-arm"](ports/bare-arm) 移植版本展示了仍包含編譯器的絕對最小配置，用於追蹤核心執行環境與虛擬機器的程式碼大小。

- The ["minimal"](ports/minimal) port provides an example of a very basic
  MicroPython port and can be compiled as both a standalone Linux binary as
  well as for ARM Cortex-M4. Start with this if you want to port MicroPython
  to another microcontroller.

- ["minimal"](ports/minimal) 移植版本提供了一個非常基本的 MicroPython 移植範例，可以編譯為獨立的 Linux 二進位檔或 ARM Cortex-M4 的韌體。如果你想將 MicroPython 移植到其他微控制器，可以從此處開始。

- The [qemu](ports/qemu) port is a QEMU-based emulated target for Cortex-A,
  Cortex-M, RISC-V 32-bit and RISC-V 64-bit architectures.

- [qemu](ports/qemu) 移植版本是以 QEMU 為基礎的模擬目標，支援 Cortex-A、Cortex-M、RISC-V 32 位元與 RISC-V 64 位元架構。

The MicroPython cross-compiler, mpy-cross
-----------------------------------------
MicroPython 交叉編譯器 mpy-cross
-------------------------------

Most ports require the [MicroPython cross-compiler](mpy-cross) to be built
first.  This program, called mpy-cross, is used to pre-compile Python scripts
to .mpy files which can then be included (frozen) into the
firmware/executable for a port.  To build mpy-cross use:

大多數移植版本需要先建置 [MicroPython 交叉編譯器](mpy-cross)。這個名為 mpy-cross 的程式用於將 Python 腳本預先編譯為 .mpy 檔案，然後可以將其包含（冷凍）到移植版本的韌體或可執行檔中。建置 mpy-cross 的方法如下：

    $ cd mpy-cross
    $ make

External dependencies
---------------------
外部相依性
----------

The core MicroPython VM and runtime has no external dependencies, but a given
port might depend on third-party drivers or vendor HALs. This repository
includes [several submodules](lib/) linking to these external dependencies.
Before compiling a given port, use

MicroPython 核心虛擬機器與執行環境沒有外部相依性，但特定的移植版本可能依賴第三方驅動程式或廠商 HAL。此儲存庫包含[數個子模組](lib/)連結這些外部相依性。在編譯特定移植版本前，請執行：

    $ cd ports/name
    $ make submodules

to ensure that all required submodules are initialised.

以確保所有必要的子模組都已初始化。
