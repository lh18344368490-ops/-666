# CAH-AILS-STYLE-E2-SCORE-CORRECTION-REPORT-001

- 报告日期：2026-12-15（Asia/Shanghai）
- 任务：`CAH-AILS-STYLE-E2-SCORE-CORRECTION-001`
- 执行状态：`SCORE_CORRECTION_COMPLETED`
- 修正性质：只读核验原图 + 新建派生评分文件；不覆盖原始文件，不重新推理
- 项目：`D:\AI-Development\Projects\CaptainAIHub`

## 1. 摘要与结论

本次只读核验了 E2 原始输出 `S3_A_s20261227`、`S3_B_s20261227`、`S3_C_s20261227`，三张图片均由背身或侧背身人物构成，面部/眼睛不可见，且没有足以评价皮肤质感绘制的有效可见皮肤区域。原始评分文件已记录这三张图 `eyes_score=0`、`skin_score=0`，但原始 `eyes_basis`/`skin_basis` 已明确写明“面部/眼睛/皮肤不可见”。该 0 分不应作为“质量为零”的有效评分，本次按授权将其修订为 `N/A`，并按“仅当对应两组均有有效评分时才计算配对差值”的规则重新汇总。

**结论：`SCORE_CORRECTION_COMPLETED`**。原始评分文件、原始图片、manifest、workflow、history、GPU 日志和 Git 状态均未变化；仅新增允许的修正评分文件、修正报告和分析报告。修正后的眼睛绘制/皮肤质感有效样本量由 27 降至 24（每个 A/B/C 组由 9 降至 8，S3 场景各组由 3 降至 2）；其余六个维度（含整体维度）仍为 27（每组 9）。修正不改变任何其他可观察评分，也不改变总体结论。

## 2. 核查的原始图片及可观察性判断

| run_id | 证据镜像路径 | ComfyUI 输出路径 | 图片 SHA-256 | 原 eyes | 新 eyes | 原 skin | 新 skin |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S3_A_s20261227 | C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-E2-INFERENCE-EVALUATION-001\images\S3_A_s20261227_00001_.png | D:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\output\CAH-AILS-STYLE-E2-INFERENCE-EVALUATION-001\S3_A_s20261227_00001_.png | 8580060C711BBA93846DA483350301AD0632D9C2CCF482BE46B19CD86CDA4DD9 | 0 | N/A | 0 | N/A |
| S3_B_s20261227 | C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-E2-INFERENCE-EVALUATION-001\images\S3_B_s20261227_00001_.png | D:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\output\CAH-AILS-STYLE-E2-INFERENCE-EVALUATION-001\S3_B_s20261227_00001_.png | 96275DC13A54F11654CBA174844D0813D58D971F3F8DDB8B0B1F5DA08C0DC110 | 0 | N/A | 0 | N/A |
| S3_C_s20261227 | C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-E2-INFERENCE-EVALUATION-001\images\S3_C_s20261227_00001_.png | D:\Comfy-Desktop\ComfyUI-Installs\ComfyUI\ComfyUI\output\CAH-AILS-STYLE-E2-INFERENCE-EVALUATION-001\S3_C_s20261227_00001_.png | CD79723807252D7E1BFDEBBAE758F0CB236896E9703350FC3A239DB3C8C4E4A7 | 0 | N/A | 0 | N/A |

三张图均为 512×512 PNG；证据镜像文件、ComfyUI 输出文件与 manifest 中记录的图片哈希一致。逐张判断：

- **S3_A_s20261227**：人物背身站立在抽象几何/窗景前，头部转向画面内侧，无面部可见；紫色大衣从颈部覆盖至腿部，未见可评价的手部/腿部/面部皮肤区域。`eyes` 与 `skin` 均不可观察，修订为 `N/A`。
- **S3_B_s20261227**：人物侧背身站在巨大月形/弧面几何背景前，面部被转向/遮挡，未见眼部；大衣覆盖躯干与四肢，无有效皮肤质感可见区域。`eyes` 与 `skin` 均不可观察，修订为 `N/A`。
- **S3_C_s20261227**：人物侧背身于城市街景/大窗背景前，面部不可见，人物在画面中较小且被大衣覆盖，未见可用于评分的眼睛或皮肤质感。`eyes` 与 `skin` 均不可观察，修订为 `N/A`。

