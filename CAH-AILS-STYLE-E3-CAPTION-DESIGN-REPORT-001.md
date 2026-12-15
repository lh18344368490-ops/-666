# CAH-AILS-STYLE-E3-CAPTION-DESIGN-REPORT-001

E3 Caption-v2 设计分析报告

- 任务：`CAH-AILS-STYLE-E3-CAPTION-DESIGN-001`
- 项目：`D:\AI-Development\Projects\CaptainAIHub`
- 授权性质：`READ_ONLY_ANALYSIS`
- 执行日期：2026-12-15
- 最终状态：`CAPTION_DESIGN_COMPLETED_WITH_NOTES`

> 说明：本报告只读取原始图片、V1、Bucket-v1、既有训练/推理/诊断报告并进行分析；没有创建 Caption-v2 数据集、没有修改原始 Caption、没有训练或推理。下文所有风格词均为对可见画面的描述性语言，不等同于对软件、笔刷或具体绘画媒介的鉴定。

## 1. 执行摘要

1. V1 与 Bucket-v1 均为 20 张图片与 20 条 Caption 一一对应；Bucket-v1 实际使用 384×576（13 张）、384×704（4 张）、576×384（3 张）三个桶，最大裁切 4.5221%，没有缺失、错配或孤儿 Caption。
2. 原始 20 条 Caption 共 286 个标签（平均 14.3 个/条，190 个唯一标签）；`yslx_style` 20/20，`1girl` 19/20，`solo` 18/20，多人物 2/20。内容标签非常充分，但**没有一条真正描述线稿、媒介、笔触、渲染、皮肤/头发/眼睛画法或轮廓处理**；只有 1 条明确写出 `backlight`，光影/时间词基本是场景照明，不是渲染技法。
3. 20 张图片共享可观察的“半写实动漫插画”渲染语言：柔和渐变与局部体积塑形、皮肤柔亮、细发丝高光、分层眼睛高光、细而轻的轮廓线、精细的布料/蕾丝/针织/毛绒/金属质感、明显逆光/轮廓光与柔光散景。与此同时，色彩温度、明暗调、构图、人物数量和背景复杂度差异显著，属于同一画师的多种画面变体，不应假设全部作品都只有一种固定配色。
4. 已制定 Caption-v2 两行规范：第一行为 `yslx_style` + 必要内容标签；第二行为仅描述该图可见画风特征的 4–6 个短语。每张图的风格行均依据该图证据单独选择，不复制同一条模板。
5. 已为全部 20 张图片给出逐图分析、原 Caption 问题、保留/删除/新增说明、Caption-v2 草案及置信度。仍存在若干需人工/后续实验确认的事项：`p02_151591761` 眼部颜色与原文不一致、`p02_151891635` 长笛材质不能确认、`p04_151591761` 与 `p05_151854809` 多人物属性绑定不清、`p08_151809312` 的站姿在画面中不完全可见；这些均已在草案中避免臆断或标注不确定。
6. 仅从本设计不能证明“改 Caption 就会提升画风”。D1 已确认风格标签缺失，E1-100/E2 显示 LoRA 有可见但有限的作用；Caption-v2 应作为下一阶段受控变量，而不是已验收集。

## 2. 数据集只读核验结果

### 2.1 目录与文件

- 原始图片目录：`D:\Pixiv 画师「永世离香」（ID：30533471）`
- V1：`D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-v1`
- Bucket-v1：`D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-bucket-v1`
- V1 结构：20 张 1024×1024 RGB PNG（白色 contain-fit 居中填充，未拉伸）+ 20 份同名 TXT Caption + manifest + 报告。
- Bucket-v1 结构：20 张实际桶尺寸 PNG + 20 份同名 TXT Caption + manifest + 报告。
- 核验结果：V1 20/20 图片与 20/20 Caption 配对；Bucket 20/20 配对；无缺失文件；Bucket 最大裁切比例 4.5221%（≤12% 限制），未拉伸、未改变内容。

### 2.2 本次只读快照（基线）

| 对象 | 结果 |
|---|---|
| V1 manifest SHA-256 | `00BDCBA6F951CC2F98A57598D9A3477625FE9762CF078A62C940907F0F7AAFE3` |
| Bucket-v1 manifest SHA-256 | `857F637638CFE8EAD31A0054BA994A11BD5713A8AE297FD685A3103C5F3DE14E` |
| V1 Caption 20 文件聚合 SHA-256 | `6FCF00130E12C4AFA17CA9B57A4F173D6B1499B6E251294EA7861187FF9CE584` |
| Bucket-v1 Caption 20 文件聚合 SHA-256 | `6FCF00130E12C4AFA17CA9B57A4F173D6B1499B6E251294EA7861187FF9CE584` |
| V1 图片 20 文件聚合 SHA-256 | `66FBECAA6974ECB733A1BA1616B120D729C153C785916F3C21C65F692E6920AE` |
| Bucket 图片 20 文件聚合 SHA-256 | `8E6BE819C72E1DFB56153BFA59FC74E4A4DC8A2AE2617DD264AEA400FB153F3C` |
| 原始 20 张候选图聚合 SHA-256 | `D639F40FB13461509777D750DAE10688FB21D61262FAF31D4694743E065CEA2F` |
| B2 LoRA SHA-256 | `23022C332CD16427E3E3037FCDA4310BB9337D90B30763337E70CB2BA80FF6D1` |
| E1-100 LoRA SHA-256 | `346ABB4B2F962E0A743C20723E5A5B9C2EE60E3A6F91F20FBD41BFFDE9E0F4DC` |
| 底模 SHA-256 | `31E35C80FC4829D14F90153F4C74CD59C90B779F6AFE05A74CD6120B893F7E5B` |
| Git | `master` / `b0592d37622583c6d9ba69e7a2b473d2aab30dd1`；porcelain 162 条；porcelain SHA-256 `A6A9731FBBCE37A7AFB2617CCB622EBCEA78189085C951284961393AEB0A8928` |

聚合方式：文件名排序后以 `文件名:文件SHA-256` 及换行拼接再取 SHA-256（与 D1/修正任务相同口径）。本次只读检查前后，上述保护对象保持不变；最终复核见第 11 节。

### 2.3 相关既有报告

| 报告 | 本次使用的内容 |
|---|---|
| `CAH-AILS-STYLE-D1-READONLY-DIAGNOSIS-REPORT-001.md` | Caption 风格缺失、数据集覆盖、训练参数与推理评价证据 |
| `CAH-AILS-STYLE-D1-5-RELATION-DIAGNOSIS-REPORT-001.md` | Alpha 固定 1.0、rank/alpha 关系、Bucket 与训练关系 |
| `CAH-AILS-STYLE-D1-5-CORRECTION-RECORD-001.md` | 关系诊断纠错记录 |
| `CAH-AILS-STYLE-E1-100-EXECUTION-REPORT-001.md` | E1-100 实际训练参数、步数、产物与显存记录 |
| `CAH-AILS-STYLE-E2-INFERENCE-EVALUATION-REPORT-001.md` | E2 推理评价、三场景联系表与限制 |
| `CAH-AILS-STYLE-E2-SCORE-CORRECTION-REPORT-001.md` | 不可观察 eyes/skin 的 N/A 修正与有效样本量 |

## 3. 原始 Caption 统计与问题

### 3.1 统计扫描

- 20 条 Caption，每条 11–17 个标签，总计 **286** 个标签，平均 **14.3** 个/条，唯一标签 **190** 个。
- `yslx_style`：20/20（全部位于首位，使用一致）。
- `1girl`：19/20；`solo`：18/20；`2girls, 1boy`：1/20；`1girl, 1boy`：1/20（多人物共 2/20）。
- 发色/肤色外貌、眼睛颜色、服装、姿势/动作、背景/场景：几乎每条都有；内容信息覆盖充分。
- 光影/时间词（`warm sunlight`, `warm light`, `cool moonlight`, `summer daylight`, `warm golden backlight`, `dappled sunlight` 等）：20/20 均有某种形式的光照/时间词，但绝大多数是**场景照明描述**。
- 明确出现 `backlight`：1/20；`glossy`：1/20（且是服装 `black glossy top`，并非渲染技法）。
- 风格、媒介、笔触、渲染、皮肤/头发/眼睛画法、线稿/轮廓处理等描述性标签：**0/20**（`style` 仅作为触发词出现）。
- 出现频率最高的标签：`yslx_style` 20、`1girl` 19、`solo` 18、`red eyes` 5、`long white hair` 5、`cat ears` 5、`warm light` 4、`warm sunlight` 3、`purple eyes` 3、`window` 3、`golden eyes` 3、`sea` 3。
- 同一 Caption 内未发现完全重复的标签；但 20 条之间存在明显的结构模板化：几乎都是 `yslx_style, 1girl, solo, [发色/眼色/服装/姿势/场景], [光照]`。

