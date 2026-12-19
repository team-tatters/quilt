---
title: 本地模型
description: 把本机的 LM Studio、Ollama 或团队的 SGLang 服务器设为模型服务器节点，让代理节点、默认代理和流程用它的模型工作。加载与卸载模型，以及直接提问的标签页。
---

# 本地模型

中枢所在机器上的 LM Studio 或 Ollama，以及已知地址的团队 SGLang 服务器，都可以在 Quilt 中使用。把一台服务器设为**模型服务器节点** 后，代理节点和默认代理就用这台服务器的模型代替账户工作，流程的 `ask` 步骤也向这些模型提问。发给本机模型的文字不会离开本机。

Quilt 不下载模型。请先在 LM Studio 或 Ollama 中下载；加载和卸载只在下面的模型服务器画面中、你看过命令并允许之后才进行。

## 添加模型服务器节点

1. 用侧边栏 Nodes 行的 `+` 打开 Add a node，在 **Find** 中选择 `Model server`。
2. 在 **Choose** 中选择服务器。中枢在本机找到的 LM Studio 和 Ollama 会连同状态列出。SGLang 需要填写服务器地址。
3. 查看 **Changes** 后应用。

侧边栏 LM Studio 应用行菜单中的 `Add as Model Server…` 也打开同一处。模型服务器节点没有会话也没有文件夹，从不唤醒或休眠。在侧边栏中它显示为 `model server`，而不是状态。

## 为代理节点选择

添加代理节点时，在 **Choose** 的 `where the model runs` 中选择模型运行的位置。

| 选项 | 含义 |
|---|---|
| The agent's own account | 代理自己的账户（默认） |
| 模型服务器节点 | 该服务器的模型。只能选择已加载的模型 |
| 尚未成为节点的服务器 | 选择后会同时创建模型服务器节点 |
| hub.json provider | 中枢设置中的提供方 |
| Other address… | 其他地址的服务器 |

选择模型后，中枢会检查一次该服务器以哪些请求格式应答。Claude Code 需要 Anthropic 格式，Codex 需要 OpenAI Responses 格式，Antigravity 需要 Gemini 格式；缺少格式的代理会连同原因被关闭。LM Studio 不提供 Gemini 格式，所以 Antigravity 关闭。检查结果在中枢重新启动后仍会保留。

唤醒节点时如果服务器已关闭或没有模型，该节点的会话不会启动并说明原因，例如 `piece dev is not started: model server lm: LM Studio is installed but not running on <机器>`。

## 为默认代理选择

`<中枢> settings › Default agent` 中 Claude Code 和 Codex 的部分有 `where the model runs`。选择自己的账户、模型服务器节点或 hub.json 提供方之一。即使服务器现在关闭，也可以选择模型服务器节点，该行会显示当前状态。尚未成为节点的服务器以关闭的行显示，请先在 Add a node 中把它添加为模型服务器节点。

中枢在启动时读取这个值，所以更改后请用 `save and restart the hub` 重新启动中枢。此后每次默认代理启动时，中枢都会查找该服务器。服务器关闭时，默认代理不会启动，并像 `claude.main is not started: …` 这样说明原因。

## 模型服务器画面

在侧边栏点击模型服务器节点即可打开。

- **顶部。** 服务器的状态和地址，以及使用它的代理节点和流程。
- **模型表。** 每个模型是否已加载及其上下文长度，以及上次检查中开启的代理。已加载的模型有 `Ask` 和 `Unload…`，未加载的模型有 `Load…`。LM Studio 的 `Load…` 旁有上下文长度栏，留空则由 LM Studio 决定。
- **Start server…。** 服务器关闭时显示。

点击 `Load…`、`Unload…` 或 `Start server…` 时，会先显示中枢将在本机运行的命令，包括程序的完整路径，例如 `/Users/<你>/.lmstudio/bin/lms load qwen --context-length 32768 --yes`。只有点击 `Run it` 才会按这一行原样运行一次，结果和输出留在原处，并重新读取表格。`Cancel` 不运行任何东西。大模型加载可能需要几分钟（最多五分钟）。

如果有 Claude Code 使用此节点，而所选上下文长度短于 Claude Code 认为的上下文，命令下方会出现警告：长会话可能在压缩前溢出。

SGLang 节点和其他机器上的服务器只显示状态，没有命令：中枢只在自己的机器上运行命令。

## 直接向模型提问

模型服务器画面的 `Ask`，或侧边栏 LM Studio 应用行的 `Ask <模型>…`，会在工作区打开提问标签页。写下提示词并用 `⌘ Enter` 发送，答案下方会附上耗时和 token 数，模型的思考文字折叠在 `Thinking` 中单独显示。在标签页顶部可以切换模型，用 `Refresh` 重新询问服务器。

对话只在标签页打开期间保留，不会保存到任何地方。未加载的模型以 `Load it first` 关闭；如果该服务器有模型服务器节点，`Load it on its model server…` 会转到那个画面。

## 在流程中提问

[流程](flows.md) work 组中的 `ask` 步骤，把由前面步骤的文字组成的提示词发给模型服务器节点的模型，或 Claude、Codex（账户或提供方）、Antigravity（提供方），并把答案传给下一步。服务器关闭或模型未加载时，该步骤会连同原因失败。

## 谁能做什么

向模型提问、检查服务器、加载 · 卸载 · 启动服务器，只能由本机的人（操作员令牌或已配对的控制台）进行。代理不能做这些，连接的中枢只能查看本机的模型服务器。通过模型服务器节点的用量单独计为 `provider:<节点名称>`。
