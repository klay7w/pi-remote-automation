# pi-remote-automation

一个用于 Pi 的本机与 SSH 任务监视插件：在当前会话里设置提醒、轮询检查条件、管理后台作业，并在条件满足时收到通知。

[English](README.md) | 简体中文

[快速开始](#快速开始) · [平时可以怎么用](#平时可以怎么用) · [接入 SSH 目标](#接入-ssh-目标) · [日常查看和控制](#日常查看和控制) · [工具一览](#工具一览) · [会话与使用边界](#会话与使用边界)

不用反复切去终端看任务跑完没有。装上之后，你可以在同一个 Pi 会话里直接完成这几件事：

- **提醒与条件监视** —— 设置一次性或周期提醒，或按间隔运行 JSON 探针，等结果文件出现、状态命中后再通知你。
- **托管后台作业** —— 在本机或 SSH 机器上启动、附加、查看状态和近期输出；Pi 退出后托管作业也能继续运行。
- **轻量常驻栏与完整面板** —— 底部 Activity 常驻栏汇总活跃和未读任务，打开 `/remote activity` 可查看检查时间、观测证据和响应记录。
- **可选独立响应模型** —— 默认等主助手空闲后跟进；也可以通过 `/remote model` 指定独立模型即时回复通知，不打断正在进行的主对话。

下面是在本机 Pi 会话里设置一条 10 秒提醒的实际效果，可以看到对话中的 Monitor 处理标记和底部的 Activity 常驻栏：

![Pi 中的本机会话和 10 秒提醒](docs/assets/remote-automation-local.png)

## 快速开始

环境只需要 **Node.js 22+**、支持包管理的 **Pi** 和 **Git**（Windows / Linux / macOS 都可以）。在终端里装上插件：

```bash
pi install git:github.com/klay7w/pi-remote-automation
```

重启 Pi，或在已有会话里执行 `/reload` 生效。默认会装到个人配置里；想只对当前项目生效可以加 `-l`（项目包需要授予项目信任后才会加载）。平时可以用 `pi list` 查看已安装的包，`pi remove <source>` 卸载。

<details>
<summary>从本地源码目录安装（适合开发调试）</summary>

克隆仓库后，用检出目录的绝对路径运行 `pi install "/absolute/path/to/pi-remote-automation"`，Pi 会直接从该目录加载包。

</details>

<details>
<summary>让编码助手帮你安装和配置</summary>

把尖括号里的占位内容换成你的实际信息，发给编码助手即可。

本机使用：

```text
请安装这个 Pi 插件：<仓库 URL 或本地目录>。
在 <项目目录> 中配置本地使用，检查插件是否加载成功，
并告诉我如何创建一条 10 秒后的提醒。
```

SSH 远程使用：

```text
请安装这个 Pi 插件：<仓库 URL 或本地目录>。
通过 <SSH 别名> 为 <项目绝对路径> 配置自动化，
目标系统是 <Windows/Linux/macOS>。请检查连接、部署 runner，
并给我一条可以直接使用的 Pi 启动命令。
```

</details>

接着进到你的项目目录，启动 Pi：

```bash
# POSIX
cd /path/to/project
pi
```

```powershell
# Windows PowerShell
cd C:/work/project
pi
```

默认盯的是本机和 Pi 的当前目录。如果想指定另一个本地目录，启动时带上参数就行：`pi --automation-target local --automation-cwd <absolute-project-path>`。

进入 Pi 后，先运行 `/remote resume`（为了防止一打开会话就自动乱跑命令，新建和恢复的会话默认都是暂停的），然后发一句：

> 用 remote_schedule 在 10 秒后提醒我检查这个项目。

保持这个会话开着，大约 10 秒后 Pi 就会发来提醒。顺手运行 `/remote activity`，就能看到刚才的监视记录。

## 平时可以怎么用

装好后不用背工具名和参数，直接跟 Pi 说话就行：

- 「每 30 秒看一眼 `result.json` 出来没有，出来了叫我一次。」
- 「10 秒后提醒我回来看看这个项目。」
- 「帮我把指定的命令放到后台跑着，回头查一下状态和最近的输出。」

> 文件检查本质上是在目标机器上运行自定义 JSON 探针；探针和后台作业都使用目标用户的权限执行。Pi 提出命令时，放行前记得扫一眼确认。

## 接入 SSH 目标

想盯远程服务器或另一台电脑，需要两样准备：本机有 OpenSSH 客户端，目标机器装好 **Node.js 22+**。提前配好 SSH 别名，确保能免交互登录（比如配置好密钥），并且主机密钥已经验证写进 `known_hosts`。

启动 Pi 时指定目标别名、目标上的绝对目录和系统平台：

```bash
# POSIX 目标（sh 登录）
pi --automation-target ssh:lab --automation-cwd /srv/project --automation-platform posix
```

```powershell
# Windows 目标（PowerShell 登录）
pi --automation-target ssh:lab --automation-cwd C:/work/project --automation-platform win32
```

进到 Pi 后，按顺序跑三步：

1. `/remote doctor` —— 先给目标机器做个体检，确认环境和可用 shell。
2. `/remote deploy-runner` —— 显式把随包提供的 runner 复制到 SSH 用户的状态目录（不会静默自动上传）。
3. `/remote resume` —— 开启监视。

这些启动参数只决定自动化工具跑在哪台机器上。带上 `--automation-target ssh:lab` 后，自动化命令会在 `lab` 上执行。

<details>
<summary>使用 Pi 官方旧版 --ssh 扩展时的说明</summary>

Pi 官方另有一个 SSH 示例扩展，会把普通 Pi 工具一并重定向到远程，要求目标机器有 `bash`。把下面的路径换成 Pi 中 `examples/extensions/ssh.ts` 的实际位置后运行：

```bash
pi install "/absolute/path/to/pi-coding-agent/examples/extensions/ssh.ts"
pi --ssh lab:/srv/project
```

启动 Pi 时，旧版 `--ssh` 和上面的 `--automation-*` 参数只能二选一。旧版 SSH 在 POSIX 目标上默认使用 tmux 作业（需要目标安装 tmux）；如果想用托管作业，同样需要目标有 Node.js 22+ 并在 Pi 中显式运行 `/remote deploy-runner`。

</details>

## 日常查看和控制

有任务在盯的时候，编辑器下方会出现 **Activity 常驻栏**，最多挑出 3 个活跃或未读的监视源给你看，不占地方。已确认取消的监视源会排到最后，同一组里按最近变化时间排序（没变化就按开始观察的时间），出错的监视源依然会高亮标出。想看完整列表、每次检查时间、观测结果和通知提交状态，直接开 `/remote activity`。

记不住子命令也无所谓：输入 `/remote` 后敲个空格就会给补全提示；在 `/remote activity` 后敲空格还能看到 `hide`、`show`、`clear`。

| 命令 | 做什么 |
| --- | --- |
| `/remote` 或 `/remote menu` | 打开 Remote 菜单。进 Activity 子菜单可以查看更新、开关常驻栏或全部标为已读，按 `Esc` 回到主菜单。 |
| `/remote activity` | 打开 Activity 面板，按 `r` 翻看 Monitor 响应记录。 |
| `/remote model` | 给 `replyVia: "selected"` 和未指定 `replyVia` 的通知选一个独立响应模型；选 **Follow main model** 切回默认。 |
| `/remote status` | 打开 Activity 概览。 |
| `/remote jobs`、`/remote watches`、`/remote schedules` | 按类型只看作业、监视或定时任务的 Activity。 |
| `/remote activity hide` / `/remote activity show` | 暂时隐藏常驻栏，或恢复自动显示。 |
| `/remote activity clear` | 把所有 Activity 更新标成已查看，不删监视注册和历史。 |
| `/remote doctor` | 检查目标机器能力。 |
| `/remote deploy-runner` | 把托管 runner 部署到 SSH 目标的用户状态目录。 |
| `/remote pause` / `/remote resume` | 暂停或恢复检查与通知提交。 |
| `/remote clear` | 忘掉当前会话的监视注册，并清空 Activity 历史。 |

暂停监视期间，后台作业会照常运行。如果某个 watch 连续三次探针报错，会自动停用，免得一直刷错——想重试的话重新建一个就好。

### 给通知单独配一个响应模型

默认情况下，通知会等主助手空下来，再交由主助手回复。如果主助手正在忙着改代码、不想被提醒打断，或者想让一个轻快便宜的模型来播报事件，可以给通知单独配一个模型。

运行 `/remote model`，挑一个 `provider/model` 条目。如果你在 Pi 里设过模型范围，列表会优先显示范围内的模型；选 `Show all available models` 可以看全量列表。选择会跟着当前会话保存，随时选 `Follow main model` 就能恢复默认。

创建监视或定时任务、启动作业或首次附加作业时，还可以用 `replyVia` 精确指定这条任务由谁来回：

- `replyVia: "main"`：等主助手空闲后再交给主助手回复。
- `replyVia: "selected"`：交给发通知时 `/remote model` 选中的模型。如果当时没选独立模型，会退回等主助手空闲，并附带一句提示告诉你怎么选。
- 省略 `replyVia`：直接跟随当前会话的 `/remote model` 设置。

如果只想在 Activity 里记一笔、不想惊动任何模型，创建监视或定时任务时设 `delivery: "activity"` 就行。

单独指定的模型只能看到这次事件的详情，不能调工具，也看不到聊天记录，所以即使主助手正忙也能立刻回复。对话和 Monitor 响应记录里都会标出它的模型名并按 Markdown 渲染正文，同时不会触发主助手开启新一轮对话。万一请求所选模型失败，监视会自动暂停并保留待发事件，**不会**改交主助手——检查好凭据或换个模型后，运行 `/remote resume` 重试即可。

### 翻看 Monitor 响应记录

通知发出去之后，助手具体是怎么回的，都能在记录详情里对照着看：

![Pi Monitor 响应详情中的关联通知和助手文本](docs/assets/remote-automation-response.png)

在 `/remote activity` 里按 `r`，可以浏览当前对话分支的响应记录（最新的排在最前）。用上下方向键选择，按 `Enter` 看详情，按 `Esc` 依次退回记录列表、Activity 和对话。界面展示的是打开 Activity 时的快照，想看刚产生的记录重新打开即可。

在跟随主模型模式下，每条记录会把通知内容、事件时间，以及通过明确消息 ID 关联上的已保存助手正文串在一起。留意一点：这里记录的是**助手对通知的处理过程**，不代表远程任务本身一定跑完了；作业的真实状态请通过 `remote_job` 查看。

| 响应状态 | 说明 |
| --- | --- |
| `response ended` | 助手已经处理完这条通知。 |
| `interrupted` | 处理中途被打断。 |
| `user handover / source uncertain` | 中间穿插了用户输入或其他消息，响应来源不再确定。 |
| `incomplete / unknown` | 记录里缺少结束标记。 |

对话流里会给关联响应加上 Monitor 处理标记；已保存且关联明确的助手消息，在渲染时还会带上 `Monitor-triggered response` 标签。

### 标为已读还是彻底清空

两个清理命令长得有点像，但轻重完全不同：

- **只想消掉未读**：用 `/remote activity clear`。把所有更新标成已查看，正在盯的监视、定时任务和历史都留着。
- **想把监视彻底清干净**：用 `/remote clear`（对应工具是 `remote_control` 的 `action: "clear"`）。它会移掉当前会话里的所有 watch、schedule、作业监视注册、待提交事件和 Activity 历史，保存空状态、暂停监视，并在查看器里隐藏之前的 Monitor 响应记录。之后需要重新创建注册才会继续监视。

`/remote clear` **不会**杀掉正在跑的作业，也不会删目标文件和对话文本。唯一要注意的是，清空会忘掉本地的作业所有权记录——之后再重新 attach 这些作业时，就只能观察状态，不能再取消它们。

## 工具一览

| 工具 | 用途 |
| --- | --- |
| `remote_watch` | 跑自定义 JSON 探针，盯着某个状态直到匹配。 |
| `remote_schedule` | 发一次性或周期提醒，或定时执行检查。 |
| `remote_job` | 启动或附加后台作业，查状态和输出，或取消自己启动的作业。 |
| `remote_control` | 检查目标能力，控制监视启停、部署和清理。 |

## 会话与使用边界

几件用起来值得提前知道的事：

- **会话在线与后台作业**：watch 和 schedule 依赖当前运行中的 Pi 会话；托管后台作业（managed job）在 Pi 退出后依然可以继续运行，查询输出时返回的是最近的有限末尾内容。
- **恢复会话默认暂停**：创建 watch 或 schedule 时设 `persist: true`，回到同一会话和目标后会恢复它们的配置，但初始处于暂停状态。运行 `/remote resume` 会从当前时间继续检查。
- **通知状态含义**：`Follow-up requested` 表示请求已提交给 Pi，`Model responded` 表示你选的事件响应模型已经回复；具体内容可以打开 Monitor 响应记录查看。如果提交失败，去 `/remote activity` 看一眼原因，然后用 `/remote resume` 重试。
- **会话存档与凭据**：Pi 会话里会记录 Activity 历史、待处理事件和工具参数，`persist` 只控制是否保存 watch 和 schedule 的配置本身。认证尽量直接用目标机器上已有的凭据配置，不要把明文密钥写进提示词；把会话分享给别人前也记得先检查一下。

## 许可证

[MIT](LICENSE)
