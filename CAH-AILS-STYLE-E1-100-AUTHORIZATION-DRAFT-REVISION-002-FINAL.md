# CAH-AILS-STYLE-E1-100-AUTHORIZATION-DRAFT-REVISION-002-FINAL

**E1-100 单次 Bucket-V1 / 100 optimizer steps LoRA 训练实验最终授权草案（待负责人授权）**

- 修订任务：`CAH-AILS-STYLE-E1-100-PATH-VERIFICATION-FIX-001`
- 草案状态：**DRAFT_AWAITING_OWNER_AUTHORIZATION**
- 修订自：`CAH-AILS-STYLE-E1-100-AUTHORIZATION-DRAFT-REVISION-001-FINAL.md`（SHA-256 `DABF151EFCA0513624620BFD597B1340B53A75940B5704D489D4079DAC556787`）；原 Rev.001 与更早的 `CAH-AILS-STYLE-E1-100-AUTHORIZATION-DRAFT-001.md`（SHA-256 `D497A63EDE3E6D0663CC0BBEA40E4220553C1DB6D04BE6076B90259375C5FF85`）均保留、不覆盖
- 项目：`D:\AI-Development\Projects\CaptainAIHub`
- 基线：`master` / `b0592d37622583c6d9ba69e7a2b473d2aab30dd1`
- **本文件仍是待审批草案，不是已生效的训练、推理或应用启动授权。** 只有项目负责人明确授权 E1-100 后，才可进入执行。执行时允许启动已存在且经确认的 Captain AI Hub EXE 与必要的本地 ComfyUI；但不得构建、替换生产 EXE、安装/升级依赖或修改源码。

---

## 1. 实验目标与假设

### 1.1 唯一目标

固定其余条件，**只把训练步数从 B2 的 20 optimizer steps 提高到 100 optimizer steps**，运行一次新的 Bucket-v1 LoRA 训练，检验训练预算是否是当前画风表现不理想的限制之一，并留下可审计的执行、桶级采样与权重证据。

### 1.2 主假设（已修订）

- **H1（训练预算，探索性）：** 在相同数据集、Caption、Rank/Alpha、LR、优化器、Batch、GradAccum、BF16、Checkpointing/Offload、Seed 与推理协议下进行一次单次 100 步训练；经后续**另行授权**的固定推理评价，观察其画风/触发词相关表现是否与 B2 的 20 步结果不同。该假设尚待验证，不预设“100 步一定学会”或“效果一定增强”。
- **权重变化表述边界：** B2 缺少训练前初始化权重快照；E1 原则上也不增加为比较而设计的训练改动。因此**不得声称可以严格比较 B2 与 E1 的逐权重训练变化量或做因果归因**；单次实验只比较最终产物/推理观察，不能从最终权重统计反推出两次训练每一步增量。
- **初始化统计（可选）：** 若现有已存在接口能在不改变训练行为的前提下提供 E1 初始化权重统计，可以记录；否则不记录、不增加源码改动（见 3.4）。该统计缺失不作为 E1 停止条件。
- **不预设结论：** 100 步只是单次实验档位，不是已调好的正式参数；即使训练完成，也不能仅凭权重幅度、loss 或“无 OOM”宣称画风验收通过。后续推理/画风评价必须独立授权。 **[D]**

### 1.3 不在本次范围

- 不做 300 步或更长训练；不自动续训。
- 不训练 C1/B2 的追加步骤；不修改/覆盖 B2、C1。
- 不执行推理、不做正式画风验收；推理需独立授权。
- 不修改 Caption、V1、Bucket-v1、原始素材、LoRA、模型、源码、配置、数据库、Git、生产 EXE。
- 不允许构建、替换生产 EXE、安装、升级或卸载依赖。
- 不允许为避免每图采样不可观测而修改 ComfyUI 源码或工作流。

---

## 2. 固定环境、基线与保护对象

### 2.1 获授权后允许使用的环境与 EXE

