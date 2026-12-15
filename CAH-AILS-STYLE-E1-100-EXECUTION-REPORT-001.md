# CAH-AILS-STYLE-E1-100-EXECUTION-REPORT-001

## E1-100 单次 Bucket-v1 / 100 optimizer steps LoRA 训练执行报告

- 项目：`D:\AI-Development\Projects\CaptainAIHub`
- 任务授权：`CAH-AILS-STYLE-E1-100-EXECUTION-AUTHORIZATION-001`（OWNER_AUTHORIZED，负责人 m10244）
- 执行依据：`CAH-AILS-STYLE-E1-100-AUTHORIZATION-DRAFT-REVISION-002-FINAL.md`
- Git：分支 `master`，HEAD `b0592d37622583c6d9ba69e7a2b473d2aab30dd1`
- 执行时间：2026-12-15 21:12–21:18（Asia/Shanghai）
- **最终状态：`E1_100_COMPLETED`**
- 结论边界：**仅表示训练执行完成并留证，不表示画风学习成功、LoRA 收敛或可用于正式验收。** 本次未执行推理、A/B 测试或画风评分。

---

## 1. 执行摘要

E1-100 已按照 Rev.002 授权，使用已通过 B1 验证的 Captain AI Hub EXE 提交**一次** Bucket-v1 训练任务：

- 任务名：`yslx_style_e1`
- Prompt ID / ComfyUI job ID：`3101fd43-7796-4cf2-9bf7-558525f4b0c4`
- 数据集：`yslx-style-bucket-v1`，20 张图 + 20 份同名 Caption，3 个桶（13/4/3）
- 底模：SDXL Base 1.0（`sd_xl_base_1.0.safetensors`）
- 实际运行参数：Rank 16、节点固定 Alpha 1.0、LR 0.0001、AdamW、Batch 1、GradAccum 1、BF16/bf16、MSE、Gradient Checkpointing=true、checkpoint_depth=5、Offloading=true、Bucket Mode=true、bypass_mode=false、quantized_backward=false、steps=100、Seed=20261206、existing_lora=`[None]`
- 执行结果：ComfyUI `status_str=success`；Task 状态 `succeeded`；实际完成 **100/100** optimizer steps；总训练耗时 **319.49 秒**；无 OOM、无 CUDA 异常、无重试、无第二次提交。
- 新 LoRA：`yslx_style_e1_100_steps_00001_.safetensors`，102,459,244 B，SHA-256 `346ABB4B2F962E0A743C20723E5A5B9C2EE60E3A6F91F20FBD41BFFDE9E0F4DC`；ComfyUI output 与 shared 自动登记副本一致。
- 所有受保护对象前后核验未发生未授权变化；Git 状态保持不变。

执行成功；但有以下记录限制/notes：

1. 旧测试 EXE 的训练界面仍显示旧的 `Alpha (= rank)` 标签（值为 16）；实际工作流节点没有 alpha 输入，Safetensors alpha tensor 全为 1.0。本次以源码/历史节点契约与实际权重结构为准，未依据旧 UI 标签推断参数。
2. 未记录初始化权重快照（既有接口不提供，Rev.002 亦不要求，且不得为此改源码）。E1 与 B2 的权重存在差异，但这不能证明收敛或质量提升。
3. 每张图片实际被抽中的次数在当前日志/接口中**不可观测**；只记录了每步 bucket 索引与 loss。GPU 以约 1 秒间隔采样，可能漏掉瞬时峰值。
4. 预检脚本的旧版 `preflight_dataset_check.json` 对 Bucket-v1 文件名使用了错误字段键，产生 20 条伪问题；人工复核及独立 `preflight_bucket_manifest_check.json`（20/20、issues=[]、13/4/3）与最终 `postflight_dataset_check.json`（V1/Bucket 均 20/20、issues=0）确认实际数据集无缺失/错配。此伪问题未影响提交；特此披露证据口径。

---

## 2. 执行前核验（只读）

检查时间：2026-12-15 21:10–21:12，时间戳为 Asia/Shanghai；详细记录见 `CAH-AILS-STYLE-E1-100-EVIDENCE-001/preflight_protected_baseline.json`、`preflight_original_and_lora_sha256.json`、`preflight_bucket_manifest_check.json`。

