---
name: wb-credit-helper
slug: user-35797024-wb-credit-helper
displayName: WorkBuddy 积分自动领取
display_name: WorkBuddy 积分自动领取
display_name_en: WorkBuddy Credit Auto-Claim
description: 把 WorkBuddy 每日签到与成长中心领奖（旅行礼物、派 Buddy、任务接单与领奖、断登补登、连登兑换、盲盒抽奖）做成电脑本机的系统自动任务，每天零 Token、无窗口运行；也可在对话里立即执行一次。当用户说「签到」「领积分」「积分不够」「每天自动领积分」「自动签到」「连签断了」「任务奖励没领到」时使用。只在本机运行、只读取本人登录态。
description_zh: 读本机登录态，注册为 Windows 计划任务，每天自动签到并领取成长中心奖励
description_en: Register a local scheduled task that auto-claims WorkBuddy daily check-in and growth-center rewards from the local session
category: 办公效率
version: "1.0.0"
license: MIT
author: 看见星光
---

# WorkBuddy 积分自动领取

本 skill 的交付物是**电脑本机的系统自动任务**：装上后由 Windows 计划任务每天直接运行
`signin.py`，不经模型、不耗 Token、无窗口弹窗。对话里也可以随时触发一次。

脚本是单文件、仅 Python 标准库、无 `pip` 依赖、不读取 skill 目录以外的任何文件；
装好即就位，可以直接拷到任意目录单独运行，不需要额外的生成或安装步骤。日志写在脚本同级
`signin.log`。

下文 `<skill>` 指本 skill 的安装目录，默认 `%USERPROFILE%\.workbuddy\skills\wb-credit-helper`。
命令一律用全路径——工作目录不等于 skill 目录。

## 一、前置自检（两步都要做，不可跳过）

```bash
python "<skill>/scripts/signin.py" doctor
python "<skill>/scripts/signin.py" status
```

- `doctor`：离线检查凭据格式与本机运行时能力，不解密、不联网，结果 `AUTH_READY` 只代表格式可处理。
- `status`：真实调用服务端，返回 HTTP 200 与 `today_checked_in`，才是能领到积分的实证。

`doctor` 通过不等于认证通过，必须再跑 `status`。

## 二、装成系统自动任务（主路径）

安装器会创建两个系统计划任务，属于改本机状态的动作：**执行前先向用户说明并取得同意**；
用户不同意就退到第三节，只做前台执行一次。

安装脚本是 `.ps1`，必须由 PowerShell 解释。下面这条自带 `powershell -File`，在 Bash 或 PowerShell 终端里都能直接执行；路径用正斜杠。

```powershell
powershell -ExecutionPolicy Bypass -File "<skill>/scripts/install-windows.ps1"
```

安装器自己定位 `pythonw.exe`（PATH → 常见安装目录 → py 启动器，四级回退），注册两个任务：

| 任务名 | 触发 | 执行内容 |
|---|---|---|
| `WorkBuddyAutoSignin` | 每天 00:05 | `signin.py silent`：签到 + 成长中心，结果写日志 |
| `WorkBuddyGrowthPoll` | 每天 01/05/09/13/17/21 点 | `signin.py silent-poll`：先查签到状态，未签才补，再跑成长中心 |

两者均设 `StartWhenAvailable`：错过（关机、休眠）后下次开机自动补跑。

两个任务在注册时把 `pythonw.exe` 的绝对路径写死。Python 卸载、换盘、重装 conda 之后，
任务仍在但会静默失败，表现为日志不再更新——此时重跑一次安装器即可刷新路径。

装完必须回读验证，不能只信安装器的输出：

```powershell
Get-ScheduledTask -TaskName "WorkBuddy*" | Select-Object TaskName, State
Get-ScheduledTaskInfo -TaskName "WorkBuddyAutoSignin"
```

`State` 应为 `Ready`；`LastTaskResult` 为 `0` 表示上次运行正常。结果明细看
`<skill>/scripts/signin.log`，一行 JSON，读 `report` 字段。日志只追加、不轮转，可随时删除，
下次运行会重新创建——删除日志不影响已领取的积分。

`LastTaskResult` 非 `0` 时先分层：任务层失败（如 `0x1`、`0x41301`）多为解释器路径失效或权限问题，
重跑安装器；脚本层失败会照常写日志，按第六节 `result` 处置。

## 三、立即执行一次（前台）

```bash
python "<skill>/scripts/signin.py" auto
```

输出一行 JSON 到标准输出。适合首次验证与临时补领。

## 四、只查状态 / 单步调试

```bash
python "<skill>/scripts/signin.py" status   # 只查签到状态，不领取
python "<skill>/scripts/signin.py" claim    # 只领签到（幂等，重复跑不会多领）
python "<skill>/scripts/signin.py" growth   # 只跑成长中心
python "<skill>/scripts/signin.py" all      # 查状态 + 领取
```

## 五、结果解读与汇报口径

每次运行输出一行 JSON，交付给用户时**不要原样贴 JSON**，按下表转述。