### 3.2 主要问题

1. **画风信号几乎全部依赖触发词**：20/20 的 `yslx_style` 之外，几乎没有跨人物/服装/场景的渲染、笔触、光影组织或轮廓描述。模型若只看到少量风格术语，容易把未被文字解释的差异归因到触发词或内容共现上。
2. **内容标签过密，风格标签过稀**：发色、眼色、服装件数、动作和背景物件占绝大部分；许多标签准确但训练目标聚焦表层内容，尤其是长笛材质、背景小物件等细节对纯画风目标帮助有限。
3. **光影词不等于画风词**：`warm sunlight`, `cool moonlight`, `warm light` 描述的是场景照明，没有说明高光组织、冷暖关系、柔光/散景、轮廓光、渐变与材质塑形；不能据此让模型学会画师的光影处理。
4. **少量事实性/绑定风险**：
   - `p02_151591761_by_永世离香.png`：原写 `red eyes`，但画面可见眼部呈金黄/琥珀色；原标签与可见证据不一致（复核后可确认）。
   - `p02_151891635_by_永世离香.png`：`playing bamboo flute` 的“bamboo”材质不能从画面可靠确认；改为中性 `playing flute`。
   - `p04_151591761_by_永世离香.png`：`2girls, 1boy, black hair, cat ears, red and white kimono, white military uniform...` 未把属性绑定到具体人物，且 `sitting, running` 未标出对应人物；存在多人属性串味风险。
   - `p05_151854809_by_永世离香.png`：`short green hair, cat ears, golden eyes, dark navy coat... man in dark coat and military cap, holding scarf` 同样存在属性绑定和“谁在拿围巾”的歧义。
   - `p08_151809312_by_永世离香.png`：`standing` 在桶图裁切中不能完整确认；改为可确认的上半身构图。
   - `p06_151891635_by_永世离香.png`：`kneeling` 的下肢部分被裁切，改为较中性的 `sitting on picnic blanket`，并标记不确定项。
5. **模板化不等于完全错误**：大多数内容标签与图片相符；问题是缺少风格层，不是所有内容标签都要删除。Caption-v2 需保留必要的主体/构图信息，否则可能把人物特征与画风进一步混在一起。

## 4. 20 张图片逐图分析

以下每行对应一张 Bucket-v1 图片（同时核对了 V1 与原始图片）。`共性` 表示与其他图共有的可迁移特征；`差异/不确定` 表示该图特有或需谨慎的特征。

| # | 文件 | 可见画风特征 | 与其他图的共性/差异 | 不确定项 |
|---:|---|---|---|---|
| 1 | `p01_151591761_by_永世离香.png` | 黑发细束发丝带暖金轮廓光；红眸高光清晰；皮肤柔滑并有淡腮红；红黑和服绸缎褶皱与金色扇饰细节丰富；细线勾边；大面积暖红/金逆光。 | 共有：半写实动漫、柔滑渐变、细发丝高光、精细金饰；差异：运动中展开的宽袖和扇面、暖秋日光、横向构图。 | 金饰材质与“丝/绸”只能按可见光泽描述，不能确认具体布料。 |
| 2 | `p01_151769840_by_永世离香.png` | 白发受金黄逆光形成亮边，发梢透光；皮肤明亮柔和；蕾丝/薄纱裙面有细腻明暗；金属浇水壶高光；整体高调暖金色散景。 | 共有：柔光轮廓与细腻材质；差异：高调金色、向日葵背景、无强烈暗部；眼睛被下视角度/发丝部分遮挡。 | 眼部虹膜细节受角度影响，不把眼睛高光列为强证据。 |
| 3 | `p01_151891635_by_永世离香.png` | 长发细线高光；粉紫大眼分层高光明显；皮肤柔亮、脸颊泛粉；针织/蕾丝/毛毯质感精细；暖炉光与冷窗光并存；柔和体积塑形。 | 共有：细致织物、明亮分层眼睛、柔滑皮肤；差异：室内壁炉暖光+冷窗、半厚涂感较强的近景。 | 无明显不确定；毛毯/衣物材质按可见纹理描述。 |
| 4 | `p01_152158438_by_永世离香.png` | 白发在冷蓝夜空下带蓝/金双色边光；细发丝分束清楚；金色眼睛高光；皮靴/马甲/金饰反光锐利；旋转木马灯光形成圆形散景。 | 共有：冷暖对比、清晰边缘与精细发丝；差异：夜景、旋转木马高光结构、动态斜构图；整体高对比。 | 背景光斑受运动模糊影响，边缘细节不完全可评。 |
| 5 | `p02_151591761_by_永世离香.png` | 黑发细线在月光下泛冷蓝边光；可见眼部为金黄/琥珀色；皮肤白皙柔滑；暗红缎面裙的折痕有大块柔亮高光；蕾丝边与发饰有细致勾边。 | 共有：冷暖强对比、缎面与蕾丝；差异：低照度月光场景、红色与蓝色对比；原 Caption 眼色与可见不一致。 | 另一只眼被遮挡；表情细节有限。 |
| 6 | `p02_151854809_by_永世离香.png` | 金色长发高马尾，发丝高光成束；金色眼睛明亮；皮肤柔和；黑色高领、酒红绒感外套、毛绒玩具与木柜反光细节丰富；暖棕室内光。 | 共有：细发丝、精细织物/毛绒；差异：成熟温婉的室内暖色、物件密集、低饱和棕金调。 | 外套“毛/绒”按可见绒毛轮廓描述，具体材质不鉴定。 |
| 7 | `p02_151891635_by_永世离香.png` | 白发在暖色窗光下呈柔亮边缘；闭合眼睑与睫毛清晰；深红天鹅绒和服有厚重体积褶皱与金线刺绣细节；背景圆窗/木格形成几何框景。 | 共有：精细织物与金色装饰、柔和轮廓；差异：低对比暖室内、安静闭合眼睛、传统服饰。 | 长笛看起来金黄，但 `bamboo` 材质不能确认；已改为 `flute`；眼睛闭合无法评价虹膜画法。 |
| 8 | `p03_151591761_by_永世离香.png` | 粉发亮面高光、青色挑染边光；明亮蓝紫眼睛分层高光；皮肤白皙且有柔软腮红；白/粉布料轻薄透亮；整体粉青高调、低阴影密度。 | 共有：亮面发丝与分层眼睛；差异：最明亮高调之一、现代街景自拍、浅色透明材质；半厚涂感弱于夜景图但渐变仍柔。 | 高调光可能受后期/场景光影响；不声称具体软件或滤镜。 |
| 9 | `p03_151809312_by_永世离香.png` | 白发双马尾+编发，细发束与冷蓝边缘高光；蓝色大眼精细高光；皮肤柔滑；黑色亮面紧身上衣有锐利高光，紫色外套/金属饰件质感明确。 | 共有：细线勾边、亮面材质；差异：高反差黑白高光、蓝天海景、上半身近景；整体较干净平滑。 | 无明显；亮面材质的具体类型按“glossy”描述，不推断皮革/塑料。 |
| 10 | `p04_151591761_by_永世离香.png` | 多人场景仍保持细发丝与明亮眼睛；白色制服/红白和服布料边缘清晰、金色饰边反光；粉色花瓣高调逆光与柔和散景；人物脸部为动漫化大眼睛但带柔和皮肤渐变。 | 共有：高调粉白逆光、精细服饰；差异：多人/大小景深、樱花场景；人物小，眼睛细节有限。 | 小人物面部细节有限；原 Caption 未做属性绑定，需在草案中用短语明确谁穿什么。 |
| 11 | `p04_151809312_by_永世离香.png` | 棕发细束与暖橙轮廓光；粉红/红眼分层高光；皮肤软亮、脸颊泛红；白色荷叶边与红色粗针织围巾纹理突出；暖色傍晚散景。 | 共有：细针织/蕾丝质感、柔滑皮肤；差异：暖色近景、粗针织成为主要材质焦点、低对比背景。 | 无关键不确定；发丝细节受浅景深影响。 |
| 12 | `p04_151891635_by_永世离香.png` | 白发被风吹出细长分束，冷暖灰蓝调；侧脸皮肤平滑、少高光；奶油色毛呢/皮草外套有细软绒感，灰蕾丝上衣与半透明浅蓝围巾层次分明；线条轻、阴影低对比。 | 共有：细发丝与轻柔轮廓；差异：最克制的冷灰/低饱和调、侧脸构图、无强发光眼睛；更偏柔和淡彩。 | 侧脸眼睛闭合/半闭，无法评价虹膜；毛绒具体材质不鉴定。 |
| 13 | `p04_152158438_by_永世离香.png` | 淡紫发丝清晰分束、柔和蓝紫边光；闭合/下视眼睑与长睫毛；皮肤白皙柔亮；针织围巾与毛绒兔的绒感明确；浅蓝外套有细碎闪点；柔和散景与浅蓝/暖黄对比。 | 共有：精细针织/毛绒、柔滑皮肤、柔和边光；差异：最柔和粉蓝调之一、闭合眼睛、坐姿生活场景。 | 眼睛闭合，不能描述虹膜；标题中的 `long purple hair` 可见，保留。 |
| 14 | `p05_151854809_by_永世离香.png` | 短发绿发丝层次清楚但整体更柔软；琥珀色眼睛有清晰高光；皮肤平滑低饱和；男士深色外套与帽檐有细腻暗部；背景灰蓝阴天，整体明暗对比和饱和度较低。 | 共有：细发丝、柔和皮肤与细线；差异：低饱和灰蓝冬景、双人近景、较平的柔光，半厚涂高光少于夜景图。 | 双人属性需绑定；男士面部/发型描述有限；阴天光使对比判断不完全确定。 |
| 15 | `p05_152158438_by_永世离香.png` | 深棕发丝带金色逆光，细发束清楚；黄眼高光；皮肤白皙柔滑；粗针织奶油围巾、红色外套与毛绒兔耳形成暖色材质群；银杏叶与暖光散景。 | 共有：细发丝/针织/柔光；差异：暖金色秋景、蹲姿近景、兔耳装饰；与 #11 同属暖秋但材质更偏针织/毛绒。 | 背景中的水面/海滨按可见蓝灰区域保留为场景，不做地理确认。 |
| 16 | `p06_151809312_by_永世离香.png` | 红发高光细密、发尾分束；红眼大而有透明感高光；皮肤干净柔亮；白色杯与干净桌面形成冷暖对比；窗外蓝雨与室内暖灯的冷暖关系明确；线条细。 | 共有：分层大眼、细发丝、暖冷对比；差异：正面大近景、圆润脸部与道具高光、室内咖啡馆氛围。 | 桌面物件简化后不再逐项保留；具体器物材质不鉴定。 |
| 17 | `p06_151891635_by_永世离香.png` | 绿发受透光形成亮边，细发丝飘散；黄眼高光；皮肤透亮；针织毛衣的绞花、格纹毯与藤叶疏密细节清楚；叶片斑驳暖光、柔和阴影与高调散景。 | 共有：细发丝、织物细节、柔光；差异：斑驳叶影是最明确的特色光照；高调暖绿/金调。 | 下肢在毯上被遮挡，原 `kneeling` 改为较中性的 `sitting on picnic blanket`。 |
| 18 | `p08_151809312_by_永世离香.png` | 白发在极浅粉白环境中泛淡紫蓝阴影，发丝柔细；皮肤极柔亮、淡腮红；白裙/蕾丝头纱/手套有多层透光与细纹；低对比强柔光、樱花散景，体积塑形更轻。 | 共有：细发丝与蕾丝/白纱质感、柔光；差异：最高调粉白场景之一、强柔光压低对比；眼睛在裁图中闭合/不明显。 | 眼睛状态不清晰，不把虹膜/眼高光写入 style line；`standing` 未完整可见，移除。 |
| 19 | `p08_151854809_by_永世离香.png` | 红发亮面高光极明显；红眼分层高光；皮肤白皙且有柔滑阴影；暗红缎面裙/丝绒褶皱与黑蕾丝袖质感对比强；酒吧暖灯与窗外暮色构成暖冷关系；细轮廓线。 | 共有：细发丝、缎面/蕾丝、暖冷对比；差异：低照度夜酒吧、成熟感、强烈暖红高光；整体对比和饱和度高于多数图。 | 具体金属/玻璃反光无法确定器物材质；无需写进风格行。 |
| 20 | `p10_151891635_by_永世离香.png` | 粉发被金色秋光打出明亮轮廓，发丝飘散分束；紫眼高光；皮肤柔亮暖红腮红；米色蕾丝外套、皮革相机、酒红裙形成清晰材质层次；暖色光柱与背景散景。 | 共有：细发丝、逆光、材质细节；差异：动态行走/回头姿势、秋叶光柱、暖金粉高饱和；与 #15 同为暖秋但更动态、更高调。 | 光柱是场景光/后期效果无法区分；只写可见的逆光/散景效果。 |

