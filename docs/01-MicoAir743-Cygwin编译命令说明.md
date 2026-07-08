# 01-MicoAir743 Cygwin 编译命令说明

本文说明如何在 Windows + Cygwin 环境下编译 ArduPilot 的 MicoAir743 固件，并解释常用编译命令中每一行的含义。

注意：仓库中的实际板卡名称是 `MicoAir743`，不是 `MicroAir743`。ReleaseNotes 中可能出现过 `MicroAir743` 的历史写法，但 waf 编译时必须使用 `MicoAir743`。

## 1. 编译环境

当前推荐在 VS Code 中打开 Cygwin 终端，然后进入 ArduPilot 仓库根目录：

```bash
cd /cygdrive/d/89-ad/ardupilot
```

Windows 路径：

```text
D:\89-ad\ardupilot
```

在 Cygwin 中对应为：

```text
/cygdrive/d/89-ad/ardupilot
```

## 2. 一次性环境变量

如果 Cygwin 终端中还没有配置好 Python UTF-8 和 ARM 工具链路径，需要先执行：

```bash
export PYTHONUTF8=1
export PATH="$(cygpath -u 'C:\Program Files (x86)\Arm GNU Toolchain arm-none-eabi\12.2 mpacbti-rel1\bin'):$PATH"
```

这两行不是 ArduPilot 的编译逻辑本身，而是为当前 Windows/Cygwin 环境补齐必要条件。

### 2.1 `export PYTHONUTF8=1`

作用：强制 Python 使用 UTF-8 模式。

在中文 Windows 环境中，Python 有时会按 GBK 编码读取文本文件。ArduPilot 的部分 hwdef 文件、注释或生成流程中可能包含非 GBK 字符，如果 Python 使用 GBK 读取，就可能出现类似错误：

```text
UnicodeDecodeError: 'gbk' codec can't decode byte ...
```

设置：

```bash
export PYTHONUTF8=1
```

之后，waf 配置阶段会按 UTF-8 处理文本，避免这类编码问题。

### 2.2 `export PATH=...`

作用：把 ARM 交叉编译器加入当前 shell 的搜索路径。

MicoAir743 使用 STM32H743 MCU，目标平台是 ARM Cortex-M，并不是 Windows 本机程序。因此编译时需要 ARM 交叉编译工具链，例如：

```text
arm-none-eabi-gcc
arm-none-eabi-g++
arm-none-eabi-objcopy
arm-none-eabi-size
arm-none-eabi-ar
```

本机工具链路径为：

```text
C:\Program Files (x86)\Arm GNU Toolchain arm-none-eabi\12.2 mpacbti-rel1\bin
```

Cygwin 使用类 Unix 路径格式，所以通过 `cygpath -u` 把 Windows 路径转换成 Cygwin 路径：

```bash
cygpath -u 'C:\Program Files (x86)\Arm GNU Toolchain arm-none-eabi\12.2 mpacbti-rel1\bin'
```

然后加到 `PATH` 最前面：

```bash
export PATH="$(cygpath -u 'C:\Program Files (x86)\Arm GNU Toolchain arm-none-eabi\12.2 mpacbti-rel1\bin'):$PATH"
```

可以用下面命令确认工具链是否可用：

```bash
which arm-none-eabi-gcc
arm-none-eabi-gcc --version
```

## 3. 编译 MicoAir743 Copter 固件

完整命令：

```bash
cd /cygdrive/d/89-ad/ardupilot
export PYTHONUTF8=1
export PATH="$(cygpath -u 'C:\Program Files (x86)\Arm GNU Toolchain arm-none-eabi\12.2 mpacbti-rel1\bin'):$PATH"

python3.12 ./waf configure --board MicoAir743
python3.12 ./waf copter
```

编译成功后，固件产物位于：

```text
build/MicoAir743/bin/
```

常见输出文件：

```text
arducopter
arducopter.apj
arducopter.bin
arducopter_with_bl.hex
```

其中：

```text
arducopter.apj
```

通常是地面站刷机常用的固件包。

```text
arducopter.bin
```

是裸二进制固件。

```text
arducopter_with_bl.hex
```

是带 bootloader 的 hex 文件。

```text
arducopter
```