这三张图并非“眼/皮肤画得差”（有效评分 0），而是“该维度在图像中不可观察/证据缺失”；因此改为 `N/A`，不纳入分母。

## 3. 原始评分与修订评分差异

| run_id | eyes 原→新 | skin 原→新 | 其余六维度 |
| --- | --- | --- | --- |
| S3_A_s20261227 | 0 → N/A | 0 → N/A | 保持原值（未修改） |
| S3_B_s20261227 | 0 → N/A | 0 → N/A | 保持原值（未修改） |
| S3_C_s20261227 | 0 → N/A | 0 → N/A | 保持原值（未修改） |

- `hair`、`lighting`、`color`、`lines`、`material`、`overall` 六维保持原始评分，不作任何主观调整；其他 24 张图片的所有 8 维评分保持不变。
- 原始评分文件（`scores/e2-scores.csv`、`scores/e2-scores.json`、`scores/e2-score-summary.json`）均保留原样，未覆盖；修订仅写入新建的派生文件。
- 原图本身没有修改；`eyes_basis`/`skin_basis` 的原始说明保留了“不可见/缺证据”的依据，修订评分文件中对应数值为字符串 `N/A`。

## 4. 每个维度修订前后的有效样本量

| 维度 | 总体 n（前→后） | A 组 n（前→后） | B 组 n（前→后） | C 组 n（前→后） |
| --- | --- | --- | --- | --- |
| 发丝渲染 | 27 → 27 | 9 → 9 | 9 → 9 | 9 → 9 |
| 眼睛绘制 | 27 → 24 | 9 → 8 | 9 → 8 | 9 → 8 |
| 皮肤质感 | 27 → 24 | 9 → 8 | 9 → 8 | 9 → 8 |
| 光影处理 | 27 → 27 | 9 → 9 | 9 → 9 | 9 → 9 |
| 色彩关系 | 27 → 27 | 9 → 9 | 9 → 9 | 9 → 9 |
| 线条表现 | 27 → 27 | 9 → 9 | 9 → 9 | 9 → 9 |
| 材质渲染 | 27 → 27 | 9 → 9 | 9 → 9 | 9 → 9 |
| 整体画风接近程度 | 27 → 27 | 9 → 9 | 9 → 9 | 9 → 9 |

- 仅 `eyes` 与 `skin` 各排除 3 个样本（S3_A/B/C_s20261227），有效 n 由 27 降至 24；A/B/C 各由 9 降至 8；S3 场景各由 3 降至 2。
- 其余六维（含 `overall`）的 n 保持 27；A/B/C 各 9；S3 场景各 3。
- 配对差值中 `eyes`/`skin` 的每个配对 n 由 9 降至 8（仅排除 S3/Seed 20261227）；其余维度及整体配对的 n 保持 9。

## 5. A/B/C 组修正前后统计（每个维度 n/均值/中位数/最小-最大）

