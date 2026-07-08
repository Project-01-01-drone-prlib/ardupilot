# 02-waf、Python、wscript 与构建系统关系说明

本文说明 ArduPilot 中 `waf`、`Python`、`wscript`、`make`、`scons`、`cmake` 之间的关系，并解释为什么 ArduPilot 编译 MicoAir743 这类固件时使用：

```bash
python3.12 ./waf configure --board MicoAir743
python3.12 ./waf copter
```

而不是直接使用：

```bash
make
scons
cmake
```

## 1. 总体关系

可以先用一句话理解：

```text
Python 是运行环境。
waf 是用 Python 写的构建系统。
wscript 是 ArduPilot 写给 waf 的构建说明书。
make、scons、cmake 是其他构建系统或构建配置工具。
arm-none-eabi-gcc/g++ 才是真正编译 C/C++ 固件的编译器。
```

ArduPilot 的 ChibiOS 固件构建链路大致是：

```text
用户输入命令
  ↓
Cygwin bash
  ↓
python3.12
  ↓
./waf
  ↓
wscript
  ↓
Tools/ardupilotwaf/*
  ↓
解析 libraries/AP_HAL_ChibiOS/hwdef/<board>/hwdef.dat
  ↓
生成 build/<board>/hwdef.h、ldscript.ld 等文件
  ↓
调用 arm-none-eabi-gcc / arm-none-eabi-g++
  ↓
编译 ArduCopter / ArduPlane / libraries / ChibiOS
  ↓
生成 .apj / .bin / .hex 固件
```

对于 MicoAir743 Copter，完整链路就是：

```text
python3.12 ./waf configure --board MicoAir743
  ↓
读取 MicoAir743/hwdef.dat
  ↓
生成 build/MicoAir743/hwdef.h 等配置文件

python3.12 ./waf copter
  ↓
编译 ArduCopter 固件
  ↓
输出 build/MicoAir743/bin/arducopter.apj
```

## 2. Python 和 waf 的关系

`waf` 本质上是一个 Python 程序。

ArduPilot 根目录中有这个文件：

```text
waf
```

当执行：

```bash
python3.12 ./waf configure --board MicoAir743
```

含义是：

```text
使用 Python 3.12 运行当前目录下的 waf 程序，
并把 configure --board MicoAir743 作为参数传给 waf。
```

这并不表示 Python 在编译 C/C++。真正编译 C/C++ 的仍然是 ARM 交叉编译器：

```text
arm-none-eabi-gcc
arm-none-eabi-g++
```

也就是说：

```text
Python 负责运行 waf。
waf 负责组织构建流程。
ARM GCC/G++ 负责真正编译源码。
```

在 Cygwin/Linux 环境下，如果 `waf` 文件权限和 shebang 正常，也可以直接运行：

```bash
./waf configure --board MicoAir743
./waf copter
```

本文推荐写成：

```bash
python3.12 ./waf ...
```

是为了明确使用 Cygwin 的 Python 3.12，避免误调用 Windows Python。

## 3. waf 是什么

`waf` 是一个构建系统，功能类似于：

```text
make
scons
cmake + ninja
meson
bazel
```

它负责回答以下问题：

```text
哪些源文件需要编译？
使用哪个编译器？
使用哪些 include 路径？
使用哪些宏定义？
使用哪些编译参数？
哪些文件需要先生成？
哪些库需要链接？
输出文件放在哪里？
哪些文件变化后需要重新编译？
```

在 ArduPilot 中，waf 还承担了嵌入式固件特有的任务：

```text
根据 --board 选择目标板。
解析 hwdef.dat。
生成 hwdef.h。
生成链接脚本。
生成 MAVLink 代码。
生成 DroneCAN 代码。
编译 ChibiOS。
编译 ArduCopter、ArduPlane、Rover 等 vehicle target。
生成 .apj、.bin、.hex 固件。
统计 Flash/RAM 使用情况。
```