- **已存在且经确认的 Captain AI Hub EXE（本草案指定的 B2 已验证构建）：**
  - 路径：`D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\release-build-validation-001\release\captain-ai-hub.exe`
  - 本修订执行只读核对值（2026-12-15）：存在；大小 **14,307,840 B**；SHA-256 **`4532D68011DCD01497DA717B6FB2B14AB23C1FBB64703DAEF6B8C30B36DD2664`**；ProductVersion/FileVersion **0.15.48**。
  - 上述值是本次修订的只读预检记录；**E1 执行前必须重新核对路径、大小、SHA-256、版本以及与 B2 环境的兼容性**。任一项无法确认、文件变化或哈希不匹配 → 立即停止，不构建、不替换、不自动改用其他 EXE。若负责人指定其他已有 EXE，必须事先提供其路径/大小/SHA-256/版本及与 B2 兼容性依据，并在执行前同样核对；未确认前停止。
  - 该既有验证版 EXE 的 UI 可能仍显示旧 Alpha 文案；不得依据界面标签推断 `TrainLoraNode` 的真实 Alpha 输入。必须按 B2 已验证的节点输入与历史参数确认 Alpha 固定 1.0（无独立 alpha 输入）；若无法确认，停止。
- ComfyUI 版本：**0.47.3**（与 B2 已验证环境一致）；只允许启动已存在且确认的本地 ComfyUI 0.47.3。
- 底模：`D:\Comfy-Desktop\ComfyUI-Shared\models\checkpoints\sd_xl_base_1.0.safetensors`（已有 B2 使用环境）。本次修订只读核验（2026-12-15）：文件存在；实际绝对路径即此路径；大小 **6,938,078,334 B**；SHA-256 **`31E35C80FC4829D14F90153F4C74CD59C90B779F6AFE05A74CD6120B893F7E5B`**；E1 执行前必须重新核对该文件的存在、绝对路径、大小和 SHA-256，任何一项无法确认即停止，不猜测、不替换模型。
- **执行授权范围（仅获负责人明确授权后）：** 允许启动已存在且经确认的 Captain AI Hub EXE 和必要的本地 ComfyUI；**不允许构建、替换生产 EXE、安装依赖、升级/降级依赖、启动额外服务或修改配置**。不得手工修改 ComfyUI 工作流或用外部脚本绕过 Captain AI Hub 提交训练；不得为记录每图采样次数修改 ComfyUI 源码、工作流或新增节点。
- 允许写入的新产物：由本次应用创建的 `cah_bucket_yslx_style_e1_<owner>` 临时 input 子目录、E1 新 LoRA 输出/共享登记副本、本次运行日志和显存监控记录、本次执行报告。

### 2.2 只读保护对象及基线哈希

| 保护对象 | 基线 SHA-256 / 状态 |
|---|---|
| Git | `master`，HEAD `b0592d37622583c6d9ba69e7a2b473d2aab30dd1`，porcelain 162 条（原有未提交改动保持） |
| 原始授权草案 | `CAH-AILS-STYLE-E1-100-AUTHORIZATION-DRAFT-001.md`，SHA-256 `D497A63EDE3E6D0663CC0BBEA40E4220553C1DB6D04BE6076B90259375C5FF85`，只读、不得覆盖 |
| Bucket-v1 manifest | `857F637638CFE8EAD31A0054BA994A11BD5713A8AE297FD685A3103C5F3DE14E`；20 PNG + 20 TXT；384×576:13、384×704:4、576×384:3 |
| V1 manifest | `00BDCBA6F951CC2F98A57598D9A3477625FE9762CF078A62C940907F0F7AAFE3`（只读保护，不修改） |
| B2 LoRA | `23022C332CD16427E3E3037FCDA4310BB9337D90B30763337E70CB2BA80FF6D1`（102,459,244 B，只读，不覆盖） |
| C1 LoRA | `073AB9BBB983F2D84BB5BB3F02D0C890B9AB6D23CAB7779905FABC5DB2477942`（只读，不覆盖） |
| D1 / D1-5 报告 | D1：`6002A256FF1A53FE62748791C8B74BFE2FFD802B7478F47DA7FB655B925D17AB`；D1-5：`AC3AE989F4B8327D62FF42E116C02ABF764DC8E3B9A3034010EC129ABAFA3C3B` |
| 修正记录 | `CAH-AILS-STYLE-D1-5-CORRECTION-RECORD-001.md`，SHA-256 `3C2DF0C134FE1575A3C0A756D64130A479C81C6A37489A95CD658EB9D4D36D99`（只读，不修改） |
| 原始素材 | `D:\Pixiv 画师「永世离香」（ID：30533471）` 与 `D:\永世离香` 中既有文件（只读，不移动/重命名/覆盖/删除） |
| 项目源码 / 配置 / 数据库 / Cargo 与前端锁 | `D:\AI-Development\Projects\CaptainAIHub` 既有源码、配置、数据库与锁文件（只读，不修改） |
| Git 工作区 | 既有 162 条未提交改动保留；不 commit/tag/reset/checkout/clean/stash |
| 当前 E1 输出前缀 | 只读预检：ComfyUI `output/loras` 与 Shared `models/loras` 中未发现 `yslx_style_e1` / `e1_100` 命中；执行前必须再次检查 |

