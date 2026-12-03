# WorkBuddy 积分自动领取（wb-credit-helper）

把每日签到与成长中心领奖做成 Windows 系统计划任务：每天由 `pythonw.exe` 直接运行
`signin.py`，不经模型、不耗 Token、无窗口弹窗。也可以随时在命令行执行一次。

脚本单文件、仅 Python 标准库、无需 `pip` 依赖，不读取 skill 目录以外的文件。
日志写在脚本同级 `signin.log`。

## 三步上手

`<skill>` 指安装目录，默认 `%USERPROFILE%\.workbuddy\skills\wb-credit-helper`。命令一律用全路径。

1. **前置自检**（两步都要做）：

   ```bash
   python "<skill>/scripts/signin.py" doctor
   python "<skill>/scripts/signin.py" status
   ```

   `doctor` 离线检查凭据格式，输出 `AUTH_READY` 只代表格式可处理；`status` 真实调用服务端，
   返回 HTTP 200 与 `today_checked_in` 才是能领到积分的实证。前者通过不等于认证通过。

2. **装成系统任务**：

   ```powershell
   powershell -ExecutionPolicy Bypass -File "<skill>/scripts/install-windows.ps1"
   ```

   安装器创建两个任务：

   | 任务名 | 触发 | 执行内容 |
   |---|---|---|
   | `WorkBuddyAutoSignin` | 每天 00:05 | `signin.py silent`：签到 + 成长中心 |
   | `WorkBuddyGrowthPoll` | 每天 01/05/09/13/17/21 点 | `signin.py silent-poll`：未签才补，再跑成长中心 |

   两者均设 `StartWhenAvailable`，关机或休眠错过的轮次会在下次开机补跑。
   安装器会注册系统计划任务，**执行前请确认本机允许修改任务计划**。

3. **立即执行一次**（可选，不需安装任务）：

   ```bash
   python "<skill>/scripts/signin.py" auto
   ```

## 回读任务状态

```powershell
Get-ScheduledTask -TaskName "WorkBuddy*" | Select-Object TaskName, State
Get-ScheduledTaskInfo -TaskName WorkBuddyAutoSignin | Select-Object LastRunTime, LastTaskResult
```

`LastTaskResult = 0` 表示上次执行成功。再看 `<skill>/scripts/signin.log` 的最后几行确认实际结果。

卸载任务：

```powershell
Unregister-ScheduledTask -TaskName "WorkBuddyAutoSignin" -Confirm:$false
Unregister-ScheduledTask -TaskName "WorkBuddyGrowthPoll" -Confirm:$false
```

## 常见情况

- **日志不再更新**：任务里写死了 `pythonw.exe` 的绝对路径。Python 卸载、换盘、重装 conda
  后任务仍在但静默失败，重跑一次安装器即可刷新路径。
- **认证失败**：`doctor` 通过但 `status` 报 401 时，打开 WorkBuddy 桌面端重新登录一次。
- **接口失效**：签到端点从客户端逆向所得，服务端改版可能失效；修复版本见上游仓库。

## 许可与来源

MIT。签到逻辑基线为 `88lin/workbuddy-auto-signin`（MIT，`main@1e5d365`），本分发版只增注释、
未改运行逻辑。完整许可见本地分发包内的 `LICENSE` 文件；平台上架包按扩展名白名单要求不含该文件，许可不变。