| 项目 | 核验结果 |
|---|---|
| Git | branch=`master`；HEAD=`b0592d37622583c6d9ba69e7a2b473d2aab30dd1`；porcelain 条目数=162（与基线一致） |
| 测试 EXE | `D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\release-build-validation-001\release\captain-ai-hub.exe`；大小 14,307,840 B；SHA-256 `4532D68011DCD01497DA717B6FB2B14AB23C1FBB64703DAEF6B8C30B36DD2664`；ProductVersion/FileVersion 0.15.48 |
| 生产 EXE | `src-tauri\target\release\captain-ai-hub.exe`，未被使用/替换；SHA-256 `61A894888DFC181096EBC4529940ABC21755F6C28742FE1E4AF5EC313796E2A3` |
| 底模 | `D:\Comfy-Desktop\ComfyUI-Shared\models\checkpoints\sd_xl_base_1.0.safetensors`；大小 6,938,078,334 B；SHA-256 `31E35C80FC4829D14F90153F4C74CD59C90B779F6AFE05A74CD6120B893F7E5B` |
| ComfyUI | 版本 0.47.3；所需节点 `LoadImageTextDataSetFromFolder`、`MakeTrainingDataset`、`ResolutionBucket`、`TrainLoraNode`、`SaveLoRA` 均存在；队列空（running=0, pending=0） |
| 数据集 | V1 manifest SHA `00BDCBA6F951CC2F98A57598D9A3477625FE9762CF078A62C940907F0F7AAFE3`；Bucket manifest SHA `857F637638CFE8EAD31A0054BA994A11BD5713A8AE297FD685A3103C5F3DE14E`；Bucket-v1 20 图 + 20 Caption；384×576=13、384×704=4、576×384=3；无 1024×1024、无缺失/空 Caption；每份 Caption 含 `yslx_style` |
| 碰撞检查 | `yslx_style_e1` 输出名与已有 LoRA/input 目录无碰撞；B2/C1/历史 LoRA 哈希核对通过 |
| 进程/服务 | 既有 Captain AI Hub PID 34076、ComfyUI PID 7588、Ollama PID 38452 正常；未停止用户既有服务；未构建、未替换程序、未安装依赖 |
| GPU 基线（监控首样本） | 2026-12-15 21:12:55.614，显存 6867 / 8188 MiB，45.67°C，利用率 18% |

---

## 3. 实际参数与工作流

### 3.1 实际参数对照

以下实际值取自 ComfyUI history 的 prompt 定义与执行日志，取值为**完整数值**；不是从旧 UI 标签推断。

| 参数 | 授权值（Rev.002） | 实际值/证据 |
|---|---|---|
| 任务名 / SaveLoRA prefix | `yslx_style_e1` | 任务名 `yslx_style_e1`；SaveLoRA prefix=`loras/yslx_style_e1` |
| Dataset | `yslx-style-bucket-v1` | 输入 `cah_bucket_yslx_style_e1_1797340386588461900-1`，20 图 + 20 Caption |
| Base model | SDXL Base 1.0 | ckpt_name=`sd_xl_base_1.0.safetensors` |
| Algorithm / Existing LoRA | LoRA / `[None]` | node100 `algorithm=LoRA`、`existing_lora="[None]"` |
| Rank / Alpha | 16 / 1.0（节点固定，无输入） | node100 `rank=16`；无 `alpha` input；Safetensors 794 个 alpha 全部 1.0 |
| Learning rate / Optimizer | 0.0001 / AdamW | 完全一致 |
| Batch size / Gradient accumulation | 1 / 1 | 完全一致；total_steps=100×1=100 |
| Training dtype / LoRA dtype | bf16 / bf16 | 完全一致 |
| Gradient checkpointing | true；checkpoint_depth=5 | node100 `gradient_checkpointing=True`, `checkpoint_depth=5`；日志：patching 1050 modules at depth 5 |
| Offloading | true | node100 `offloading=True` |
| Loss / bypass_mode / quantized_backward | MSE / false / false | node100 一致 |
| Bucket mode | true | node100 `bucket_mode=True`；`ResolutionBucket` 已连接 |
| Steps | 100 | node100 `steps=100`；日志实际完成 100/100 |
| Seed | 20261206 | node100 `seed=20261206` |
| 其他未暴露项 | 保持节点默认/已验证行为 | 未修改节点、工作流或源码 |

### 3.2 实际工作流节点与连接

提交的 prompt 仅含 6 个节点，由 Captain AI Hub 的正式 Rust 后端构造并提交；未手工构造/绕过 App 提交：