| 组别 | 维度 | 修订前（n / mean / median / min-max） | 修订后（n / mean / median / min-max） |
| --- | --- | --- | --- |
| A | 发丝渲染 | n=9, mean=1.5556, median=2, min=1, max=2 | n=9, mean=1.5556, median=2, min=1, max=2 |
| A | 眼睛绘制 | n=9, mean=1.0, median=1, min=0, max=2 | n=8, mean=1.125, median=1, min=1, max=2 |
| A | 皮肤质感 | n=9, mean=1.3333, median=1, min=0, max=2 | n=8, mean=1.5, median=1.5, min=1, max=2 |
| A | 光影处理 | n=9, mean=1.6667, median=2, min=1, max=2 | n=9, mean=1.6667, median=2, min=1, max=2 |
| A | 色彩关系 | n=9, mean=1.3333, median=1, min=1, max=2 | n=9, mean=1.3333, median=1, min=1, max=2 |
| A | 线条表现 | n=9, mean=1.5556, median=2, min=1, max=2 | n=9, mean=1.5556, median=2, min=1, max=2 |
| A | 材质渲染 | n=9, mean=1.5556, median=2, min=1, max=2 | n=9, mean=1.5556, median=2, min=1, max=2 |
| A | 整体画风接近程度 | n=9, mean=1.2222, median=1, min=1, max=2 | n=9, mean=1.2222, median=1, min=1, max=2 |
| B | 发丝渲染 | n=9, mean=1.5556, median=2, min=1, max=2 | n=9, mean=1.5556, median=2, min=1, max=2 |
| B | 眼睛绘制 | n=9, mean=1.0, median=1, min=0, max=2 | n=8, mean=1.125, median=1, min=1, max=2 |
| B | 皮肤质感 | n=9, mean=1.3333, median=1, min=0, max=2 | n=8, mean=1.5, median=1.5, min=1, max=2 |
| B | 光影处理 | n=9, mean=1.6667, median=2, min=1, max=2 | n=9, mean=1.6667, median=2, min=1, max=2 |
| B | 色彩关系 | n=9, mean=1.3333, median=1, min=1, max=2 | n=9, mean=1.3333, median=1, min=1, max=2 |
| B | 线条表现 | n=9, mean=1.5556, median=2, min=1, max=2 | n=9, mean=1.5556, median=2, min=1, max=2 |
| B | 材质渲染 | n=9, mean=1.6667, median=2, min=1, max=2 | n=9, mean=1.6667, median=2, min=1, max=2 |
| B | 整体画风接近程度 | n=9, mean=1.2222, median=1, min=1, max=2 | n=9, mean=1.2222, median=1, min=1, max=2 |
| C | 发丝渲染 | n=9, mean=1.3333, median=1, min=1, max=2 | n=9, mean=1.3333, median=1, min=1, max=2 |
| C | 眼睛绘制 | n=9, mean=1.5556, median=2, min=0, max=2 | n=8, mean=1.75, median=2, min=1, max=2 |
| C | 皮肤质感 | n=9, mean=1.4444, median=2, min=0, max=2 | n=8, mean=1.625, median=2, min=1, max=2 |
| C | 光影处理 | n=9, mean=1.3333, median=1, min=1, max=2 | n=9, mean=1.3333, median=1, min=1, max=2 |
| C | 色彩关系 | n=9, mean=2.0, median=2, min=1, max=3 | n=9, mean=2.0, median=2, min=1, max=3 |
| C | 线条表现 | n=9, mean=1.7778, median=2, min=1, max=2 | n=9, mean=1.7778, median=2, min=1, max=2 |
| C | 材质渲染 | n=9, mean=1.2222, median=1, min=1, max=2 | n=9, mean=1.2222, median=1, min=1, max=2 |
| C | 整体画风接近程度 | n=9, mean=1.7778, median=2, min=1, max=2 | n=9, mean=1.7778, median=2, min=1, max=2 |

- 修订后的 `eyes` 与 `skin` 均值上升是移除不可观察的 0 分后有效分数条件变化的结果；不能把修订后的数值理解为新增了视觉质量，也不能把原 0 分视为有效评价。其余六维及整体的 A/B/C 统计与修订前相同。
- 按场景×组别的完整修订统计保存在 `scores/e2-score-summary-corrected.json` 的 `by_scene_group` 中；其中 S3 的三个组在 `eyes`/`skin` 上 n=2，其他维度 n=3。

## 6. 同场景同 Seed 的配对差值（C−B、C−A、B−A）