### 4.1 风格共性与差异结论

- **稳定共性**：动漫化但带半写实体积的面部与身体；皮肤柔滑渐变和淡腮红；眼睛分层渐变与明显高光（当眼睛可见时）；头发按细束绘制并在受光边缘出现亮线/高光带；细而轻的轮廓线；高信息密度的服装/饰品材质（蕾丝、针织、缎面、毛绒、金属）；逆光/侧逆光与柔光散景；暖色受光与冷色阴影的对比（夜景/冬景/窗边更明显）。
- **重要差异**：高调粉/青（#8、#10、#18）、暖金秋景（#1、#15、#17、#20）、冷蓝夜景（#4、#5、#19）、暖暗室内（#3、#7、#16）、低饱和冷灰（#12、#14）；有双人/多人，也有单人近景/全身；因此 20 张不是单一颜色的模板，但共享相同的柔光半厚涂渲染方式。
- **不确定**：这些描述是基于 Bucket-v1 完整图像（并经原始图片/质量记录交叉核对）的视觉判断，不是笔刷/软件鉴定；高调图中的低对比可能是场景光/后期共同作用；眼部在 #2、#7、#12、#13、#18 等图中被遮挡或闭合，未强行写入眼睛画法。

## 5. Caption-v2 统一规范

### 5.1 文件格式

建议每个 Caption 文件使用**两行纯文本**（不写 `CONTENT:`/`STYLE:` 等额外标签，以免引入未验证的额外语义）：

```text
yslx_style, <必要内容标签>
<该图可见的画风短语>
```

- 第 1 行：触发词 + 必要的内容/构图标签。
- 第 2 行：只写该图实际可见的画风描述，4–6 个逗号分隔短语。
- 换行只是作者/审核分离用；当前训练读取整段文本，CLIP 会把两行当连续文本。如果后续管线要求单行，只需用空格拼接两行，不额外加入 `style:` 等词。Caption-v2 的实际解析/编码方式必须在实施阶段验证，不在本设计阶段假定已验证。

### 5.2 内容行规范

1. `yslx_style` 固定在第一行最前，每条恰好一次；不写 `yslx_style` 的变体或重复词。
2. 保留：`1girl/solo` 或明确人物数、主要人物/多人关系、必要发色/眼色（仅当可见）、主体服装轮廓、主要动作/姿势、主要场景/季节/时间；总内容标签尽量控制在约 10–13 个，避免把背景杂物列成清单。
3. 删除：重复/近义背景物件、与画风无关的小物细节、无法从图片确认的材质/动作/身份。
4. 多人物图必须把属性绑定到人物（使用简短自然短语），不得把发色、衣服、动作并列后让读者猜测。
5. 不把风格词放入内容行；`glossy` 仅作为内容材质标签时也不能替代风格描述。

### 5.3 风格行规范

1. 只描述**可见的**画风特征：光影组织、色彩/饱和度/渐变、线条/轮廓、发丝/眼睛/皮肤渲染、材质塑形、柔光/散景等。
2. 不写人物发色、眼色、服装颜色、身份、姿势、地点或背景物件；材质只写其**渲染方式**（如“针织纹理清晰”），不靠材质名称暗示人物属性。
3. 每图 4–6 个短语；不得堆砌同义词；不得编造具体软件、笔刷、绘画媒介或历史技法名称（如“厚涂”只以“可见柔滑半厚涂感”分析，不写入未经证实的媒材标签）。
4. 眼睛被遮挡/闭合的图片不写“layered eyes/eye highlights”；线条不明显的强柔光图可省略轮廓线描述。
5. 允许共享的稳定核心词（如 `semi-realistic anime painting`），但每张图的完整风格行必须不同；每行至少 2 个短语应体现该图特有的光源/材质/色彩/构图事实，避免机械复制。

### 5.4 受控风格词汇（仅在设计层面定义）

