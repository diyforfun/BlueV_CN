<p align="center">
  <img src="assets/icon0.png" alt="BlueV" width="160">
</p>

<h1 align="center">BlueV_CN</h1>

<h3 align="center">PS5 蓝牙音频（中文版）</h3>

<p align="center">
  通过蓝牙音响或耳机畅玩游戏，并用网页进行控制。
</p>

---

BlueV 是一个用于已破解 PS5 主机的 payload（载荷）。它获取主机正在播放的声音，进行编码，然后发送到蓝牙音响或耳机。你可以通过一个简单的网页来控制它——既可以在主机本机上操作，也可以在同一网络中的手机或电脑上操作。

## 本中文版（BlueV_CN）的改动

本仓库基于上游 `0xZ3n0x/BlueV` v0.5.0，界面、文档和本说明已汉化，并针对以下两个实际使用问题做了修复：

- **待机唤醒后进程消失**：PS5 进入/退出待机会挂起和恢复 payload（`SIGSTOP`/`SIGCONT`）。原版没有处理 `SIGCONT`，且待机期间送达的 `SIGTERM` 会被当成「新副本接管」而正常退出；网络 down/up 后监听 socket 失效也没有自愈。本版监听 `SIGCONT`，丢弃待机期间残留的退出请求，并在监听 socket 失效时自动重启 Web 服务，唤醒后网页仍在。相关代码：`src/platform/posix/quit_signal.*`、`src/service/service.cpp`、`src/service/web.*`。
- **已配对音响有时不自动连接**：原版只等音响主动拨入，不会主动寻呼上次连接的设备。本版在设置文件中保存最近一次成功连接的地址，并在蓝牙适配器打开后主动寻呼该设备（仍要求该设备已配对）；同时在配对 key 写入时使用临时文件 + 重命名，损坏的 key 不再被误认为有效配对。相关代码：`src/service/settings.*`、`src/service/service.cpp`、`src/platform/posix/file_bond_store.cpp`。

行为变化：打开蓝牙适配器后，如果上次连接的音响已开机且仍保持配对，BlueV 会自动尝试连接它。可在网页上像以前一样使用「断开连接」和「取消配对」。

## 功能

- 将主机的音频串流到任何支持 A2DP (SBC) 的蓝牙音响或耳机
- 可使用 USB 蓝牙适配器，也可使用主机自带的蓝牙芯片
- 控制页面支持扫描、连接、配对和断开，也可在主机浏览器中使用
- 记住已配对的设备，并在它们自行连接时接受
- BlueV 启动时可自行打开 USB 适配器
- 可在页面上设置耳机音量（当耳机通过 AVRCP 上报音量时）
- 两种音质：普通（Normal）和高（High）
- 可将页面限制为仅主机本机访问
- 主屏幕上有一个「BlueV」条目，可打开控制页面

## 你需要准备