| 配对 | 维度 | 修订前（n / mean / median / min-max） | 修订后（n / mean / median / min-max） |
| --- | --- | --- | --- |
| C-B | 发丝渲染 | n=9, mean=-0.2222, median=0, min=-1, max=1 | n=9, mean=-0.2222, median=0, min=-1, max=1 |
| C-B | 眼睛绘制 | n=9, mean=0.5556, median=1, min=0, max=1 | n=8, mean=0.625, median=1, min=0, max=1 |
| C-B | 皮肤质感 | n=9, mean=0.1111, median=0, min=0, max=1 | n=8, mean=0.125, median=0, min=0, max=1 |
| C-B | 光影处理 | n=9, mean=-0.3333, median=0, min=-1, max=1 | n=9, mean=-0.3333, median=0, min=-1, max=1 |
| C-B | 色彩关系 | n=9, mean=0.6667, median=1, min=0, max=1 | n=9, mean=0.6667, median=1, min=0, max=1 |
| C-B | 线条表现 | n=9, mean=0.2222, median=0, min=0, max=1 | n=9, mean=0.2222, median=0, min=0, max=1 |
| C-B | 材质渲染 | n=9, mean=-0.4444, median=0, min=-1, max=0 | n=9, mean=-0.4444, median=0, min=-1, max=0 |
| C-B | 整体画风接近程度 | n=9, mean=0.5556, median=1, min=0, max=1 | n=9, mean=0.5556, median=1, min=0, max=1 |
| C-A | 发丝渲染 | n=9, mean=-0.2222, median=0, min=-1, max=1 | n=9, mean=-0.2222, median=0, min=-1, max=1 |
| C-A | 眼睛绘制 | n=9, mean=0.5556, median=1, min=0, max=1 | n=8, mean=0.625, median=1, min=0, max=1 |
| C-A | 皮肤质感 | n=9, mean=0.1111, median=0, min=0, max=1 | n=8, mean=0.125, median=0, min=0, max=1 |
| C-A | 光影处理 | n=9, mean=-0.3333, median=0, min=-1, max=1 | n=9, mean=-0.3333, median=0, min=-1, max=1 |
| C-A | 色彩关系 | n=9, mean=0.6667, median=1, min=0, max=1 | n=9, mean=0.6667, median=1, min=0, max=1 |
| C-A | 线条表现 | n=9, mean=0.2222, median=0, min=0, max=1 | n=9, mean=0.2222, median=0, min=0, max=1 |
| C-A | 材质渲染 | n=9, mean=-0.3333, median=0, min=-1, max=1 | n=9, mean=-0.3333, median=0, min=-1, max=1 |
| C-A | 整体画风接近程度 | n=9, mean=0.5556, median=1, min=0, max=1 | n=9, mean=0.5556, median=1, min=0, max=1 |
| B-A | 发丝渲染 | n=9, mean=0.0, median=0, min=0, max=0 | n=9, mean=0.0, median=0, min=0, max=0 |
| B-A | 眼睛绘制 | n=9, mean=0.0, median=0, min=0, max=0 | n=8, mean=0.0, median=0, min=0, max=0 |
| B-A | 皮肤质感 | n=9, mean=0.0, median=0, min=0, max=0 | n=8, mean=0.0, median=0, min=0, max=0 |
| B-A | 光影处理 | n=9, mean=0.0, median=0, min=0, max=0 | n=9, mean=0.0, median=0, min=0, max=0 |
| B-A | 色彩关系 | n=9, mean=0.0, median=0, min=0, max=0 | n=9, mean=0.0, median=0, min=0, max=0 |
| B-A | 线条表现 | n=9, mean=0.0, median=0, min=0, max=0 | n=9, mean=0.0, median=0, min=0, max=0 |
| B-A | 材质渲染 | n=9, mean=0.1111, median=0, min=0, max=1 | n=9, mean=0.1111, median=0, min=0, max=1 |
| B-A | 整体画风接近程度 | n=9, mean=0.0, median=0, min=0, max=0 | n=9, mean=0.0, median=0, min=0, max=0 |

- 配对规则：只有同一场景、同一 Seed 下两组的对应维度均有数字评分时才计算差值；`N/A` 不作为 0，也不进入分母。修订后 `eyes`、`skin` 的配对 n=8；其他六维及整体 n=9。
- 逐场景/逐 Seed 的总体配对差值与 eyes/skin 有效性如下；其中 `N/A/N/A/N/A` 表示该 Seed 三组 eyes 或 skin 均不可观察（S3 Seed 20261227）：