| 词汇短语 | 可见依据（必须逐图确认） | 使用注意 |
|---|---|---|
| `semi-realistic anime painting/rendering/illustration` | 动漫化面部比例 + 半写实体积/材质 | 三个近义变体每图只用其一；不叠加 |
| `soft blended painterly shading` | 皮肤/布料/暗部的平滑渐变与体积塑形 | 不推断软件或具体笔刷 |
| `luminous smooth skin with soft blush` | 柔亮皮肤高光、脸颊/身体淡红晕 | 皮肤不可见或被衣物遮挡时不用 |
| `glossy fine hair strands with edge highlights` | 可见分束发丝与受光边线/亮带 | 不写发色；头像过小或发丝不可辨时慎用 |
| `layered eyes with bright highlights` | 可见虹膜渐变/瞳孔层次与点状高光 | 闭眼/遮眼/眼睛过小时不用 |
| `delicate thin outlines` | 面部/发丝/衣缘的细而轻勾线 | 极强柔光图可省略 |
| `warm backlight / cool rim light / soft bloom` | 逆光/侧逆光、轮廓光与柔光光晕 | 依据实际光源方向与可见光晕选择 |
| `warm-cool color contrast` / `high-key pastel palette` / `muted overcast palette` | 画面整体冷暖关系、明度和饱和度 | 色彩词描述整体光色，不写角色发/眼色 |
| `detailed fabric folds and knit-lace-fur texture` | 可见衣褶、蕾丝、针织、毛绒等细纹 | 只写确实可见的材质纹理，不猜测纤维 |
| `soft bokeh and atmospheric depth` | 背景虚化与前后景层次 | 背景清楚的图可不用 |

### 5.5 `yslx_style` 使用策略与语义局限

- **策略**：20/20 继续保留 `yslx_style` 作为固定触发词，固定在内容行开头且只出现一次；不新增同义触发词（如 `yslx style`, `artist_yslx` 等）；不把触发词当作风格描述的替代品。风格行不重复触发词。
- **局限**：`yslx_style` 是一个任意训练标签，其语义由训练数据分布决定，不天然等于“画师风格”。在 20 张图、内容属性混杂、训练步数有限的条件下，它可能同时吸收色彩、人物特征或场景共现；仅增加风格描述并不能保证触发词语义变纯。风格描述也可能被 CLIP 当作普通内容词，且短步数训练未必能学到；需要通过受控 Caption A/B 实验验证。
- **禁止过度承诺**：不把 `yslx_style` 称为“已学会画风”，不把 Caption-v2 称为已解决问题，不把 E1/E2 的有限变化归因于单一因素。

## 6. 20 张 Caption-v2 草案

> 格式：每个草案给出两行；第一行为 `yslx_style` + 内容，第二行为仅风格短语。所有新增风格描述在后文或对应条目中给出视觉依据。

### 6.1 `p01_151591761_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long black hair, red eyes, black and red kimono, wide sleeves, gold hair ornaments, holding folding fan, arm raised, Japanese garden, wooden veranda, autumn, red maple leaves, warm sunlight`
- 原问题：内容基本准确，但包含宽袖、金色发饰、木质走廊、枫叶等细碎内容；没有发丝、金饰、衣褶、逆光或细线描述。
- 保留：`yslx_style, 1girl, solo, long black hair, red eyes, black and red kimono, holding folding fan, arm raised, Japanese garden, autumn`
- 删除/调整：删 `wide sleeves`, `gold hair ornaments`, `wooden veranda`, `red maple leaves`, `warm sunlight`（减少背景/物件清单；暖光移至风格行）。
- 新增风格与视觉证据：发丝有暖金边光与细束高光；皮肤柔滑淡腮红；红黑布料有大块丝绸褶皱；金扇/饰边细节清晰；细线勾边；暖红金逆光带柔光。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long black hair, red eyes, black and red kimono, holding folding fan, arm raised, Japanese garden, autumn
semi-realistic anime painting, warm backlight, soft luminous skin, glossy fine hair strands, layered eyes with bright highlights, delicate thin outlines, detailed fabric folds and gold ornament highlights, soft bloom
```
- 置信度/不确定项：高（发丝、皮肤、布料、逆光均可见）；不确定项：具体布料/金饰材质不鉴定。

### 6.2 `p01_151769840_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long white hair, purple eyes, cream puff-sleeve dress, white rose hair ornament, holding brass watering can, sunflower garden, flowers, warm golden backlight`
- 原问题：内容准确，但 `flowers` 与花园重复；只有 `warm golden backlight` 一个光照词，没有发丝透光、皮肤、蕾丝、金属或柔光描述。
- 保留：`yslx_style, 1girl, solo, long white hair, purple eyes, cream puff-sleeve dress, white rose hair ornament, holding brass watering can, sunflower garden`
- 删除/调整：删 `flowers`（重复），将 `warm golden backlight` 从内容行移入风格行。
- 新增风格与视觉证据：白发被金色逆光打出透亮边缘和分束高光；皮肤柔亮、脸颊暖色；裙摆蕾丝/薄纱层叠柔软；黄铜水壶有金属高光；整体金色散景柔光。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long white hair, purple eyes, cream puff-sleeve dress, white rose hair ornament, holding brass watering can, sunflower garden
semi-realistic anime illustration, golden-hour backlight, translucent glowing hair edges, luminous skin with warm blush, detailed lace and metallic highlights, smooth painterly gradients, soft bokeh bloom
```
- 置信度/不确定项：中高（发丝、皮肤、布料、逆光明确）；眼睛受下视和发丝部分遮挡，未写 eye highlights；具体金属壶材质按可见金属反光描述，不鉴定为黄铜工艺。

### 6.3 `p01_151891635_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long brown hair, pink eyes, cream lace top, knit cardigan, white shorts, knee-high socks, kneeling on fluffy rug, pointing forward, fireplace, lamp, window, indoor, warm light`
- 原问题：内容标签很多（袜子、灯、窗），但未描述针织/蕾丝纹理、皮肤/眼睛、暖冷光关系或柔和阴影。
- 保留：`yslx_style, 1girl, solo, long brown hair, pink eyes, cream lace top, knit cardigan, white shorts, kneeling on fluffy rug, pointing forward, fireplace, indoor`
- 删除/调整：删 `knee-high socks`, `lamp`, `window`, `warm light`（减少配饰/背景细节；光照进入风格行）。
- 新增风格与视觉证据：眼睛是清晰分层粉紫色高光；皮肤柔亮带粉腮红；粗针织与蕾丝网眼清楚；毛毯绒毛质感；壁炉暖光与窗边冷光对比；细发丝高光。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long brown hair, pink eyes, cream lace top, knit cardigan, white shorts, kneeling on fluffy rug, pointing forward, fireplace, indoor
semi-realistic anime rendering, warm firelight with cool window fill, glowing layered eyes, soft luminous skin, fine hair strands with bright highlights, detailed knit and lace texture, soft blended shading, gentle bloom
```
- 置信度/不确定项：高；不确定项：针织与蕾丝的具体用途/材质不鉴定；`long brown hair` 与 `white shorts` 按可见保留。

### 6.4 `p01_152158438_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long white hair, cat ears, golden eyes, black coat, red turtleneck, black pantyhose, black heeled boots, sitting on carousel horse, holding pole, carousel, blue night sky, warm lights`
- 原问题：服装/动作标签齐全，但 `blue night sky`, `warm lights` 只是场景照明；缺少冷暖对比、发丝、金属/皮革材质和柔光描述。
- 保留：`yslx_style, 1girl, solo, long white hair, cat ears, golden eyes, black coat, red turtleneck, black pantyhose, black heeled boots, sitting on carousel horse, holding pole, carousel`
- 删除/调整：删 `blue night sky`, `warm lights`（移至风格行）；保留座位/道具等构图信息。
- 新增风格与视觉证据：白发在冷蓝夜空下出现蓝/金双色边缘；发丝分束清楚；金眸层叠高光；皮革靴/金饰锐利反光；木马与灯光形成柔亮散景和斜向构图。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long white hair, cat ears, golden eyes, black coat, red turtleneck, black pantyhose, black heeled boots, sitting on carousel horse, holding pole, carousel
semi-realistic anime painting, cool night light with warm gold accents, luminous pale skin, glossy fine hair strands, glowing layered eyes, crisp leather and metal highlights, fine contour lines, soft atmospheric glow
```
- 置信度/不确定项：高；不确定项：旋转木马灯光运动模糊使部分边缘细节不完全可评；不能把夜景色彩直接归因于角色属性。