- 一台可运行 payload 的 PS5（例如让 `elfldr` 监听 9021 端口）
- 一个蓝牙音响或耳机
- **推荐：** USB 蓝牙适配器。CSR 4.0 适配器（`0a12:0001`）已经过测试。Realtek 适配器（如 TP-Link UB600，RTL8761BU）可配合主机上的固件文件使用；参见 [Realtek 适配器](#realtek-adapters)。主机自带芯片也可用，但它与手柄共用（参见 [须知](#good-to-know)）。

## 安装

1. 获取 `bluev.elf`（参见 [构建](#build)）。
2. 将其发送到主机：

   ```sh
   nc --send-only <console-ip> 9021 < build/bluev.elf
   ```

   BlueV 启动，显示通知，并在主屏幕上添加 **BlueV** 条目。再次发送该文件会替换正在运行的副本。

## 使用

1. 打开控制页面：主屏幕上的 **BlueV** 条目，或从其他设备访问 `http://<console-ip>:7733`。
2. 在 **蓝牙适配器（Bluetooth adapter）** 下选择你的 USB 适配器，然后按 **Start（启动）**。（使用内置芯片？请先阅读页面上的警告。）
3. 将音响或耳机置于配对模式，然后按 **Scan（扫描）**。
4. 按旁边的 **Connect（连接）**。首次连接会多花几秒钟，因为要完成配对。在内置芯片上，新配对有时需要再按一次 **Connect**，因为刚刚完成配对的那条链路无法传输音频。
5. 启动游戏，声音就会从蓝牙设备输出。

适配器启动后，勾选 **Start this adapter when BlueV starts（BlueV 启动时启动此适配器）**，下次 BlueV 就会自行打开它（主机自带芯片始终需要手动启动）。

下次打开设备电源：已配对的设备会自动连接。使用 **Disconnect（断开）** 结束串流，**Turn off（关闭）** 交还适配器，**Stop BlueV（停止 BlueV）** 退出。

## 须知

- **内置芯片与手柄。** 主机自带芯片与系统蓝牙共用，而手柄使用的正是系统蓝牙。当内置射频开启时，将手柄关机再开机可能导致它显示为已连接但无输入，直到主机重启。请在按 Start **之前**打开手柄，之后不要动它。USB 适配器没有这个问题。
- 使用 USB 适配器时连接大约需要 10 秒。在内置芯片上，寻呼现在耗时很短；音频设置仍需几秒钟，期间如果有一个数据包被主机拿走，就会终止设置，而不是在一条损坏的链路上串流（页面随后会要求再次按 **Connect**）。
- 控制页面没有密码。默认情况下，网络中的任何人都可以打开它，因此请仅在可信网络中使用。在共享网络上，将 **Who can open this page（谁可以打开此页面）** 设为 **Only this console（仅此主机）**；此后页面只能从主机主屏幕上的 BlueV 条目打开（你的电脑和手机将无法访问，用同一选项可以改回来）。
- 可能不是音频设备的设备（电视等）会在列表中标记。
- BlueV 使用 SBC——所有蓝牙音频设备都支持的编解码器。它不发送麦克风音频。
- 已在 PS5 Slim 和 PS5 Pro（CFI-7119，MediaTek `0e8d:3605`）上测试。使用 USB 适配器时，Creative Stage Air V2 和 Sony WH-CH720N 耳机可用。使用内置芯片时，Creative 和 Sony WH-1000XM5 可用；WH-CH720N 可用，但连接常常需要尝试几次。

## Realtek 适配器

Realtek USB 适配器（UB600 中的 RTL8761BU、UB500 及其他 Realtek 棒）以 ROM 模式启动：能响应蓝牙命令并出现在适配器列表中，但射频无法扫描。BlueV 会像 Linux 的 `btrtl` 一样，从你放到主机上的文件中上传缺失的补丁：

```text
/data/bluev/firmware/rtl8761bu_fw.bin
/data/bluev/firmware/rtl8761bu_config.bin      (optional)
```

用你常用的文件传输 payload 复制它们（如果你的工具不会自动创建 `/data/bluev/firmware/`，请先创建）。这些文件位于 `linux-firmware` 包中（Linux 上为 `/lib/firmware/rtl_bt/`，Debian 和 Ubuntu 上为 `firmware-realtek`），或者位于 [linux-firmware 的 `rtl_bt` 目录](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/rtl_bt)。TP-Link 提供的 Windows 驱动包也可用：只要文件名为 `rtl8761bu_fw.bin`，BlueV 同时接受 `Realtech` 和 `RTBTCore` 两种文件格式。

如果文件缺失，**Start** 会报错停止：`this adapter needs firmware: put rtl8761bu_fw.bin in /data/bluev/firmware/`。每当芯片回到 ROM 模式时（主机断电重启后，或适配器插入时）都会上传补丁。已经带有厂商补丁的 Realtek 芯片会先被恢复到 ROM 模式（与 Linux 的 `btrtl` 做法相同），然后重新上传文件。用于其他芯片的文件会被拒绝（日志会指出此芯片所需的文件）。其他 Realtek 芯片使用各自的文件（例如 `rtl8761cu_fw.bin`、`rtl8821cu_fw.bin`）；错误信息会指出适配器所需的文件名。

目前只有 RTL8761BU（UB600）经过硬件测试。加载器声明它认识 Linux `btrtl` 表中的其他 USB 芯片，但这些芯片尚未测试：特别是安全启动型号（RTL8852AU/BU/CU、RTL8851BU、RTL8922AU、RTL8852BTU），其补丁来自 key-id 安全段，这条路径尚未在主机上运行过。

目前仅支持 Realtek。需要固件补丁的 Broadcom、Intel 和 MediaTek 适配器尚未处理；ROM 本身即可工作的型号（如 ASUS BT400）则保持原样。

## 故障排查

- **列表为空：** 设备必须处于配对模式，并靠近主机。Realtek 适配器在缺少固件时扫描不到设备的情况，参见 [Realtek 适配器](#realtek-adapters)；**Start** 会报告所需文件的确切名称。
- **没有声音：** 检查页面是否显示 *Streaming*，以及游戏是否正在发声（BlueV 串流的是主机正在播放的声音）。
- **「Audio setup failed; press Connect again（音频设置失败；请再次按 Connect）」：** 耳机建立音频通道时丢失了一个数据包。链路正常，配对也保留着；再按一次 **Connect** 即可。BlueV 不再向设置了一半的通道串流，以免播放出现断续。
- **日志：** 控制页面上的 *Log* 卡片，或主机上的 `/data/bluev/bluev.log` 文件。文件大小受控：达到 512 KB 时会变成 `bluev.log.1`（替换之前的同名文件），因此两个文件合计始终低于 1 MB。BlueV 不会写入主机的内核日志。
- **配对信息**保存在 `/data/bluev/` 中。使用页面上的 **Forget（忘记）** 可删除某一配对。

## 参与贡献

BlueV 已在 PS5 Slim 和 PS5 Pro 上测试，因此在其他硬件上的测试是你最有价值的贡献。请提交 issue 或 pull request 报告你的发现，并附上日志（*Log* 卡片或 `/data/bluev/bluev.log`）。

**在其他主机上试试。** 内置芯片已在 PS5 Slim 和 **PS5 Pro**（CFI-7119，MediaTek `0e8d:3605`）上测试；仍需要有初代 **厚机 PS5（fat PS5）** 的用户参与。如果你有一台，请试用并报告结果：射频能否启动、日志显示哪些端点、音响能否连接并串流？日志开头的几行（主机型号、适配器、端点）最有价值。

**尝试其他蓝牙适配器。** 这里测试的 USB 适配器是 CSR 4.0（`0a12:0001`）。Realtek 路径是新增的（参见 [Realtek 适配器](#realtek-adapters)），欢迎提交 UB600 及其他 Realtek 棒的测试报告。其他品牌的结果也欢迎，包括无法正常工作的。目前只有 Realtek 系列有固件上传器；从 ROM 启动的 Broadcom（`.hcd`）、Intel（`.sfi`/`.ddc`）和 MediaTek 适配器尚未处理。

**尝试其他音响和耳机，尤其是在内置芯片上。** Creative Stage Air V2 和 Sony WH-1000XM5 在内置芯片上可用，Sony WH-CH720N 也可用但常需多次尝试。如果你在内置芯片上测试了其他设备，请分享日志。

**改进内置芯片支持。** 内置芯片与主机自身的蓝牙协议栈共用，这是最难的部分（已知情况和尝试过的方案参见 [`docs/shared-chip.md`](docs/shared-chip.md)）。非常欢迎这方面的想法和修复。我会审阅每一个 pull request。

**代码改动。** 测试在 PC 上运行（`tests/run.sh`），代码使用 `clang-format` 格式化。请为新行为添加测试（`tests/support/` 中的假实现可以轻松模拟蓝牙控制器和音响），并保持 `third_party/` 不变。待办事项列在 [`docs/todo.md`](docs/todo.md) 中。请不要提交读写主机内核内存的改动。

## 构建

依赖：[ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk)（默认位于 `/opt/ps5-payload-sdk`，也可设置 `TOOLCHAIN=<path>/bin`）、`git` 和 `python3`。SDK 的封装脚本需要本机有 `llvm-config`；如果它不在 PATH 中，可显式设置 `LLVM_CONFIG`（例如 macOS Homebrew 的 `/opt/homebrew/opt/llvm@18/bin/llvm-config`）。

```sh
git clone --recurse-submodules https://github.com/diyforfun/BlueV_CN.git
cd BlueV_CN
make                      # 生成 build/bluev.elf
make clean release        # 生成 build/release/bluev.elf 及其 .sha256
```

编译好的发布版 ELF 也放在仓库的 `dist/` 目录：`bluev_cn.elf` 和 `bluev_cn.elf.sha256`，可直接发送主机。它使用上面的 `make clean release` 生成。

`make release` 生成用于发布的文件：经过优化，去掉符号表和编译器备注，并移除构建机器的路径（如果仍有残留，构建会失败）。请在标签的干净检出中运行（`make clean release`）。

测试在 PC 上运行，支持 x86-64 或 arm64（需要 `clang++`、`cmake` 和 `ninja`）：

```sh
tests/run.sh              # all tests
tests/run.sh address      # with AddressSanitizer (also: thread)
```

或者使用 CMake 预设 `debug`、`release`、`asan` 和 `tsan`（构建目录为 `build-host/<preset>`）：

```sh
cmake --preset asan && cmake --build --preset asan && ctest --preset asan
```

## 面向开发者

BlueV 的工作原理、代码组织方式，以及关于主机蓝牙芯片的调研成果，都在 [`docs/`](docs/README.md) 中。

| 目录 | 内容 |
|---|---|
| `src/` | 程序本体：`core`（蓝牙和音频，无主机相关代码）、`service`（Web 服务器和状态）、`platform`（主机和文件系统）、`app`（`main`） |
| `tests/` | 单元测试、协议测试（假控制器和假音响）以及 Web API 测试 |
| `docs/` | 程序工作原理以及关于主机的调研成果 |
| `web/` | 控制页面 |
| `assets/` | 图标 |
| `tools/` | `usbprobe`，一个 USB 诊断 payload |
| `third_party/` | libsbc 和 googletest（git 子模块） |

## 法律声明

（一般性信息，非法律建议。）

- BlueV 与 Sony Interactive Entertainment 无关联，也未获其背书。PlayStation、PS5 和 DualSense 是 Sony Interactive Entertainment Inc. 的商标。
- BlueV 不包含漏洞利用代码，也不包含绕过复制保护的功能。它需要一台你已经能运行 payload 的主机。
- 本仓库不包含 Sony 的代码、二进制文件或解密的系统库。它包含系统函数名称、其 NID、文件路径以及程序所需的数据结构布局——这些都通过在主机上运行软件验证过——以便与其他蓝牙设备配合工作。
- 运行自制软件可能违反 Sony 针对主机的条款，且不同国家/地区的法律规定各异。请确认适用于你的情况；使用风险自负。

## 许可证

Copyright (C) 2026 0xZ3n0x

BlueV 是自由软件：你可以依据自由软件基金会发布的 GNU General Public License 条款重新发布和/或修改它，可以选择第 3 版许可证，或（由你决定）任何更新的版本。参见 [LICENSE](LICENSE)。发布它是希望它有用，但不提供任何担保。

它采用 GPL，是因为构建它所用的 [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk)：用它构建的每一个 payload 都包含 SDK 的启动代码，而其头文件采用 GPL-3.0-or-later。BlueV 本身包含 `ps5/kernel.h`（`src/platform/ps5/ps5_api.hpp`），并调用 SDK 的 `kernel_dynlib_*` 函数（`avcap_library.cpp`、`ps5_system.cpp`、`ps5_usb_directory.cpp`）。第三方部分保留各自的许可证，这些许可证与 GPL 兼容：

- `third_party/sbc`（来自 BlueZ 的 libsbc）为 LGPL-2.1-or-later，未经修改地构建
- `third_party/googletest` 为 BSD-3-Clause，仅用于测试
- SDK 附带的 FreeBSD USB 头文件（`dev/usb/*.h`、`libusb.h`）采用 BSD 许可证

SDK 自身的 `LICENSE` 是纯粹的 GPL-3.0，没有链接例外（2026 年 10 月核实），因此用它构建的 payload 必须以 GPL 提供，并同时提供源代码。

**发布版本的源代码。** 发布版中的 `bluev.elf` 采用 GPL-3.0-or-later。其源代码是本仓库中该发布版对应的版本标签（发布工作流会用 `make release` 从该标签构建文件）：执行 `git clone --recurse-submodules` 并检出该标签。GitHub 为该标签提供的源码归档包含 BlueV 自身的文件，但不包含子模块，因此请使用克隆方式，按标签指定的确切提交获取 libsbc（以及归档中没有的 GoogleTest）。任何获得该文件的人都可以从这里索取相应源代码。

## 致谢

- BlueV 最初源于对 [ghost-toothAPI](https://gbatemp.net/threads/ghosttoothapi-custom-payload-framework-for-bluetooth-audio-and-bluetooth-gamepads.684768/) 的逆向研究——这是一个闭源的 PS5 payload，可将主机音频发送到蓝牙设备——因为它在我的 PS5 上无法工作。其作者只发布了二进制文件，没有源代码，也没有许可证。随后 BlueV 受该项目启发从头重写：结构、Web 界面、USB 适配器支持、日志和测试都是全新的，但蓝牙和 A2DP 逻辑遵循了该研究揭示的原理。感谢其作者证明这是可行的。如果你就是该作者，有任何问题或疑虑，请提交 issue。
- 来自 BlueZ 的 [libsbc](https://git.kernel.org/pub/scm/bluetooth/sbc.git)（LGPL），未经修改使用
- [ps5-payload-sdk](https://github.com/ps5-payload-dev)
- [GoogleTest](https://github.com/google/googletest)，用于测试

BlueV 与 Sony Interactive Entertainment 无关联，也未获其背书。PlayStation、PS5 和 DualSense 是 Sony Interactive Entertainment Inc. 的商标。使用风险自负。
