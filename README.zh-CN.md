# Sidekick

[English](README.md) · 简体中文 · [Polski](README.pl.md) · [Español](README.es.md)

**你的个人 AI 工作台，适用于 macOS 和 Linux。**

Sidekick 把 AI 对话、智能体、笔记、项目文件和终端放在同一个工作台里。应用在本机运行，通过浏览器使用。

**免费使用** · 自由选择模型 · 无需注册 Sidekick 云端账号

[下载 Sidekick](#下载) · [快速上手](#快速上手) · [主要功能](#主要功能) · [沙箱与审批模式](#沙箱与审批模式) · [常见问题](#常见问题) · [反馈](#反馈)

你可以连接在线模型服务，也可以使用本地模型。对话和笔记默认保存在本机。外部模型服务商可能按用量收费。

## 使用示例

**对比方案**

> 帮我对比这三份方案。它们有哪些共同假设？哪些数字对不上？标出每个数字的出处，再列出我们还需要追问的问题。

**把零散笔记写成文章**

> 把这些实地走访笔记整理成一篇短文。保留我写的第一段，用笔记里的例子，标出还需要补充来源的说法。

**读懂一个陌生的代码库**

> 从用户点击「保存」开始，带我走一遍完整流程。告诉我涉及哪些文件、数据最终存在哪里、有哪些测试覆盖了这个过程。先不要改代码。

**定期跟进项目**

> 每周五下午 4 点，回顾这个项目本周的变更。分别列出已完成的工作、卡住的地方和需要我做决定的事项。报告准备好后通知我。

最后一个例子可以交给 Home 创建定时任务，再到 **Triggers** 确认下次运行时间。任务到点时，Sidekick 需要保持运行。

## 主要功能

### 在 Home 讨论，在 Work 专注做事

日常提问、梳理思路、安排任务都可以从 **Home** 开始。用 `@` 选择负责的角色，告诉它目标和工作区。任务会在独立的 Work 会话里执行，最终答复会回到 Home。想看细节时，打开对应会话即可。

你也可以直接选择角色，开始一个 **Work** 会话。需要处理项目时，再关联本地文件夹。在绑定了工作区的会话里，`@` 用来选择项目文件。你可以一边对话，一边查看文件变更、打开终端、跟进工具的执行过程。

### 为不同角色选择合适的模型

可以连接 OpenAI、Anthropic、Google Gemini、OpenRouter 等服务，也可以通过 Ollama 使用本地模型，或接入兼容的 API。

每个智能体都可以有自己的模型、指令、技能和工具。例如，让写作助手根据笔记起草文章，再让审稿助手逐条核对出处。启用任务委派后，Work 里的主智能体还可以请另一个角色独立复核。想了解用量时，可以在 **Usage** 按模型或会话比较 Token 用量和预估费用。

### 笔记、常用指令和工具

搜索过去的对话，添加附件，用收藏集和标签整理 Markdown 笔记。下次讨论时，直接引用需要的笔记，不必粘贴整段聊天记录。智能体无法通过笔记工具读取私密收藏集里的内容。

| 想做什么 | 用什么 |
| --- | --- |
| 复用常用提示词，发送前再调整 | **Commands**：输入 `/` 选择命令 |
| 让智能体按固定步骤工作，比如遵循你的审查清单 | **Skills**：输入 `$` 选择技能，或为角色启用 |
| 在智能体或工具执行过程中响应特定事件 | **Hooks**：例如任务失败时发出通知 |
| 让某个角色使用外部服务 | **MCP**：连接服务，再选择允许该角色调用的工具 |

### 安排任务，跟进结果

**Triggers** 支持一次性任务、周期任务，也可以响应其他服务发来的已认证请求。选好执行角色，写清任务和通知条件。收到通知后，打开对应会话即可查看完整报告。

除了应用内通知，你还可以配置 Telegram、电子邮件、Discord、Slack 或 Webhook。

### 语音输入、网页搜索与媒体生成

下载语言包后，还可以使用本地语音识别来口述问题。配置相应的工具和模型后，也能搜索网页、生成图片或视频。

## 沙箱与审批模式

**沙箱限制工具能访问什么，审批模式决定智能体何时需要先问你。** 同意执行一条命令，不会让它自动获得沙箱外的文件访问权。同样，告诉智能体「不要修改文件」，也不会撤销它的写入权限。

### 文件访问白名单

在 **Agents → Tools** 选择每个角色可以使用的工具。默认情况下，沙箱内的命令可以写入工作区和系统临时目录，但不能读取整个用户主目录。

如果经常需要访问其他文件，可以到 **Settings → Sandbox → Filesystem access**，填写用户主目录下的绝对路径：

- **Additional readable paths（只读白名单）**：增加读取权限，适合参考文档等只需查阅的文件。
- **Additional writable paths（读写白名单）**：同时授予读取和写入权限，适合存放导出报告的文件夹。不能把整个用户主目录加入读写白名单。

目录授权会覆盖其中的文件和子目录。**权限重叠时，读写优先**：如果上级目录已经可写，把其中一个文件加入只读白名单并不能阻止修改。页面还会列出 `config.yaml` 中的 `sandbox_readable_paths` 和 `sandbox_writable_paths` 预设。要调整这些预设，需编辑配置文件并重启 Sidekick。

偶尔用一次的文件不必加入长期白名单。智能体可以通过 `request_permissions` 申请临时权限。例如，对比项目文件和「下载」目录中的一份文档时，只需批准读取那份文档，不必开放整个目录。

### 网络、命令与环境变量

- **Settings → Sandbox → Network access**：沙箱内的 Shell 命令可以设为允许联网，或先申请权限。执行 JavaScript 和 TypeScript 脚本的 `code_exec` 有独立的联网开关，即使在 Full Access 下也默认关闭。
- **Settings → Tools Settings → shell**：命令白名单与文件权限分开管理。例如，将 `pwd` 加入 **Always allow commands** 后，在 Restricted 模式下执行它可以跳过常规确认，但不会绕过命令禁用规则，也不会增加文件或网络权限。
- **Inherited environment variables（环境变量白名单）**：限制沙箱内的 Shell 和 `code_exec` 可以继承哪些宿主环境变量。**留空表示不按白名单过滤，并非不继承任何变量。** 开启 **Use login shell** 也会对这两种工具停用该过滤。

### 选择何时需要审批

**Home** 固定使用 **Trusted**。在 **Work** 中，可以在消息输入框旁切换当前会话的模式。新建 Work 会话默认使用 **Supervised**，可在 **Settings → General → New Session Approval Mode** 修改默认值。

| 模式 | 文件操作 | 智能体执行的 Shell 命令 | `code_exec` 脚本 |
| --- | --- | --- | --- |
| **Restricted（受限）** | 常规读取和编辑需要审批，工作区内也一样。 | 在沙箱内执行。通常会先询问，匹配 **Always allow** 规则时除外。 | 每次都需要审批。 |
| **Supervised（监督）** | 工作区内自动读写。写入已绑定的 Skill 目录仍需审批。 | 在沙箱内自动执行常规命令。 | 默认需要审批，可在 **Settings → Tools Settings** 调整。 |
| **Trusted（信任）** | 在已授权范围内自动读写。访问额外路径需要申请权限。 | 在沙箱内自动执行常规命令。 | 在沙箱内自动执行。 |
| **Full Access（完全访问）** | 可访问工作区以外的路径，仍受工具自身和系统权限限制。 | 交互会话中的命令**在 Shell 沙箱外执行**，可以联网。 | 仍在沙箱内执行，无需常规审批。 |

**Trusted 不会关闭沙箱。** 如果只有一条命令需要在沙箱外执行，在支持该功能的环境中，你可以单独审批这一次请求。它不会改变会话模式，也不适用于 `code_exec`。所有模式都保留 Shell 的 **Always confirm** 规则和 MCP 工具明确要求的审批。

这些设置针对智能体调用的工具，不限制你在终端里手动输入的命令。Hook Agent 执行的 Shell 命令始终在沙箱内运行。外部 MCP 服务和命令型 Hook 则不一定受智能体沙箱的保护。

## 下载

点击下表中的文件名即可下载最新版。旧版本见 [Releases](https://github.com/gihnius/sidekick/releases)。不确定处理器类型时，可在终端运行 `uname -m`。GitHub 自动生成的 **Source code** 压缩包不含应用，无需下载。

| 系统 | 处理器 | 下载文件 |
| --- | --- | --- |
| macOS | Apple 芯片（`arm64`） | [`sidekick-darwin-arm64.dmg`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-darwin-arm64.dmg) |
| macOS | Intel（`x86_64`） | [`sidekick-darwin-x64.dmg`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-darwin-x64.dmg) |
| Linux | Intel/AMD（`x86_64`） | [`sidekick-linux-x64`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-linux-x64) |
| Linux | ARM64（`aarch64`） | [`sidekick-linux-arm64`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-linux-arm64) |

校验下载文件：macOS 运行 `shasum -a 256 FILE`，Linux 运行 `sha256sum FILE`，将 `FILE` 替换为文件名。请与同一版本 [`checksums.txt`](https://github.com/gihnius/sidekick/releases/latest/download/checksums.txt) 中对应的值核对。

## 安装

**macOS** — 打开 DMG，把 `Sidekick.app` 拷贝到 `~/Applications`（没有就新建），推出磁盘映像，再打开拷贝后的应用。Sidekick 没有 Apple Developer ID 签名，也未经过苹果公证。如果 macOS 阻止打开，请先校验文件。确认信任后，参考[苹果说明](https://support.apple.com/zh-cn/102445)，在「系统设置 → 隐私与安全性」中选择「仍要打开」。更新后系统可能再次要求确认。

如果之前在 Mac 上直接运行单个可执行文件，请先退出，再用 DMG 安装一次。之后可以在应用内更新。

**Linux 桌面（Debian、Ubuntu）** — 将同一版本的 [`install-desktop.sh`](https://github.com/gihnius/sidekick/releases/latest/download/install-desktop.sh) 和对应的 Linux 程序下载到同一个文件夹，保留原文件名。在该目录运行：

```sh
sh install-desktop.sh
```

脚本会安装或替换 `~/.local/bin/sidekick`，并在应用菜单里添加 Sidekick 图标。无需 `sudo`。也可以不安装：依次运行 `chmod +x sidekick-linux-x64` 和 `./sidekick-linux-x64`（ARM 用户把 `x64` 换成 `arm64`）。

## 快速上手

1. 启动 Sidekick。如果浏览器没有自动打开，请访问 [localhost:1897](http://localhost:1897)，或在托盘菜单中选择 **Open in browser**。创建本地管理员账号，确认端口。
2. 在 **Settings → LLM Providers** 启用模型服务，登录、填写 API 密钥或配置本地服务地址。找到一个对话模型并收藏。
3. 在 **Agents** 创建或选择一个角色，在 **About** 中为它指定模型，在 **Tools** 中检查它能使用的工具。收藏模型后，仍需把模型分配给角色。
4. 用这个角色开始 **Work** 会话。不选文件夹也能聊天。想试试文件工具，可以先到 **Workspaces** 添加一个测试文件夹，在会话里选中它，并选择 **Restricted** 模式，让更多操作在执行前先征求你的同意。

试着问：「这里有哪些文件？请用一句话概括每个文件的内容，不要改动任何文件。」

## 隐私与备份

对话、笔记和设置默认保存在本机的 `~/.local/share/sidekick/`。使用外部模型或工具时，相关服务可能收到提示词、文件内容以及完成任务所需的其他信息。处理敏感资料前，请先检查连接了哪些服务。

升级前，先让智能体停下手头的工作，再到 **Settings → System → Data Management** 导出数据。备份包**未加密**，请妥善保管。项目文件和默认工作目录中的文件需要另行备份。

## 更新

Sidekick 运行时每 48 小时检查一次更新，每个新版本只发一条站内通知。想立即检查，可以在托盘菜单中选择 **Check Update**，或前往 **Settings → About → Check for Updates**。

在 **Settings → About** 点击 **Update Now** 后才会开始下载。Sidekick 会校验下载内容，替换安装在可写目录中的应用，空闲时自动重启。下载失败时，点击 **Retry Update** 重试。重启后，先保存手头的工作，再点击 **Refresh now** 加载新界面。

如果会话、终端或后台 Hook 还在运行，Sidekick 会先安装更新，暂不重启。等工作结束后，在托盘菜单中选择 **Quit**，再重新打开 Sidekick。仅关闭浏览器标签页不会退出应用。

切换页面后仍能看到重启提示，点击 **Later** 可将其关闭。等待重启期间，Sidekick 仍会检查新版本，但要先重启才能安装下一个版本。

**Linux 桌面没有托盘图标时**：如果是从应用菜单启动的，请打开「系统监视器」，选中自己账号下的 `sidekick` 进程，选择「结束进程」（`SIGTERM`），不要强制杀死进程。等进程退出后，从应用菜单重新打开 Sidekick。如果是在终端里启动的，在原终端按 `Ctrl+C` 退出，再运行原来的启动命令即可。

## 常见问题

**Sidekick 免费吗？**

是的，目前可以免费下载和使用，无需订阅 Sidekick。应用不含 API 额度，外部模型服务商可能按用量收费。

**不是说无需注册云端账号吗？为什么首次启动还要创建账号？**

首次设置时创建的是本地账号，用于保护你这台电脑上的 Sidekick。它和你登录模型服务时使用的账号是分开的。

**需要 API 密钥吗？能离线用吗？**

取决于你选择的模型。部分服务支持直接登录，不必填写 API 密钥。如果已在本地通过 Ollama 等服务下载并运行模型，就可以不依赖云端 API 进行对话。网页搜索和远程服务仍需联网。Sidekick 也会通过 GitHub 检查更新，并可能下载 Bun 用于执行脚本。

**Sidekick 开源吗？**

目前不开源。我们提供编译好的应用，这个仓库用于发布使用指南、提供下载和收集问题反馈。

## 反馈

[反馈问题](https://github.com/gihnius/sidekick/issues)时，请附上 Sidekick 版本、操作系统、处理器和复现步骤。不要公开密钥、私人对话或文件。

第三方许可声明见各版本随附的 [`THIRD-PARTY-NOTICES.txt`](https://github.com/gihnius/sidekick/releases/latest/download/THIRD-PARTY-NOTICES.txt)。