保护对象在执行前后均需记录大小/mtime/SHA-256；若任一既有文件变化（除本次明确新增的 E1 新产物与 job 新增条目）立即停止并报告。既有历史报告、证据、数据集、LoRA 和项目工作区一律不得覆盖或清理。

---

## 3. 固定训练参数与本次唯一变量

### 3.1 唯一实验变量

- B2：20 optimizer steps。
- E1-100：**100 optimizer steps**（`steps=100`，不是 100 张图片、不是 100 个 epoch；batch=1、grad_accum=1 时为 100 次单图更新）。
- 其余参数全部保持 B2 已验证的运行配置；不得同时改变 LR、Rank、分辨率、Caption、数据或 Bucket 策略。

### 3.2 参数表

| 参数 | E1-100 固定值 | 证据/说明 |
|---|---|---|
| Dataset | `D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-bucket-v1` | 20 张图片 + 20 个同名 Caption；13/4/3；复用，不重新生成 |
| Base model | 实际文件：`D:\Comfy-Desktop\ComfyUI-Shared\models\checkpoints\sd_xl_base_1.0.safetensors`；ComfyUI 模型选择名（ckpt_name）：`sd_xl_base_1.0.safetensors` | SDXL Base 1.0；大小 **6,938,078,334 B**；SHA-256 `31E35C80FC4829D14F90153F4C74CD59C90B779F6AFE05A74CD6120B893F7E5B`（见 2.1） |
| Existing LoRA | `[None]`（不接续 B2/C1） | `TrainLoraNode` 输入；必须新初始化 |
| Algorithm | LoRA | B2 已验证 |
| Rank | 16 | 2D LoRA adapter |
| Alpha | 1.0（节点固定，无 alpha 输入） | B2 已验证节点实现；不修改/不假装有独立 alpha 参数 |
| Learning rate | 0.0001 | B2 历史记录 |
| Optimizer | AdamW | B2 已验证配置 |
| Batch size | 1 | 每次优化器更新 1 张图 |
| Gradient accumulation | 1 | 因此 `total_steps = steps × grad_acc = 100`（`nodes_train.py:1238-1250`） |
| Training dtype | bf16 | B2 已验证 |
| LoRA dtype | bf16 | B2 已验证 |
| Gradient checkpointing | `true`，`checkpoint_depth=5` | B2 已验证；节点会 patch 模型（`nodes_train.py:1214-1221`） |
| Offloading | `true` | B2 已验证；`nodes_train.py:1221-1228` |
| Loss | MSE | B2 已验证 |
| Bucket mode | `true` | Bucket 3/13/4；`ResolutionBucket` 输入列表 |
| bypass_mode | `false` | B2 已验证；走 weight-wrapper 路径 |
| quantized_backward | `false` | B2 已验证 |
| steps | **100** | 本实验唯一改动变量；不得自动增加 |
| Seed | `20261206` | 固定；每步噪声 seed 由节点按 `seed + i*1000` 生成（`nodes_train.py:347-357`） |
| 其他（scheduler 等未暴露项） | 保持节点默认/已验证行为，不新增修改 | 若执行时发现与 B2 不同的参数，停止报告 |

### 3.3 节点参数含义与可观测性

