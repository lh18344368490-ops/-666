# CAH-AILS-STYLE-E3-CAPTION-DESIGN-REVISION-REPORT-001

- 任务编号：`CAH-AILS-STYLE-E3-CAPTION-DESIGN-REVISION-001`
- 项目：`D:\AI-Development\Projects\CaptainAIHub`
- 任务性质：只读复核 + 派生草案文本修订（不进入正式数据集构建或训练）
- 授权：用户 m10806 明确回复“授权”
- 交付文件：`CAH-AILS-STYLE-E3-CAPTION-V2-REVISED-001.json`、本报告
- 修订后 JSON SHA-256：`707D83F28B4237535738B27EA3BF3C3DFFF269955C6777D249FD134F0A6B4A6B`
- 来源 E3 报告 SHA-256：`2EE18FC88628035AFEDE48BE743A5683DE10755058CDA830440091A6335C10CB`
- 日期：2026-12-15
- **最终状态：`REVISION_COMPLETED_WITH_NOTES`**

## 1. 执行摘要

已依据 E3 独立审阅意见完成全部 20 条 Caption-v2 草案的修订，并保留原始草案字段用于逐条对照。主要结果如下：

- 20/20 条风格行均压缩为 **6 个逗号分隔短语**（修订前为 7–9 个，修订后全部为 6–6 个；均在要求的 4–6 区间内）。
- 20 条风格行全部为独立文本，无两条完全相同；没有把 20 条强制套成同一组固定标签。
- 20 条内容行中保留原样的有 14 条，进行了内容修订的有 6 条（编号：2, 5, 7, 8, 12, 18）。
- 已移除或改写缺乏视觉证据的眼睛/材质断言：包括不可确认的 `purple eyes`、`lavender eyes`，闭合/遮挡眼的眼部细节，多人图中无依据的眼睛细节，以及未经确认的 `brass`、`satin`、`velvet`、`fur`、`denim`、`leather`、`metal`/`metallic`、`wool`、`gold` 等材质或金属措辞。
- 仍保留的 `knit`、`lace` 只作为可见的针织纹理/镂空花纹描述，`fluffy` 描述蓬松轮廓，`porcelain-like` 明确作为可见肤质的比喻，不作为纤维或材质鉴定。
- 本次只产生派生草案文本与报告；**未修改**原始图片、原始 Caption、V1、Bucket-v1、B2/E1 LoRA、底模、源码、配置、数据库、jobs.json 或 Git 状态；未训练、未推理、未创建正式 Caption-v2 数据集。
- `REVISION_COMPLETED_WITH_NOTES` 的“notes”是：部分图片的眼睛状态/眼部可见性、多人属性绑定和个别物体材质仍不可确认，已在逐条不确定项中保留；这些内容没有被写成确定事实。

## 2. 修订范围与审阅意见逐项对应

| 审阅修订点 | 本轮执行结果 |
|---|---|
| 1. 风格行统一 4–6 个短语 | 20/20 条均为 6 个短语；已程序化检查逗号分隔数量。 |
| 2. 删除/修正不可观察的眼睛颜色与细节 | #2 删除 `purple eyes`；#18 删除 `lavender eyes`；#7 为闭眼，不写虹膜/眼高光；#12 为侧脸半闭/闭眼，不写眼部画法；#13 闭眼不写虹膜/眼高光；#18 闭眼/不明显，不写眼色和高光；#2 下视遮挡，不写眼色/高光。 |
| 3. 修正多人图缺乏视觉依据的眼睛细节 | #10（樱花树下多人物）与 #14（冬季男女双人）都移除了原风格行中的 `soft layered eyes`；相关多人图的眼睛细节不作断言。 |
| 4. 删除未经确认的材质断言 | 风格行已无 `leather`、`brass`、`satin`、`velvet`、`fur`、`wool`、`denim`、`metallic`、`metal`；改为可见的反光/亮面/蓬松/柔软/衣褶/花纹/纹理描述。对应内容行 #2 去除 brass、#5 去除 satin、#7 去除 velvet/gold、#8 去除 denim、#12 的 fur→fluffy、#18 去除不可见眼色。 |
| 5. 保留每张图独立的色彩、光影与材质特征 | 20 条风格行各自保留本图的光源/色彩/纹理/轮廓差异，且 20 条互不相同；见第 3、4 节。 |
| 6. 不强行统一同一组风格标签 | 只统一数量与字段结构，不复制同一套短语；20/20 风格行唯一。 |