| 场景 | Seed | C−B 整体 | C−A 整体 | B−A 整体 | eyes A/B/C | skin A/B/C |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | 20261220 | 1 | 1 | 0 | 1 / 1 / 2 | 2 / 2 / 2 |
| S1 | 20261223 | 1 | 1 | 0 | 1 / 1 / 2 | 2 / 2 / 2 |
| S1 | 20261224 | 1 | 1 | 0 | 1 / 1 / 2 | 2 / 2 / 2 |
| S2 | 20261221 | 1 | 1 | 0 | 1 / 1 / 2 | 1 / 1 / 1 |
| S2 | 20261225 | 0 | 0 | 0 | 1 / 1 / 2 | 1 / 1 / 2 |
| S2 | 20261226 | 0 | 0 | 0 | 2 / 2 / 2 | 2 / 2 / 2 |
| S3 | 20261222 | 1 | 1 | 0 | 1 / 1 / 1 | 1 / 1 / 1 |
| S3 | 20261227 | 0 | 0 | 0 | N/A / N/A / N/A | N/A / N/A / N/A |
| S3 | 20261228 | 0 | 0 | 0 | 1 / 1 / 1 | 1 / 1 / 1 |

## 7. 统计影响解释与限制

- 移除的 3 个 `eyes`/`skin` 原始 0 分是“不可观察”而非“有效 0 分”，修订后绝对均值会变化；修订后的数值是“在可观察样本中的条件均值”，不等同于原实验图像总体均值，也不应直接与原 0 分版本做未注明口径的对比。
- `overall`、`hair`、`lighting`、`color`、`lines`、`material` 六维及全部原图/原评分均未改变，因此原 E2 评价的质量结论不受本次修正的数值影响；本次只修复了不可观察维度的计分口径缺陷。
- 评分仍然为执行者主观 0–5 分，n 很小（eyes/skin 配对 n=8），不能据此声称统计显著性或画风验收通过；本修正不重新推理，也不允许据此自动开展后续训练/推理。
- 核查图片为原输出与证据镜像的 512×512 文件；原始评分文件结构可解析，图片与 manifest 可一一对应；未发现评分结构冲突或图片缺失。

## 8. 原始文件保护情况（执行前/后）

| 保护范围 | 文件数 | 执行前聚合 SHA-256 | 执行后聚合 SHA-256 | 结果 |
| --- | --- | --- | --- | --- |
| 原始评分文件（3） | 3 | 12A28E12E1AEEFB8B76B2DCA93471C68B7F9EBD77EFBA688B0B2C53A8373A63C | 12A28E12E1AEEFB8B76B2DCA93471C68B7F9EBD77EFBA688B0B2C53A8373A63C | 不变 |
| manifest/baseline/postflight（3） | 3 | 6613903FF32CAFA277ED380B04E21EBAC56BBB4BD0A3532214FF6CCB099E43FA | 6613903FF32CAFA277ED380B04E21EBAC56BBB4BD0A3532214FF6CCB099E43FA | 不变 |
| E2 原始证据图片 images/（27） | 27 | 7E21F9B10C22964C3D81DE51B17EE4C168C42023E28655FA8DD8102439F60D2E | 7E21F9B10C22964C3D81DE51B17EE4C168C42023E28655FA8DD8102439F60D2E | 不变 |
| ComfyUI output E2 原始图片（27） | 27 | 27615C2060B587F4CE387FE5C74503B70221B88F299E83D5960C2D8D9F8A777C | 27615C2060B587F4CE387FE5C74503B70221B88F299E83D5960C2D8D9F8A777C | 不变 |
| workflows/（27） | 27 | 0BD58BB93071276BC8C120B169A60873DE3D208037CBF3A861DB8844F5F0525A | 0BD58BB93071276BC8C120B169A60873DE3D208037CBF3A861DB8844F5F0525A | 不变 |
| history/（27） | 27 | 1AC9D182FF821F92125D778A616F1EF06019D5A03C29AB49875A25562F034826 | 1AC9D182FF821F92125D778A616F1EF06019D5A03C29AB49875A25562F034826 | 不变 |
| logs/（27） | 27 | E42C636AB6D979A6F7844F6E295FF7542D25C7CF9DFF94056D972620AEE4D740 | E42C636AB6D979A6F7844F6E295FF7542D25C7CF9DFF94056D972620AEE4D740 | 不变 |
| gpu/（27） | 27 | 575707F955AC8590208363BE54BBEA7DD3C3939AD56CDB3268122023BB64B169 | 575707F955AC8590208363BE54BBEA7DD3C3939AD56CDB3268122023BB64B169 | 不变 |
| analysis 原始4文件 | 4 | 4A125AF76BCE72914952E48784ABC17971A7F0F08AE688BC238D0E4E8DEF9DCC | 4A125AF76BCE72914952E48784ABC17971A7F0F08AE688BC238D0E4E8DEF9DCC | 不变 |
| 原 E2 评价报告 | 1 | FDF2608EE6F62216354476BECF354F58CE36650DD74139D46584B7553A4F2BC9 | FDF2608EE6F62216354476BECF354F58CE36650DD74139D46584B7553A4F2BC9 | 不变 |