### 6.5 `p02_151591761_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long black hair, red eyes, dark red satin dress, lace trim, bat-shaped hair ornaments, holding wine glass, standing on balcony, night, full moon, red roses, cool moonlight`
- 原问题：可见眼部为金黄/琥珀色，原 `red eyes` 与画面不符；`red roses` 属背景物件细节；`cool moonlight` 只是光色，没有渲染/材质/线条描述。
- 保留：`yslx_style, 1girl, solo, long black hair, golden eyes, dark red satin dress, lace trim, bat-shaped hair ornaments, holding wine glass, standing on balcony, night, full moon`
- 删除/调整：删 `red roses`；`cool moonlight` 移入风格行；将 `red eyes` 改为 `golden eyes`（依据画面可见眼部颜色）。
- 新增风格与视觉证据：黑色发丝在月光下有冷蓝边光/细亮丝；皮肤白皙柔滑；暗红缎面裙有大面积柔亮褶皱；蕾丝和发饰有细线；红/蓝强对比与柔光。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long black hair, golden eyes, dark red satin dress, lace trim, bat-shaped hair ornaments, holding wine glass, standing on balcony, night, full moon
refined semi-realistic anime illustration, cool moonlit ambience, satin folds and lace texture, luminous pale skin, bright eye highlights, smooth painterly gradients, gentle bloom, delicate linework
```
- 置信度/不确定项：高（眼色经可见画面复核）；不确定项：另一只眼被遮住；`red eyes` 的原始记录保留在原文引用中，但不进入草案。

### 6.6 `p02_151854809_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long blonde hair, high ponytail, golden eyes, black turtleneck, burgundy coat, brown pleated skirt, holding plush toy, shop interior, wooden shelves, gift boxes, glass globe, warm light`
- 原问题：`gift boxes`, `glass globe` 等背景小物过细；`warm light` 泛泛；缺少发丝高光、毛绒/针织/毛绒玩具质感、柔和皮肤和暖棕调描述。
- 保留：`yslx_style, 1girl, solo, long blonde hair, high ponytail, golden eyes, black turtleneck, burgundy coat, brown pleated skirt, holding plush toy, shop interior, wooden shelves`
- 删除/调整：删 `gift boxes`, `glass globe`（背景清单）；`warm light` 移至风格行。
- 新增风格与视觉证据：高马尾发丝有清楚高光带；金眼分层高光；皮肤柔和偏暖；毛绒玩具/毛绒外套的细软边缘；黑高领与木架的反光/材质对比；暖棕室内散景。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long blonde hair, high ponytail, golden eyes, black turtleneck, burgundy coat, brown pleated skirt, holding plush toy, shop interior, wooden shelves
semi-realistic anime rendering, warm amber interior light, glossy fine-strand hair, soft luminous skin, detailed layered eyes, painted knit and fur texture, crisp fabric folds, muted warm palette, soft bokeh
```
- 置信度/不确定项：高；不确定项：毛绒/外套材质不鉴定；“gift boxes/glass globe”删除后不影响主体识别。

### 6.7 `p02_151891635_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long white hair, closed eyes, dark red velvet kimono, gold embroidery, hair ornament, kneeling, playing bamboo flute, round window, wooden interior, warm light`
- 原问题：`bamboo` 材质无法确认；`warm light` 没有描述暖光方向/层次；没有天鹅绒体积、金线刺绣、细发丝和柔光描述；`closed eyes` 使眼睛画法不可评。
- 保留：`yslx_style, 1girl, solo, long white hair, closed eyes, dark red velvet kimono, gold embroidery, hair ornament, kneeling, playing flute, round window, wooden interior`
- 删除/调整：将 `bamboo flute` 改为 `flute`（材质不确定）；删 `warm light`（进入风格行）；保留闭合眼状态作为内容。
- 新增风格与视觉证据：白发在暖窗光下有柔亮边缘；天鹅绒褶皱厚重且吸收高光；金线刺绣细节清楚；木格圆窗框景；整体琥珀色低对比柔光。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long white hair, closed eyes, dark red velvet kimono, gold embroidery, hair ornament, kneeling, playing flute, round window, wooden interior
semi-realistic anime painting, warm low-key interior light, luminous smooth skin, fine hair strands with warm rim, velvet folds with gold embroidery, delicate thin outlines, soft amber bloom
```
- 置信度/不确定项：中高；不确定项：长笛材质可能为非竹质，不能确认；眼睛闭合，不描述虹膜/眼高光。

### 6.8 `p03_151591761_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long pink hair, purple eyes, hair ornaments, white sleeveless cropped top, light blue denim shorts, sheer pink cardigan, bracelets, holding ice cream cone, holding smartphone, selfie, bright street, storefront, summer daylight`
- 原问题：配饰和场景物件多；`summer daylight` 是光照但不含高调、粉青、透材质、发丝高光/细轮廓等风格信息。
- 保留：`yslx_style, 1girl, solo, long pink hair, purple eyes, hair ornaments, white sleeveless cropped top, light blue denim shorts, sheer pink cardigan, holding ice cream cone, holding smartphone, selfie, bright street, storefront`
- 删除/调整：删 `bracelets`（可归入饰物，降低内容密度）；`summer daylight` 移入风格行。
- 新增风格与视觉证据：粉发高光呈亮面/带状；紫眼大而分层、高光清楚；皮肤白皙柔滑带腮红；薄纱外套半透明；整体粉青高调、柔和阴影和细轮廓。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long pink hair, purple eyes, hair ornaments, white sleeveless cropped top, light blue denim shorts, sheer pink cardigan, holding ice cream cone, holding smartphone, selfie, bright street, storefront
semi-realistic anime illustration, bright high-key daylight, glossy hair with crisp specular ribbons, luminous skin with soft blush, bright layered eyes, sheer fabric translucency, clean thin contours, saturated pastel palette, soft bloom
```
- 置信度/不确定项：高（可见质感）；不确定项：高调可能混入后期/场景光，不能确定具体调色方式。

### 6.9 `p03_151809312_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, white hair, twin tails, braids, blue eyes, black glossy top, purple and black jacket, hair ornaments, blue circular ornament, hand on zipper, outdoor, railing, sea, bright daylight`
- 原问题：`outdoor`, `railing`, `sea` 有一定重复场景信息；没有发丝蓝边、亮面材质、眼睛高光、细线和柔亮皮肤的绘画描述。
- 保留：`yslx_style, 1girl, solo, white hair, twin tails, braids, blue eyes, black glossy top, purple and black jacket, hair ornaments, blue circular ornament, hand on zipper, railing, sea`
- 删除/调整：删 `outdoor`（与海景/栏杆重复）、`bright daylight`（移入风格行）。
- 新增风格与视觉证据：白发有冷蓝/白边光；双马尾与编发的发束高光清楚；蓝眼大、层次分明；黑色亮面上衣有锐利高光；整体干净细线、柔和皮肤与亮调背景。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, white hair, twin tails, braids, blue eyes, black glossy top, purple and black jacket, hair ornaments, blue circular ornament, hand on zipper, railing, sea
semi-realistic anime rendering, bright cool daylight, crisp blue-white rim highlights on hair, luminous pale skin, bright layered eyes, high-gloss leather highlights, clean fine linework, soft sky bokeh
```
- 置信度/不确定项：高；不确定项：亮面上衣具体材质（皮革/涂层）不鉴定，仅写高光表现。

### 6.10 `p04_151591761_by_永世离香.png`

- 原 Caption：`yslx_style, 2girls, 1boy, black hair, cat ears, red and white kimono, white military uniform, small girl in red and white dress, sitting, running, cherry blossom park, spring, sunlight`
- 原问题：属性绑定不清（黑发/猫耳/和服未明确指向哪名少女）；`sitting`、`running` 未指向具体人物；`white military uniform` 制服性质不鉴定；缺柔光/花瓣逆光/细发丝/服饰材质。
- 保留/调整（已重写内容）：`yslx_style, 2girls, 1boy, black-haired cat-eared girl in red and white kimono sitting, boy in white ceremonial uniform, small girl in red and white dress running, cherry blossom park, spring`
- 删除/调整：把分散属性合并成明确短语；`military` 改为 `ceremonial`（降低未经证实的制服性质断言）；删 `sunlight`（移入风格行）。
- 新增风格与视觉证据：樱花高调粉白；人物头发和衣缘有柔亮逆光；白色制服高光/金色饰边清晰；人物皮肤和衣料为柔和渐变；背景花瓣散景和粉色光晕。
- Caption-v2 草案：
```text
yslx_style, 2girls, 1boy, black-haired cat-eared girl in red and white kimono sitting, boy in white ceremonial uniform, small girl in red and white dress running, cherry blossom park, spring
semi-realistic anime painting, high-key spring blossom light, translucent backlit hair edges, luminous pale skin, soft layered eyes, crisp fabric folds and gold trim, delicate thin contours, pastel pink bloom
```
- 置信度/不确定项：中高；不确定项：小人物面部细节有限；制服的具体性质（军装/礼仪服）不能从画面确证，因此使用较中性 `ceremonial uniform`。

### 6.11 `p04_151809312_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, brown hair, cat ears, red eyes, white frilled dress, red accents, holding red knit scarf, riverside park, boats, autumn leaves, warm sunlight`
- 原问题：`boats` 是背景小物；`red accents` 含义模糊；没有针织围巾、荷叶边、皮肤/眼睛高光、暖色傍晚曝光描述。
- 保留：`yslx_style, 1girl, solo, brown hair, cat ears, red eyes, white frilled dress, red accents, holding red knit scarf, riverside park, autumn leaves`
- 删除/调整：删 `boats`；`warm sunlight` 移入风格行；保留主要服装/围巾。
- 新增风格与视觉证据：棕色发丝暖橙边光；红/粉眼分层高光；皮肤柔滑带红晕；粗针织围巾纹理清楚；白色荷叶边轻薄层次；背景暖色柔焦。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, brown hair, cat ears, red eyes, white frilled dress, red accents, holding red knit scarf, riverside park, autumn leaves
semi-realistic anime rendering, warm sunset backlight, glossy hair strands, luminous skin with soft blush, glowing layered eyes, detailed knit scarf and lace texture, soft painterly gradients, warm bloom
```
- 置信度/不确定项：高；不确定项：无关键不确定；围巾材质按可见针织纹理写，不推定纤维成分。

