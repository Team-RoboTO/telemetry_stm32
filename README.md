# STM32 telemetry firmware

## Setup

Install CMake 3.22 or later, Ninja, and the Arm GNU Toolchain for the `arm-none-eabi` target. If you install the toolchain through a package manager, make sure it includes the C and C++ compilers and newlib-nano. [Arm toolchain installation guide](https://learn.arm.com/install-guides/gcc/arm-gnu/)

Add the tools to your `PATH` so your terminal can find them. Check the installation with these commands.

```sh
cmake --version
ninja --version
arm-none-eabi-gcc --version
arm-none-eabi-g++ --version
```

## Build

Run the commands from the repository root, where `CMakePresets.json` lives. The first command configures the build and the second compiles the firmware.

### Debug

Use Debug when stepping through the code with a debugger.

```sh
cmake --preset Debug
cmake --build --preset Debug
```

The firmware file is `build/Debug/telemetry_stm32.elf`.

### Release

Use Release to optimize the firmware for size.

```sh
cmake --preset Release
cmake --build --preset Release
```

The firmware file is `build/Release/telemetry_stm32.elf`.