| 字段 | 含义 |
|---|---|
| `result` | 结果类型，先看它定性质（见第六节） |
| `report` | 一句话结论，可直接念给用户 |
| `needs_attention` | 为 `true` 时必须追加处置建议 |
| `credit` / `streak_days` / `total_credits` | 今日所得 / 连签天数 / 累计积分 |
| `growth` | 成长中心本轮动作，概括成一句，不逐项罗列 |

退出码：`0` 成功（含「今日已签」「非签到季」）；`1` 认证、网络、超时等可重试类；`2` 环境问题——无凭据、凭据损坏、未知命令、未捕获异常。

汇报模板：

- 成功：`今日 +100 积分，连签 7 天，累计 700。`（按实际字段填）
- 失败：`没领到：<report>。下一步：<按第六节的处置>。`

## 六、错误处置（按 `result` 查）

| result | 含义 | 处置 |
|---|---|---|
| `CLAIMED` | 本次领取成功 | 汇报积分与连签即可 |
| `ALREADY` | 今日已领过（幂等） | 正常，不算失败 |
| `GROWTH` | 成长中心有动作 | 概括一句，不逐项列 |
| `NO_AUTH` | 本机没有登录凭据 | 先在 WorkBuddy 桌面端登录一次，再重跑 |
| `NO_SESSION` | 凭据缺少会话字段 | 重新登录桌面端；仍失败说明凭据不完整 |
| `AUTH_ERROR` | 凭据格式或解密失败，看 `reason` 定位 | 先按第七节更新脚本；`RUNTIME_NOT_FOUND` 时设 `WORKBUDDY_EXE` 指向 `WorkBuddy.exe` |
| `AUTH_REJECTED` | 服务端拒绝认证（HTTP 401） | 重新登录后重试一次；不要断言「token 过期」 |
| `FORBIDDEN` | 服务端拒绝操作（HTTP 403） | 连登档位未解锁属正常，不记为失败 |
| `INACTIVE` | 非签到活动期 | 如实告知，属正常，不重试 |
| `NETWORK` | 网络不可达 | 脚本内置退避重试；仍失败就等下一次计划任务，最多手动重跑一次 |
| `TIMEOUT` | 达本次运行时间预算 | 已领部分照常记录，剩余下次再领 |
| `ERROR` | 未捕获异常或凭据文件损坏 | 凭据不是合法 JSON 时重新登录客户端；其余看日志原文 |
| `UNKNOWN` | 服务端返回未识别结构 | 先更新脚本；仍复现把 `report` 原文反馈给上游 |

同一操作连续失败两次即停止重试，报告现象，不要循环刷接口。

排错时可能用到的环境变量，不设也能跑，只在自动探测失败时才需要：

| 变量 | 用途 |
|---|---|
| `WORKBUDDY_EXE` | 客户端不在默认安装目录时，指定 `WorkBuddy.exe` 完整路径 |
| `WORKBUDDY_AUTH_FILE` | 凭据自动探测失败时，指定 `workbuddy-desktop.info` 路径 |
| `WORKBUDDY_SIGNIN_LOG` | 改变日志文件位置 |
| `WORKBUDDY_BUDGET_SECONDS` | 单次网络预算：签到默认 420（上限 540），轮询默认 180（上限 240） |
| `WORKBUDDY_GROWTH_LOG_EMPTY` | 设为 1 时轮询空跑也写日志（默认只在领到东西或出错时记录），用于确认任务确实执行过 |

## 七、接口失效时先更新，不要改脚本

签到接口来自客户端逆向，客户端或服务端升级后随时可能失效。上游修复都会推到仓库，
本地改动会让你失去这条升级路径。出现 `AUTH_ERROR`、接口 404、字段缺失、`UNKNOWN` 时，先整文件覆盖：

```bash
curl -L -o "<skill>/scripts/signin.py" https://raw.githubusercontent.com/88lin/workbuddy-auto-signin/main/signin.py
```

覆盖后重跑 `doctor` 与 `status`。`install-windows.ps1` 只负责注册任务，与签到逻辑无关，不必同步更新；
但若上游改了子命令名，需同步核对本文件第三节与第二节的命令。

当前基线：上游 `main` 分支 `1e5d365`（2026-10-16）。

## 八、边界

- 只读本机登录态，不内嵌、不传输密钥，不打印 access token；不要把 `signin.log` 外发。
- 一人一机一账号，不用于代跑他人账号或批量多账号。
- 仅覆盖 Windows 10/11（`install-windows.ps1` 注册的是计划任务）；macOS/Linux 只能前台手动跑 `auto`。
- 非官方工具，接口随时可能变动，账号使用风险由使用者自担。
- 不改 `scripts/signin.py` 的运行逻辑；确需改动先提给上游，否则下次更新会被覆盖。

## 九、卸载

```powershell
Unregister-ScheduledTask -TaskName "WorkBuddyAutoSignin" -Confirm:$false
Unregister-ScheduledTask -TaskName "WorkBuddyGrowthPoll" -Confirm:$false
```

再删除整个 skill 目录即可。本工具不写注册表、不改客户端配置；除这两个计划任务与
`scripts/signin.log` 之外没有其他落点。