### 2.1 数量与差异概览

- 风格行修订前短语数分布：[7, 7, 7, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 9, 9, 9, 9, 9, 9]
- 风格行修订后短语数：[6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6]
- 唯一风格行数：20/20
- 改动内容行的条目数：6/20
- 所有条目均保留 `original_content_line`、`content_line`、`original_style_line`、`style_line`、短语数、内容差异、风格差异、摘要、剩余不确定项等字段。

## 3. 修订后的 20 条 Caption-v2 草案

### 3.1 `p01_151591761_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long black hair, red eyes, black and red kimono, holding folding fan, arm raised, Japanese garden, autumn
```

风格行（6 个短语）：

```text
semi-realistic anime painting, warm backlight with soft bloom, luminous skin with soft blush, glossy fine hair strands, bright layered eye highlights, fine outlines and detailed fabric folds
```

### 3.2 `p01_151769840_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long white hair, cream puff-sleeve dress, white rose hair ornament, holding watering can, sunflower garden
```

风格行（6 个短语）：

```text
semi-realistic anime illustration, golden-hour backlight, translucent glowing hair edges, luminous skin with warm blush, detailed lace and bright reflective highlights, soft bokeh bloom
```

### 3.3 `p01_151891635_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long brown hair, pink eyes, cream lace top, knit cardigan, white shorts, kneeling on fluffy rug, pointing forward, fireplace, indoor
```

风格行（6 个短语）：

```text
semi-realistic anime rendering, warm firelight with cool window fill, glowing layered eyes, luminous skin with soft blush, fine hair strands with bright highlights, detailed knit and lace textures
```

### 3.4 `p01_152158438_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long white hair, cat ears, golden eyes, black coat, red turtleneck, black pantyhose, black heeled boots, sitting on carousel horse, holding pole, carousel
```

风格行（6 个短语）：

```text
semi-realistic anime painting, cool night light with warm accents, luminous pale skin, glossy fine hair strands, glowing layered eyes, crisp glossy highlights and fine outlines
```

### 3.5 `p02_151591761_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long black hair, golden eyes, dark red dress, lace trim, bat-shaped hair ornaments, holding wine glass, standing on balcony, night, full moon
```

风格行（6 个短语）：

```text
refined semi-realistic anime illustration, cool moonlit ambience, glossy fabric folds and lace texture, luminous pale skin, bright eye highlights, gentle bloom
```

### 3.6 `p02_151854809_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long blonde hair, high ponytail, golden eyes, black turtleneck, burgundy coat, brown pleated skirt, holding plush toy, shop interior, wooden shelves
```

风格行（6 个短语）：

```text
semi-realistic anime rendering, warm amber interior light, glossy fine-strand hair, luminous skin with soft blush, detailed layered eyes, painted fabric folds and fluffy texture
```

### 3.7 `p02_151891635_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long white hair, closed eyes, dark red kimono, ornate embroidery, hair ornament, kneeling, playing flute, round window, wooden interior
```

风格行（6 个短语）：

```text
semi-realistic anime painting, warm low-key interior light, luminous smooth skin, fine hair strands with warm rim, deep rich fabric folds with ornate embroidery, delicate thin outlines
```

### 3.8 `p03_151591761_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long pink hair, purple eyes, hair ornaments, white sleeveless cropped top, light blue shorts, sheer pink cardigan, holding ice cream cone, holding smartphone, selfie, bright street, storefront
```

风格行（6 个短语）：

```text
semi-realistic anime illustration, bright high-key daylight with saturated pastel palette, glossy hair with crisp specular ribbons, luminous skin with soft blush, bright layered eyes, sheer fabric translucency and clean contours
```

### 3.9 `p03_151809312_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, white hair, twin tails, braids, blue eyes, black glossy top, purple and black jacket, hair ornaments, blue circular ornament, hand on zipper, railing, sea
```

风格行（6 个短语）：

```text
semi-realistic anime rendering, bright cool daylight, crisp blue-white rim highlights on hair, luminous pale skin, bright layered eyes, high-gloss surface highlights with clean fine linework
```

### 3.10 `p04_151591761_by_永世离香.png`

内容行：

```text
yslx_style, 2girls, 1boy, black-haired cat-eared girl in red and white kimono sitting, boy in white ceremonial uniform, small girl in red and white dress running, cherry blossom park, spring
```

风格行（6 个短语）：

```text
semi-realistic anime painting, high-key spring blossom light, translucent backlit hair edges, crisp fabric folds and trim highlights, delicate thin contours, pastel pink bloom
```

### 3.11 `p04_151809312_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, brown hair, cat ears, red eyes, white frilled dress, red accents, holding red knit scarf, riverside park, autumn leaves
```

风格行（6 个短语）：

```text
semi-realistic anime rendering, warm sunset backlight with soft bloom, glossy hair strands, luminous skin with soft blush, glowing layered eyes, detailed knit scarf texture and lace details
```

### 3.12 `p04_151891635_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long white hair, pointed ears, profile, cream fluffy coat, grey lace top, pale blue scarf, leaning on railing, sea, overcast sky
```

风格行（6 个短语）：

```text
semi-realistic anime illustration, soft overcast cool light and muted blue-grey palette, fine windblown hair strands, pale smooth skin, soft fluffy texture, translucent scarf sheen with delicate thin lines
```

### 3.13 `p04_152158438_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long purple hair, light blue coat, cream knit scarf, white tights, sitting on bench, holding plush rabbit, seaside promenade, autumn leaves
```

风格行（6 个短语）：

```text
semi-realistic anime painting, soft diffuse daylight, fine hair strands with gentle highlights, pale luminous skin, painterly pastel shading, chunky knit and plush-like texture
```

### 3.14 `p05_151854809_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, 1boy, short green-haired cat-eared girl in dark navy coat and lace blouse, man in dark coat and peaked cap, holding scarf, waterfront promenade, winter
```

风格行（6 个短语）：

```text
semi-realistic anime illustration, muted overcast winter light, short hair with soft layered edges, pale skin with subtle blush, matte fabric and lace texture, low-contrast painterly blending with fine linework
```

### 3.15 `p05_152158438_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long brown hair, rabbit ears, yellow eyes, red coat, cream knit scarf, dark pleated skirt, black tights, crouching, holding ginkgo leaf, seaside promenade, autumn
```

风格行（6 个短语）：

```text
semi-realistic anime painting, golden autumn backlight, glossy hair strands, luminous pale skin, glowing layered eyes, chunky knit and fabric folds with soft warm bloom
```

### 3.16 `p06_151809312_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, red hair, cat ears, red eyes, white blouse, blue apron dress, holding white mug, sitting at desk, window, rain, indoor
```

风格行（6 个短语）：

```text
semi-realistic anime painting, warm lamp light against cool rainy window, glossy hair with fine strands, luminous porcelain-like skin, bright layered eyes with sparkle, soft fabric texture and gentle bokeh
```

### 3.17 `p06_151891635_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long green hair, yellow eyes, cream knit sweater, green skirt, sitting on picnic blanket, picnic basket, terrace, white balustrade, grapevine canopy, sea
```

风格行（6 个短语）：

```text
semi-realistic anime rendering, dappled warm sunlight through leaves, translucent hair highlights, luminous skin, soft layered eyes, detailed knit texture with airy bokeh
```

### 3.18 `p08_151809312_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long white hair, white animal ears, white off-shoulder dress, lace veil, white lace gloves, cherry blossoms
```

风格行（6 个短语）：

```text
semi-realistic anime illustration, high-key pale pink blossom light, glowing translucent hair edges, luminous porcelain-like skin with soft blush, layered lace and sheer veil detail, delicate thin contours with airy bokeh
```

### 3.19 `p08_151854809_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long red hair, red eyes, pointed ears, dark red evening dress, black lace sleeves, black pantyhose, sitting on bar stool, holding wine glass, bar interior, window, dusk
```

风格行（6 个短语）：

```text
semi-realistic anime painting, low-key warm bar lighting with cool dusk window, glossy hair with bright speculars, luminous pale skin, glowing layered eyes, glossy fabric folds and lace texture
```

### 3.20 `p10_151891635_by_永世离香.png`

内容行：

```text
yslx_style, 1girl, solo, long pink hair, purple eyes, beige jacket, lace trim, black top, burgundy pleated skirt, black thigh-high stockings, holding camera, peace sign, autumn walkway, trees
```

风格行（6 个短语）：

```text
semi-realistic anime rendering, golden backlit autumn canopy with painterly light shafts and amber-pink palette, glowing hair with fine windblown strands, luminous skin with warm blush, bright layered eyes, glossy highlight accents and lace texture
```

## 4. 逐条差异说明

| # | 文件 | 短语数（旧→新） | 内容行改动 | 风格行改动 | 剩余不确定项 |
|---|---|---|---|---|---|
| 1 | `p01_151591761_by_永世离香.png` | 8→6 | 内容行未改动。 | 合并暖逆光与柔光；皮肤描述加入可见柔腮红；将眼睛短语收敛为一个可观察短语；删除 gold ornament 材质断言，改用 fine outlines and detailed fabric folds；压缩至6短语。 | 眼部可见但并非完整双眼；未再写具体眼色以外的眼部结构；金饰材质不鉴定。 |
| 2 | `p01_151769840_by_永世离香.png` | 7→6 | 删除 purple eyes（眼睛被下视角度/发丝部分遮挡，不能可靠确认眼色）；将 brass watering can 改为 watering can（黄铜材质未经确认）。 | 将 metallic highlights 改为 bright reflective highlights（只描述反光）；删除 smooth painterly gradients；压缩至6短语；未写眼睛细节。 | 眼睛受下视和发丝遮挡，不写眼色、眼睛高光；浇水壶仅保留对象，不推断金属种类。 |
| 3 | `p01_151891635_by_永世离香.png` | 8→6 | 内容行未改动。 | 合并皮肤描述并保留可见腮红；保留可见分层眼睛；将 knit/lace texture 收敛为 textures；删除笼统 soft blended shading 与 gentle bloom；压缩至6短语。 | 针织与蕾丝的具体纤维不鉴定；仅描述可见纹理。 |
| 4 | `p01_152158438_by_永世离香.png` | 8→6 | 内容行未改动。 | 删除 leather/metal 材质断言，改为 glossy highlights；warm gold accents 改为 warm accents；合并高光与轮廓；删除 soft atmospheric glow；压缩至6短语。 | 背景运动光斑使部分边缘不可评；未断定亮面材质类别。 |
| 5 | `p02_151591761_by_永世离香.png` | 8→6 | 将 dark red satin dress 改为 dark red dress（面料未经确认）。 | 将 satin folds 改为 glossy fabric folds（以光泽/褶皱描述）；删除 smooth painterly gradients、delicate linework；压缩至6短语；保留可见眼部高光。 | 另一只眼被遮挡；眼色 golden eyes 基于可见眼部，但不外推到另一只眼。 |
| 6 | `p02_151854809_by_永世离香.png` | 9→6 | 内容行未改动。 | 删除 fur 材质断言，改为 fluffy texture；合并 fabric folds 与绒毛描述；删除 muted warm palette、soft bokeh；压缩至6短语。 | 外套/玩偶的具体纤维不鉴定；仅描述可见蓬松轮廓。 |
| 7 | `p02_151891635_by_永世离香.png` | 7→6 | 将 velvet kimono 改为 kimono（丝绒未经确认）；gold embroidery 改为 ornate embroidery（只保留可见绣饰，不鉴定金色材质）。 | 删除 velvet 与 gold 材质断言，改为可见的深褶皱与精致刺绣；删除 soft amber bloom；压缩至6短语；保留暖暗室内光、柔肤、发丝边光与细线。 | 眼睛闭合，不能评价虹膜；长笛材质不确认，内容行仅写 flute。 |
| 8 | `p03_151591761_by_永世离香.png` | 9→6 | 将 light blue denim shorts 改为 light blue shorts（牛仔纤维未经确认）。 | 合并高调日光与粉彩色盘描述；将薄透与轮廓合并；删除 soft bloom；压缩至6短语；保留可见眼睛和亮面发丝。 | 高调可能受场景光/后期影响，未推断具体调色技术；亮面发丝为可见高光组织。 |
| 9 | `p03_151809312_by_永世离香.png` | 8→6 | 内容行未改动。 | 将 high-gloss leather highlights 改为 high-gloss surface highlights（不鉴定皮革）；删除 soft sky bokeh；合并光泽与细线；压缩至6短语。 | 黑色亮面上衣的具体材质不确认；未推断皮革或涂层。 |
| 10 | `p04_151591761_by_永世离香.png` | 8→6 | 内容行未改动；保持已绑定到人物/动作的多人内容短语。 | 删除多人图中缺乏可靠证据的 soft layered eyes；删除 gold trim 中的金色材质断言，改为 trim highlights；删除 luminous pale skin；压缩至6短语。 | 人物较小，面部/眼睛细节不足；不描述眼睛画法；具体制服/饰边材质不鉴定。 |
| 11 | `p04_151809312_by_永世离香.png` | 8→6 | 内容行未改动。 | 合并暖逆光与柔光；将针织围巾/蕾丝纹理改为可见纹理描述；删除泛化的 painterly gradients；压缩至6短语；保留可见眼睛高光。 | 发丝高光受浅景深影响；针织为可见纹理，不鉴定具体纤维。 |
| 12 | `p04_151891635_by_永世离香.png` | 9→6 | 将 cream fur coat 改为 cream fluffy coat（毛皮材质未经确认）。 | 将 soft fur texture 改为 soft fluffy texture；合并冷阴天光与灰蓝色盘；合并围巾薄透与细线；删除 low-contrast painterly shading；压缩至6短语；无眼部描述（侧脸闭/半闭）。 | 侧脸眼睛闭合/半闭，无法评价眼部画法；外套/围巾具体材质不鉴定。 |
| 13 | `p04_152158438_by_永世离香.png` | 8→6 | 内容行未改动。 | 删除 soft closed-eye lashes（眼睛闭合，不写眼部细节）；删除 fine soft outlines；保留柔和粉彩渐变、针织与绒感；压缩至6短语。 | 眼睛闭合，不评价虹膜或眼睛高光；仅描述闭合状态以外的可见整体质感。 |
| 14 | `p05_151854809_by_永世离香.png` | 8→6 | 内容行未改动；保留已绑定到女孩/男士的内容短语，不补写男士不可见眼部颜色。 | 删除 soft layered eyes（多人画面中未对所有人的眼睛建立可靠证据）；将 wool 改为 fabric；合并低对比融合与细线；压缩至6短语。 | 男士面部细节有限；围巾由谁持握在紧贴构图中不完全明确；不判定具体纤维。 |
| 15 | `p05_152158438_by_永世离香.png` | 9→6 | 内容行未改动。 | 删除 wool 材质断言；合并 chunky knit、fabric folds 与 warm bloom；删除 smooth gradients；压缩至6短语；保留可见眼睛高光。 | 外套的具体纤维不鉴定；仅写可见衣褶和亮边。 |
| 16 | `p06_151809312_by_永世离香.png` | 8→6 | 内容行未改动。 | 将 soft knit texture 改为 soft fabric texture（服装针织结构不明确）；将暖冷对比并入首句；合并 soft fabric 与 gentle bokeh；压缩至6短语；保留可见眼睛高光。 | 杯/桌面/窗外材质不鉴定；porcelain-like 为可见柔亮肤质的比喻，不是材质断言。 |
| 17 | `p06_151891635_by_永世离香.png` | 9→6 | 内容行未改动。 | 删除 painterly soft gradients 与重复的绿色金色盘表述（已由叶影暖光和画面环境体现）；合并针织纹理与空气感散景；压缩至6短语；保留可见眼睛高光。 | 叶影可能由环境光与后期共同作用，不鉴定技术来源；针织为可见纹理。 |
| 18 | `p08_151809312_by_永世离香.png` | 7→6 | 删除 lavender eyes（眼睛闭合/不清晰，不能可靠确认眼色）。 | 将细轮廓与空气散景合并；压缩至6短语；无眼部描述；保留高调粉白、透光发缘、柔肤、蕾丝/薄纱、细线和散景。 | 眼睛闭合/不明显，不写眼睛颜色或高光；白纱/蕾丝具体纤维不鉴定。 |
| 19 | `p08_151854809_by_永世离香.png` | 8→6 | 内容行未改动。 | 删除 satin/velvet 材质断言，改为 glossy fabric folds；删除 smooth gradients、golden bloom；压缩至6短语；保留可见眼睛高光。 | 玻璃/金属反光不鉴定器物材质；低照度下部分暗部边缘细节判断受限。 |
| 20 | `p10_151891635_by_永世离香.png` | 9→6 | 内容行未改动。 | 删除 leather 材质断言，改为 glossy highlight accents；合并光柱与琥珀粉调色盘；删除 soft bokeh（避免超6短语）；压缩至6短语；保留可见眼睛高光。 | 光柱可能含后期散射；相机/服装的具体材质不鉴定。 |

### 4.1 主要逐条差异摘要

- **#1 `p01_151591761_by_永世离香.png`**：旧8短语→新6短语；删除金色饰物的材质措辞；保留暖逆光、柔肤、高光发丝、可见眼睛高光和细线/衣褶。
- **#2 `p01_151769840_by_永世离香.png`**：旧7短语→新6短语；删除眼部颜色和brass材质断言；保留金色逆光、透光发缘、柔肤、蕾丝/反光和散景。
- **#3 `p01_151891635_by_永世离香.png`**：旧8短语→新6短语；移除泛化的阴影/光晕词，保留壁炉暖冷光、眼睛、皮肤、发丝高光和针织/蕾丝纹理。
- **#4 `p01_152158438_by_永世离香.png`**：旧8短语→新6短语；去掉皮革/金属断言，保留冷暖夜色、皮肤、发丝、可见眼睛及高光轮廓。
- **#5 `p02_151591761_by_永世离香.png`**：旧8短语→新6短语；删除satin断言，改描述光泽褶皱和蕾丝纹理；保留月光氛围、柔肤、眼部高光和柔光。
- **#6 `p02_151854809_by_永世离香.png`**：旧9短语→新6短语；去掉毛皮断言和冗余调色/散景词，保留室内暖光、发丝、皮肤、可见眼睛及布料/蓬松纹理。
- **#7 `p02_151891635_by_永世离香.png`**：旧7短语→新6短语；去掉丝绒/金色刺绣材质断言；眼睛闭合，因此无任何眼部颜色或眼部细节。
- **#8 `p03_151591761_by_永世离香.png`**：旧9短语→新6短语；去掉denim纤维断言，保留高调粉青、光泽发丝、柔肤、可见眼睛、薄透材质和干净轮廓。
- **#9 `p03_151809312_by_永世离香.png`**：旧8短语→新6短语；去掉皮革断言，保留冷日光、蓝白边光、柔肤、可见眼睛和高光细线。
- **#10 `p04_151591761_by_永世离香.png`**：旧8短语→新6短语；移除多人小脸的未证实眼睛细节和金色饰边断言；保留高调樱花光、发缘、布料/饰边、细线和粉色光晕。
- **#11 `p04_151809312_by_永世离香.png`**：旧8短语→新6短语；保留暖夕阳、发丝、柔肤、可见眼睛和针织/蕾丝纹理；不推断纤维成分。
- **#12 `p04_151891635_by_永世离香.png`**：旧9短语→新6短语；去掉毛皮断言；保留冷灰低饱和、风吹发丝、柔肤、蓬松纹理、薄透围巾和细线。
- **#13 `p04_152158438_by_永世离香.png`**：旧8短语→新6短语；移除闭眼眼部细节和柔线短语，保留柔和日光、发丝、柔肤、粉彩阴影、针织与蓬松质感。
- **#14 `p05_151854809_by_永世离香.png`**：旧8短语→新6短语；移除多人眼部细节和羊毛材质断言；保留阴天低饱和、短发柔边、柔肤、哑光织纹/蕾丝和细线。
- **#15 `p05_152158438_by_永世离香.png`**：旧9短语→新6短语；去掉羊毛断言，保留金色逆光、发丝、柔肤、可见眼睛、针织/衣褶和暖柔光。
- **#16 `p06_151809312_by_永世离香.png`**：旧8短语→新6短语；去掉未确认的针织断言，保留暖灯/冷雨窗、发丝、柔肤、可见眼睛、柔布纹与散景。
- **#17 `p06_151891635_by_永世离香.png`**：旧9短语→新6短语；保留斑驳叶影、透光发丝、柔肤、可见眼睛、针织纹理和散景，去掉泛化渐变/色盘堆砌。
- **#18 `p08_151809312_by_永世离香.png`**：旧7短语→新6短语；删除不可观察的lavender eyes和任何眼部细节；保留高调柔光、白纱蕾丝与皮肤柔化。
- **#19 `p08_151854809_by_永世离香.png`**：旧8短语→新6短语；去掉缎面/丝绒断言，保留低照度暖吧/冷暮窗、光泽发丝、柔肤、可见眼睛和光泽褶皱/蕾丝。
- **#20 `p10_151891635_by_永世离香.png`**：旧9短语→新6短语；去掉皮革断言，保留金色逆光、光柱、暖粉调、发丝、柔肤、可见眼睛、光泽高光和蕾丝。

## 5. 程序化规范核验

本轮对修订 JSON 执行了只读/只校验检查，结果如下：

| 检查项 | 结果 |
|---|---|
| JSON 可解析、UTF-8 | 通过 |
| 条目数 | 20/20 |
| 每条风格行逗号分隔短语数 | 全部为 6（4–6 范围内） |
| 20 条风格行互不重复 | 通过（20 条唯一） |
| 每条内容行以 `yslx_style,` 开头且触发词恰好 1 次 | 通过 |
| 风格行禁用材质词检查 | 通过，无 `leather`、`brass`、`satin`、`velvet`、`fur`、`wool`、`denim`、`metallic`、`metal` |
| #2/#7/#10/#12/#13/#14/#18 风格行无 `eye(s)` 词 | 通过 |
| #2/#10/#14/#18 内容行无 `eye(s)` 词 | 通过 |
| 原始内容行、原风格行、差异说明字段齐全 | 通过 |

> 说明：上述程序化检查只验证文本结构与禁用词，不验证画风训练效果；`knit`/`lace`/`porcelain-like`/`fluffy` 等描述按可见纹理或比喻保留，未进行纤维或材质鉴定。

## 6. 保护对象与 Git 状态核验

### 6.1 保护对象前后快照

本轮以“文件名排序 + `文件名:SHA256` 行拼接后再 SHA-256”的同一口径记录；修订前后快照一致。

| 对象 | 修订前后一致的值 |
|---|---|
| V1 manifest | `00BDCBA6F951CC2F98A57598D9A3477625FE9762CF078A62C940907F0F7AAFE3` |
| Bucket-v1 manifest | `857F637638CFE8EAD31A0054BA994A11BD5713A8AE297FD685A3103C5F3DE14E` |
| V1 20 张图片聚合（本轮口径） | `734C0A348BF19B05203FDA66F96656B931FD5ED1FA940A461BA93449ED16205C` |
| V1 20 份 Caption 聚合（本轮口径） | `542ED513F6E3F99E12EFE4FAE2BCFE8E30C66AC8E2170D3FCC80C87AB00DB6BC` |
| Bucket-v1 20 张图片聚合（本轮口径） | `8FA206F3EB064EB42A08C8DA3DD6042CF56BF70864F080B613EE82A280656ACD` |
| Bucket-v1 20 份 Caption 聚合（本轮口径） | `542ED513F6E3F99E12EFE4FAE2BCFE8E30C66AC8E2170D3FCC80C87AB00DB6BC` |
| 原始 20 张候选原图聚合（本轮口径） | `0C361260A55A45581A337450950DB99596851BEADA3509870159D9920DB1B6FC` |
| B2 LoRA | `23022C332CD16427E3E3037FCDA4310BB9337D90B30763337E70CB2BA80FF6D1` |
| E1-100 LoRA | `346ABB4B2F962E0A743C20723E5A5B9C2EE60E3A6F91F20FBD41BFFDE9E0F4DC` |
| SDXL Base 1.0 | 大小 `6938078334` 字节；mtime_ns `1796390487177077000` |
| E3 主报告 | `2EE18FC88628035AFEDE48BE743A5683DE10755058CDA830440091A6335C10CB` |

### 6.2 Git 状态

- 分支：`master`
- HEAD：`b0592d37622583c6d9ba69e7a2b473d2aab30dd1`
- `git status --porcelain` 条数：修订前后均为 162
- porcelain 排序后 SHA-256（本轮口径）：`A6A9731FBBCE37A7AFB2617CCB622EBCEA78189085C951284961393AEB0A8928`（修订前后一致）
- 本轮未执行 Git commit/reset/checkout/clean/stash；未修改项目源码、配置、数据库、jobs.json、ComfyUI、LoRA、底模或数据集。

### 6.3 本轮新增/修改文件

- 新增：`CAH-AILS-STYLE-E3-CAPTION-V2-REVISED-001.json`（33159 字节；SHA-256 `707D83F28B4237535738B27EA3BF3C3DFFF269955C6777D249FD134F0A6B4A6B`）
- 新增：`CAH-AILS-STYLE-E3-CAPTION-DESIGN-REVISION-REPORT-001.md`（本报告）
- 未覆盖原 E3 报告、原始 Caption、V1、Bucket-v1 或任何源文件。

## 7. 风险、限制与后续建议

1. 本报告及 JSON 只是 **Caption-v2 修订草案**；尚未创建正式数据集，也未通过训练/推理验证。不得把“4–6 短语、去除材质断言”直接等同于画风学习问题已解决。
2. `#5` 的 `golden eyes` 仅依据图中一只可见眼部，另一只被遮挡；内容行保留该可观察眼色，但不外推另一只眼，后续人工审核可决定是否进一步改为单眼表述或删除。
3. `#10`、`#14` 为多人图；风格行已移除缺乏依据的眼睛细节。部分多人内容属性绑定（如 #14 围巾持握者）仍不完全明确，保留在不确定项中。
4. `#7` 闭眼、`#12` 侧脸闭/半闭、`#13` 闭眼、`#18` 闭眼/不明显，#2 压低视线遮挡；这些图的眼部画法未作断言，不把不可观察内容写成风格事实。
5. 已去掉 `brass`、`satin`、`velvet`、`fur`、`denim`、`leather`、`metal`、`wool`、`gold` 等材质/金属断言；仍保留 `knit`、`lace`、`fluffy`、`porcelain-like` 作为可见纹理或比喻，人工审核若认为仍过强，可在下一版本中继续收敛。
6. `yslx_style` 作为固定触发词保留，但其语义由训练数据决定；Caption-v2 是否能改善风格解耦，仍需独立的 Caption A/B 对照实验验证。
7. 建议下一步在获得新授权后：创建独立版本化 Caption-v2 数据集（不覆盖 V1/Bucket-v1），做最小对照训练/推理；在此之前不得把本修订稿写入正式训练数据。

## 8. 最终状态

**`REVISION_COMPLETED_WITH_NOTES`**

已完成 20 条 Caption-v2 草案修订、逐条差异说明、结构校验与保护对象核验；尚待负责人审阅，不进入正式数据集构建、训练或推理阶段。
