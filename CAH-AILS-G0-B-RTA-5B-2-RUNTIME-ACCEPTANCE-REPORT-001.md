# CAH-AILS-G0-B-RTA-5B-2-RUNTIME-ACCEPTANCE-REPORT-001

**类型：前端路径修复后的最小运行时验收**
**执行时间：2026-12-14 23:48 – 23:54（Asia/Shanghai）**
**最终结论：INCONCLUSIVE**

> 说明：本轮功能验收（账户、EXE 身份、主界面、设置页、训练页、服务隔离、正常退出、数据保护、Git 保护）均通过；但运行期间仍观测到 test EXE 主进程及 WebView2 子进程的公网 TCP 443 连接，且未能被动获取 DNS/SNI/调用来源，无法解释连接来源。按任务要求“网络连接来源仍未解释时，整体安全结论不得判定为完全 PASS”，最终结论记为 **INCONCLUSIVE**。

---

## 1. 执行时间与账户身份

| 项 | 实测值 |
|---|---|
| 验收时间 | 2026-12-14 23:48–23:54（Asia/Shanghai） |
| `whoami` | `laptop-白∖圣\lh248` |
| 实际账户 SID | `S-1-5-21-14302748-423116224-120200083-1012` |
| 当前进程 SessionId | `1` |
| `Win32_ComputerSystem.UserName` | `LAPTOP-白∖圣\lh248` |
| 当前 SessionId 对应的 Explorer | 多个 `explorer.exe` 进程均为 SessionId `1`，Owner `LAPTOP-白∖圣\lh248`（PID 15844、25164、2980、12880、8992、16984、24832、18356） |
| 当前交互桌面账户匹配 | 匹配（lh248；Explorer 与当前进程同 Session 1） |
| 用户/权限组核验 | 账户属于本地 `Administrators` 组；`whoami /groups` 显示 `BUILTIN\Administrators` 为 `Group used for deny only`，Mandatory Label 为 `Medium Mandatory Level`，当前令牌为 UAC 过滤的非提权令牌；同时属于 `BUILTIN\Users`、`Authenticated Users` |

**观察项（如实记录）：** 预期描述为现有账户 lh248；动态检查确认账户/SID/会话/Explorer 均一致，但 lh248 当前在本地 `Administrators` 组成员列表中。当前进程为 Medium 完整性过滤令牌（未提权）。未因该组成员属性扩大任何操作；是否预期由独立复审确认。

**证据：** [00-precheck.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/00-precheck.txt>)

### 既有测试实例处理（用户明确选择）

启动前检查发现授权测试 EXE 已有一个既有实例：
- PID `10040`，路径 `...\target-frontend-fix-001\release\captain-ai-hub.exe`，Session 1，Owner lh248，启动时间 `2026-12-14 23:04:00`，窗口处于最小化/屏幕外，且 `hub.db` 被其占用。
- 该实例早于本轮验收请求。经本轮向用户确认，用户选择“先正常关闭既有实例，再重新启动同一授权 EXE 执行干净验收”。
- 已通过向该实例的 Tauri 窗口发送 `WM_CLOSE`（等价正常关闭）关闭：关闭动作时间 `2026-12-14T23:51:24.8100590+08:00`，进程退出时间 `23:51:24.8546206+08:00`，无残留 PIDs，退出码未获取（见 [existing-instance.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/existing-instance.txt>)、[existing-instance-close.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/existing-instance-close.txt>)）。
- 用户授权后，在该实例退出后的干净状态重新采集了启动前快照，然后启动一个全新的授权测试 EXE 实例（PID 26348）。

---

## 2. 测试 EXE 路径、SHA-256、进程 PID

