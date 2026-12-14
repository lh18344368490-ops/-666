# CAH-AILS-G0-B-RTA-5B-2-TEST-NETWORK-GUARD-IMPLEMENTATION-REPORT-001

**任务：RTA-5B-2-TEST-NETWORK-GUARD-001**
**性质：小范围安全补丁实施**
**基线 HEAD：`b0592d37622583c6d9ba69e7a2b473d2aab30dd1`**
**实施结果：`IMPLEMENTATION_COMPLETED`**

> 本报告对应严格限定范围的 5 文件补丁。未启动 Captain AI Hub、未运行测试 EXE、未做公网请求或运行时网络验收。全仓 `cargo fmt --check` 存在既有格式差异（见第 8 节），本次修改的 3 个 Rust 文件单独执行 `rustfmt --check` 通过；未修改任何授权范围外文件。

---

## 1. 实际修改文件清单

仅修改以下 5 个现有文件：

| # | 文件 | 修改类型 |
|---|---|---|
| 1 | `src/pages/Settings.tsx` | 前端测试模式按钮/事件入口防护 |
| 2 | `src/pages/Chat.tsx` | 前端以图搜图按钮/`runReverse` 入口防护 |
| 3 | `src-tauri/src/search.rs` | `search` 公网入口编译期 feature 防护 |
| 4 | `src-tauri/src/reverse.rs` | `reverse_search` 公网入口编译期 feature 防护 |
| 5 | `src-tauri/src/characters.rs` | `official_lookup` / `anilist_search_characters` 编译期 feature 防护 |

未新增、删除、移动或修改其他文件；未修改 `lib.rs` 命令注册、`Cargo.toml`、`Cargo.lock`、Tauri 配置、CSP、`src/api.ts` 或其他前端文件。

**范围证据：** 本任务开始时间（约 `2026-12-15 00:41:30`）之后，项目目录中除构建产物外的源文件只有上述 5 个文件的修改时间发生变化；Git 基线中的既有修改全部保留。

---

## 2. 每个授权文件修改前后的 SHA-256

| 文件 | 修改前 SHA-256 | 修改后 SHA-256 |
|---|---|---|
| `src/pages/Settings.tsx` | `2C11FDCF83D393A6F5A14CFD796EE12B60591AF2FC87C8F5F24602BB4B6A95E2` | `2AD75C0EE92556528EB06E3221601B666DC93C795D255F6E67CB7F41B21EA5CC` |
| `src/pages/Chat.tsx` | `34EBF940E8260DF7693474ACCD17F8A7E0BDEA8C088ED15FD11960B16DA31DDD` | `80D59587959342C39C62051D9FD35BA198F53C6E839AD96FCFD53CC68074F370` |
| `src-tauri/src/search.rs` | `FD8A23404F1A1A6AEBDA886CF5428635F5EB7CDBCD0C8F99FBE5DD578CBF5413` | `038F7847396E6D11EA69F399929B1418D2EDF0551E20E3B28A5ECD5A937663D0` |
| `src-tauri/src/reverse.rs` | `FDB163484AC963E9B3693ABF39CA06876783CBF97196271711C3F8D40C8357AB` | `ED883B55A2FC4D6DDB091B725C7FAFE01A2136BF21B0D67281641492420D8C0F` |
| `src-tauri/src/characters.rs` | `FD3B4811C7833C69D2D12BD43E791D04C0959F5E0377C45683A5E763CAC40485` | `2480FDF3C3959254B24D05585E9A4A883D73468A5681771934EF3F77B6C31AE1` |

---

## 3. 被保护入口的具体函数名称

### 3.1 前端

| 文件 | 入口 | 防护 |
|---|---|---|
| `src/pages/Settings.tsx` | SearXNG “连通性自检”按钮 | `disabled={RUNTIME_TEST_MODE || searxBusy}`；`onClick` handler 在调用 `searxProbe` 之前检查 `RUNTIME_TEST_MODE` 并 return |
| `src/pages/Chat.tsx` | 历史消息上的“以图搜图”按钮 | `disabled={RUNTIME_TEST_MODE || visionBusy}` |
| `src/pages/Chat.tsx` | `runReverse()` | 函数入口检查 `RUNTIME_TEST_MODE`，设置提示、关闭 consent、直接 return；`reverseSearch` 不会被调用 |