- **已由源码/历史产物确认：** rank=16、alpha=1.0 固定、2D LoRA `alpha/rank` 前向/加载路径、steps 与 `grad_acc` 的总步数关系、AdamW/LR 配置入口、Batch/GradAccum、bf16、Checkpointing/Offload、Bucket 模式和 seed 生成。证据见 D1-5 修正记录及 `nodes_train.py` / `lora.py` 的只读检查。
- **E1 必须记录：** 每一步的 `bucket_idx` 和 `loss`（从现有 ComfyUI 日志/进度输出读取；不修改源码或工作流）。若现有日志无法提供完整 100 步的这两项，按第 8 节停止并报告 `E1_100_BLOCKED`，不得自行加日志改动。
- **不可观测 / 明确限制：** 每张图片实际被抽中的索引/文件名与每图采样次数在现有接口下**不可观测**；E1 只要求记录每步 `bucket_idx` 与 `loss`，不能用理论抽桶概率或期望次数冒充实际采样结果。不得为了获得每图统计修改 ComfyUI 源码、工作流或添加节点。
- **GPU：** 峰值显存/温度/耗时以采样记录为准；采样间隔可能漏掉瞬时峰值，报告中必须注明。训练期间实际值尚待 E1 执行。
- 若执行时发现任何参数 UI/节点输入含义无法与上述固定值相互核对，**停止，不修改配置来绕过**；报告待确认项。 **[B][D]**

### 3.4 初始化权重统计（可选、只能不改变训练行为）

- 若现有已存在 EXE/ComfyUI 的既有只读输出或接口能够在不修改任何源码、不添加 hook、不改变 RNG/数据顺序/训练参数/训练行为的前提下记录 E1 初始化权重摘要统计，可以作为补充证据记录。
- 若无此既有能力，**不记录初始化统计，也不增加源码改动**；不得为此修改 ComfyUI 或 Captain AI Hub、不得构建、不得新增节点或工作流。
- 初始化统计缺失不构成 E1 停止条件；且不能据此声称与 B2 做逐权重训练变化量对比（B2 缺少初始化快照，见 H1 修订）。

---

## 4. 新 LoRA 输出名称与覆盖保护

### 4.1 命名

- 应用任务名/前缀建议：**`yslx_style_e1`**。
- 预期新文件名：**`yslx_style_e1_100_steps_00001_.safetensors`**。
- 预期产物路径：
  - ComfyUI 输出：`D:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\output\loras\yslx_style_e1_100_steps_00001_.safetensors`
  - 自动登记副本（若应用启用）：`D:\Comfy-Desktop\ComfyUI-Shared\models\loras\yslx_style_e1_100_steps_00001_.safetensors`
- 若实际命名与预期不同（例如因应用版本或 SaveLoRA 输出规则产生不同文件名），停止并报告，**不得先覆盖再解释**。

### 4.2 覆盖保护

- 提交前必须确认以下均不存在：
  - 目标文件名（上述两个目录，含大小写/前缀检查 `yslx_style_e1`、`e1_100`）；
  - 现有 B2/C1 及其它 LoRA 的路径；
  - 本实验创建的唯一 `cah_bucket_yslx_style_e1_*` 输入目录（若存在同名目录，先报告，不覆盖）。
- 禁止写入/覆盖 B2、C1、历史 `yslx_style_*`、V1/Bucket-v1、原始素材、项目目录、配置/数据库、历史报告与 Git 工作区。
- 允许的写入仅限：本次唯一临时 input 目录、本次新 LoRA 输出/共享登记副本、本次日志/GPU 监控/执行报告与 job 记录中新增条目。若出现任何意外覆盖或额外写入，立即停止并列为异常。

---

## 5. 执行前只读核验（只有获准后执行）