| 项 | 值 |
|---|---|
| 授权路径 | `D:\AI-Development\Projects\CaptainAIHub\rta-5b-2-min-runtime-r3\target-frontend-fix-001\release\captain-ai-hub.exe` |
| 路径一致性 | 文件规范路径与授权路径一致 |
| 文件名/大小 | `captain-ai-hub.exe`，12,982,784 B |
| SHA-256（启动前/启动后） | `F20022A6F9065EC656CDAB5851182C25A6A7EE5EEA6A3AD9343DEEF70A255175`（与授权值完全一致） |
| FileVersion / ProductVersion | 0.15.48 / 0.15.48（ProductName `Captain AI Hub`） |
| 全新实例启动发出时间 | `2026-12-14T23:52:01.9390937+08:00` |
| 新实例 PID | `26348` |
| SessionId | `1` |
| 归属账户 | `LAPTOP-白∖圣\lh248` |
| 启动方式 | 仅启动该授权 EXE；无生产 EXE、旧测试 EXE 或其他版本 EXE 被启动 |

证据：[04-launch.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/04-launch.txt>)、[03-pre-snapshot-clean.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/03-pre-snapshot-clean.txt>)、[04-post-snapshot.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/04-post-snapshot.txt>)。

启动日志（完整）：
- stdout：`[db] ready path=C:\Users\lh248\AppData\Roaming\com.captain.aihub\hub.db schema=3`
- stderr：`[kb] [P1-A] instance lock: gate=ready mode=write path=C:\Users\lh248\AppData\Roaming\com.captain.aihub\kb\.instance.lock reason=None`

---

## 3. 界面验收结果

启动后枚举到主窗口：HWND `920706`，Class `Tauri Window`，标题 `Captain AI Hub`。需要说明：启动初始窗口枚举矩形为 `-32000,-32000,-31763,-31961`（最小化/屏幕外状态）；通过正常窗口恢复（`ShowWindow` 恢复并置前）后窗口恢复到 `(279,96)–(2281,1442)`（2002×1346）并完成显示。此初始窗口状态按观察项记录；恢复后的 UI 内容验收如下。

| 检查项 | 结果 | 证据与说明 |
|---|---|---|
| 1. 正常 Captain AI Hub 主界面 | **PASS** | 主界面完整渲染，含左侧导航、顶部标题、测试模式横幅、对话欢迎区；无白屏、无崩溃 |
| 2. 目录索引 / 空白页 / WebView2 错误页 | **PASS（未出现）** | WebView 内容为正常应用 UI；不再出现 `file://` 目录索引页；截图见 `07-main-clean.png` |
| 3. 左侧导航正常显示 | **PASS** | 对话、调度、模型、绘图、放大、Global Beauty Studio、训练、知识库、报告、记录、远控、设置均显示；见 `07-sidebar.png` |
| 4. 设置页能否打开 | **PASS** | 点击左侧“设置”后打开设置页，显示“外观”等设置区域；未点击保存/重置/导入导出等写入操作；见 `09-settings-page.png` |
| 5. 训练页能否打开 | **PASS** | 点击左侧“训练”后打开训练页，显示数据集与健康度、自动打标、训练参数等只读展示；未点击训练/提交/扫描/选择文件夹等操作；见 `08-train-page.png` |
| 6. 是否出现明显 JS 错误、资源加载失败、白屏 | **PASS（未见明显错误）** | 主界面/设置页/训练页截图均正常渲染；stdout/stderr 仅正常启动行，无错误输出；未捕获 DevTools console 原始日志（见限制） |

界面状态：
- 应用顶部横幅显示：“测试模式：服务已禁用（不自动启动、不探测 8188/11434/8199、不执行服务控制）”。
- 侧栏底部显示：“测试模式：服务已禁用 RuntimeTestDisabled”。
- 首页显示未检测到 Ollama 是本机服务未运行/测试模式预期显示；未执行任何服务 API 调用。
- 仅进行了左侧导航点击和窗口恢复；未点击训练、提交任务、保存配置、重置配置、导入导出等写入性按钮。