### 3.2 Rust（编译期 `runtime-test-no-services`）

| 文件 | 被保护函数 | 测试模式返回 |
|---|---|---|
| `src-tauri/src/search.rs` | `searx_probe` | `Err(RUNTIME_TEST_DISABLED)` |
| `src-tauri/src/search.rs` | `web_search` | `SearchOutcome { error: Some(RUNTIME_TEST_DISABLED), results: [] }` |
| `src-tauri/src/search.rs` | `fetch_page` | `PageDoc { error: Some(RUNTIME_TEST_DISABLED) }` |
| `src-tauri/src/search.rs` | `reverse_image_search` | `ReverseOutcome { error: Some(RUNTIME_TEST_DISABLED), results: [] }` |
| `src-tauri/src/reverse.rs` | `reverse_search` | `ReverseOutcome { error: Some(RUNTIME_TEST_DISABLED), matches: [] }` |
| `src-tauri/src/characters.rs` | `official_lookup` | `LookupOutcome { error: Some(RUNTIME_TEST_DISABLED), hits: [] }` |
| `src-tauri/src/characters.rs` | `anilist_search_characters` | `AniOutcome { error: Some(RUNTIME_TEST_DISABLED), items: [] }` |

`reverse_image_search` 在当前源码中存在，已纳入防护。

---

## 4. 前端按钮与事件处理函数防护证据

### 4.1 `src/pages/Settings.tsx`

修改位置：

- `Settings.tsx:710-735`：
  - 按钮 `disabled={RUNTIME_TEST_MODE || searxBusy}`（第 712 行）
  - `title={RUNTIME_TEST_MODE ? RUNTIME_TEST_DISABLED : undefined}`（第 713 行）
  - 事件处理入口：
    ```ts
    if (RUNTIME_TEST_MODE) {
      setSearxMsg(RUNTIME_TEST_DISABLED);
      return;
    }
    ```
  - 此后才读取地址并调用 `searxProbe(base)`（第 726 行）。

**结论：** 测试模式下按钮不可用，且即使事件处理函数被直接触发，也会在 `searxProbe` 调用前拒绝并返回；不存在测试模式调用 `searxProbe` 的路径。正常生产模式下 `RUNTIME_TEST_MODE` 为 false，`disabled`/`title`/handler 判断不影响原有行为。

### 4.2 `src/pages/Chat.tsx`

修改位置：

- `Chat.tsx:281-286`：`runReverse()` 入口：
  ```ts
  if (RUNTIME_TEST_MODE) {
    setNotice(RUNTIME_TEST_DISABLED);
    setConsent(null);
    return;
  }
  ```
- `Chat.tsx:1205-1208`：历史消息上的反搜图按钮：
  ```tsx
  disabled={RUNTIME_TEST_MODE || visionBusy}
  title={RUNTIME_TEST_MODE ? RUNTIME_TEST_DISABLED : undefined}
  ```

**其他入口检查：**

- 确认弹窗的“同意并上传”按钮（`Chat.tsx:1460-1461`）调用的是 `runReverse()`；测试模式下 `runReverse()` 在入口直接 return，弹窗其他入口无法绕过。
- `sendVision()` 内部自动反查块（`Chat.tsx:405-420`）位于已存在的 `sendVision()` 测试模式检查之后（`Chat.tsx:323-326`），且 `runReverse` 及 Rust 命令均有独立防护。
- 普通 `send()` 仍在 `Chat.tsx:508-511` 有测试模式检查，输入/发送按钮也保持原有测试禁用。

**结论：** 测试模式下按钮禁用，`runReverse` 入口拒绝并清除 consent；生产模式下两个判断均为 false，按钮行为、确认弹窗与反搜图流程保持不变。

---

## 5. Rust 命令入口的 feature 防护证据

所有新增 Rust 防护均为 `#[cfg(feature = "runtime-test-no-services")]` 编译期分支，位于对应函数最前面，先于任何 HTTP 客户端创建、图片解码/上传或网络请求。

### 5.1 `src-tauri/src/search.rs`