因此，waf 在 ArduPilot 中可以理解为“构建调度器”。

## 4. wscript 是什么

`wscript` 是 waf 项目的构建脚本文件。

ArduPilot 根目录有：

```text
wscript
```

它的作用类似于：

```text
Makefile 之于 make
CMakeLists.txt 之于 cmake
SConstruct 之于 scons
wscript 之于 waf
```

也就是说：

```text
waf 是构建工具。
wscript 是这个项目写给 waf 的构建规则和构建逻辑。
```

当执行：

```bash
python3.12 ./waf configure --board MicoAir743
```

waf 会读取 `wscript`，然后调用里面定义的配置逻辑。

当执行：

```bash
python3.12 ./waf copter
```

waf 也会通过 `wscript` 知道 `copter` 这个 target 应该如何构建。

## 5. wscript 中通常定义什么

`wscript` 中通常会定义以下内容：

```text
项目配置逻辑。
可用命令。
构建目标。
编译选项。
链接选项。
源码扫描规则。
依赖关系。
自定义代码生成流程。
```

在 ArduPilot 的根 `wscript` 中，可以看到类似这些概念：

```text
configure
build
list_boards
generate_tasklist
vehicles = ['antennatracker', 'blimp', 'copter', 'heli', 'plane', 'rover', 'sub']
```

其中：

```text
configure
```

负责配置当前构建环境和目标板。

```text
vehicles
```

定义常见飞行器 target，例如 `copter`、`plane`、`rover`。

```text
generate_tasklist
```

会生成 `tasklist.json`，记录不同 board 对应哪些可构建 target。

## 6. wscript 和 Makefile 的区别

`Makefile` 是 `make` 使用的规则文件。

典型形式是：

```makefile
main.o: main.c
	gcc -c main.c -o main.o

app: main.o
	gcc main.o -o app
```

`make` 擅长处理：

```text
输入文件 -> 输出文件
```

这种依赖关系。

而 `wscript` 是 waf 使用的 Python 风格构建脚本。它更适合写复杂的构建逻辑，例如：

```text
根据 --board 动态选择板级配置。
根据 hwdef.dat 动态生成头文件。
根据不同 vehicle target 选择不同应用目录。
根据平台选择不同 HAL。
生成 MAVLink/DroneCAN 代码。
生成固件打包格式。
```

简单对比：

```text
Makefile:
  主要描述文件依赖和命令。
  语法较传统。
  对复杂条件逻辑和跨平台构建不如 Python 灵活。

wscript:
  使用 Python 风格描述构建逻辑。
  可以写更复杂的条件判断和代码生成流程。
  更适合 ArduPilot 这种多板卡、多平台、多飞行器类型的项目。
```

ArduPilot 的根目录中虽然有 `Makefile`，但现代 ArduPilot 固件构建的主入口是 waf：

```bash
./waf configure --board MicoAir743
./waf copter
```

不是：

```bash
make
```

## 7. wscript 和 CMakeLists.txt 的区别

`CMakeLists.txt` 是 CMake 项目的配置文件。

CMake 本身一般不直接编译源码，而是生成底层构建系统文件。例如：

```bash
cmake -B build -G Ninja
cmake --build build
```

典型链路是：

```text
CMakeLists.txt
  ↓
cmake
  ↓
生成 Ninja 或 Makefile 构建文件
  ↓
ninja 或 make
  ↓
gcc/g++ 编译
```

而 ArduPilot 的 waf 链路是：

```text
wscript
  ↓
waf
  ↓
直接组织编译、代码生成、链接和固件打包
  ↓
arm-none-eabi-gcc/g++
```

所以：

```text
CMakeLists.txt 是 CMake 的项目描述文件。
wscript 是 waf 的项目描述文件。
```

二者角色相似，都是“项目构建说明”，但所属工具不同。

对比：