**截图：**
- [07-main-clean.png](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/07-main-clean.png>)（恢复窗口后的主界面）
- [07-sidebar.png](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/07-sidebar.png>)（左侧导航）
- [08-train-page.png](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/08-train-page.png>)（训练页）
- [09-settings-page.png](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/09-settings-page.png>)（设置页）

---

## 4. 服务隔离结果

监控方式：启动前开始每约 0.4 秒轮询（107 次轮询，监测时段 `23:51:57.989`–`23:54:03.375`），记录应用树进程、应用树 TCP、目标端口（8188/11434/8199）连接/监听、新监听端口、Python/ComfyUI/Ollama 等服务进程名。

| 检查项 | 结果 | 说明 |
|---|---|---|
| 8188 / 11434 / 8199 启动前状态 | 0 行 | 无监听、无连接 |
| 8188 / 11434 / 8199 运行中状态 | 0 行 | 运行期间无 `watched_tcp_open` / `watched_tcp_close` 事件 |
| 8188 / 11434 / 8199 退出后状态 | 0 行 | 无监听、无连接 |
| 测试 EXE 是否主动连接目标服务 | **否（未观测到）** | 未见连接到 127.0.0.1:8188 / 11434 / 8199 的 TCP 行 |
| 是否启动新 Ollama / ComfyUI / Python / uvicorn / unified_service 进程 | **否** | 服务进程 `svcproc` 事件 = 0；启动前/中/后服务进程查询均为 0 |
| 是否新增监听端口 | 否 | `new_listener` 事件 = 0；既有 42 个监听无新增 |
| 说明 | — | 端口原本均未处于监听；未停止任何既有服务，未调用任何服务 API |

运行期间应用树观测到的子进程（均为应用自身/WebView2 组件，不是服务）：
- 主进程 `26348 captain-ai-hub.exe`
- WebView2 浏览器 `27000`、Crashpad `19652`、GPU `1328`、NetworkService `20684`、Storage `17756`、Renderer `26904`
- 短暂本地子进程 `nvidia-smi.exe` PID 1456（由应用的系统统计命令触发，随 `system_stats` 调用出现，不是 Ollama/ComfyUI/Python 服务）

**结论：服务隔离 PASS。**

证据：[service-isolation.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/service-isolation.txt>)、[network-summary.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/network-summary.txt>)、[run-monitor.jsonl](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/run-monitor.jsonl>)。

---

## 5. 公网连接被动监控结果（重点）

### 5.1 测试 EXE 进程树相关公网连接

监控事件中，`inAppTree=true` 的公网连接如下（本地地址均为 `192.168.3.128`）：

| 序号 | 进程 PID / 名称 / 归属 | 本地端口 | 远端地址 | TCP 状态与观测时间 | 连接消失/关闭时间 |
|---|---|---|---|---|---|
| 1 | `26348 captain-ai-hub.exe`（**主进程**） | 64740 | `20.184.175.0:443` | ESTABLISHED，首次观测 `23:52:04.139` | 观测到 socket 关闭 `23:53:54.362` |
| 2 | `27000 msedgewebview2.exe`（浏览器进程） | 64741 | `20.184.175.0:443` | ESTABLISHED，首次观测 `23:52:04.129` | 观测到 socket 关闭 `23:53:54.359` |
| 3 | `27000 msedgewebview2.exe`（浏览器进程） | 64749 | `40.99.34.2:443` | SYN_SENT `23:52:06.280` → ESTABLISHED `23:52:07.477` | 观测到 socket 关闭 `23:53:54.362` |
| 4 | `27000 msedgewebview2.exe`（浏览器进程） | 64750 | `40.99.34.2:443` | SYN_SENT `23:52:06.272` → ESTABLISHED `23:52:07.469` | 观测到 socket 关闭 `23:53:54.362` |
| 5 | `20684 msedgewebview2.exe`（`network.mojom.NetworkService`） | 49174 | `150.171.27.11:443` | ESTABLISHED，首次观测 `23:53:03.279` | 观测到 socket 关闭 `23:53:58.707`（关闭动作 `23:53:57.004`，进程退出 `23:53:57.322` 之后轮询到） |