| 函数 | 位置 | 测试分支行为 | 后续原有生产逻辑 |
|---|---|---|---|
| `searx_probe` | 第 454-459 行 | 返回 `Err(RUNTIME_TEST_DISABLED)`，位于 `base.trim()`、`client()` 之前 | 未删除/未改写 |
| `web_search` | 第 495-506 行 | 返回带 `error=Some(RUNTIME_TEST_DISABLED)`、空结果的 `SearchOutcome`，位于 `Instant::now()`、`q`、引擎调用之前 | 未删除/未改写 |
| `fetch_page` | 第 598-610 行 | 返回带 `error=Some(RUNTIME_TEST_DISABLED)`、空正文的 `PageDoc`，位于 `Instant::now()`、`client()` 之前 | 未删除/未改写 |
| `reverse_image_search` | 第 711-721 行 | 返回带 `error=Some(RUNTIME_TEST_DISABLED)`、空结果的 `ReverseOutcome`，位于图片解码、`reqwest::Client::builder()`、multipart 上传和 `POST` 之前 | 未删除/未改写 |

### 5.2 `src-tauri/src/reverse.rs`

- `reverse_search`（第 343-359 行）在函数最前面返回带 `error=Some(RUNTIME_TEST_DISABLED)`、空 `matches` 的 `ReverseOutcome`。
- 分支位于 `Instant::now()`、`decode(&image_b64)`、provider 分发及任何 client/上传之前。
- `provider` 与 `needs_proxy` 保留兼容返回；生产代码从第 360 行开始，原逻辑未删除/未改写。

### 5.3 `src-tauri/src/characters.rs`

- `official_lookup`（第 122-133 行）：函数最前面返回带 `error=Some(RUNTIME_TEST_DISABLED)`、空 `hits` 的 `LookupOutcome`，位于 `search::web_search` 调用之前。
- `anilist_search_characters`（第 175-185 行）：函数最前面返回带 `error=Some(RUNTIME_TEST_DISABLED)`、空 `items` 的 `AniOutcome`，位于 `reqwest::Client::builder()` 和 GraphQL 请求之前。
- 两个函数均保留原有签名和 `#[tauri::command]` 接口。

**通用要求检查：**

| 要求 | 结果 |
|---|---|
| 使用现有 `runtime-test-no-services` feature | 是：所有 Rust 防护均使用该 feature |
| 测试构建下在实际网络请求发生前拒绝 | 是：均位于函数进入处，先于 HTTP client / 上传 / 请求 |
| 不只依赖 React 按钮禁用 | 是：Rust 命令入口独立防护 |
| 不依赖 CSP | 是：未修改 CSP，Rust 侧直接拒绝 |
| 保留原函数签名、IPC 接口和生产逻辑 | 是：仅增加 cfg 分支，未改签名/注册/生产函数体 |
| 返回兼容明确错误，不伪装成功 | 是：使用 `RUNTIME_TEST_DISABLED`；返回类型结构保持兼容，错误字段为 `Some(...)` |
| 测试模式不创建 HTTP client / 请求 / 上传 | 是：分支先于这些代码；`reverse_image_search` 与 `reverse_search` 的上传路径均不可达 |

---

## 6. 测试模式下的拒绝行为验证结果

本轮未启动应用或测试 EXE，按授权只做源码检查、TypeScript 检查和 Rust 编译检查。验证结果：

| 入口 | 防护证据 | 测试模式返回 | 验证 |
|---|---|---|---|
| Settings SearXNG 自检 | 按钮 `disabled` + handler 入口 `if (RUNTIME_TEST_MODE)` | 提示 `RUNTIME_TEST_DISABLED`，不调用 `searxProbe` | 静态检查通过；TypeScript 通过 |
| Chat 历史反搜图 | 按钮 `disabled` + `runReverse` 入口检查 | `setNotice(RUNTIME_TEST_DISABLED)`、清除 consent、不调用 `reverseSearch` | 静态检查通过；TypeScript 通过 |
| Chat 确认弹窗 | 确认按钮调用 `runReverse`，且 `runReverse` 已防护 | 无法进入上传流程 | 源码调用链检查通过 |
| `search::searx_probe` | 函数入口 `cfg` 分支 | `Err(RUNTIME_TEST_DISABLED)` | test feature 编译检查通过 |
| `search::web_search` | 函数入口 `cfg` 分支 | `SearchOutcome.error` 为 `RUNTIME_TEST_DISABLED` | test feature 编译检查通过 |
| `search::fetch_page` | 函数入口 `cfg` 分支 | `PageDoc.error` 为 `RUNTIME_TEST_DISABLED` | test feature 编译检查通过 |
| `search::reverse_image_search` | 函数入口 `cfg` 分支 | `ReverseOutcome.error` 为 `RUNTIME_TEST_DISABLED` | test feature 编译检查通过 |
| `reverse::reverse_search` | 函数入口 `cfg` 分支 | `ReverseOutcome.error` 为 `RUNTIME_TEST_DISABLED` | test feature 编译检查通过 |
| `characters::official_lookup` | 函数入口 `cfg` 分支 | `LookupOutcome.error` 为 `RUNTIME_TEST_DISABLED` | test feature 编译检查通过 |
| `characters::anilist_search_characters` | 函数入口 `cfg` 分支 | `AniOutcome.error` 为 `RUNTIME_TEST_DISABLED` | test feature 编译检查通过 |