是 ELF 文件，适合调试和查看符号。

## 4. 编译 MicoAir743 Plane 固件

如果要编译固定翼 `ArduPlane` 固件，把最后一行换成 `plane`：

```bash
cd /cygdrive/d/89-ad/ardupilot
export PYTHONUTF8=1
export PATH="$(cygpath -u 'C:\Program Files (x86)\Arm GNU Toolchain arm-none-eabi\12.2 mpacbti-rel1\bin'):$PATH"

python3.12 ./waf configure --board MicoAir743
python3.12 ./waf plane
```

编译成功后，产物同样位于：

```text
build/MicoAir743/bin/
```

常见输出文件：

```text
arduplane
arduplane.apj
arduplane.bin
arduplane_with_bl.hex
```

## 5. 每条 waf 命令的含义

### 5.1 `python3.12 ./waf configure --board MicoAir743`

这是配置阶段。

它会执行以下工作：

```text
1. 读取仓库根目录的 wscript。
2. 设置当前目标板为 MicoAir743。
3. 检查 Python 版本。
4. 检查 ARM 编译器、make、git、objcopy、size 等工具。
5. 读取 libraries/AP_HAL_ChibiOS/hwdef/MicoAir743/hwdef.dat。
6. 生成 build/MicoAir743/hwdef.h。
7. 生成链接脚本 ldscript.ld。
8. 处理 defaults.parm。
9. 设置 MCU、Flash、RAM、UART、PWM、I2C、SPI、CAN 等板级配置。
10. 准备 build/MicoAir743 构建目录。
```

`--board MicoAir743` 对应的板级配置目录是：

```text
libraries/AP_HAL_ChibiOS/hwdef/MicoAir743/
```

主硬件定义文件是：

```text
libraries/AP_HAL_ChibiOS/hwdef/MicoAir743/hwdef.dat
```

配置后会生成：

```text
build/MicoAir743/hwdef.h
```

### 5.2 `python3.12 ./waf copter`

这是实际编译 Copter 固件。

它会编译：

```text
ArduCopter/                         多旋翼应用层代码
libraries/                          通用库和驱动
libraries/AP_HAL_ChibiOS/           ChibiOS 硬件抽象层
modules/ChibiOS/                    ChibiOS RTOS
modules/mavlink/                    MAVLink 代码生成与协议头
modules/DroneCAN/                   DroneCAN 代码生成
```

最后生成：

```text
build/MicoAir743/bin/arducopter.apj
build/MicoAir743/bin/arducopter.bin
build/MicoAir743/bin/arducopter_with_bl.hex
```

### 5.3 `python3.12 ./waf plane`

这是实际编译 Plane 固件。

它与 `copter` 的区别是应用层目标不同：

```text
python3.12 ./waf copter  -> 编译 ArduCopter/
python3.12 ./waf plane   -> 编译 ArduPlane/
```

底层 HAL、驱动、板级配置仍然来自同一个 `MicoAir743` board 配置。

## 6. 日常是否每次都要执行完整命令

不需要。

如果已经配置过同一块板，并且没有更换 board、没有修改 hwdef、没有清理 build 目录，日常改代码后通常只需要执行：

```bash
cd /cygdrive/d/89-ad/ardupilot
python3.12 ./waf copter
```

或者：

```bash
cd /cygdrive/d/89-ad/ardupilot
python3.12 ./waf plane
```

以下情况建议重新执行 configure：

```text
1. 更换目标板，例如 MicoAir743 -> MicoAir743v2。
2. 修改了 hwdef.dat 或 hwdef-bl.dat。
3. 修改了构建选项。
4. 清理过 build 目录。
5. 更换了工具链或 Python 环境。
6. waf 提示需要重新 configure。
```

## 7. 避免每次手动 export

可以把环境变量写入 Cygwin 的 `~/.bashrc`：

```bash
cat >> ~/.bashrc <<'EOF'

export PYTHONUTF8=1
export PATH="$(cygpath -u 'C:\Program Files (x86)\Arm GNU Toolchain arm-none-eabi\12.2 mpacbti-rel1\bin'):$PATH"
EOF
```

重新打开 Cygwin 终端后，只需要：