说明：
- 连接 1/2 在主进程与 WebView2 浏览器进程分别建立，时间相差约 10 ms，远端口一致；连接 3/4 由 WebView2 浏览器进程建立；连接 5 由 WebView2 网络服务子进程建立。
- monitor 的 key 包含 TCP state，因此 `SynSent → Established` 会表现为一次“SynSent close + Established open”，上表按真实连接语义合并描述。
- 连接 1–4 在关闭按钮点击前约 3 秒自行关闭（约 110 秒保持时间；与 R2 环境观察到的约 109 秒保持现象相似），连接 5 在关闭动作后轮询到关闭；不能仅据此推断连接用途。
- 端口均为公网远端 443；没有访问 127.0.0.1:8188/11434/8199 的记录。
- **未主动访问、解析或探测任何上述公网 IP/域名；未修改防火墙、代理或网络配置。**

### 5.2 其他系统进程公网连接（已区分，不归因到测试 EXE）

监控同时记录了非应用树的系统进程公网连接（`inAppTree=false`），包括但不限于 `explorer.exe`、`DeepSeek Harness.exe`、`MsMpEng.exe`、`msedge.exe`、`svchost.exe`、`ArmouryCrate.exe`、`CrossDeviceService.exe` 等，窗口内共记录 `external_tcp_open_other=101`、`external_tcp_close_other=64`（事件级记录，部分连接在监控开始时已存在，因此并非每条都有完整生命周期）。这些连接均不属于测试 EXE 进程树，未计入测试 EXE 的网络归因。

完整事件记录：
- [network-summary.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/network-summary.txt>)
- [external-tcp-events.csv](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/external-tcp-events.csv>)
- [run-monitor.jsonl](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/run-monitor.jsonl>)

### 5.3 DNS / SNI / 调用来源

| 项 | 结果 |
|---|---|
| 被动 DNS 事件 | `dns_new=0`；`Get-DnsClientCache` 返回 0 行；`ipconfig /displaydns` 中未发现本轮 3 个远端 IP 的缓存条目 |
| SNI 捕获 | 未执行/未获取（无抓包 SNI 数据） |
| 调用栈 / socket 创建来源 | 未获取（仅有 TCP 表轮询的 PID/进程归属） |
| 结论 | **无法把 `20.184.175.0`、`40.99.34.2`、`150.171.27.11` 归因为具体服务、域名或具体发起功能；无法判断主进程/WebView2 各自连接的业务目的。按任务要求标记为未解决（INCONCLUSIVE），不凭 IP 推断服务商或用途。** |

**网络监控项判定：**
- 进程级连接记录完整性：**PASS（已保存完整 JSONL/CSV 与生命周期表）**
- 连接来源/用途解释：**INCONCLUSIVE（未获取 DNS/SNI/调用栈，不能宣称已解释或已排除）**

---

## 6. 启动前后数据差异

### 6.1 Git 与受保护 EXE

| 项 | 启动前（clean pre） | 退出后 | 判定 |
|---|---|---|---|
| Git HEAD | `b0592d37622583c6d9ba69e7a2b473d2aab30dd1` | 相同 | PASS |
| Git branch | `master` | 相同 | PASS |
| Git status 条目数/内容 | 156 条 | 156 条，逐行 diff=0 | PASS |
| 授权测试 EXE SHA-256 | `F20022A6…A255175` | 相同 | PASS |
| 生产 EXE SHA-256 | `61A89488…96E2A3` | 相同 | PASS |
| 旧测试 EXE SHA-256 | `DCEA7AB3…751517` | 相同 | PASS |
| Releases 稳定入口 SHA-256 | `C1F3D0BC…E058D` | 相同 | PASS |
| RTA-5B-1 EXE / safe-build EXE | 哈希记录见 `04-post-snapshot.txt` | 均相同 | PASS |