### 6.12 `p04_151891635_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long white hair, pointed ears, profile, cream fur coat, grey lace top, pale blue scarf, leaning on railing, sea, overcast sky, cool daylight`
- 原问题：内容准确但 `cool daylight` 只是光色；缺少低饱和、风吹细发丝、毛绒/蕾丝/半透明围巾材质、皮肤柔化和细轮廓描述。
- 保留：`yslx_style, 1girl, solo, long white hair, pointed ears, profile, cream fur coat, grey lace top, pale blue scarf, leaning on railing, sea, overcast sky`
- 删除/调整：删 `cool daylight`（移入风格行）；保留侧脸构图与场景。
- 新增风格与视觉证据：风把白发拉成细长分束并带冷灰蓝阴影；皮肤平滑低对比；毛绒外套有细软边缘；蕾丝上衣纹理精细；浅蓝围巾半透明；整体灰蓝柔光、低饱和。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long white hair, pointed ears, profile, cream fur coat, grey lace top, pale blue scarf, leaning on railing, sea, overcast sky
semi-realistic anime illustration, soft overcast cool light, muted blue-grey palette, fine windblown hair strands, pale smooth skin, soft fur texture, translucent scarf sheen, delicate thin lines, low-contrast painterly shading
```
- 置信度/不确定项：高（材质/光线可见）；不确定项：侧脸眼睛闭合/半闭，眼部画法不可评；毛绒材质仅按可见绒感描述。

### 6.13 `p04_152158438_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long purple hair, light blue coat, cream knit scarf, white tights, sitting on bench, holding plush rabbit, seaside promenade, autumn leaves, daylight`
- 原问题：`daylight` 过于笼统；缺少粉蓝调、细发丝、闭合眼睛睫毛、针织围巾/毛绒质感、柔焦背景描述。
- 保留：`yslx_style, 1girl, solo, long purple hair, light blue coat, cream knit scarf, white tights, sitting on bench, holding plush rabbit, seaside promenade, autumn leaves`
- 删除/调整：删 `daylight`（移入风格行）；保留人物、坐姿、长椅、秋叶与兔子。
- 新增风格与视觉证据：紫发细束、柔和蓝紫边光；眼睛闭合/下视但睫毛与眼睑清楚；皮肤柔白；粗针织围巾纹理与毛绒兔细软质感；浅蓝外套带细碎亮闪；背景柔和粉蓝散景。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long purple hair, light blue coat, cream knit scarf, white tights, sitting on bench, holding plush rabbit, seaside promenade, autumn leaves
semi-realistic anime painting, soft diffuse daylight, fine hair strands with gentle highlights, pale luminous skin, soft closed-eye lashes, chunky knit and plush texture, painterly pastel shading, fine soft outlines
```
- 置信度/不确定项：高；不确定项：眼睛闭合，不能评价虹膜细节；不写眼睛高光。

### 6.14 `p05_151854809_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, 1boy, short green hair, cat ears, golden eyes, dark navy coat, lace blouse, man in dark coat and military cap, holding scarf, waterfront promenade, winter, cool daylight`
- 原问题：多人属性不绑定；`holding scarf` 不清楚谁在拿围巾；`military cap` 性质可中性描述；`cool daylight` 泛泛，缺少低饱和、柔化发丝/皮肤/羊毛与蕾丝纹理、暗部层次。
- 保留/调整（已重写内容）：`yslx_style, 1girl, 1boy, short green-haired cat-eared girl in dark navy coat and lace blouse, man in dark coat and peaked cap, holding scarf, waterfront promenade, winter`
- 删除/调整：用短语明确属性归属；`military cap` 改 `peaked cap`（降低性质断定）；删 `cool daylight`（移入风格行）；保留围巾动作但通过短语表达。
- 新增风格与视觉证据：短发分层发束柔顺、边缘有冷光；琥珀眼高光可见；皮肤柔和低对比；深色外套/帽子暗部层次丰富；蕾丝/针织袖口细纹；阴天灰蓝柔光。
- Caption-v2 草案：
```text
yslx_style, 1girl, 1boy, short green-haired cat-eared girl in dark navy coat and lace blouse, man in dark coat and peaked cap, holding scarf, waterfront promenade, winter
semi-realistic anime illustration, muted overcast winter light, short hair with soft layered edges, pale skin with subtle blush, soft layered eyes, matte wool and lace texture, low-contrast painterly blending, fine linework
```
- 置信度/不确定项：中高；不确定项：围巾由谁持握在紧贴构图中不完全明确，保留动作但未指定人物；男性细节有限。

### 6.15 `p05_152158438_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long brown hair, rabbit ears, yellow eyes, red coat, cream knit scarf, dark pleated skirt, black tights, crouching, holding ginkgo leaf, seaside promenade, autumn, warm sunlight`
- 原问题：内容基本准确，但 `warm sunlight` 没有逆光/金秋发丝边光/针织/毛绒材质与暖色散景；背景海滨描述可保留但不必堆更多物件。
- 保留：`yslx_style, 1girl, solo, long brown hair, rabbit ears, yellow eyes, red coat, cream knit scarf, dark pleated skirt, black tights, crouching, holding ginkgo leaf, seaside promenade, autumn`
- 删除/调整：删 `warm sunlight`（移入风格行）；保留蹲姿与银杏叶。
- 新增风格与视觉证据：深棕发丝在金色逆光中形成亮边；黄眼分层高光；皮肤白皙、脸颊柔红；奶油色粗针织围巾纹理清晰；红色外套褶皱和绒毛/毛呢质感；暖金背景散景。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long brown hair, rabbit ears, yellow eyes, red coat, cream knit scarf, dark pleated skirt, black tights, crouching, holding ginkgo leaf, seaside promenade, autumn
semi-realistic anime painting, golden autumn backlight, glossy hair strands, luminous pale skin, glowing layered eyes, chunky knit and wool texture, smooth gradients, crisp fabric folds, soft warm bloom
```
- 置信度/不确定项：高；不确定项：红色外套具体纤维/毛呢类型不鉴定，仅写可见褶皱与质感。

### 6.16 `p06_151809312_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, red hair, cat ears, red eyes, white blouse, blue apron dress, holding white mug, sitting at desk, papers, pen, window, rain, indoor, warm light`
- 原问题：`papers`, `pen` 是桌面小物；`warm light` 笼统；缺少雨窗冷色与室内暖灯的冷暖关系、发丝/眼睛/皮肤、干净线条和柔光描述。
- 保留：`yslx_style, 1girl, solo, red hair, cat ears, red eyes, white blouse, blue apron dress, holding white mug, sitting at desk, window, rain, indoor`
- 删除/调整：删 `papers`, `pen`；`warm light` 移入风格行；保留桌面/窗/雨作为构图与场景。
- 新增风格与视觉证据：红发有暖光发束高光；红眼大、透明感高光清楚；皮肤干净柔亮；白色杯与桌面反光简洁；窗外蓝雨与室内暖灯形成暖冷对比；细线勾边。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, red hair, cat ears, red eyes, white blouse, blue apron dress, holding white mug, sitting at desk, window, rain, indoor
semi-realistic anime painting, warm lamp light against cool rainy window, glossy hair with fine strands, luminous porcelain-like skin, bright layered eyes with sparkle, soft knit texture, gentle bokeh, warm-cool contrast
```
- 置信度/不确定项：高；不确定项：杯/桌面/窗户材质不鉴定；`blue apron dress` 按可见蓝色连衣裙式外搭保留。