1. **核对 EXE：** 检查 2.1 指定 Captain AI Hub EXE 的存在、路径、大小、SHA-256、ProductVersion/FileVersion 与 B2 环境兼容性。本修订记录值：大小 14,307,840 B、SHA-256 `4532D68011DCD01497DA717B6FB2B14AB23C1FBB64703DAEF6B8C30B36DD2664`、版本 0.15.48。任一不一致或无法确认 → 不启动/不提交，报告 `E1_100_BLOCKED`；不得构建、替换生产 EXE 或自动改用其他 EXE。若负责人指定其他已有 EXE，须事先提供并完成同等核对。
2. 核对 Git `master`、HEAD `b0592d37622583c6d9ba69e7a2b473d2aab30dd1`、工作区保护状态；记录 porcelain 数量（基线 162）。
3. 核对 ComfyUI 版本为 0.47.3；确认所需节点存在：`LoadImageTextDataSetFromFolder`、`MakeTrainingDataset`、`ResolutionBucket`、`TrainLoraNode`、`SaveLoRA`；记录当前 ComfyUI/相关服务状态（不停止用户已有服务）。
4. 复核 Bucket-v1 20 张图 + 20 份同名 TXT、每份含触发词 `yslx_style`、20/20 配对；复核图片尺寸/哈希与 manifest；确认 384×576=13、384×704=4、576×384=3；无 1024×1024、无缺失/空 Caption。
5. 复核 SDXL Base 1.0 实际文件存在、绝对路径（`D:\Comfy-Desktop\ComfyUI-Shared\models\checkpoints\sd_xl_base_1.0.safetensors`）、大小 **6,938,078,334 B** 与 SHA-256 `31E35C80FC4829D14F90153F4C74CD59C90B779F6AFE05A74CD6120B893F7E5B`，确认与 2.1/3.2 一致；同时复核 V1/Bucket manifest、B2/C1 LoRA、原始素材、历史报告与项目关键源码哈希；确认保护对象无变化。
6. 复核新输出名/前缀无碰撞（两个 loras 目录及 input 目录）。
7. 读取 GPU 基线（显存占用/总量/温度/utilization）、系统内存/磁盘空间；记录时间、进程和端口现状；不停止用户已有服务。
8. 提交前确认 ComfyUI 队列为空；记录 `jobs.json` 当前条目数/哈希/大小。
9. 确认现有日志/进度输出能够记录每一步的 `bucket_idx` 与 `loss`。该项由现有接口提供，**不得通过修改 ComfyUI 源码/工作流或新增节点来实现**。若无法取得，停止并报告 `E1_100_BLOCKED`。**不要求每图采样统计，也不要求初始化权重统计。**

任何一项失败 → **不提交训练**，报告 `E1_100_BLOCKED`，等待用户决定。本阶段不启动或关闭任何应用/服务（仅在第 6 节获授权后启动已确认的 EXE 与 ComfyUI）。

---

## 6. 执行流程与监控计划（获批后）

1. 按项目既有流程，仅启动第 2.1 节已存在且经确认的 Captain AI Hub EXE 与必要的本地 ComfyUI 0.47.3（仅获授权后）；不得构建、替换生产 EXE、安装/升级依赖或启动额外服务。
2. 在客户端训练页选择 Bucket-v1、任务名 `yslx_style_e1`，按第 3.2 节设置所有参数；确认界面/任务预览中的步数为 **100**、Rank 16、Alpha 固定 1.0、LR 0.0001、AdamW、Batch 1、GradAccum 1、BF16、Bucket Mode=true、Offload/Checkpointing 配置与 B2 一致；不得依据旧 UI 的 Alpha 标签推断真实参数；任何无法确认的参数立即停止。
3. 只提交一次训练任务；记录任务名、提交时间、Prompt ID、ComfyUI 队列状态。
4. 训练期间记录：
   - ComfyUI 日志（stdout/自有日志）与节点提示；记录数据集加载、VAE/CLIP 编码、ResolutionBucket、**每一步的 `bucket_idx` 与 `loss`**、训练结束信息；
   - 若现有只读接口可不改训练行为地提供 E1 初始化权重摘要，则记录；否则明确记录“不可用/未记录”，不做源码改动；
   - GPU 采样：固定约 1 秒间隔（执行前确认采样命令可用；避免与训练抢占 GPU 资源），记录时间戳、`memory.used`、`memory.total`、温度、GPU utilization；同时记录起始/结束值与观察到的最大值。**采样峰值不是连续峰值，报告必须注明间隔/可能漏峰**；
   - 应用 job 状态（queued/running/succeeded/failed/error）和 `jobs.json` 新增条目；
   - 训练耗时。
   - 不得为记录每张图片的实际采样式而修改 ComfyUI 源码、工作流或添加额外 hook；不得以理论概率代替实际观测。
5. 仅在任务终态（成功或失败）后整理证据；不得自动重试、追加步骤、降级参数或启动第二个任务；完成后停止，不自动推理。