| 节点 ID | class_type | 关键输入/连接 |
|---|---|---|
| 1 | `CheckpointLoaderSimple` | ckpt_name=`sd_xl_base_1.0.safetensors` |
| 10 | `LoadImageTextDataSetFromFolder` | folder=`cah_bucket_yslx_style_e1_1797340386588461900-1` |
| 20 | `MakeTrainingDataset` | vae=[1,2]、clip=[1,1]、texts=[10,1] |
| 30 | `ResolutionBucket` | latents=[20,0]、conditioning=[20,1] |
| 100 | `TrainLoraNode` | model=[1,0]、latents=[30,0]、positive=[30,1]；其余参数见 3.1 |
| 101 | `SaveLoRA` | lora=[100,0]；prefix=`loras/yslx_style_e1`；steps=100 |

完整 prompt 与执行记录见 `e1-history.json`（14,065 B，SHA-256 `CEDBF97946D72653AF5AB820B9CBFB62740B887107A1E59143CF2FE354FA4021`）。

### 3.3 桶解析

日志（`comfy.log` 行 1425–1429）记录：

- `Created dataset with 20 latents and 20 conditioning.`
- `Resolution bucket (48x72): 3 samples`
- `Resolution bucket (72x48): 13 samples`
- `Resolution bucket (88x48): 4 samples`
- `Created 3 resolution buckets from 20 samples`

按 latent 形状与表面尺寸（VAE 下采样 8 倍）对应关系：

| 桶索引 | 日志 latent H×W | 表面尺寸 W×H | 图片数 | 100步实际桶次数 | 每图实际次数 |
|---:|---|---:|---:|---:|---|
| 0 | 48×72 | 576×384 | 3 | 17 | **不可观测** |
| 1 | 72×48 | 384×576 | 13 | 67 | **不可观测** |
| 2 | 88×48 | 384×704 | 4 | 16 | **不可观测** |
| 合计 | — | — | 20 | 100 | — |

理论抽桶概率（仅先验，按样本数）：3/20、13/20、4/20；100 步期望为 15/65/20。实际 17/67/16 与理论期望的偏差只作描述，不能据此判定实现错误；每张图片的实际采样次数在现有接口不可观测，未修改源码来获取该指标。

---

## 4. 执行结果

### 4.1 任务与队列终态

- 提交时间：`startedAt=1797340386`（2026-12-15 21:13:06 +08:00 附近）；prompt `create_time=1797340386629`。
- 仅提交一次；未重试、未追加步骤。
- 完成：`Prompt executed in 319.49 seconds`（`comfy.log:1641`）；history `status_str=success`、`completed=true`；`execution_success` timestamp `1797340706114`。
- 最终队列：running=0，pending=0（`e1-final-queue-snapshot.json`）。
- 训练日志：`Training LoRA: 100/100 [05:02<00:00, 3.03s/it, loss=16.0723, bucket=2]`（行 1640）。
- 最终 Task：`status=succeeded`；`totalSteps=100`；`error=""`；`verifyState=succeeded`；`verifiedAt=1797340711`。

### 4.2 Loss 与 bucket 记录（100 步）

提取口径：从 ComfyUI tqdm 进度输出中，对每个展示计数 n=0..99 取最后一条带 `loss=` 的进度行；展示计数 n 的 loss 更新属于 optimizer step i=n，故报告中的 step = i+1。忽略最终 100/100 的重复刷新；不使用任何推算/理论值替代实际日志。完整 100 行见附录 A；机器可读文件：`e1-loss-steps.csv`（2,653 B，SHA-256 `0CF9F018D58770CBD7AC60A5C9A6C828FA18AFAF418CC28C3D54CC77BD264D8D`）；汇总见 `e1-loss-summary.json`（SHA `07CF352E90E431E59EE01B2CEE5FF4CE5C0B4B2C962E2136FFC164EBEF67F2F2`）。

| 指标 | 数值 |
|---|---:|
| 记录步数 | 100 |
| mean loss | 8.2725 |
| median loss | 4.6923 |
| min loss | 0.0405（step 24，bucket 1） |
| max loss | 31.2746（step 12，bucket 1） |
| first 10 steps mean | 4.1868 |
| last 10 steps mean | 6.4797 |
| steps with loss > 10 | 37 |
| steps with loss < 5 | 52 |
| bucket 0（576×384，17 步） | mean 9.253；min 0.2267；max 27.3466 |
| bucket 1（384×576，67 步） | mean 8.2021；min 0.0405；max 31.2746 |
| bucket 2（384×704，16 步） | mean 7.5255；min 0.3466；max 17.9679 |