### 6.17 `p06_151891635_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long green hair, yellow eyes, cream knit sweater, green skirt, kneeling on picnic blanket, picnic basket, grapes, bread, terrace, white balustrade, grapevine canopy, leaves, sea, warm dappled sunlight`
- 原问题：内容过长，葡萄/面包/叶子等细碎；`kneeling` 的下肢被遮挡不完全可确认；`warm dappled sunlight` 虽提到斑驳光，但缺少透光发丝、针织纹理、柔亮皮肤、柔光与色彩层次。
- 保留：`yslx_style, 1girl, solo, long green hair, yellow eyes, cream knit sweater, green skirt, sitting on picnic blanket, picnic basket, terrace, white balustrade, grapevine canopy, sea`
- 删除/调整：删 `grapes`, `bread`, `leaves`；`kneeling` 改 `sitting`（更中性的可见状态）；`warm dappled sunlight` 移入风格行。
- 新增风格与视觉证据：绿发在逆光中透出亮边并有细束高光；黄眼高光；皮肤透亮；粗针织毛衣/格纹毯细纹丰富；叶影斑驳；背景白栏杆与蓝海形成高调清新光。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long green hair, yellow eyes, cream knit sweater, green skirt, sitting on picnic blanket, picnic basket, terrace, white balustrade, grapevine canopy, sea
semi-realistic anime rendering, dappled warm sunlight through leaves, translucent hair highlights, luminous skin, soft layered eyes, detailed knit sweater texture, painterly soft gradients, airy bloom and bokeh, fresh green-gold palette
```
- 置信度/不确定项：中高；不确定项：坐/跪姿态因下肢遮挡改为较保守的 `sitting`；葡萄/面包等删除；叶片斑驳光形似后期/环境共同作用，不鉴定技术来源。

### 6.18 `p08_151809312_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long white hair, white animal ears, lavender eyes, white off-shoulder dress, lace veil, white lace gloves, standing, cherry blossoms, spring, pale pink light`
- 原问题：`standing` 在桶图裁切中不能完整确认；`pale pink light` 未说明高调、低对比、透明白纱、细发丝和皮肤柔化；眼睛在画面中闭合/不明显，不能据此写眼高光。
- 保留：`yslx_style, 1girl, solo, long white hair, white animal ears, lavender eyes, white off-shoulder dress, lace veil, white lace gloves, cherry blossoms`
- 删除/调整：删 `standing`（改为不写不确定构图）、`spring`, `pale pink light`（移入风格行）。
- 新增风格与视觉证据：白发在粉白背景中有淡蓝紫阴影和细发丝；皮肤极柔亮带淡腮红；白裙、头纱、手套的多层透薄质感与蕾丝细纹；花瓣柔光散景；整体低对比高调。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long white hair, white animal ears, lavender eyes, white off-shoulder dress, lace veil, white lace gloves, cherry blossoms
semi-realistic anime illustration, high-key pale pink blossom light, glowing translucent hair edges, luminous porcelain-like skin with soft blush, layered lace and sheer veil detail, delicate thin contours, airy bloom and bokeh
```
- 置信度/不确定项：中高；不确定项：眼睛闭合/不清晰，未写眼睛高光；`standing` 不保留；薄纱与蕾丝材质按视觉层次描述，不鉴定纤维。

