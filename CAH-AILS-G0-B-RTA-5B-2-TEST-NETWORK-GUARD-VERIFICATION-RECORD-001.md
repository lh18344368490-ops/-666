# CAH-AILS-G0-B-RTA-5B-2-TEST-NETWORK-GUARD-VERIFICATION-RECORD-001

**类型：RTA-5B-2-TEST-NETWORK-GUARD 实施后补充核验记录**
**核验时间：2026-12-15 00:53–00:55（Asia/Shanghai）**
**补充内容：5 个修改后源码文件 SHA-256 核验 + 测试模式下 7 个 Rust 公网入口调用拦截测试**

---

## 1. 五个修改后源码文件 SHA-256 核验

以下值由当前工作区文件直接计算，并与主实施报告记录的实施后 SHA-256 完全一致：

| 文件 | 大小 | 修改后 SHA-256 | 核验 |
|---|---:|---|---|
| `src/pages/Settings.tsx` | 36,163 B | `2AD75C0EE92556528EB06E3221601B666DC93C795D255F6E67CB7F41B21EA5CC` | 一致 |
| `src/pages/Chat.tsx` | 59,444 B | `80D59587959342C39C62051D9FD35BA198F53C6E839AD96FCFD53CC68074F370` | 一致 |
| `src-tauri/src/search.rs` | 29,620 B | `038F7847396E6D11EA69F399929B1418D2EDF0551E20E3B28A5ECD5A937663D0` | 一致 |
| `src-tauri/src/reverse.rs` | 13,021 B | `ED883B55A2FC4D6DDB091B725C7FAFE01A2136BF21B0D67281641492420D8C0F` | 一致 |
| `src-tauri/src/characters.rs` | 9,639 B | `2480FDF3C3959254B24D05585E9A4A883D73468A5681771934EF3F77B6C31AE1` | 一致 |

实施前 SHA-256（用于对照）：

| 文件 | 实施前 SHA-256 |
|---|---|
| `src/pages/Settings.tsx` | `2C11FDCF83D393A6F5A14CFD796EE12B60591AF2FC87C8F5F24602BB4B6A95E2` |
| `src/pages/Chat.tsx` | `34EBF940E8260DF7693474ACCD17F8A7E0BDEA8C088ED15FD11960B16DA31DDD` |
| `src-tauri/src/search.rs` | `FD8A23404F1A1A6AEBDA886CF5428635F5EB7CDBCD0C8F99FBE5DD578CBF5413` |
| `src-tauri/src/reverse.rs` | `FDB163484AC963E9B3693ABF39CA06876783CBF97196271711C3F8D40C8357AB` |
| `src-tauri/src/characters.rs` | `FD3B4811C7833C69D2D12BD43E791D04C0959F5E0377C45683A5E763CAC40485` |

---

## 2. 测试模式下七个 Rust 入口的调用拦截测试

### 2.1 测试方式与运行环境

为不改动项目实施文件及已导出的补丁，测试在 `%TEMP%` 下的临时源码副本中执行，临时副本只追加测试模块，不修改任何生产源码；测试结束后临时副本已删除。

执行命令（在临时副本中）：

```text
cargo test --manifest-path <TEMP>\rta-5b-2-guard-tests-...\src-tauri\Cargo.toml \
  --locked --offline --features runtime-test-no-services \
  --lib runtime_test_network_guard_tests -- --nocapture
```

环境：`CARGO_HOME=D:\AI-Development\Rust.cargo`，`RUSTUP_HOME=D:\AI-Development\Rust.rustup`，`CARGO_NET_OFFLINE=true`。

### 2.2 测试结果汇总

- **退出码：0**
- **结果：7 passed；0 failed；0 ignored；397 filtered out；finished in 0.00s**
- 测试构建启用：`runtime-test-no-services`
- 每个测试都断言被调用函数返回 `RUNTIME_TEST_DISABLED`，且不产生结果数据；测试未启动 App、未启动测试 EXE，也未主动发起外部请求。

| # | Rust 入口 | 测试名称 | 测试输入 / 断言 | 结果 |
|---|---|---|---|---|
| 1 | `search::searx_probe` | `search::runtime_test_network_guard_tests::searx_probe_blocked` | 输入空 base；断言返回 `Err(RUNTIME_TEST_DISABLED)` | **PASS** |
| 2 | `search::web_search` | `search::runtime_test_network_guard_tests::web_search_blocked` | 空关键词；断言 `error=Some(RUNTIME_TEST_DISABLED)`、结果为空、engine 为 `-` | **PASS** |
| 3 | `search::fetch_page` | `search::runtime_test_network_guard_tests::fetch_page_blocked` | 输入 `not-a-url`；断言 `error=Some(RUNTIME_TEST_DISABLED)`、正文为空 | **PASS** |
| 4 | `search::reverse_image_search` | `search::runtime_test_network_guard_tests::reverse_image_search_blocked` | 输入 `not-base64`；断言 `error=Some(RUNTIME_TEST_DISABLED)`、结果为空、provider 为 `trace.moe` | **PASS** |
| 5 | `reverse::reverse_search` | `reverse::runtime_test_network_guard_tests::reverse_search_blocked` | `not-base64` / provider `trace`；断言 `error=Some(RUNTIME_TEST_DISABLED)`、matches 为空、`needs_proxy=false` | **PASS** |
| 6 | `characters::official_lookup` | `characters::runtime_test_network_guard_tests::official_lookup_blocked` | 空查询；断言 `error=Some(RUNTIME_TEST_DISABLED)`、hits 为空、official_count 为 0 | **PASS** |
| 7 | `characters::anilist_search_characters` | `characters::runtime_test_network_guard_tests::anilist_search_characters_blocked` | 输入 `runtime-test-guard`；断言 `error=Some(RUNTIME_TEST_DISABLED)`、items 为空 | **PASS** |

### 2.3 原始测试输出摘要

```text
running 7 tests
test search::runtime_test_network_guard_tests::searx_probe_blocked ... ok
test search::runtime_test_network_guard_tests::reverse_image_search_blocked ... ok
test search::runtime_test_network_guard_tests::web_search_blocked ... ok
test reverse::runtime_test_network_guard_tests::reverse_search_blocked ... ok
test characters::runtime_test_network_guard_tests::official_lookup_blocked ... ok
test characters::runtime_test_network_guard_tests::anilist_search_characters_blocked ... ok
test search::runtime_test_network_guard_tests::fetch_page_blocked ... ok
test result: ok. 7 passed; 0 failed; 0 ignored; 0 measured; 397 filtered out; finished in 0.00s
```

完整测试日志：`rta-5b-2-test-network-guard-evidence/runtime-test-seven-entries.log`

---

## 3. 核验后项目状态

| 项 | 结果 |
|---|---|
| HEAD | `b0592d37622583c6d9ba69e7a2b473d2aab30dd1` |
| 分支 | `master` |
| Git status | 159 条（46 modified、113 untracked），与实施报告完成时一致 |
| 授权 5 文件 SHA-256 | 与第 1 节、实施报告完全一致 |
| 临时测试模块是否存在于项目 | 否（仅在临时副本中存在，已删除） |
| App / 测试 EXE | 未启动 |
| 公网主动请求 | 无 |
| 数据库 / 用户数据 | 未修改 |

**结论：五个修改后源码文件 SHA-256 核验一致；测试模式下七个 Rust 公网入口均通过调用拦截测试，7/7 PASS。**