---

## 7. 桶级采样与 Loss 记录（每图实际采样不可观测）

### 7.1 E1 要求与数据

- 数据集固定桶：n₀=3（576×384）、n₁=13（384×576）、n₂=4（384×704）。
- **E1 只要求记录每一步的 `bucket_idx` 与 `loss`。** 现有 B2 日志/进度输出已能提供这类信息；E1 从现有日志读取，不增加训练节点或源码改动。
- 每桶实际次数从每步 `bucket_idx` 序列汇总得到；桶与尺寸的映射须以实际日志中的 latent H×W/表面尺寸证据确认，不得仅凭猜测。若映射无法确认，报告必须标注不确定。
- 理论抽桶概率（若实现按样本数抽样）：`p=(3/20,13/20,4/20)`；100 步的**期望**次数仅作为统计先验（15,65,20），**不是实际采样结果，也不能替代实际日志计数**。 **[B]**

### 7.2 每图实际采样次数不可观测（已确认的限制）

- 现有接口的每步日志/进度输出不记录被抽中的全局图片索引/文件名；**E1 无法观测每张图片实际被抽中的次数**。这是已知证据边界，不是执行前置阻断条件。
- **禁止**为了获得每图统计而修改 ComfyUI 源码、节点、工作流、添加 hook、构建或安装依赖。
- 报告不得用理论概率、期望值、B2 样本或其他推断冒充每图实际采样结果；若未观测到，必须明确写“每图实际采样次数不可观测”。

### 7.3 E1 报告统计表模板

| 桶索引 | 表面尺寸（W×H） | 图片数 | 理论抽桶概率（仅先验） | 100步实际桶次数 | 每图实际次数 | 合计 |
|---:|---|---:|---:|---:|---|---:|
| 0 | 576×384 | 3 | 0.15 | 待实测/log | **不可观测** | 待实测 |
| 1 | 384×576 | 13 | 0.65 | 待实测/log | **不可观测** | 待实测 |
| 2 | 384×704 | 4 | 0.20 | 待实测/log | **不可观测** | 待实测 |

- 报告须列出每步 `bucket_idx` 与 `loss`（或其证据文件位置/哈希），并核对：记录步数=100、Σ各桶实际次数=100。
- 实际抽桶分布与理论期望的偏差仅作描述；单次 20/100 步实验不据此判定实现错误。
- 不得声称已获得每图实际采样次数；如需该指标，未来只能在另行授权下设计，不作为 E1 执行条件。

---

## 8. 停止条件与异常处理（严格）

发生以下任一情况，**立即停止训练/不提交或终止当前任务，禁止自动重试、降级、降分辨率、改参数、续训或启动第二任务**，保留现场日志/证据并按授权流程报告：

1. CUDA OOM、显存不足导致系统不稳定、CUDA/驱动异常、PyTorch 异常、NaN/Inf loss 或 loss 非法。
2. VAE 编码失败、CLIP 编码失败、任一图片/Caption 缺失、错配、空 Caption、触发词规则失败。
3. `ResolutionBucket` 桶数量/尺寸/张数与 13/4/3 不符；训练实际步数不是 100、超出 100、提前结束且状态非预期成功。
4. 节点缺失、工作流入队失败、模型加载失败、参数与第 3.2 节不一致、现有 LoRA 非 `[None]`、Alpha 被改动、Bucket Mode/bypass/quantize/checkpoint/offload 等参数偏离。
5. 新旧输出文件碰撞、发生任何已有 LoRA/数据/源码/报告/Git 覆盖或意外写入。
6. 无法从现有日志/输出取得完整的每一步 `bucket_idx` 与 `loss`；且不得为修复该问题修改源码/工作流 → 不开始/停止，报告 `E1_100_BLOCKED`。
7. EXE 路径/大小/SHA-256/版本/B2 环境兼容性任一项无法确认，或实际使用的不是第 2.1 节确认的 EXE → 不启动/不提交。
8. 出现用户其他任务干扰、队列非空、无法区分本次任务输出等无法确保可审计性的情况。