- 原始文件全部保持原样；原有评分文件、原始证据图片、manifest、workflow、history、GPU 日志、原有 analysis 文件均未覆盖或删除。聚合哈希按“相对路径:size:sha256 + 换行”的排序串计算，执行前后相同。
- 本次只有新建的派生文件（修正 CSV/JSON/汇总及修正报告）写入 E2 证据目录/工作区；不在上述保护范围内的 ComfyUI 服务日志、模型、数据集、源码、数据库和 `jobs.json` 未被本次修正写入。

## 9. Git HEAD 与工作区状态

- 分支：`{before_git['branch']}`；HEAD：`{before_git['head']}`（执行前后相同）
- `git status --porcelain` 行数：`{before_git['porcelain_count']}` → `{after_git['porcelain_count']}`；排序后的 porcelain 输出 SHA-256：`{before_git['porcelain_sha256']}` → `{after_git['porcelain_sha256']}`（执行前后相同）
- 未执行 `git commit/reset/checkout/clean/stash`；未修改项目源码、配置、数据库、`jobs.json`、模型、数据集、B2/E1 LoRA。

## 10. 实际新增文件清单及 SHA-256

| 新增文件 | SHA-256 |
| --- | --- |
| CAH-AILS-STYLE-E2-INFERENCE-EVALUATION-001/scores/e2-scores-corrected.csv | 4C02F630E749E926467F42B438A63491C7FA2F764FC6E0839AD5B23EC825129B |
| CAH-AILS-STYLE-E2-INFERENCE-EVALUATION-001/scores/e2-scores-corrected.json | D263171CE08B16CAC204BF3E666357F44CFDEF0B1A362EAC4F3AC03D374A01ED |
| CAH-AILS-STYLE-E2-INFERENCE-EVALUATION-001/scores/e2-score-summary-corrected.json | 87A9F5FE6891F77C500D23627FA06472119ABF91F3F90A3EF5B099111ADC4329 |
| CAH-AILS-STYLE-E2-INFERENCE-EVALUATION-001/analysis/e2-score-correction-report.md | 94F840E5011D4E812F487EF8BA87D4AE7C94940C6AE55AD73263415C8C971163 |
| CAH-AILS-STYLE-E2-SCORE-CORRECTION-REPORT-001.md（工作区主报告，当前文件） | （自身哈希见交付消息） |

- 主报告：`{ROOT_REPORT}`；分析副本：`{ANALYSIS_REPORT}`。
- `scores/e2-scores-corrected.csv` / `.json` 仅修改 `S3_A/B/C_s20261227` 的 `eyes_score` 与 `skin_score` 为 `N/A`，其他字段、行序、字段结构保持原样。
- `scores/e2-score-summary-corrected.json` 同时保留修订后的 `by_group`/`by_scene_group`/`pairs` 与 `before_*` 对照、修订说明和样本计数；机器可读有效样本量均来自实际有效数值评分。

## 11. 状态

**SCORE_CORRECTION_COMPLETED**

本次只读核验与派生文件修正完成；未重新推理、未修改原始输入/评分/证据文件、未修改 Git 或项目源码。等待独立复审与下一阶段授权。
