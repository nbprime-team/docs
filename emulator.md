# PC 端 Prime G1 真实固件模拟器

## 1. 简介

分支源于 `nbprime-team/PrimeShim` 的 `nbprime/headless-bringup`。
添加了运行后门应用的功能，便于在 PC 上测试二进制程序。
避免实体机的频繁文件传输，以及可能的崩溃、卡死或重启等情况。

## 2. 准备

- 一台 x86-64 Linux 或 WSL2；
- 已安装后门的 20250915 版本 `PRIME_APP.DAT`，同 Prime 端；
- 本地 `arm-linux-gnueabi-gcc`、`qemu-arm`、SDL2。

## 3. 运行

```bash
# 取出 ELF
python3 tools/fw_extract.py PRIME_APP.DAT -o firmware/20250915/armfir.elf

# 准备 A: 盘（见下）
mcopy -s -i a.img ::/ runtime/prime_data/A/
cp runtime/prime_data/A/programs/misc/armfir.dat runtime/prime_data/A/dummy.DAT

# 无头运行，保存画面
python3 tools/run_keys.py out/x.png "0xB1@8" 14
```

**注意**：该分支中，A: 盘里必须有 `dummy.DAT`，否则不能正常显示。

有窗口用 `build/pc/primeshim-sdl`；WSL2 上使用 WSLg 的
wayland：

```bash
SDL_VIDEODRIVER=wayland SDL_RENDER_DRIVER=software \
WAYLAND_DISPLAY=wayland-0 XDG_RUNTIME_DIR=/run/user/1000 \
build/pc/primeshim-sdl <qemu-arm> ... primeshim.elf --firmware firmware/.../armfir.elf
```

更具体内容请参考 `primeshim` 文档。