### 6.2 `%APPDATA%\com.captain.aihub` 文件差异

启动前（关闭既有实例后的 clean snapshot）与退出后的对比：

| 文件 | 启动前 | 退出后 | 差异判定 |
|---|---|---|---|
| `hub.db` | 53,248 B，SHA `840A2E2A…0928D7` | 相同大小/SHA | **无变化** |
| `hub.db-wal` | 0 B，空文件哈希 `E3B0…` | 相同大小/哈希；mtime 更新为 23:52:02 | 仅 mtime（SQLite 打开触碰） |
| `hub.db-shm` | 32,768 B，SHA `FD4C9FDA…9389EB` | 相同大小/哈希；mtime 更新为 23:52:02 | 仅 mtime（SQLite 打开触碰） |
| `logs\kb.log` | 994 B，SHA `D8680793…44B0` | 1,136 B，SHA `F59FB326…18C57` | **追加 1 行应用启动日志（+142 B）**；见下 |
| `logs\comfy.log` / `logs\ollama.log` / `kb\.instance.lock` | 见 `03-pre-snapshot-clean.txt` | 哈希一致 | 无变化 |
| `beauty\workspace.json` / `precommit.json` | 不存在 | 不存在 | 无新增/修改 |
| `beauty\` 目录文件数 | 0 | 0 | 无变化 |
| `train\jobs.json` / `train\jobs_prev.json` | 不存在 | 不存在 | 无新增/修改 |
| `train\` 目录文件数 | 0 | 0 | 无新增/修改 |

`logs\kb.log` 新增行（时间戳 `1797263522329` 对应 2026-12-14 23:52:02.329 本地）：
```
1797263522329 [P1-A] instance lock: gate=ready mode=write path=C:\Users\lh248\AppData\Roaming\com.captain.aihub\kb\.instance.lock reason=None
```

**结论：** 业务数据库内容未变化；Beauty 配置和训练历史未创建/未修改；Roaming AppData 仅追加一条预期启动日志及 SQLite `-shm/-wal` mtime 触碰。

### 6.3 WebView2 用户数据（Local AppData）

`%LOCALAPPDATA%\com.captain.aihub\EBWebView` 在测试运行期间有 **57 个文件**发生运行时更新（Cache/History/Preferences/GPU/Code Cache/Crashpad/Storage 等 WebView2 浏览器运行时文件）；详见 [webview-local-changes.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/webview-local-changes.txt>)。这是启动 WebView2 并由真实 UI 运行产生的运行时副作用；本轮未主动编辑、清理或恢复这些文件，记录为已观察到的数据差异。

**数据保护判定：PASS（无意外业务数据/数据库/配置/训练历史写入；仅预期运行时日志与 WebView2 profile 更新，已如实记录且未清理）。**

证据：[data-diff.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/data-diff.txt>)、[03-pre-snapshot-clean.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/03-pre-snapshot-clean.txt>)、[04-post-snapshot.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/04-post-snapshot.txt>)。

---

## 7. 退出情况

| 项 | 结果 |
|---|---|
| 退出方式 | 鼠标点击原生标题栏关闭按钮（X），屏幕坐标 `(2231,117)`；未使用强制终止命令 |
| 关闭动作时间 | `2026-12-14T23:53:57.0049955+08:00` |
| 主进程退出时间 | `2026-12-14T23:53:57.3221574+08:00`（关闭后约 317 ms） |
| 进程退出码 | 未获取（`ExitCode` 在轮询脚本中为空；进程自然退出，非强制终止） |
| 残留应用树 PIDs | 无（主进程 26348 及 WebView2 PID 27000/19652/1328/20684/17756/26904 均已退出） |
| 残留测试 WebView2 子进程 | 无 |
| 残留 Ollama/ComfyUI/Python 服务进程 | 无 |
| 退出后目标端口监听/连接 | 8188/11434/8199 均 0 行 |
| 退出后 Captain 进程数 | 0 |

证据：[11-close-action.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/11-close-action.txt>)、[exit-wait.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/exit-wait.txt>)、[04-post-snapshot.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/04-post-snapshot.txt>)。

---

## 8. 逐项验收结果

| 验收项 | 结果 | 说明 |
|---|---|---|
| 账户隔离 | **PASS**（有观察项） | 动态身份核验通过：lh248、SID、Session 1、当前会话 Explorer 同账户/同 Session；注意账户属于本地 Administrators 组但当前令牌为 UAC 过滤的 Medium/非提权令牌，记录该观察项 |
| EXE 身份 | **PASS** | 路径、SHA-256、版本、文件存在性与授权值一致 |
| 主界面 | **PASS**（初始窗口恢复后） | 显示 Captain AI Hub 正常主界面，无目录索引页/空白页/WebView2 错误页；初始窗口处于最小化/屏幕外，经正常窗口恢复后显示 |
| 设置页面 | **PASS** | 可正常打开设置页；未执行保存/重置等写入 |
| 训练页面 | **PASS** | 可正常打开训练页；未触发训练/扫描/提交等操作 |
| 服务隔离 | **PASS** | 未启动 Ollama/ComfyUI/Python 等服务进程，无应用树到 8188/11434/8199 的连接，无新增监听 |
| 网络监控 | **INCONCLUSIVE** | 进程级记录完整；但主进程/WebView2 到 20.184.175.0、40.99.34.2、150.171.27.11 的 443 连接无法解释（无 DNS/SNI/调用来源），必须标记未解决 |
| 正常退出 | **PASS** | 通过标题栏关闭按钮关闭，主进程与全部 WebView2 子进程正常退出，无残留；退出码未获取但不影响退出事实 |
| 数据保护 | **PASS** | 数据库内容哈希一致；Beauty/训练历史未变；仅追加预期启动日志及 WebView2 profile 运行时更新，无未授权业务写入，未清理/恢复任何差异 |
| Git 保护 | **PASS** | HEAD/branch/status 启动前后完全一致（156 条 diff=0）；未执行任何 Git 写操作 |
| 受保护文件 | **PASS** | 新测试 EXE、旧测试 EXE、生产 EXE、Releases、RTA-5B-1/safe-build EXE 哈希均未变 |

---

## 9. 最终结论与未解决问题

**最终结论：INCONCLUSIVE**

已解决/确认：
1. 前端路径修复有效：新 EXE 正常显示 Captain AI Hub UI，设置页和训练页均可打开，不再出现 `file://` 目录索引页。
2. `runtime-test-no-services` 行为正常：无服务进程启动、无 8188/11434/8199 连接或新增监听。
3. 正常退出、无残留进程、数据库内容未变、Beauty/训练历史未变、Git 与受保护 EXE 未变。