**限制：** 20 步 B2 与 100 步 E1 的训练数据/步数/权重演化条件不同，loss 的均值/中位数/波动不能直接用于判断收敛或画风质量；本次未计算验证集 loss、未做 held-out 评估，也未执行正式训练或画风验收。

### 4.3 日志异常检查

- `comfy.log` 最终大小 133,039 B；mtime `2026-12-15T21:18:26.1180875+08:00`；SHA-256 `C15435E2C72067348A9FB6B5E8A398FA4721CAD1D5D6737B1814F2021BEFB2C2`（以共享只读句柄读取）。
- 日志关键行摘录：`e1-log-key-lines.txt`（1,185 B，SHA `11F702DE2765199A7DD10867B5861E8BC671F6DB5DB3F5247870475D627F9E49`）。
- 训练日志区段（行 1425–1641）：未发现 `error`、`OOM`、`OutOfMemory`、`CUDA error`、`Traceback`、`NaN`、`Inf` 命中；有 202 条 `Training LoRA` 进度展示行、100 条 loss 更新记录。 
- `jobs.json` 最终：6,830 B；SHA-256 `94C0242E08A57D4947DCCD1490D37B9D38105CC51A0F6CEC9284C07AA6D8E1EF`。

---

## 5. GPU、耗时与异常

GPU 监控：1 秒间隔采样，`gpu-e1-monitor.csv`（16,980 B，SHA `6A2CC68427027069C3D9A49AB84F09A84F45FB3B32C875AE756DC2B89EA62A2C`）共 **354** 条样本，覆盖 2026-12-15 21:12:55.614 至 21:18:51.394；stderr 空；监控进程 PID 23028 在训练后确认停止（仅监控进程，不影响 ComfyUI/App）。

| 项目 | 值 |
|---|---:|
| 首样本 | 21:12:55.614，6867 / 8188 MiB，45.67°C，18% |
| 训练期间峰值显存（采样最大值） | **7453 / 8188 MiB**，21:13:10.743 |
| 最小空闲显存（采样） | **735 MiB**，21:13:10.743 |
| 峰值温度（采样最大值） | **61.71°C**，21:16:40.395 |
| 最大 GPU 利用率（采样） | **79%**，21:18:02.000 |
| 末样本 | 21:18:51.394，1550 / 8188 MiB，49.60°C，18% |
| 实际 ComfyUI 训练执行耗时 | 319.49 秒（约 5 分 19 秒） |

说明：采样峰值不等于连续硬件峰值，1 秒间隔可能漏掉瞬时峰值；本次未采集 NVML 连续峰值。未出现 OOM、CUDA 异常或节点异常；未重试、未降级、未改变分辨率或参数。

---

## 6. 新 LoRA 产物与结构核验

- 预期/实际文件名：`yslx_style_e1_100_steps_00001_.safetensors`
- 两处路径（文件内容一致）：
  - ComfyUI output：`D:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\output\loras\yslx_style_e1_100_steps_00001_.safetensors`
  - shared 自动登记副本：`D:\Comfy-Desktop\ComfyUI-Shared\models\loras\yslx_style_e1_100_steps_00001_.safetensors`
- 大小：**102,459,244 B**（两处一致）
- SHA-256：**346ABB4B2F962E0A743C20723E5A5B9C2EE60E3A6F91F20FBD41BFFDE9E0F4DC**
- mtime：`2026-12-15T21:18:26.0928381+08:00`
- Task verifiedFile 指向 ComfyUI output 路径；verifyState=`succeeded`。

只读 Safetensors 结构检查（`e1-weight-structure.json`，SHA `089C3DA74E9426034D7BE84C314DE96A4B9FD3C074B53769EDE225E7A9ACEFC6`）：