### 6.19 `p08_151854809_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long red hair, red eyes, pointed ears, dark red evening dress, black lace sleeves, black pantyhose, sitting on bar stool, holding wine glass, bar interior, window, dusk, warm lamps`
- 原问题：`warm lamps` 只是场景光；服装/动作标签完整但无缎面/丝绒褶皱、蕾丝、皮肤柔滑、眼睛高光、冷暖对比与低对比暗部描述。
- 保留：`yslx_style, 1girl, solo, long red hair, red eyes, pointed ears, dark red evening dress, black lace sleeves, black pantyhose, sitting on bar stool, holding wine glass, bar interior, window, dusk`
- 删除/调整：删 `warm lamps`（移入风格行）；保留酒吧/窗/黄昏场景。
- 新增风格与视觉证据：红发带亮面高光；红眼分层高光；皮肤白皙并有柔滑明暗；缎面裙褶皱有明显柔亮带，蕾丝袖细纹；暖灯与冷暮窗对比；背景金色散景。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long red hair, red eyes, pointed ears, dark red evening dress, black lace sleeves, black pantyhose, sitting on bar stool, holding wine glass, bar interior, window, dusk
semi-realistic anime painting, low-key warm bar lighting with cool dusk window, glossy hair with bright speculars, luminous pale skin, glowing layered eyes, satin and velvet folds with lace texture, smooth gradients, golden bloom
```
- 置信度/不确定项：高；不确定项：酒具/金属反光不进一步鉴定；低对比暗部使部分边缘细节判断受限。

### 6.20 `p10_151891635_by_永世离香.png`

- 原 Caption：`yslx_style, 1girl, solo, long pink hair, purple eyes, beige jacket, lace trim, black top, burgundy pleated skirt, black thigh-high stockings, holding camera, peace sign, autumn walkway, trees, golden sunlight`
- 原问题：`golden sunlight` 只是光照；缺少逆光发丝、暖色光柱、皮肤/眼睛高光、材质（皮革相机/蕾丝/针织）和动态构图下的柔焦描述。
- 保留：`yslx_style, 1girl, solo, long pink hair, purple eyes, beige jacket, lace trim, black top, burgundy pleated skirt, black thigh-high stockings, holding camera, peace sign, autumn walkway, trees`
- 删除/调整：删 `golden sunlight`（移入风格行）；保留相机/手势/秋日步道作为动作与场景。
- 新增风格与视觉证据：粉发在金色逆光中呈亮边、飘散发丝高光；紫眼分层高光；皮肤柔滑暖腮红；米色外套蕾丝与黑色相机皮革/金属有材质差异；背景金色光柱与散景；整体暖粉金高饱和。
- Caption-v2 草案：
```text
yslx_style, 1girl, solo, long pink hair, purple eyes, beige jacket, lace trim, black top, burgundy pleated skirt, black thigh-high stockings, holding camera, peace sign, autumn walkway, trees
semi-realistic anime rendering, golden backlit autumn canopy, glowing hair with fine windblown strands, luminous skin with warm blush, bright layered eyes, leather and lace texture, painterly light shafts, soft bokeh, saturated amber-pink palette
```
- 置信度/不确定项：高；不确定项：光柱可能含后期散射效果，不鉴定来源；相机/服装材质按可见反光与纹理描述。

## 7. 风格特征共性与差异分析

### 7.1 稳定且可迁移的特征（建议作为风格词汇核心）

1. **半写实动漫人物 + 柔滑体积塑形**：动漫化眼/脸比例与较写实的身体、材质、光影结合；皮肤/布料多为柔和渐变，局部保留较硬高光与细线。可迁移证据：20 张图均可见（夜景与暗部的体积更明显，高调图更柔和）。
2. **皮肤渲染**：干净、柔亮、低颗粒；脸颊/鼻尖/肩颈少量红晕；高光柔和，不出现厚重油画笔触；在 #1、#2、#3、#8、#11、#16、#20 等尤其明显。
3. **眼睛渲染**：眼睛大而明亮，虹膜有分层渐变与点状高光、睫毛纤细；但在 #2、#7、#12、#13、#18 等图中被遮挡或闭合，不能把“眼睛高光”当作所有图的必然标签。
4. **头发渲染**：细束发丝、沿受光方向出现亮线/亮带；高调图有透光发梢，夜景图有冷色边光；发丝不是粗块状，也不是无细节平涂。
5. **线条与边缘**：细而轻的勾线，轮廓不抢眼；在极强柔光/高调图中线更淡；不应当把“粗描边”当作共性（E2 中 E1 的粗线属模型/训练结果，不等于原图风格）。
6. **光影组织**：逆光/侧逆光、受光轮廓、强烈高光与柔和阴影；散景/光斑用来分离主体和背景；暖受光/冷阴影的对比在夜景、冬景、窗边反复出现。
7. **色彩与渐变**：整体饱和度较高但受柔和亮度控制；高调粉白、暖金秋、冷蓝夜、暖暗室内是不同调色变体；共同点是颜色渐变平滑、受光色明确、不是完全平涂。
8. **材质表现**：蕾丝/褶边、针织纹、缎面折光、丝绒暗褶、毛绒边缘、金属/玻璃反光等均有细致可见纹理；人物服装与背景物件会共享这套材质渲染语言。注意：材质名称是内容，材质**如何被画**才是风格。

### 7.2 不应写入“画风”的内容特征

发色/眼色/服装颜色、猫耳/兔耳/尖耳、角色身份、性别、具体姿势、手持物（扇子、酒杯、长笛、相机、浇水壶等）、具体地点/季节/背景物件、人物数量等属于内容/构图信息，应留在内容行。否则容易把“白毛猫耳 + 和服”误学成画风。

### 7.3 图像间差异的归类

- **调色变体**：夜景冷蓝红（#4、#5、#19）、暖金秋（#1、#15、#17、#20）、高调粉白/粉青（#8、#10、#18）、暖暗室内（#3、#7、#16）、冷灰低饱和（#12、#14）。
- **构图/人数变体**：单人近景/全身为主，另有 #10 多人和 #14 双人；#8 自拍、#17 俯身野餐、#20 动态行走。Caption-v2 用较少的必要内容标签保留这些，但不把“多人”当画风。
- **线条/明暗差异**：#12、#13、#14 的对比和线条较柔，#1、#4、#5、#19 的对比与材质高光更强；因此 #5.3 规定仅使用可见词，不强加“强对比”到所有图。
- **眼睛可见性差异**：眼睛被发丝/角度遮挡或闭合的图不写眼高光；这是避免编造事实的关键。

## 8. 与 E1 训练问题的关联

- D1 报告（只读诊断）已确认：原始 Caption 的共同问题是内容标签充足、风格术语缺失；风格/媒介/笔触/渲染/线条术语 0/20；只靠 `yslx_style` 与场景光词无法表达“画师怎样画”。
- E1-100 使用 Bucket-v1（20 图）实际训练 100 steps；D1-5 与源头实现确认 TrainLoraNode 的 `alpha` 固定为 1.0、无独立 Alpha 输入；rank 16、lr 0.0001、AdamW、batch 1、grad accumulation 1、bf16、gradient checkpointing、offload 等参数见 E1 报告；不能把 100-step LoRA 直接视为风格学习收敛。
- E1 产物只更新扩散模型权重；B2/E1 文件均不含 CLIP/文本编码器权重（D1-5），而风格学习可能受 UNet-only 训练、步数、数据量、Caption 与底模共同限制。E2 的 27 张固定协议结果显示 E1 相对 B2/底模有可见变化，但绝对风格评分仍较低；2.0 strength 的探索性输出有更强风格化同时出现过度平滑/内容漂移风险。
- 因此 Caption-v2 应作为“提高可见画风语义、降低内容混入”的**待验证假设**：可能对风格学习有帮助，也可能因风格词太抽象、训练步数不足或 CLIP 将风格词当普通词而效果有限。不能用 D1/E1/E2 的事后相关性断言 Caption 是唯一根因。
- 建议把“caption 变更”与“步数/结构/alpha/底模/推理参数”分开评估；E1-100 的现有基线可复用，下一次实验必须保持图像、桶、seed、LoRA 结构、训练步数等一致，仅改变 Caption 版本（或明确的单一变量）。

## 9. 风险与不确定性

1. **主观性**：风格描述来自视觉观察，没有客观评分器；不同评审者对“半厚涂感/柔和塑形”的边界可能不同；需独立复核。
2. **观察分辨率**：本次以 Bucket-v1 完整图像为主，并核对 V1/原图记录；Bucket 最大裁切 4.52%，没有新增内容，但极小的发丝/眼部细节受 384/704 尺寸限制，不能用于声称像素级笔刷分析。
3. **不可观察维度**：闭眼/侧脸/人物过小的图中眼睛画法不可评；#2、#7、#12、#13、#18 已避免写入眼高光。
4. **事实标签**：`p02_151591761` 眼色有更正；`p02_151891635` 长笛材质不确认；`p04_151591761`/`p05_151854809` 多人属性易串；`p08_151809312` 站姿与 `p06_151891635` 跪姿不完全可见。这些需要在实施前人工确认，不能偷偷改动原图/原记录。
5. **Caption-v2 未验证**：未创建正式数据集、未训练；标签更丰富不等于模型一定学到，可能出现 token 稀释、风格词漂移或与内容标签冲突。
6. **权限/合规**：本次仅分析已授权本地素材；风格标签不改变素材授权状态；不在本报告中推定任何再训练、发布或商用许可。
7. **触发词语义**：`yslx_style` 的语义可能继续绑定共现的人物/服装/场景特征；需要 Caption-v2 vs 原 Caption 的独立对照。

## 10. 后续实施建议（均需新授权，不在本次执行）

1. **先独立审核收尾的少数事实标签**：由负责人确认 `p02_151591761` 眼色、`p02_151891635` 长笛材质、多人图的属性绑定、`p08_151809312` 站姿/`p06_151891635` 姿态后，再冻结 Caption-v2 文本；禁止直接覆盖 V1/Bucket-v1 Caption。
2. **创建独立版本**：在 E2/E3 之外建立 `yslx-style-caption-v2`（或带版本号的新目录），只复制 Caption 文本与必要 manifest，不覆盖 V1、Bucket-v1、原始图片；保留原 Caption 的哈希、行号、修改说明和作者/审核记录。
3. **实现最小校验**：20/20 同名配对；每条首行以 `yslx_style,` 开始且仅一次；content/style 两行非空；风格行 4–6 个短语；禁止把发色/眼色/服装颜色/场景名写入风格行；禁止完整风格行重复超过既定阈值；每张新增风格短语需能在对应图片找到证据；同时核验原数据与输出数据集的 manifest/hash。
4. **最小受控训练实验（需新授权）**：
   - 图像与 Bucket-v1 完全不变，仅将 Caption 替换为 Caption-v2；
   - 保持 E1-100 相同的训练步数（100）、rank 16、alpha 固定 1.0、lr 0.0001、AdamW、batch 1、grad accumulation 1、bf16、gradient checkpointing、offload、seed 等可控参数固定；
   - 生成唯一命名的 LoRA，不覆盖 E1/B2；记录实际工作流、节点、训练日志和 Loss/GPU 数据；
   - 用 E2 相同的 3 场景 × 3 seed 固定协议比较 base / E1-100（旧 Caption）/ Caption-v2-100（仅 Caption 变更），沿用量表评分与不可观察维度 N/A 规则。
   - 若需要排除“事实性标签修正”与“风格标签增加”的混淆，第二阶段再加一个仅修正事实标签的对照版本（额外训练），但最小第一阶段只需一个 Caption-v2 训练与清晰记录不可归因因素。
5. **防止过拟合/误判**：不用户单 seed/单场景升级为全局结论；同时记录内容漂移、结构变形、过度平滑、细节丢失；若评分未改善或出现负面效果，保留结论为“Caption-v2 无已验证收益”。
6. **不进入实施阶段的红线**：不得把本报告中的草案自动写入训练目录/数据集；不得修改源图、V1、Bucket、LoRA、底模、源码、数据库、Git；不得趁本设计阶段进行任何训练或推理。

## 11. Git HEAD、工作区状态及保护对象核验

### 11.1 Git

- 分支：`master`
- HEAD：`b0592d37622583c6d9ba69e7a2b473d2aab30dd1`
- `git status --porcelain`：162 条
- 排序（保留 Git 输出顺序）porcelain 输出 SHA-256：`A6A9731FBBCE37A7AFB2617CCB622EBCEA78189085C951284961393AEB0A8928`
- 未执行 `git commit/reset/checkout/clean/stash`；本次只添加/更新工作区分析报告，未修改项目源码、配置、数据库或 jobs.json。

### 11.2 保护对象

| 对象 | 基线 SHA-256 | 结果 |
|---|---|---|
| V1 manifest | `00BDCBA6F951CC2F98A57598D9A3477625FE9762CF078A62C940907F0F7AAFE3` | 只读，未被本次分析写入 |
| Bucket-v1 manifest | `857F637638CFE8EAD31A0054BA994A11BD5713A8AE297FD685A3103C5F3DE14E` | 只读，未被本次分析写入 |
| V1 20 Caption 聚合 | `6FCF00130E12C4AFA17CA9B57A4F173D6B1499B6E251294EA7861187FF9CE584` | 只读，未被本次分析写入 |
| Bucket 20 Caption 聚合 | `6FCF00130E12C4AFA17CA9B57A4F173D6B1499B6E251294EA7861187FF9CE584` | 只读，未被本次分析写入 |
| V1 20 图片聚合 | `66FBECAA6974ECB733A1BA1616B120D729C153C785916F3C21C65F692E6920AE` | 只读，未被本次分析写入 |
| Bucket 20 图片聚合 | `8E6BE819C72E1DFB56153BFA59FC74E4A4DC8A2AE2617DD264AEA400FB153F3C` | 只读，未被本次分析写入 |
| 原始 20 张候选图聚合 | `D639F40FB13461509777D750DAE10688FB21D61262FAF31D4694743E065CEA2F` | 只读，未被本次分析写入 |
| B2 LoRA | `23022C332CD16427E3E3037FCDA4310BB9337D90B30763337E70CB2BA80FF6D1` | 只读，未修改 |
| E1-100 LoRA | `346ABB4B2F962E0A743C20723E5A5B9C2EE60E3A6F91F20FBD41BFFDE9E0F4DC` | 只读，未修改 |
| 底模 | `31E35C80FC4829D14F90153F4C74CD59C90B779F6AFE05A74CD6120B893F7E5B` | 只读，未修改 |

- 本次只创建/更新工作区分析报告（以及需要时的分析副本）；没有写入 V1/Bucket、原始图片、Caption、训练目录、LoRA、底模、源码、配置、数据库或 jobs.json。
- 保护对象完成后的只读复核与上表基线一致（最终报告哈希见交付消息）。没有重新执行训练或推理。

**最终状态：`CAPTION_DESIGN_COMPLETED_WITH_NOTES`**