```bash
cd /cygdrive/d/89-ad/ardupilot
python3.12 ./waf configure --board MicoAir743
python3.12 ./waf copter
```

同一块板第二次以后通常可以简化为：

```bash
cd /cygdrive/d/89-ad/ardupilot
python3.12 ./waf copter
```

## 8. 为什么不是直接 make

ArduPilot 的主构建系统是 waf，不是传统 Makefile。

仓库根目录虽然存在 `Makefile`，但完整固件构建的主入口不是直接 `make`，而是：

```bash
./waf configure --board ...
./waf copter
./waf plane
```

waf 在 ArduPilot 中负责：

```text
1. 根据 --board 选择板级配置。
2. 解析 hwdef.dat。
3. 自动生成 hwdef.h、链接脚本、ROMFS 嵌入文件。
4. 生成 MAVLink 头文件。
5. 生成 DroneCAN 代码。
6. 管理不同 vehicle target，例如 copter、plane、rover、sub。
7. 管理 SITL、Linux、ChibiOS、AP_Periph 等不同平台。
8. 处理 bootloader、上传、固件格式 apj/bin/hex。
9. 维护 build/<board>/ 独立构建目录。
10. 生成 compile_commands.json 和构建摘要。
```

也就是说，`make` 更像执行已有编译规则，而 ArduPilot 需要先根据板卡、飞行器类型和平台自动生成大量构建规则。这个角色由 waf 完成。

ChibiOS 等底层模块在内部可能会间接用到 make，但用户入口仍然是 waf。

## 9. 为什么不是 scons

SCons 是另一种构建系统，PX4 等项目中更常见。

ArduPilot 项目选择的是 waf，因此日常命令是：

```bash
./waf configure --board MicoAir743
./waf copter
```

而不是：

```bash
scons
```

这不是本机环境问题，而是项目本身的构建系统设计。

## 10. 为什么写成 `python3.12 ./waf`

在 Cygwin 终端中，通常也可以尝试：

```bash
./waf configure --board MicoAir743
./waf copter
```

本文使用：

```bash
python3.12 ./waf ...
```

是为了明确使用 Cygwin 的 Python 3.12，避免误调用 Windows Python。

之前在纯 PowerShell/Windows Python 中运行 waf 时，可能出现：

```text
FileNotFoundError: /dev/null
```

这是因为 Windows Python 没有 POSIX 风格的 `/dev/null`。Cygwin Python 具备该环境，所以在 Cygwin 中使用 `python3.12 ./waf` 更稳。

可以用下面命令确认当前 Python：

```bash
which python3.12
python3.12 --version
```

## 11. 常用 target

同一个 board 可以编译不同飞行器固件：

```bash
python3.12 ./waf copter
python3.12 ./waf plane
python3.12 ./waf rover
python3.12 ./waf sub
python3.12 ./waf heli
python3.12 ./waf blimp
python3.12 ./waf antennatracker
python3.12 ./waf bootloader
```

常见用法：

```bash
python3.12 ./waf configure --board MicoAir743
python3.12 ./waf copter
```

或：

```bash
python3.12 ./waf configure --board MicoAir743
python3.12 ./waf plane
```

## 12. 快速检查

检查 Cygwin Python：

```bash
python3.12 --version
```

检查 ARM 编译器：

```bash
which arm-none-eabi-gcc
arm-none-eabi-gcc --version
```

检查当前 board 构建目录：

```bash
ls build/MicoAir743
```

检查固件输出：

```bash
ls build/MicoAir743/bin
```

## 13. 推荐日常流程

第一次编译 Copter：

```bash
cd /cygdrive/d/89-ad/ardupilot
python3.12 ./waf configure --board MicoAir743
python3.12 ./waf copter
```

之后重复编译 Copter：

```bash
cd /cygdrive/d/89-ad/ardupilot
python3.12 ./waf copter
```

第一次编译 Plane：

```bash
cd /cygdrive/d/89-ad/ardupilot
python3.12 ./waf configure --board MicoAir743
python3.12 ./waf plane
```

切换到其他 MicoAir 板卡，例如 `MicoAir743v2`：

```bash
cd /cygdrive/d/89-ad/ardupilot
python3.12 ./waf configure --board MicoAir743v2
python3.12 ./waf copter
```

