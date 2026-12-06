# Fastfetch for Asuswrt-Merlin (`fastfetch-Asuswrt`)

[![GitHub license](https://img.shields.io/github/license/TK50P/fastfetch-Asuswrt)](https://github.com/TK50P/fastfetch-Asuswrt/blob/main/LICENSE)
[![GitHub top language](https://img.shields.io/github/languages/top/TK50P/fastfetch-Asuswrt?logo=c&label=)](https://github.com/TK50P/fastfetch-Asuswrt/blob/main/CMakeLists.txt)
[![GitHub release (with filter)](https://img.shields.io/github/v/release/TK50P/fastfetch-Asuswrt?logo=github)](https://github.com/TK50P/fastfetch-Asuswrt/releases)
[![GitHub all releases](https://img.shields.io/github/downloads/TK50P/fastfetch-Asuswrt/total?logo=github)](https://github.com/TK50P/fastfetch-Asuswrt/releases)

A port of [Fastfetch](https://github.com/fastfetch-cli/fastfetch) (`v2.30.1`) patched and compiled for **Asuswrt-Merlin** routers running **Entware**.

Official upstream Fastfetch binaries are compiled against newer `glibc` versions and newer upstream releases require a C23 compiler (`GCC 13+`), making them incompatible out-of-the-box with Entware's `glibc 2.27` and `GCC 8.4.0` toolchain. This fork resolves header compatibility issues (`<net/if.h>` vs `<linux/if.h>`) so `fastfetch` and `flashfetch` compile and run natively on Asuswrt-Merlin.

## Screenshot

<!-- Replace the placeholder path below with your screenshot file -->
![Fastfetch on Asuswrt-Merlin](screenshots/asuswrt-example.png)

## Tested Environment

* **Router Model:** ASUS RT-BE58U
* **Firmware:** Asuswrt-Merlin
* **Architecture:** `aarch64` (`Broadcom-v8A`, 4 cores)
* **Kernel:** `Linux 4.19.294` (`#1 SMP PREEMPT`)
* **Entware Toolchain:** `glibc 2.27` / `GCC 8.4.0`

## Installation (Prebuilt Binary)

### Prerequisites
* An `aarch64` router running **Asuswrt-Merlin**
* **Entware** installed via `amtm` (with `/opt/bin` in your `$PATH`)

### Quick Install
Run the following commands over SSH on your router:

```sh
cd /tmp
curl -L -o fastfetch.tar.gz https://github.com/TK50P/fastfetch-Asuswrt/releases/latest/download/fastfetch-2.30.1-asuswrt-aarch64.tar.gz
tar -xzf fastfetch.tar.gz -C /opt/bin/
chmod +x /opt/bin/fastfetch /opt/bin/flashfetch
rm -f /tmp/fastfetch.tar.gz
```

Verify the installation:

```sh
fastfetch
```

## Build from Source (On Router via Entware)

If you want to compile `fastfetch` directly on your router (a USB drive with a swap file enabled via `amtm` is recommended):

1. **Install build dependencies via Entware:**
   ```sh
   opkg update
   opkg install gcc cmake make git ca-bundle
   ```

2. **Clone this repository onto your USB drive:**
   ```sh
   cd /tmp/mnt/MERLIN
   git clone https://github.com/TK50P/fastfetch-Asuswrt.git
   cd fastfetch-Asuswrt
   ```

3. **Configure, compile, and install:**
   ```sh
   mkdir build && cd build
   cmake .. -DCMAKE_INSTALL_PREFIX=/opt
   make -j2
   make install
   ```

## Usage

* Run with default configuration:
  ```sh
  fastfetch
  ```
* Run with all supported modules:
  ```sh
  fastfetch -c all.jsonc
  ```
* Generate a custom configuration file (`~/.config/fastfetch/config.jsonc`):
  ```sh
  fastfetch --gen-config
  ```
* Hide public/local IP output:
  ```sh
  fastfetch -s title:separator:host:kernel:uptime:shell:terminal:cpu:memory:swap:disk:locale:break:colors
  ```

For full configuration and module documentation, see the upstream [Fastfetch Wiki](https://github.com/fastfetch-cli/fastfetch/wiki).

## Upstream & Credits

* Upstream project: [fastfetch-cli/fastfetch](https://github.com/fastfetch-cli/fastfetch) (MIT License)
* Original author: [@LinusDierheimer](https://github.com/LinusDierheimer)
* Upstream maintainer: [@CarterLi](https://github.com/CarterLi)
