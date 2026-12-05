# 🤖 Agent Playbooks

**适用于 AI 编程智能体的可移植工程工作流。**

[English README](../README.md)

## 🚀 快速开始 / 安装

```bash
curl -fsSL https://raw.githubusercontent.com/chiragmangaldev3112/agent-playbooks/main/install.sh -o install.sh
chmod +x install.sh
./install.sh .
```

**在 Windows PowerShell 中：** 上面的命令是 bash 命令，无法直接在 PowerShell 中运行。请先安装 [Git for Windows](https://git-scm.com/download/win)，它会提供 bash：

```powershell
winget install jqlang.jq          # once. Then close and reopen PowerShell
curl.exe -fsSL https://raw.githubusercontent.com/chiragmangaldev3112/agent-playbooks/main/install.sh -o install.sh
& "C:\Program Files\Git\bin\bash.exe" install.sh .
```

更多 Windows 选项（Git Bash、WSL）请参阅[完整英文 README 的 Windows 说明](../README.md#windows)。

> [!TIP]
> 不到一分钟即可完成。无需账号、注册，也无需手写配置文件。

运行环境需要能够执行 bash 的 shell，以及 `curl`、`jq`、`base64` 和 `ssh-keygen`（安装程序会检查并提示缺少哪一项）。macOS 和 Linux 通常已自带这些工具，只有部分系统需要另行安装 `jq`（`brew install jq` 或 `apt install jq`）。

安装后，可以直接用一句话向智能体提出任务，例如：*“修复这个 bug：先复现它，写一个回归测试，再实现修复并验证结果。”*

## 🔁 日常使用：你实际会怎样使用它

不需要学习新命令，也不需要记忆技能名称。你只需像平时一样描述需求，路由器（`core/engineering-loop.md`）就会自动把任务交给对应的 playbook：

| 你说的话 | 实际会发生什么 |
|---|---|
| “修复这个 bug：……” | 先复现故障，再修复并重新确认，绝不会凭猜测给出修复 |
| “添加一个功能：……” | 在编写任何实现代码之前，先根据规格写出会失败的测试 |
| “审查这个 PR” | 审查真实 diff，单独检查安全问题，并区分已确认的事实与仅属假设的内容 |
| “这个接口很慢” | 先进行性能分析，而不是猜测“慢的部分” |
| “把它发布到生产环境” | 先制定分阶段发布和回滚方案，再在扩大影响范围前进行确认 |
| “这个功能会存储用户数据” | 先判断哪些属于敏感数据，再决定处理方式，并避免它们进入日志 |
| “为这个代码库 / 数据库编写文档” | 根据真实代码或 schema 梳理实际的模块、表边界，而不是只看目录名或列名 |
| “接入 X 的 API” | 实测真实 API 行为，绝不直接处理你的凭据 |
| “这是一个 URL，找出它的问题”（未指定流程或规格） | 先梳理应用真实的页面和用户旅程，确定优先级后逐项测试，而不是猜测你指的是哪条流程 |
| “这是 bug 的录屏”（任意视频或音频文件） | 提取音频和画面帧，在本地转写，并依据这些证据重新验证每项发现；如果你希望修复，再将每项发现交给工程闭环处理 |
| “这是规格 / 报告”（PDF、Word 或任意格式） | 提取文本（扫描件还会提取页面图像），通过有界分块，让 600 页文档和 6 页文档一样易于处理；重新验证每项发现，如果你希望落实，再将每个行动项交给工程闭环处理 |
| 🚫 任何破坏性操作（强制推送、删除表） | 直接硬阻止，而不只是劝阻 |

这就是全部使用方式。你不需要先读完 58 个文件才能使用其中任意一个：路由器会找到合适的 playbook，而每个文件都可独立阅读；如果想了解刚刚触发的流程，直接查看对应文件即可。

完整的 playbook 目录、安装后的文件说明以及其他主题，请参阅[英文 README](../README.md)。