```text
CMake 项目：
  CMakeLists.txt -> cmake -> ninja/make -> gcc/g++

ArduPilot：
  wscript -> waf -> arm-none-eabi-gcc/g++
```

## 8. wscript 和 SConstruct 的区别

SCons 的项目入口通常是：

```text
SConstruct
SConscript
```

SCons 与 waf 都偏 Python 风格，都能写复杂构建逻辑。

区别是：

```text
SCons 读取 SConstruct/SConscript。
waf 读取 wscript。
ArduPilot 选择 waf 作为主构建系统。
```

所以 ArduPilot 中不会使用：

```bash
scons
```

作为主构建入口。

## 9. make、scons、waf、cmake 的对比

| 工具 | 常见配置文件 | 类型 | ArduPilot 是否作为主构建入口 |
| --- | --- | --- | --- |
| make | Makefile | 构建执行工具 | 否 |
| scons | SConstruct / SConscript | 构建系统 | 否 |
| cmake | CMakeLists.txt | 构建系统生成器 | 否 |
| waf | wscript | 构建系统 | 是 |

更直观地说：

```text
make 读取 Makefile。
scons 读取 SConstruct。
cmake 读取 CMakeLists.txt。
waf 读取 wscript。
ArduPilot 的主构建说明写在 wscript 中，所以使用 waf。
```

## 10. ArduPilot 为什么选择 waf

ArduPilot 需要同时支持：

```text
多种飞行器类型：Copter、Plane、Rover、Sub、Blimp、AntennaTracker。
多种平台：ChibiOS、SITL、Linux、AP_Periph。
大量飞控板：MicoAir、Pixhawk、Cube、Matek、CUAV 等。
板级 pin/外设自动生成：hwdef.dat -> hwdef.h。
MAVLink 和 DroneCAN 代码生成。
bootloader 和应用固件分别构建。
多种固件输出格式：apj、bin、hex。
```

这些需求需要比较强的脚本能力和动态构建能力。

使用 waf 后，ArduPilot 可以用 Python 风格逻辑组织：

```text
板卡扫描。
target 生成。
编译参数拼装。
代码生成。
固件打包。
构建摘要。
```

这也是为什么日常命令是：

```bash
./waf configure --board MicoAir743
./waf copter
```

而不是简单的：

```bash
make
```

## 11. configure 阶段和 build 阶段

waf 在 ArduPilot 中通常分两步：

```bash
python3.12 ./waf configure --board MicoAir743
python3.12 ./waf copter
```

第一步：

```bash
python3.12 ./waf configure --board MicoAir743
```

作用是选择和配置目标板。

它会：

```text
读取 wscript。
设置 board 为 MicoAir743。
检查 Python、编译器和构建工具。
读取 MicoAir743/hwdef.dat。
生成 build/MicoAir743/hwdef.h。
生成链接脚本。
处理默认参数。
准备 build/MicoAir743 构建目录。
```

第二步：

```bash
python3.12 ./waf copter
```

作用是编译具体飞行器固件。

它会：

```text
编译 ArduCopter/。
编译 libraries/。
编译 AP_HAL_ChibiOS。
编译 ChibiOS。
链接固件。
生成 arducopter.apj、arducopter.bin、arducopter_with_bl.hex。
```

因此：

```text
configure 选择板子。
copter / plane / rover 选择飞行器类型。
```

组合结果示例：

```text
MicoAir743 + copter -> build/MicoAir743/bin/arducopter.apj
MicoAir743 + plane  -> build/MicoAir743/bin/arduplane.apj
```

## 12. 为什么不直接用 gcc/g++

最终真正编译 C/C++ 的确实是：

```text
arm-none-eabi-gcc
arm-none-eabi-g++
```

但是直接手写 gcc/g++ 命令几乎不可行，因为需要人工处理：

