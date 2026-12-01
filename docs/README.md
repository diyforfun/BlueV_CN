# BlueV 架构

开发者文档：程序的构建方式以及关于主机的调研成果。安装和使用 BlueV 请参见 [README](../README.md)。

这是一个 PS5 payload：捕获主机的音频混音（Remote Play 使用的那一路），用 SBC 编码，再通过主机的 USB 蓝牙控制器以 A2DP 串流到蓝牙耳机或音响。它不触碰系统自身的蓝牙协议栈（DualSense 等），而是与其共用控制器，直接收发原始 HCI。

它在 PS5 Slim 和 PS5 Pro 上以 Web 驱动的服务形式运行：一个长时间运行的进程，用户通过网页控制它（见 [1](program.md#1-top-level-appmaincpp-serviceservicecpp) 和 [2](program.md#2-web-interface-servicewebcpp-webindexhtml) 节）。

整个程序使用 C++20（不使用异常，不使用 RTTI），按端口与适配器（ports and adapters）组织，使每一层都能在 PC 上的 gtest/gmock 下运行。命名规范：类 `PascalCase`，方法 `camelCase`，成员 `m_snake_case`，命名空间 `bluev`。依赖规则：`app -> service -> core`；`platform -> core/ports`；`core` 绝不包含 `platform` 或 `service`。为何这样构建，以及尝试过又放弃的方案，见 [16](design.md#16-design-decisions) 和 [17](todo.md#17-todo) 节。

| 路径 | 作用 |
|---|---|
| `src/app/main.cpp` | 组装入口：加锁文件、构造真实对象、运行服务 |
| `src/core/ports/` | 接口：`IClock`、`ILogSink`、`IHciTransport`、`IUsbDevice`、`IBondStore`、`IFirmwareStore`、`IAudioSource`、`IAvcap2`、`IUsbDirectory`、`IAppInstaller`。只有在测试需要模拟无法运行的对象（控制器、主机、时间、文件）时才定义接口；其余都是普通类或 `std::function` |
| `src/core/bluetooth/bt_stack*.cpp` | `BtStack`：控制器启动/停止、查询、寻呼/配对/加密、事件与 ACL 循环、L2CAP、信用流控、配对信息 |
| `src/core/bluetooth/`（其余） | `UsbHciTransport`（USB 上的 HCI：基于 `IUsbDevice` 的读取、命令和队列）、`HciPacketQueue`、`handleSdpRequest`（SDP）、地址、名称、`device_filter`（电视分类、EIR 名称）、`L2capReassembler`、HCI 操作码 |
| `src/core/audio/` | `A2dpSession`（AVDTP）、`A2dpStreamer`（采集、重采样、SBC、RTP）、`Avrcp`（耳机音量，[9a 节](audio.md#9a-the-headsets-volume-avrcp-coreaudioavrcp)）、`avdtp`、`a2dp_params`、`PcmFifo`、`LinearResampler`、`rtp.hpp` |
| `src/core/radio.*` | `IRadio`（服务所需的接口）和 `Radio`（把 `BtStack` + `A2dpSession` + `Avrcp` + `A2dpStreamer` 连接起来） |
| `src/service/service.*` | `Service`：由 Web 界面驱动的状态机；依赖 `IRadio`、`IUsbDirectory` 以及具体的 `HomeScreenShortcut` / `LogBuffer` |
| `src/service/web.*` | `HttpServer`：控制页面和 JSON API |
| `src/service/log_buffer.*`、`app_log.*` | 日志环形缓冲区 + 文件缓冲区，程序的 `ILogSink`（也负责发送屏幕通知） |
| `src/service/home_screen_shortcut.*` | 主屏幕条目（文件 + `IAppInstaller`） |
| `src/service/json.hpp` | JSON 写入器 |
| `src/platform/ps5/` | 唯一了解主机的代码：`UgenDevice`（ugen USB_FS ioctl）、`Ps5UsbDirectory`（USB 设备列表 + libSceUsbd 描述符）、`AvcapLibrary`（libSceAvcap2）、`Ps5AppInstaller`、`askOtherInstanceToQuit`（进程列表查找）、`consoleModelName()`、`sendNotification()` |
| `src/platform/posix/` | `FileBondStore`、`LogFile`（普通文件，测试也会用到） |
| `web/index.html` | 控制页面，构建时嵌入 ELF（`tools/embed.py`） |
| `third_party/sbc/` | BlueZ libsbc 2.2，git 子模块，未经修改地构建（未测试） |
| `src/compat/config.h` | libsbc 的构建设置（强制包含） |
| `tests/` | gtest/gmock：`unit/`、`protocol/`（假控制器 + 假音响 + 假音频）、`service/`（mock radio、真实 HTTP）；`tests/run.sh [plain|thread|address] [filter]` |

主机构建：先执行 `git submodule update --init`（libsbc），然后 `make`。PC 端测试：`tests/run.sh`。libsbc 是未经改动的上游 2.2 版本；`src/compat/config.h` 仅提供构建设置。主机构建使用 libsbc 的 MMX 和 SSE 路径；PC 端测试在所有 CPU（x86-64 和 arm64）上都使用其纯 C 路径，生成的帧逐字节相同。

## 阅读指引

| 文件 | 内容 |
|---|---|
| [程序](program.md) | 程序如何启动、Web 界面、日志、线程和主屏幕条目。 |
| [蓝牙协议栈](bluetooth.md) | USB 传输、控制器初始化、连接、L2CAP 和 SDP。 |
| [适配器固件](adapter-firmware.md) | 上传某些 USB 适配器所需的固件。 |
| [音频](audio.md) | 采集、A2DP 设置、耳机音量和串流循环。 |
| [主机芯片](shared-chip.md) | 与主机共用芯片意味着什么，以及尝试过和测量过的内容。 |
| [设计决策](design.md) | 做出的选择，以及尝试过但未采用的方案。 |
| [TODO](todo.md) | 待办工作。 |