**说明：** 没有执行 Rust 单元测试或运行时调用（任务只授权静态/编译验证，且不得启动 App/测试 EXE）；上述验证为源码入口覆盖检查 + 启用 `runtime-test-no-services` 的 `cargo check`。可执行层测试需由独立复审阶段决定。

---

## 7. 生产模式行为保持不变的证据

- Rust 5 个文件的新增逻辑全部在 `#[cfg(feature = "runtime-test-no-services")]` 分支内；未启用该 feature 时，这些分支完全不被编译，原函数体从函数入口后的第一行原样保留。
- 未改动任何原有请求 URL、HTTP client 构建方式、请求参数、图片上传构造、正常返回结构或错误处理。
- 命令注册未改动：`lib.rs` 的 `invoke_handler` 和命令签名保持原样。
- 前端：
  - `Settings.tsx` 仅在 `disabled` 条件中追加 `RUNTIME_TEST_MODE ||`，并增加 test-mode 的 `title` 和 handler 早退；生产模式下 `RUNTIME_TEST_MODE` 为 false，`searxProbe` 调用路径不变。
  - `Chat.tsx` 仅在按钮 `disabled` 条件中追加 `RUNTIME_TEST_MODE ||`，并增加 `runReverse` 的 test-mode 早退；生产模式下流程不变。
- 已执行无 feature 的生产构建 `cargo check`，退出码 0。

---

## 8. TypeScript、Rust 检查结果及完整退出码

命令环境：`CARGO_HOME=D:\AI-Development\Rust.cargo`，`RUSTUP_HOME=D:\AI-Development\Rust.rustup`，Rust 工具链位于 `D:\AI-Development\Rust.cargo\bin`，工作目录 `D:\AI-Development\Projects\CaptainAIHub`。

| # | 命令 | 退出码 | 结果 / 说明 |
|---|---|---|---|
| 1 | `.\node_modules\.bin\tsc.cmd --noEmit` | **0** | TypeScript 检查通过；无输出（`tsc.log` 为空） |
| 2 | `cargo fmt --manifest-path D:\AI-Development\Projects\CaptainAIHub\src-tauri\Cargo.toml -- --check` | **1** | 全仓格式检查失败，257 处既有差异，涉及 `adapters.rs`、`beauty_*.rs`、`boot.rs`、`comfy.rs`、`config_store.rs`、`lib.rs`、`services.rs`、`train.rs` 等**授权范围外**文件；本次修改的 3 个 Rust 文件不在差异列表中。未执行任何格式化写操作。 |
| 3 | `rustfmt --edition 2021 --check src-tauri/src/search.rs src-tauri/src/reverse.rs src-tauri/src/characters.rs` | **0** | 本次修改的 3 个 Rust 文件格式检查通过；无输出 |
| 4 | `cargo check --manifest-path ... --locked --offline --features runtime-test-no-services` | **0** | 测试 feature 编译检查通过；使用既有 `target-check-test` 目录，Finished `dev` profile in 8.12s；109 条现有警告，无新增错误 |
| 5 | `cargo check --manifest-path ... --locked --offline` | **0** | 生产 feature 编译检查通过；使用既有 `target-check-prod` 目录，Finished `dev` profile in 6.96s；23 条现有警告，无错误 |