| 项目 | E1 结果 |
|---|---|
| tensor 总数 | 3268，全部 BF16 |
| 前缀 | 全部 `diffusion_model.`；无 `text_encoder` / CLIP 权重 |
| 后缀计数 | weight 1588；alpha 794；diff_b 630；diff 256 |
| 适配器数量/秩 | 794 个 rank-16 适配器；rank_counts `{16:1588}` |
| alpha 值 | 794 个 alpha 全部为 1.0 |
| mean_abs / RMS / max（LoRA weights） | 0.06116783 / 0.10040439 / 0.25（49,412,736 元素） |
| mean_abs / RMS / max（diff_b） | 0.00144514 / 0.00203909 / 0.00848388671875（1,289,284 元素） |
| diff 张量 | 256 个，全部为 0 |
| 与 B2 的 key/shape | 完全一致；45,772,383 个元素不同；relative L2(E1−B2)=1.414128 |

注意：没有 E1 初始化权重快照（既有接口不可提供；Rev.002 不要求，未添加 hook/源码）。因此不能把 E1 与 B2 的权重差解释为“100步训练造成的增益”；B2 是独立的 20 步训练。权重存在且结构完整、alpha 固定 1.0、无 CLIP 权重，这些是本次核验可确认的事实；不能据此判断画风或收敛。

---

## 7. 数据集与保护对象后核验

### 7.1 数据集后核验

`postflight_dataset_check.json`（25,498 B，SHA-256 `D0B506C7F73B3B6446C5322140EF2AD1521B91561B59CF91C31B24E610890FE4`）结果：

- V1：文件总数 42；item_count=20；逐项 checked=20；issues=0；manifest SHA `00BDCBA6F951CC2F98A57598D9A3477625FE9762CF078A62C940907F0F7AAFE3` 未变。
- Bucket-v1：文件总数 42；item_count=20；checked=20；issues=0；PNG=20、TXT=20；尺寸 `384x576=13`、`384x704=4`、`576x384=3`；无 1024×1024；manifest SHA `857F637638CFE8EAD31A0054BA994A11BD5713A8AE297FD685A3103C5F3DE14E` 未变；Bucket Caption 哈希集合与 V1 Caption 哈希集合一致。
- 每张图片 SHA-256 与 manifest 对应；每份 Caption SHA-256 与 manifest 对应且包含 `yslx_style`；无缺失/空 Caption。V1 图片为 1024×1024 RGB；Bucket 图片实际三桶尺寸。

### 7.2 保护对象核验

`postflight_protected_comparison.json`（29,100 B，SHA-256 `A1E4584BEDF92218F757FF4D8E974190D2BAAAAF0DC0E9B1423AB3035FE45017`）及检查结果：

| 保护对象 | 结果 |
|---|---|
| 原始素材：Pixiv 全量目录 | 167 文件，SHA-256 全部未变；changed=0，missing=0，added=0 |
| 原始素材：`D:\永世离香` | 10 文件，SHA-256 全部未变；新增=0 |
| 既有 output LoRA 目录 | 训练前 8 个文件全部 SHA-256 未变；训练后 9 个文件，唯一新增 `yslx_style_e1_100_steps_00001_.safetensors` |
| 既有 shared LoRA 目录 | 训练前 6 个文件全部 SHA-256 未变；训练后 7 个文件，唯一新增同上文件 |
| B2 / C1 LoRA（output 与 shared） | 均未变化；SHA 与训练前基线一致 |
| V1 / Bucket-v1 数据集文件、manifest、dataset-report | 均未变化；见 7.1 |
| 历史报告：D1/D1-5/draft Rev.001/Rev.002 | 均未变化 |
| 底模 SDXL Base 1.0 | 未变化；SHA `31E35C80...` |
| 测试 EXE / 生产 EXE | 均未变化；测试 EXE 仍为 `4532D680...`，生产 EXE 仍为 `61A89488...` |
| `hub.db` | 未变化（按共享只读句柄比对 SHA-256 与基线一致） |
| 项目源码/配置/锁文件 | 全部未变化（train.rs、comfy.rs、scheduler.rs、progress.rs、boot.rs、services.rs、lib.rs、cai_train.py、Train.tsx、lib/train.ts、Cargo.toml、Cargo.lock、build.rs、tauri.conf.json、package.json、package-lock.json 等） |
| 既有 ComfyUI input 目录 | 训练前 130 个文件全部 size/mtime 未变（按写入端文件 mtime 重新核对）；新增 40 个文件，全部属于本次唯一目录 `cah_bucket_yslx_style_e1_1797340386588461900-1` |
| Git | 分支 `master`；HEAD `b0592d37622583c6d9ba69e7a2b473d2aab30dd1`；porcelain 条目 162，均与基线一致；未 commit/tag/reset/clean/checkout |
| 授权变化文件 | 仅新增 E1 输出/共享副本、E1 input 目录、`jobs.json` 新增 job 条目、ComfyUI 日志、本次证据/报告；没有任何覆盖旧 LoRA/旧数据/旧报告/源码 |