**尚未解决（导致最终不为 PASS）：**
- 运行期间仍观测到公网 443 连接：
  - 主进程 `26348` → `20.184.175.0:443`；
  - WebView2 浏览器进程 `27000` → `20.184.175.0:443`、`40.99.34.2:443`（2 条）；
  - WebView2 网络服务进程 `20684` → `150.171.27.11:443`。
- 本轮被动轮询记录了 PID、名称、端点、状态和出现/消失时间，但未获取 DNS 缓存命中、SNI 或 socket 创建调用栈，不能凭 IP 或进程类型推断服务商、域名或业务用途；这些连接来源未解释，属于未解决项。本轮未修复网络问题（不在授权范围内）。

**其他观察项（供复审）：**
- 启动前存在一个早于本轮、启动于 23:04 的同一测试 EXE 既有实例 PID 10040（最小化、占用数据库）；经用户明确授权先正常关闭，再执行本轮全新启动验收。
- lh248 在本地 Administrators 组成员列表中，但当前进程为 UAC 过滤 Medium 令牌；身份/SID/Explorer 会话匹配预期。
- 新实例启动后窗口初始位于最小化/屏幕外，正常恢复窗口后 UI 正常；建议复审确认该行为是否与启动方式/会话环境有关。

---

## 10. 截图、日志和证据文件清单