- **缺少每图实际采样次数或初始化权重统计不是停止条件**；不得因此修改 ComfyUI 源码、构建或绕过限制。报告中如实标注不可观测即可。
- 异常后不得自行清理/删除证据；如需恢复环境或清理，只能另行报告并等待授权。

---

## 9. 训练后完整性核验（E1 仍不含推理）

仅在训练正常结束后执行（只读+记录本次新产物）：

1. 记录 E1 新 LoRA 的完整路径、大小、SHA-256；核验 safetensors 可解码、tensor 数量/rank=16/alpha=1.0 等结构字段（若可读）；确认新文件仅一份且与共享登记副本一致（若应用自动登记）。
2. 记录终端状态、Prompt ID、ComfyUI log/log 哈希、GPU 记录文件哈希、耗时、实际步数、每步 `bucket_idx` 与 `loss` 序列、每桶实际计数；每图实际采样次数标注“不可观测”。若已按 3.4 记录 E1 初始化权重统计，则记录其来源/哈希并标注该统计不可用于与 B2 做逐权重训练变化量比较；否则标注未记录。
3. 核对 B2/C1 LoRA、V1/Bucket-v1 全部 42 文件、manifest、原始素材、历史报告、项目关键源码、EXE（如核对）、数据库/jobs.json 的预期状态：除 E1 新增产物和 jobs 新增条目外无变化；Git HEAD/分支/worktree 保持不变（不得提交/清理）。
4. 核对没有自动启动推理、没有覆盖任何历史资产、没有额外 LoRA/临时文件绕过授权。
5. 报告状态建议：`E1_100_COMPLETED`（仅表示训练执行完成并留证）、`E1_100_BLOCKED`、`E1_100_FAILED`；**不是画风验收通过**。后续推理/画风评估必须单独授权，另行使用固定协议（本次不执行）。

---

## 10. 训练与后续推理的分开授权

- **本 E1-100 只训练，不推理、不做画风验收、不启动 ComfyUI 推理队列。**
- 后续若要评价 E1-100 LoRA：需新的明确授权，固定底模、Prompt、Seed、步骤、强度、触发词、对照基线、采样和盲评协议；不得在 E1 完成后自动执行。
- 不得把“训练成功/权重增幅/触发词出现变化”直接当“目标画风已学会”。2.0 仍是探索性参数，不作为推荐配置；E1 不修改任何推理参数。

---

## 11. 待项目负责人确认的授权清单

- [ ] 仅授权一次 E1-100 训练：`steps=100`、单一新任务、完成后停止；不授权 300 步、不自动续训。
- [ ] 确认本草案指定的现有 EXE（路径、大小 14,307,840 B、SHA-256 `4532D680...`、版本 0.15.48）用于 E1，并确认执行前复核通过；不授权构建、替换生产 EXE、安装/升级依赖。若改用其他已有 EXE，需另行提供并确认。
- [ ] 确认获授权后允许启动已存在且经确认的 Captain AI Hub EXE 与必要的本地 ComfyUI 0.47.3；不授权关闭既有服务、启动额外服务或其他应用。
- [ ] 确认第 4 节输出名 `yslx_style_e1_100_steps_00001_.safetensors` 与禁止覆盖策略。
- [ ] 确认 E1 仅要求记录每一步 `bucket_idx` 与 `loss`；接受“每张图片实际采样次数不可观测”，不修改 ComfyUI/Captain AI Hub 源码、工作流或新增节点/依赖。
- [ ] 确认初始化权重统计仅在现有接口可无行为变更地获取时记录；否则不记录、不改源码、不影响 E1 执行。
- [ ] 确认只允许写入：唯一 input 目录、本次新 LoRA/自动登记副本、E1 日志/显存记录/报告、jobs 新条目；禁止其他写入。
- [ ] 确认所有既有保护对象哈希与 Git 基线在提交前复核，出现任何意外变化即停止。
- [ ] 确认训练完成后不自动进行推理；推理与画风验收另行授权。
- [ ] 本草案不预授权任何依赖安装、构建、生产 EXE 替换、数据库/配置/Git 操作或数据/Caption 修改。

**草案结束；等待项目负责人审阅和明确授权。**  
**草案状态：`DRAFT_AWAITING_OWNER_AUTHORIZATION`**  
**本次修订任务状态：`DRAFT_REVISION_COMPLETED`**