未执行：推理、A/B 评价、正式训练、300 steps、Caption V2、依赖安装/升级、构建、生产 EXE 替换、数据库迁移、Git 写入、目录清理、服务停止。

---

## 8. 未完成事项与证据限制

1. **未做画风验收/推理质量评价**：Rev.002 明确 E1 只训练、不推理；画风效果需另行授权和固定协议评价。
2. **未做收敛性判断**：无验证集、无 held-out、无初始化权重快照，100 步 loss 序列只能作为运行记录；不得将本次 loss 波动或权重变化率解释为质量结论。
3. **每张图片实际采样次数不可观测**：现有日志只有每步 bucket_idx，未记录全局图片索引/文件名；未为此修改源码或节点。
4. **初始化权重统计未记录**：既有接口不可在不改变行为的前提下获取；Rev.002 将其列为可选、非停止条件。
5. **GPU 采样间隔限制**：1 秒采样，354 条样本；报告的 7453 MiB/61.71°C 为采样峰值，不是连续峰值。
6. **旧 UI 标签**：测试 EXE 的训练页面仍显示 `Alpha (= rank) 16`；该标签与节点实际无 alpha 输入、权重 alpha=1.0 的事实不一致。本次未修改 EXE/源码；实际训练参数以 history 与 Safetensors 核验为准。
7. **预检脚本伪问题披露**：旧脚本 `preflight_dataset_check.json` 因字段键写错产生 20 条 Bucket 伪 issue；这 20 条不是实际文件缺失/错配。独立 `preflight_bucket_manifest_check.json` 已确认 20/20、issues=[]，最终 `postflight_dataset_check.json` 也确认 V1/Bucket 各 20/20、issues=0。未发生数据写入。

---

## 9. 关键证据文件（本次新建，位于 workspace 证据目录）

证据目录：`C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-E1-100-EVIDENCE-001`

| 文件 | 大小 | SHA-256 |
|---|---:|---|
| `preflight_protected_baseline.json` | 56,801 | `4E52639B5E39562538FDC1321EC992247F1BF6E0D825C751BA9B77EAC1332FAE` |
| `preflight_original_and_lora_sha256.json` | 44,271 | `5982DF4FAF4E53C56964932207D09C16456E92B974CC3C9CBC232B6633408C4A` |
| `preflight_bucket_manifest_check.json` | 140 | `B751967FC17C7DB0E6DC9180A7DCC6D55CDBBE2A39ABD4FD1AE1070A6DE1CF91` |
| `e1-history.json` | 14,065 | `CEDBF97946D72653AF5AB820B9CBFB62740B887107A1E59143CF2FE354FA4021` |
| `e1-log-key-lines.txt` | 1,185 | `11F702DE2765199A7DD10867B5861E8BC671F6DB5DB3F5247870475D627F9E49` |
| `e1-loss-steps.csv` | 2,653 | `0CF9F018D58770CBD7AC60A5C9A6C828FA18AFAF418CC28C3D54CC77BD264D8D` |
| `e1-loss-summary.json` | 2,084 | `07CF352E90E431E59EE01B2CEE5FF4CE5C0B4B2C962E2136FFC164EBEF67F2F2` |
| `e1-weight-structure.json` | 4,566 | `089C3DA74E9426034D7BE84C314DE96A4B9FD3C074B53769EDE225E7A9ACEFC6` |
| `gpu-e1-monitor.csv` | 16,980 | `6A2CC68427027069C3D9A49AB84F09A84F45FB3B32C875AE756DC2B89EA62A2C` |
| `postflight_dataset_check.json` | 25,498 | `D0B506C7F73B3B6446C5322140EF2AD1521B91561B59CF91C31B24E610890FE4` |
| `postflight_protected_comparison.json` | 29,100 | `A1E4584BEDF92218F757FF4D8E974190D2BAAAAF0DC0E9B1423AB3035FE45017` |
| `e1-final-queue-snapshot.json` | 114 | `2E69521FDA37145964AE56A11D16B0AA949C7BB845C0C8E7DD83A769374392C5` |