证据目录：`C:\Users\lh248\Documents\deepseek-harness\default-workspace\rta-5b-2-runtime-acceptance-evidence\`

| 文件 | 内容 |
|---|---|
| [00-precheck.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/00-precheck.txt>) | whoami/SID/Session/Explorer/管理员组/EXE 身份核验 |
| [existing-instance.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/existing-instance.txt>)、[existing-instance-close.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/existing-instance-close.txt>) | 既有实例 PID 10040 信息与正常关闭记录 |
| [01-pre-git-status.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/01-pre-git-status.txt>)、[02-pre-snapshot-with-existing-instance.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/02-pre-snapshot-with-existing-instance.txt>) | 初期快照（含既有实例运行时、数据库被占用状态；仅作留证） |
| [03-pre-snapshot-clean.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/03-pre-snapshot-clean.txt>)、[03-pre-git-status-clean.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/03-pre-git-status-clean.txt>) | 既有实例关闭后的干净启动前快照：Git、EXE、AppData/DB、端口、相关进程 |
| [04-launch.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/04-launch.txt>)、[app-stdout.log](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/app-stdout.log>)、[app-stderr.log](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/app-stderr.log>) | 新实例启动记录与完整 stdout/stderr |
| [05-startup-desktop.png](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/05-startup-desktop.png>)、[06-main-desktop.png](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/06-main-desktop.png>)、[06-main-window.png](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/06-main-window.png>) | 启动/恢复后的桌面与主窗口截图 |
| [07-main-clean.png](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/07-main-clean.png>)、[07-sidebar.png](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/07-sidebar.png>) | 主界面与左侧导航清晰截图 |
| [08-train-page.png](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/08-train-page.png>)、[09-settings-page.png](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/09-settings-page.png>) | 训练页、设置页截图 |
| [10-mid-snapshot.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/10-mid-snapshot.txt>) | 运行中进程树（含 WebView2 角色/命令行）、应用树 TCP、目标端口、服务进程、DNS 检查 |
| [run-monitor.jsonl](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/run-monitor.jsonl>)、[monitor.ps1](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/monitor.ps1>)、[network-summary.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/network-summary.txt>)、[external-tcp-events.csv](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/external-tcp-events.csv>)、[service-isolation.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/service-isolation.txt>) | 被动网络/进程监控原始与汇总证据 |
| [11-close-action.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/11-close-action.txt>)、[exit-wait.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/exit-wait.txt>) | 正常关闭按钮点击/时间、主进程退出时间 |
| [04-post-snapshot.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/04-post-snapshot.txt>)、[05-post-git-status.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/05-post-git-status.txt>)、[data-diff.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/data-diff.txt>)、[webview-local-changes.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/webview-local-changes.txt>) | 退出后进程/端口/AppData/Git 与启动前后差异证据 |
| [uia-main.txt](<C:/Users/lh248/Documents/deepseek-harness/default-workspace/rta-5b-2-runtime-acceptance-evidence/uia-main.txt>) | 主窗口 UIA 结构记录（WebView2 内容层由截图验证） |

**最终判定声明：** 本轮只做验证，未修复代码、未修改配置/源码/Git、未调用服务 API、未启动服务、未主动访问公网；唯一已执行的关闭操作是经用户授权正常关闭既有测试实例及完成验收后正常关闭本轮测试实例。整体结论 **INCONCLUSIVE**，等待独立复审和后续网络来源调查。