日志文件位于工作区证据目录：

- `rta-5b-2-test-network-guard-evidence/tsc.log`
- `rta-5b-2-test-network-guard-evidence/cargo-fmt-check.log`
- `rta-5b-2-test-network-guard-evidence/rustfmt-3files-check.log`
- `rta-5b-2-test-network-guard-evidence/cargo-check-test-feature.log`
- `rta-5b-2-test-network-guard-evidence/cargo-check-production.log`

**关于第 2 项的结论：** 全仓 `cargo fmt --check` 的失败由仓库既有未格式化文件造成，与本次补丁无关；这些文件不在授权修改范围内，按授权未处理。本次补丁涉及的 3 个 Rust 文件经独立 `rustfmt --check` 通过；必要编译检查全部通过。

---

## 9. Git HEAD、分支及工作区状态前后对比

| 项 | 修改前 | 修改后 | 说明 |
|---|---|---|---|
| HEAD | `b0592d37622583c6d9ba69e7a2b473d2aab30dd1` | 相同 | 未变 |
| 分支 | `master` | 相同 | 未变 |
| `git status --porcelain` 条目数 | 156（43 modified、113 untracked） | 159（46 modified、113 untracked） | 新增的 3 个 modified 条目恰为 `src-tauri/src/search.rs`、`src-tauri/src/reverse.rs`、`src-tauri/src/characters.rs` |
| 既有工作区修改 | 保留 | 保留 | `src/pages/Settings.tsx`、`src/pages/Chat.tsx` 原本已在既有 modified 列表中，本次在其上追加授权修改 |
| 新增/删除/移动文件 | 无 | 无 | untracked 数量保持 113；无删除、无新增跟踪文件 |
| Git 写操作 | 无 | 无 | 未执行 reset/clean/checkout/stash/commit/add |

**工作区差异核对：** 将调查开始时使用的 156 条状态基线（`rta-5b-2-runtime-acceptance-2-evidence/01-pre-git.txt`）与修改后 `git status --porcelain` 对比，差异仅 3 行，均为上述 Rust 文件：

```
 M src-tauri/src/characters.rs
 M src-tauri/src/reverse.rs
 M src-tauri/src/search.rs
```

`Settings.tsx` 与 `Chat.tsx` 在基线中已属于既有 modified 文件，因此不新增状态条目；其原有未提交改动均被保留。按文件修改时间核对，本任务开始后项目内（构建产物目录之外）发生变化的文件为授权 5 个文件，无其他文件。

**证据：** `rta-5b-2-test-network-guard-evidence`（工作区）；Git 只读查询（`rev-parse`、`branch --show-current`、`status --porcelain`）。

---

## 10. 明确声明

- 未启动 Captain AI Hub，未启动任何测试 EXE 或生产 EXE。
- 未启动、停止或重启 Ollama、ComfyUI、Python 或其他服务。
- 未发送任何公网请求，未执行 DNS 查询/IP 探测/网络验收。
- 未修改 SQLite 数据库、用户配置、训练数据、注册表、防火墙、代理或网络配置。
- 未修改 `.tmp-tests`。
- 未运行会生成临时测试文件的测试工具；仅执行 TypeScript 类型检查和 Rust 格式/编译检查，编译产物写入既有 build/target 目录；验证日志写入工作区证据目录，不在项目源码目录新增文件。
- 未修改授权范围外源码文件；仅修改第 1 节列出的 5 个现有文件。

---

## 11. 完成状态

**`IMPLEMENTATION_COMPLETED`**

本补丁范围内：
- 5 个授权文件以外无源码修改；
- 指定的前端和 Rust 公网入口在 `runtime-test-no-services` 测试构建下均有入口级拒绝路径；
- 前端按钮禁用且事件处理函数入口拒绝；
- Rust 命令不依赖前端/CSP，直接 IPC 调用也被函数入口的编译期 feature 分支阻断；
- 生产模式逻辑保持不变；
- TypeScript 检查通过，测试 feature 和生产 feature 的 `cargo check` 均通过，修改的 3 个 Rust 文件格式检查通过。

**待独立只读复审。** 注意：全仓 `cargo fmt --check` 的既有格式基线差异不属于本次补丁范围，未修改任何范围外文件。