```text
上千个 C/C++ 源文件。
大量 include 路径。
大量宏定义。
CPU 参数，例如 -mcpu=cortex-m7。
FPU 参数，例如 -mfpu=fpv5-d16。
浮点 ABI，例如 -mfloat-abi=hard。
链接脚本。
启动文件。
ChibiOS 源码。
MAVLink 生成代码。
DroneCAN 生成代码。
ROMFS 嵌入文件。
板级 hwdef.h。
newlib/libgcc 链接。
固件格式转换。
Flash 使用量检查。
```

waf 的价值就是把这些复杂步骤统一组织起来。

## 13. 为什么 Windows 下推荐 Cygwin Python

ArduPilot 的 waf 构建流程更接近 POSIX/Linux 环境，会用到：

```text
/dev/null
bash
make
rsync
Unix 风格路径
```

纯 Windows Python/PowerShell 下可能遇到：

```text
FileNotFoundError: /dev/null
```

而 Cygwin 提供：

```text
/usr/bin/python3.12
/dev/null
/usr/bin/make
/usr/bin/git
bash
```

所以在 Windows 上构建 ArduPilot，推荐使用 Cygwin 终端和 Cygwin Python。

## 14. 最小心智模型

可以把它们理解成下面这样：

```text
Python：
  运行 waf 的解释器。

waf：
  ArduPilot 使用的构建系统。

wscript：
  ArduPilot 写给 waf 的构建说明书。

hwdef.dat：
  某块飞控板的硬件接线和外设配置。

arm-none-eabi-gcc/g++：
  真正编译 STM32 固件的 ARM 交叉编译器。

make：
  另一种传统构建工具，ArduPilot 主流程不直接用它作为入口。

scons：
  另一种 Python 风格构建系统，ArduPilot 没有选择它作为主入口。

cmake：
  常见的构建系统生成器，ArduPilot 主流程不使用 CMakeLists.txt 管理固件构建。
```

最简洁的记忆方式：

```text
Python 是发动机。
waf 是驾驶员。
wscript 是路线图。
hwdef.dat 是板子的接线图。
arm-none-eabi-gcc/g++ 是真正干活的编译器。
make、scons、cmake 是同类或相关工具，但不是 ArduPilot 当前固件构建的主入口。
```

## 15. MicoAir743 示例

配置 MicoAir743：

```bash
python3.12 ./waf configure --board MicoAir743
```

含义：

```text
用 Python 运行 waf。
waf 读取 wscript。
配置目标板为 MicoAir743。
解析 libraries/AP_HAL_ChibiOS/hwdef/MicoAir743/hwdef.dat。
生成 build/MicoAir743 里的构建配置。
```

编译 Copter：

```bash
python3.12 ./waf copter
```

含义：

```text
用 Python 运行 waf。
waf 根据上一步的 MicoAir743 配置。
编译 ArduCopter 固件。
输出 arducopter.apj、arducopter.bin、arducopter_with_bl.hex。
```

编译 Plane：

```bash
python3.12 ./waf plane
```

含义：

```text
用 Python 运行 waf。
waf 根据上一步的 MicoAir743 配置。
编译 ArduPlane 固件。
输出 arduplane.apj、arduplane.bin、arduplane_with_bl.hex。
```

## 16. 结论

ArduPilot 中这些工具的关系不是互相替代的语言关系，而是层级关系：

```text
Python 运行 waf。
waf 读取 wscript。
wscript 定义 ArduPilot 怎么构建。
waf 根据 wscript 和 hwdef.dat 生成构建配置。
waf 调用 ARM GCC/G++ 编译固件。
make、scons、cmake 是其他构建工具或构建配置体系，但不是这里的主入口。
```

因此，在当前 ArduPilot 项目中，正确的核心构建入口是：

```bash
python3.12 ./waf configure --board MicoAir743
python3.12 ./waf copter
```

或：

```bash
python3.12 ./waf configure --board MicoAir743
python3.12 ./waf plane
```

