# BlueV：Claude Code 规则

`docs/` 说明程序的构建方式以及关于主机的调研成果；`docs/README.md` 是索引。修改某部分之前请先阅读该部分，并保持内容准确：代码变更时，应在同一次改动中更新描述它的文字。

仓库中的所有内容均使用英语：代码、标识符、注释、测试、文档、日志消息、提交信息和 pull request 文本。

## 目录结构与分层

- 依赖规则：`app -> service -> core`，`platform -> core/ports`。`core` 绝不包含 `platform` 或 `service`。
- 所有与主机相关的代码都放在 `src/platform/ps5/` 中。`core` 不包含任何主机头文件。
- C++20，不使用异常，不使用 RTTI。命名规范：类 `PascalCase`，方法 `camelCase`，成员 `m_snake_case`，命名空间 `bluev`。
- 除 `third_party` 外的所有文件都用 `clang-format` 格式化（`.clang-format`：Microsoft 风格，指针靠左，始终使用花括号）。

## 保持简单

代码库正在逐步去复杂化。不要增加新的层次。

- 只有在测试需要模拟无法运行的对象（控制器、主机、时间、文件）时才定义接口。判断是否需要新接口的标准是：「测试中是否真的有对应的假实现？」否则就使用普通函数、`std::function` 或具体类。
- 优先使用提前返回。只有 `main.cpp` 会用到的代码，请放在 `main.cpp` 或 `platform/ps5` 下的小文件中。
- 不要为单一调用方添加选项或包装层，也不要为不可能发生的情况添加错误处理。如果小辅助函数能让代码更易读，即使只有一个调用方也可以接受。
- 代码、注释、测试、文档、日志和提交信息中不得包含个人信息：真实姓名、电子邮件地址、主目录路径、用户名、设备序列号、真实设备的蓝牙地址或个人网络的地址。测试和示例请使用虚构值（`192.168.1.20`、`AA:BB:CC:DD:EE:FF`）。只有 `README.md` 和 `LICENSE` 中的版权所有者行会出现人名。
- 注释风格与周围代码保持一致：简短、朴素的英语，解释原因或字节含义，而不是逐行叙述代码。

## 构建与测试

- PC 端测试：`BLUEV_BUILD_DIR=<scratch dir>/host sh tests/run.sh plain`（也可用 `thread`、`address`；第二个参数可指定 gtest 过滤器）。
- PS5 主机构建：`make -j8`（SDK 位于 `/opt/ps5-payload-sdk`），输出 `build/bluev.elf`。
- PC 端测试不编译 `src/platform/ps5` 或 `src/app/main.cpp`。只有 PS5 主机上的 `make` 和主机本身会检查它们，因此当改动涉及这些文件且尚未在主机上运行时，请明确说明。
- 只有在被要求时才将 elf 发送到主机（`nc --send-only <console-ip> 9021 < build/bluev.elf`）。控制页面为 `http://<console-ip>:7733`。

## Git

- 提交信息使用英语：主题行使用祈使句且结尾不加句号；当改动原因不明显时，再写一段简短正文说明改了什么以及为什么。
- 提交信息或 pull request 描述中不要出现 `Co-Authored-By` 行，也不要出现「Generated with Claude Code」行。其中不应出现 Claude 的名字。
- 除非被要求，否则不要提交或推送。不要未经说明就强制推送；请使用 `--force-with-lease`。
- GitHub 工作流：`main` 始终保持可发布状态。所有改动都在从最新的 `main` 创建的短期分支上进行，分支名按工作内容命名（`fix/xm5-sdp-disconnect`、`ci/release-workflow`），并通过 pull request 合并到 `main`。除非用户要求，否则不要直接提交到 `main`。
- pull request 的目标是 `main`。合并后删除该分支。发布版本就是 `main` 上的一个版本标签。
- 合并 pull request：通常采用 squash。当分支包含多个值得在历史中区分的改动时，则保留其提交。给出建议，由用户决定。

## 汇报

- 说明验证了什么（PC 端测试、主机构建、在主机上运行）以及没有验证什么。不要声称未经主机实际运行验证的行为。