另：`preflight_dataset_check.json` 为旧字段键预检脚本的原始产物（含 20 条伪 issue，见第 1/8 节说明）；其 SHA-256 为 `A4788F501188C4A2425BA9BFDF93A674F85BEC049AF8C6E3A7E7545F90F26305`。

外置授权/基线文件（未修改）：
- 授权草案 Rev.002：`CAH-AILS-STYLE-E1-100-AUTHORIZATION-DRAFT-REVISION-002-FINAL.md`（SHA `89A776529255ECD685097E8BDF3636C723F43EE86E3A02996453658C0272764C`）
- 路径核验报告：`CAH-AILS-STYLE-E1-100-PATH-VERIFICATION-REPORT-001.md`（SHA `9DD22A239FB5514CED88BC8F2E801534CEE50EEB440EA55DAF8E91FA044A85B6`）

---

## 附录 A：完整 100 步 loss / bucket 记录

来源：`e1-loss-steps.csv`。列：`step`（1–100）、日志物理行号、`loss`、`bucket`（0=576×384、1=384×576、2=384×704）。

```csv
step,line,loss,bucket
1,1440,8.6543,1
2,1442,1.0595,1
3,1444,4.5131,1
4,1446,2.4146,0
5,1448,7.2519,1
6,1450,1.9537,1
7,1452,4.3324,1
8,1454,5.8372,1
9,1456,2.0211,2
10,1458,3.8305,1
11,1460,4.6232,1
12,1462,31.2746,1
13,1464,0.4775,1
14,1466,23.4628,1
15,1468,4.3995,1
16,1470,16.5643,1
17,1472,0.1413,1
18,1474,14.901,1
19,1476,24.1097,1
20,1478,3.3424,1
21,1480,0.4007,1
22,1482,4.7615,2
23,1484,21.0516,0
24,1486,0.0405,1
25,1488,13.7198,1
26,1490,1.839,1
27,1492,24.1607,1
28,1494,4.7993,2
29,1496,11.8104,1
30,1498,0.1673,1
31,1500,25.0507,1
32,1502,2.7989,1
33,1504,0.4047,1
34,1506,27.3466,0
35,1508,5.1607,2
36,1510,18.4854,1
37,1512,25.3756,0
38,1514,12.8028,1
39,1516,11.2371,1
40,1518,4.2949,1
41,1520,19.5028,0
42,1522,3.3002,2
43,1524,0.5907,1
44,1526,16.281,2
45,1528,1.7972,1
46,1530,17.5821,1
47,1532,26.8141,1
48,1534,0.1961,1
49,1536,3.584,1
50,1538,1.6852,2
51,1540,6.3514,0
52,1542,10.1104,0
53,1544,11.8747,1
54,1546,0.431,1
55,1548,11.0949,1
56,1550,2.4425,2
57,1552,2.867,2
58,1554,2.3763,1
59,1556,5.3684,1
60,1558,0.3526,1
61,1560,1.9117,0
62,1562,0.3233,1
63,1564,3.6135,1
64,1566,12.059,2
65,1568,15.4945,0
66,1570,15.3709,1
67,1572,13.18,0
68,1574,2.1827,0
69,1576,1.0683,0
70,1578,0.2261,1
71,1580,13.7167,2
72,1582,1.057,1
73,1584,0.6362,0
74,1586,7.8401,1
75,1588,1.6896,0
76,1590,5.1046,1
77,1592,7.7647,1
78,1594,23.2769,1
79,1596,11.1473,1
80,1598,11.3178,1
81,1600,20.0894,1
82,1602,19.2778,1
83,1604,0.9254,0
84,1606,7.5896,1
85,1608,17.9679,2
86,1610,0.8141,2
87,1612,0.3466,2
88,1614,12.4949,1
89,1616,7.8322,0
90,1618,0.6588,1
91,1620,0.2267,0
92,1622,0.2952,1
93,1624,25.1985,1
94,1626,0.2797,1
95,1628,2.4847,1
96,1630,0.4786,1
97,1632,16.1134,2
98,1634,3.1185,1
99,1636,0.5299,1
100,1638,16.0723,2
```

## 附录 B：授权执行停止/后续边界

- 已完成并停止；未自动开始正式训练、未增加步数、未重试、未运行推理或画风验收。
- 下一阶段任何推理、对比或模型评价需新的明确授权；本报告不包含画风接受结论。
- 状态：**E1_100_COMPLETED**。
