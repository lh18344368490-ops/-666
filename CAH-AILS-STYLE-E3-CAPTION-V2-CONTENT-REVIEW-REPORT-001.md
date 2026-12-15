# CAH-AILS-STYLE-E3-CAPTION-V2-CONTENT-REVIEW-REPORT-001

- 任务编号：`CAH-AILS-STYLE-E3-CAPTION-V2-CONTENT-REVIEW-001`
- 项目：`D:\AI-Development\Projects\CaptainAIHub`
- 仓库：`lh18344368490-ops/-666`
- 任务性质：只读审核（原图实看）与派生审核交付物生成；不是数据集生成任务
- 审核输入 JSON：`C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-E3-CAPTION-V2-REVISED-001.json`
- 输入 JSON SHA-256：`707D83F28B4237535738B27EA3BF3C3DFFF269955C6777D249FD134F0A6B4A6B`
- 审核输入报告：`C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-E3-CAPTION-DESIGN-REVISION-REPORT-001.md`
- 审核输入报告 SHA-256：`689DEE149E43ECC1AB36CAA108711EB4A29DC9B759127F9504B5D1554094F706`
- 审核结果 JSON：`C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-E3-CAPTION-V2-CONTENT-REVIEW-001.json`（SHA-256 `23C9CA6CF6FB6BFD076D07E8AA59860C4B46A269664B23DD8729C71B259B8EC7`，43286 字节）
- 审核日期：2026-12-15
- **E3_CAPTION_V2_CONTENT_REVIEW = COMPLETED**
- **E3_CAPTION_V2_DATASET = NOT_CREATED**
- **E3_TRAINING = NOT_AUTHORIZED**

## 1. 执行摘要

已对 20 条 Caption-v2 修订草案逐条对照原始图片进行只读内容准确性审核。审核以原始图片 `D:\Pixiv 画师「永世离香」（ID：30533471）` 中的对应 20 张可见内容为依据，未使用旧报告代替事实判断；原图不修改、不重生成、不改写。

- 审核总数：**20**
- `PASS`：**12**
- `PASS_WITH_NOTES`：**2**
- `NEEDS_REVISION`：**6**

需要修订的 6 条（具体短语见第 4 节）：

- **#2**：原图双眼可见紫色虹膜，当前内容行缺少 `purple eyes`，且不确定项称“被遮挡”不准确。
- **#5**：原图仅一只眼可见；`golden eyes` 复数不准确；`standing on balcony` 无法由上半身裁图确认，改为 `at balcony railing`。
- **#13**：主要玩偶是白色独角兽（单角、紫色鬃毛），不是普通 `plush rabbit`；另有小型白色玩偶。
- **#14**：多人图中 `holding scarf` 归属不明；原图为男子在女子颈侧握住深红围巾。
- **#17**：原图为侧身斜倚/半卧于野餐垫，非 `sitting`。
- **#20**：原图一眼闭起/眨眼，`purple eyes` 复数不准确；风格行 `bright layered eyes` 不适用，删除后余 5 短语。

`PASS_WITH_NOTES` 的 2 条：#10（风格短语 `translucent backlit hair edges` 可保守改为 `soft backlit hair edges`）与 #12（`translucent scarf sheen` 可改为 `soft scarf sheen`）。这些为可选改写，不影响通过。

## 2. 审核范围与状态定义

审核字段：风格描述准确性、内容描述准确性、需要修改的具体短语、修改理由与可见图像依据、可选建议、建议最终 Caption。

| 状态 | 定义 |
|---|---|
| PASS | 内容行与风格行均与可见原图一致，无需修改 |
| PASS_WITH_NOTES | 主体准确，存在可选保守措辞建议，不阻塞使用 |
| NEEDS_REVISION | 存在明确的内容或风格短语不准确、缺失或属性归属问题，建议修订后再进入正式数据集 |

规范检查：每条内容行以 `yslx_style,` 开头、触发词恰好一次；所有建议风格行均为 4–6 个逗号分隔短语；未修改输入 JSON/报告或任何数据集。

## 3. 总体审核结果

| # | 文件 | 状态 | 风格描述准确性 | 内容描述准确性 | 需要修改的具体短语 |
|---|---|---|---|---|---|
| 1 | `p01_151591761_by_永世离香.png` | PASS | 准确。暖色逆光及柔光散景、皮肤柔亮与腮红、黑发细束高光、红眼高光、细轮廓线和衣褶均可从原图观察到；未出现无法确认的材质断言。 | 准确。黑长发、红眼、黑红日式服装、执折扇与抬臂、日式庭园和红叶均可见；`kimono` 是可见服装类型的概括性表述。 | 无强制修改。 |
| 2 | `p01_151769840_by_永世离香.png` | NEEDS_REVISION | 风格行准确。暖金逆光、透亮发缘、柔亮肤色与暖腮红、蕾丝和反光高光、柔焦散景均有可见依据；风格行无需强制修改。 | 内容行不完整，且 JSON 剩余不确定项不准确。原图双眼可见紫色虹膜（头略低垂、视线向下，但未被发丝完全遮挡）；当前内容行删除了 `purple eyes`，不确定项却称眼睛受下视和发丝遮挡。 | 内容行补充 `purple eyes`；修正/删除不确定项“眼睛受下视和发丝遮挡，不写眼色、眼睛高光”。 |
| 3 | `p01_151891635_by_永世离香.png` | PASS | 准确。暖壁炉光与冷色窗光并置、发光分层眼睛、柔亮皮肤与腮红、细发丝高光、针织和蕾丝纹理可见；无材质越界。 | 准确。棕长发、粉眼、奶油色蕾丝上衣、针织开衫、白短裤、跪坐在毛绒地毯、手指向前、壁炉和室内均可观察。 | 无强制修改。 |
| 4 | `p01_152158438_by_永世离香.png` | PASS | 准确。冷蓝夜光与金色暖光点缀、柔亮浅肤、白色细发丝高光、金黄分层眼睛、亮面高光和细轮廓均可见；无未确认材质断言。 | 准确。白色长发、猫耳状头饰、金黄眼、黑色外套、红色高领、黑色连裤袜、黑色短靴、坐旋转木马并握杆均可观察。 | 无强制修改。 |
| 5 | `p02_151591761_by_永世离香.png` | NEEDS_REVISION | 风格行基本准确。冷月光夜景、亮面衣褶与蕾丝、柔亮浅肤、可见眼部高光、柔和光晕均有依据；`bright eye highlights` 对可见单眼成立，无需强制改动。 | `golden eyes` 复数不准确：原图仅一只金黄色眼可见，另一只被长刘海遮住。`standing on balcony` 的下半身不可见；改为可见的 `at balcony railing` 更稳妥。 | `golden eyes` → `one visible golden eye`；`standing on balcony` → `at balcony railing`。 |
| 6 | `p02_151854809_by_永世离香.png` | PASS | 准确。暖琥珀室内光、细束金发高光、柔亮皮肤与腮红、可见的细节眼睛、衣褶与蓬松玩偶纹理均有依据；无特定纤维断言。 | 准确。金色长发高马尾、金眼、黑色高领、酒红外套、棕色百褶裙、抱玩偶、商店室内和木架均可见。 | 无强制修改。 |
| 7 | `p02_151891635_by_永世离香.png` | PASS | 准确。暖色低照度室内光、平滑柔亮皮肤、白发暖色轮廓光、带装饰刺绣的深红服饰厚重褶皱、细线均可见；无材质断言越界。 | 准确。白色长发、闭眼、深红和服、华丽纹样/刺绣、发饰、跪坐、吹横笛、圆形窗与木质室内均可观察；`flute` 未推断具体材质。 | 无强制修改。 |
| 8 | `p03_151591761_by_永世离香.png` | PASS | 准确。明亮高调日光与饱和粉彩、发丝亮面高光、柔亮皮肤与腮红、明亮分层眼睛、薄纱透感和干净轮廓可见；无未确认材质断言。 | 准确。粉色长发、紫眼、发饰、白色无袖短上衣、浅蓝短裤、粉色薄纱开衫、冰淇淋、手机自拍、明亮街道和店面前景均可观察。 | 无强制修改。 |
| 9 | `p03_151809312_by_永世离香.png` | PASS | 准确。明亮冷日光、发丝蓝白边光、浅色柔亮皮肤、明亮分层眼睛、亮面高光与干净细线均可见；无特定亮面材质断言。 | 准确。白色双马尾/辫子、蓝眼、黑色亮面上衣、紫黑外套、发饰、蓝色圆形饰物、手放拉链、栏杆与海/水景均可观察。 | 无强制修改。 |
| 10 | `p04_151591761_by_永世离香.png` | PASS_WITH_NOTES | 基本准确。高调樱花光、明亮衣褶与边饰、细轮廓、粉色散景可见；`translucent backlit hair edges` 在深发多人场景中“半透明”证据偏弱，建议可选改写为 `soft backlit hair edges`。 | 准确。2 女 1 男；左侧黑发猫耳、红白和风服饰少女坐姿，白衣男孩，远处红白裙小女孩跑动，樱花公园春日均可观察；多人属性归属基本明确。 | 可选：`translucent backlit hair edges` → `soft backlit hair edges`；无强制内容修改。 |
| 11 | `p04_151809312_by_永世离香.png` | PASS | 准确。暖色逆光与柔光、头发细束高光、柔亮肤色与腮红、发亮分层眼睛、针织围巾纹理与蕾丝细节均可见；无未确认材质断言。 | 准确。棕色长发、猫耳、红眼、白色褶边裙、红色装饰、手持红色针织围巾、河滨公园与秋叶均可观察。 | 无强制修改。 |
| 12 | `p04_151891635_by_永世离香.png` | PASS_WITH_NOTES | 基本准确。阴天冷散射光、低饱和蓝灰调、被风吹动的细发丝、浅色平滑皮肤、蓬松外套纹理和细线可见；`translucent scarf sheen` 的透明性证据不够明确，建议可选改为 `soft scarf sheen`。 | 准确。白色长发、尖耳、侧脸、奶油色蓬松外套、灰色蕾丝上衣、浅蓝围巾、倚靠栏杆、海面与阴天均可见。 | 可选：`translucent scarf sheen` → `soft scarf sheen`；无强制内容修改。 |
| 13 | `p04_152158438_by_永世离香.png` | NEEDS_REVISION | 准确。柔和漫射日光、细发丝柔和浅金/紫调高光、浅亮肤、粉彩渐变、厚针织与蓬松玩偶质感均有依据；风格行无需强制修改。 | 主要玩偶描述错误/不完整。原图抱持的大型白色玩偶具有单根螺旋角和紫色鬃毛（独角兽外观），其胸前/手边还有小型白色玩偶；`holding plush rabbit` 未准确描述主体。 | `holding plush rabbit` → `holding a white unicorn plush and a small white plush`。 |
| 14 | `p05_151854809_by_永世离香.png` | NEEDS_REVISION | 基本准确。柔和冷调冬季感、短绿发柔软边缘、浅色皮肤与淡腮红、哑光外套/蕾丝纹理、低对比融合与细线均有依据；风格行无需强制修改。 | 人物与服饰描述清楚，但 `holding scarf` 未指明人物归属。原图男子手在女子颈侧抓握深红围巾，女子双手放在男子外套/胸前；多人属性描述需要明确。 | `holding scarf` → `man holding a dark red scarf around the girl's neck`。 |
| 15 | `p05_152158438_by_永世离香.png` | PASS | 准确。暖金秋日逆光、头发细束高光、浅亮皮肤、发光分层黄眼、粗针织与衣褶及柔和暖光晕均可见；无未确认材质断言。 | 准确。棕色长发、兔耳、黄眼、红色宽袖外套、奶油色针织围巾、深色百褶裙、黑色裤袜、蹲姿、手持银杏叶、海滨步道与秋日均可观察。 | 无强制修改。 |
| 16 | `p06_151809312_by_永世离香.png` | PASS | 准确。暖台灯与冷雨窗对比、细发丝高光、柔亮肤质（`porcelain-like` 为修辞而非材质鉴定）、带闪光的分层眼睛、柔和布料与散景可见。 | 准确。红发、猫耳、红眼、白色衬衫、蓝色背带裙、白色杯子、坐在桌前、窗、雨与室内均可观察。 | 无强制修改。 |
| 17 | `p06_151891635_by_永世离香.png` | NEEDS_REVISION | 准确。叶隙暖阳、头发透亮高光、浅亮肤、可见分层眼睛、针织纹理与背景虚化均有依据；风格行无需强制修改。 | 姿态不准确。原图人物侧身倚在野餐垫上，以一只手臂支撑/向前伸，呈斜倚/半卧姿态，并非普通坐姿；其余绿发、黄眼、针织上衣、绿裙、篮子、露台、白栏杆、葡萄藤与海景均可观察。 | `sitting on picnic blanket` → `reclining on picnic blanket`。 |
| 18 | `p08_151809312_by_永世离香.png` | PASS | 准确。高调浅粉花色光、透亮发光发缘、柔亮浅肤与腮红、层叠蕾丝/薄纱、细轮廓和柔和散景均可见；无不可确认材质断言。 | 准确。白色长发、白色兽耳、白色露肩裙、蕾丝头纱、白色蕾丝手套、樱花均可观察；未声称闭眼/眼色的细节。 | 无强制修改。 |
| 19 | `p08_151854809_by_永世离香.png` | PASS | 准确。低照度暖酒吧光与冷暮色窗、红发亮面高光、浅亮肤、发光分层红眼、亮面衣褶和蕾丝纹理均可见；无特定材质断言。 | 准确。红色长发、红眼、尖耳、暗红晚礼服、黑色蕾丝袖、黑色连裤袜、坐在吧凳、手持酒杯、酒吧内部、窗与黄昏均可观察。 | 无强制修改。 |
| 20 | `p10_151891635_by_永世离香.png` | NEEDS_REVISION | 风格行整体基本准确：金色逆光秋叶、光柱与琥珀粉调、发光发丝、柔亮肤色与腮红、高光与蕾丝可见；但 `bright layered eyes` 按双眼高光描述不适用于单眼眨眼的画面，需删除。 | `purple eyes` 复数不准确：原图一眼闭起/眨眼，另一只紫色眼可见；`peace sign`、相机、服装和秋日步道等其余内容可观察。 | 内容行 `purple eyes` → `one visible purple eye, winking`；风格行删除 `bright layered eyes`。 |

## 4. 20 张图片逐条审核与建议最终 Caption

### 4.1 `p01_151591761_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p01_151591761_by_永世离香.png`
- **风格描述准确性：** 准确。暖色逆光及柔光散景、皮肤柔亮与腮红、黑发细束高光、红眼高光、细轮廓线和衣褶均可从原图观察到；未出现无法确认的材质断言。
- **内容描述准确性：** 准确。黑长发、红眼、黑红日式服装、执折扇与抬臂、日式庭园和红叶均可见；`kimono` 是可见服装类型的概括性表述。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图可见前侧红眼、左手抬扇与宽袖展开，背景为庭园、红叶与木质回廊。
- **剩余不确定项：** 服装是否严格属于传统 kimono 存在分类宽泛性；不影响当前描述可用性。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long black hair, red eyes, black and red kimono, holding folding fan, arm raised, Japanese garden, autumn
semi-realistic anime painting, warm backlight with soft bloom, luminous skin with soft blush, glossy fine hair strands, bright layered eye highlights, fine outlines and detailed fabric folds
```
- 建议风格短语数：**6**

### 4.2 `p01_151769840_by_永世离香.png`

- **审核结果：`NEEDS_REVISION`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p01_151769840_by_永世离香.png`
- **风格描述准确性：** 风格行准确。暖金逆光、透亮发缘、柔亮肤色与暖腮红、蕾丝和反光高光、柔焦散景均有可见依据；风格行无需强制修改。
- **内容描述准确性：** 内容行不完整，且 JSON 剩余不确定项不准确。原图双眼可见紫色虹膜（头略低垂、视线向下，但未被发丝完全遮挡）；当前内容行删除了 `purple eyes`，不确定项却称眼睛受下视和发丝遮挡。
- **需要修改的具体短语：** 内容行补充 `purple eyes`；修正/删除不确定项“眼睛受下视和发丝遮挡，不写眼色、眼睛高光”。
- **修改理由：** 原图眼部区域可见双眼紫色虹膜与高光；额前发丝未遮住双眼。保留可观察眼色可以提高内容准确性，同时不增加未见的眼部结构断言。
- **可见图像依据：** 原图 `p01_151769840_by_永世离香.png`：双眼在向日葵光线下可见，虹膜呈紫/紫色调；发丝主要位于额前。
- **剩余不确定项：** 眼部具体高光/瞳孔结构不做过细断言；浇水壶材质不鉴定。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long white hair, purple eyes, cream puff-sleeve dress, white rose hair ornament, holding watering can, sunflower garden
semi-realistic anime illustration, golden-hour backlight, translucent glowing hair edges, luminous skin with warm blush, detailed lace and bright reflective highlights, soft bokeh bloom
```
- 建议风格短语数：**6**

### 4.3 `p01_151891635_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p01_151891635_by_永世离香.png`
- **风格描述准确性：** 准确。暖壁炉光与冷色窗光并置、发光分层眼睛、柔亮皮肤与腮红、细发丝高光、针织和蕾丝纹理可见；无材质越界。
- **内容描述准确性：** 准确。棕长发、粉眼、奶油色蕾丝上衣、针织开衫、白短裤、跪坐在毛绒地毯、手指向前、壁炉和室内均可观察。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图右侧可见壁炉火光，左侧/后方为窗与冷光；人物以手指向镜头，长棕发和粉眼清楚。
- **剩余不确定项：** 针织/蕾丝的具体纤维不鉴定；仅描述可见纹理。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long brown hair, pink eyes, cream lace top, knit cardigan, white shorts, kneeling on fluffy rug, pointing forward, fireplace, indoor
semi-realistic anime rendering, warm firelight with cool window fill, glowing layered eyes, luminous skin with soft blush, fine hair strands with bright highlights, detailed knit and lace textures
```
- 建议风格短语数：**6**

### 4.4 `p01_152158438_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p01_152158438_by_永世离香.png`
- **风格描述准确性：** 准确。冷蓝夜光与金色暖光点缀、柔亮浅肤、白色细发丝高光、金黄分层眼睛、亮面高光和细轮廓均可见；无未确认材质断言。
- **内容描述准确性：** 准确。白色长发、猫耳状头饰、金黄眼、黑色外套、红色高领、黑色连裤袜、黑色短靴、坐旋转木马并握杆均可观察。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图可见金色旋转木马灯饰与蓝色夜空、人物坐在木马上握杆；两眼为金/黄色并有高光。
- **剩余不确定项：** 猫耳为可见头部装饰，不判定其设定属性；亮面衣物材质不鉴定。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long white hair, cat ears, golden eyes, black coat, red turtleneck, black pantyhose, black heeled boots, sitting on carousel horse, holding pole, carousel
semi-realistic anime painting, cool night light with warm accents, luminous pale skin, glossy fine hair strands, glowing layered eyes, crisp glossy highlights and fine outlines
```
- 建议风格短语数：**6**

### 4.5 `p02_151591761_by_永世离香.png`

- **审核结果：`NEEDS_REVISION`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p02_151591761_by_永世离香.png`
- **风格描述准确性：** 风格行基本准确。冷月光夜景、亮面衣褶与蕾丝、柔亮浅肤、可见眼部高光、柔和光晕均有依据；`bright eye highlights` 对可见单眼成立，无需强制改动。
- **内容描述准确性：** `golden eyes` 复数不准确：原图仅一只金黄色眼可见，另一只被长刘海遮住。`standing on balcony` 的下半身不可见；改为可见的 `at balcony railing` 更稳妥。
- **需要修改的具体短语：** `golden eyes` → `one visible golden eye`；`standing on balcony` → `at balcony railing`。
- **修改理由：** 原图中长刘海遮住一侧眼，另一侧可见金黄色虹膜与高光；画面只显示上半身及阳台石栏，无法确认站姿。
- **可见图像依据：** 原图 `p02_151591761_by_永世离香.png`：右侧眼可见金黄色；左侧眼被黑发遮挡；前方可见石质阳台栏杆。
- **剩余不确定项：** 被遮挡眼无法评价；不推断站姿或下半身。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long black hair, one visible golden eye, dark red dress, lace trim, bat-shaped hair ornaments, holding wine glass, at balcony railing, night, full moon
refined semi-realistic anime illustration, cool moonlit ambience, glossy fabric folds and lace texture, luminous pale skin, bright eye highlights, gentle bloom
```
- 建议风格短语数：**6**

### 4.6 `p02_151854809_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p02_151854809_by_永世离香.png`
- **风格描述准确性：** 准确。暖琥珀室内光、细束金发高光、柔亮皮肤与腮红、可见的细节眼睛、衣褶与蓬松玩偶纹理均有依据；无特定纤维断言。
- **内容描述准确性：** 准确。金色长发高马尾、金眼、黑色高领、酒红外套、棕色百褶裙、抱玩偶、商店室内和木架均可见。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图可见高马尾金发、柜台木架与礼盒、人物双手抱蓬松玩偶，整体暖色室内光。
- **剩余不确定项：** 玩偶/外套的具体纤维与材质不鉴定。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long blonde hair, high ponytail, golden eyes, black turtleneck, burgundy coat, brown pleated skirt, holding plush toy, shop interior, wooden shelves
semi-realistic anime rendering, warm amber interior light, glossy fine-strand hair, luminous skin with soft blush, detailed layered eyes, painted fabric folds and fluffy texture
```
- 建议风格短语数：**6**

### 4.7 `p02_151891635_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p02_151891635_by_永世离香.png`
- **风格描述准确性：** 准确。暖色低照度室内光、平滑柔亮皮肤、白发暖色轮廓光、带装饰刺绣的深红服饰厚重褶皱、细线均可见；无材质断言越界。
- **内容描述准确性：** 准确。白色长发、闭眼、深红和服、华丽纹样/刺绣、发饰、跪坐、吹横笛、圆形窗与木质室内均可观察；`flute` 未推断具体材质。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图可见闭眼侧脸、双手横持金色乐器、圆形格窗与暖色室内；衣料有金色纹样。
- **剩余不确定项：** 乐器具体材质、和服装饰的工艺细节不鉴定。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long white hair, closed eyes, dark red kimono, ornate embroidery, hair ornament, kneeling, playing flute, round window, wooden interior
semi-realistic anime painting, warm low-key interior light, luminous smooth skin, fine hair strands with warm rim, deep rich fabric folds with ornate embroidery, delicate thin outlines
```
- 建议风格短语数：**6**

### 4.8 `p03_151591761_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p03_151591761_by_永世离香.png`
- **风格描述准确性：** 准确。明亮高调日光与饱和粉彩、发丝亮面高光、柔亮皮肤与腮红、明亮分层眼睛、薄纱透感和干净轮廓可见；无未确认材质断言。
- **内容描述准确性：** 准确。粉色长发、紫眼、发饰、白色无袖短上衣、浅蓝短裤、粉色薄纱开衫、冰淇淋、手机自拍、明亮街道和店面前景均可观察。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图可见举手机自拍、手持冰淇淋、粉色薄纱与浅蓝短裤、背景商店立面与街面。
- **剩余不确定项：** 薄纱的具体纤维不鉴定。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long pink hair, purple eyes, hair ornaments, white sleeveless cropped top, light blue shorts, sheer pink cardigan, holding ice cream cone, holding smartphone, selfie, bright street, storefront
semi-realistic anime illustration, bright high-key daylight with saturated pastel palette, glossy hair with crisp specular ribbons, luminous skin with soft blush, bright layered eyes, sheer fabric translucency and clean contours
```
- 建议风格短语数：**6**

### 4.9 `p03_151809312_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p03_151809312_by_永世离香.png`
- **风格描述准确性：** 准确。明亮冷日光、发丝蓝白边光、浅色柔亮皮肤、明亮分层眼睛、亮面高光与干净细线均可见；无特定亮面材质断言。
- **内容描述准确性：** 准确。白色双马尾/辫子、蓝眼、黑色亮面上衣、紫黑外套、发饰、蓝色圆形饰物、手放拉链、栏杆与海/水景均可观察。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图可见双马尾和辫子、蓝眼、黑亮拉链上衣、紫黑外套、蓝色圆形颈饰、背景白色栏杆与海面。
- **剩余不确定项：** 黑色亮面上衣的具体材质不确认；未断言皮革/涂层。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, white hair, twin tails, braids, blue eyes, black glossy top, purple and black jacket, hair ornaments, blue circular ornament, hand on zipper, railing, sea
semi-realistic anime rendering, bright cool daylight, crisp blue-white rim highlights on hair, luminous pale skin, bright layered eyes, high-gloss surface highlights with clean fine linework
```
- 建议风格短语数：**6**

### 4.10 `p04_151591761_by_永世离香.png`

- **审核结果：`PASS_WITH_NOTES`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p04_151591761_by_永世离香.png`
- **风格描述准确性：** 基本准确。高调樱花光、明亮衣褶与边饰、细轮廓、粉色散景可见；`translucent backlit hair edges` 在深发多人场景中“半透明”证据偏弱，建议可选改写为 `soft backlit hair edges`。
- **内容描述准确性：** 准确。2 女 1 男；左侧黑发猫耳、红白和风服饰少女坐姿，白衣男孩，远处红白裙小女孩跑动，樱花公园春日均可观察；多人属性归属基本明确。
- **需要修改的具体短语：** 可选：`translucent backlit hair edges` → `soft backlit hair edges`；无强制内容修改。
- **修改理由：** 左侧深色头发与远景人物的逆光边缘发亮可见，但没有足够证据说明头发“半透明”；柔化边光描述更保守。服装 `red and white kimono` 为风格化日式服装概括，可保留。
- **可见图像依据：** 原图左侧深发少女、白衣男孩、远处奔跑的小女孩分别可辨；樱花树、草地与粉色散景清晰。
- **可选建议（不阻塞通过）：** 可将 `translucent backlit hair edges` 改为 `soft backlit hair edges`。
- **剩余不确定项：** 左侧少女服装是否严格为 kimono 不判定；群像中远处人物面部/眼睛细节不足，不描述眼部。
- **建议最终 Caption（两行）：**

```text
yslx_style, 2girls, 1boy, black-haired cat-eared girl in red and white kimono sitting, boy in white ceremonial uniform, small girl in red and white dress running, cherry blossom park, spring
semi-realistic anime painting, high-key spring blossom light, translucent backlit hair edges, crisp fabric folds and trim highlights, delicate thin contours, pastel pink bloom
```
- 建议风格短语数：**6**

### 4.11 `p04_151809312_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p04_151809312_by_永世离香.png`
- **风格描述准确性：** 准确。暖色逆光与柔光、头发细束高光、柔亮肤色与腮红、发亮分层眼睛、针织围巾纹理与蕾丝细节均可见；无未确认材质断言。
- **内容描述准确性：** 准确。棕色长发、猫耳、红眼、白色褶边裙、红色装饰、手持红色针织围巾、河滨公园与秋叶均可观察。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图可见红眼、双手举起粗针织围巾、白色荷叶边裙与秋叶河滨背景。
- **剩余不确定项：** 针织围巾只说可见纹理，不鉴定纤维。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, brown hair, cat ears, red eyes, white frilled dress, red accents, holding red knit scarf, riverside park, autumn leaves
semi-realistic anime rendering, warm sunset backlight with soft bloom, glossy hair strands, luminous skin with soft blush, glowing layered eyes, detailed knit scarf texture and lace details
```
- 建议风格短语数：**6**

### 4.12 `p04_151891635_by_永世离香.png`

- **审核结果：`PASS_WITH_NOTES`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p04_151891635_by_永世离香.png`
- **风格描述准确性：** 基本准确。阴天冷散射光、低饱和蓝灰调、被风吹动的细发丝、浅色平滑皮肤、蓬松外套纹理和细线可见；`translucent scarf sheen` 的透明性证据不够明确，建议可选改为 `soft scarf sheen`。
- **内容描述准确性：** 准确。白色长发、尖耳、侧脸、奶油色蓬松外套、灰色蕾丝上衣、浅蓝围巾、倚靠栏杆、海面与阴天均可见。
- **需要修改的具体短语：** 可选：`translucent scarf sheen` → `soft scarf sheen`；无强制内容修改。
- **修改理由：** 围巾有柔和反光和褶皱，但无法从图像确认面料半透明；改为柔和光泽更可观察。
- **可见图像依据：** 原图侧脸可见，浅蓝围巾呈柔和高光，背景为灰蓝海面与阴天。
- **可选建议（不阻塞通过）：** 可将 `translucent scarf sheen` 改为 `soft scarf sheen`。
- **剩余不确定项：** 围巾/外套具体材质不鉴定；眼睛闭合/半闭，不评价眼部细节。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long white hair, pointed ears, profile, cream fluffy coat, grey lace top, pale blue scarf, leaning on railing, sea, overcast sky
semi-realistic anime illustration, soft overcast cool light and muted blue-grey palette, fine windblown hair strands, pale smooth skin, soft fluffy texture, translucent scarf sheen with delicate thin lines
```
- 建议风格短语数：**6**

### 4.13 `p04_152158438_by_永世离香.png`

- **审核结果：`NEEDS_REVISION`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p04_152158438_by_永世离香.png`
- **风格描述准确性：** 准确。柔和漫射日光、细发丝柔和浅金/紫调高光、浅亮肤、粉彩渐变、厚针织与蓬松玩偶质感均有依据；风格行无需强制修改。
- **内容描述准确性：** 主要玩偶描述错误/不完整。原图抱持的大型白色玩偶具有单根螺旋角和紫色鬃毛（独角兽外观），其胸前/手边还有小型白色玩偶；`holding plush rabbit` 未准确描述主体。
- **需要修改的具体短语：** `holding plush rabbit` → `holding a white unicorn plush and a small white plush`。
- **修改理由：** 原图裁剪中大型玩偶的单角与紫色鬃毛明确可见，不是普通兔子玩偶；小白色玩偶种类不够清楚，因此使用通用 `small white plush`。
- **可见图像依据：** 裁剪 `e3_crop_13_toy.png` 及原图 `p04_152158438_by_永世离香.png`：大型白色玩偶有单角、紫色鬃毛与白色身体；其胸前另见小型白色玩偶。
- **剩余不确定项：** 小型白色玩偶的具体种类不完全清晰；使用 `small white plush` 避免再次误认。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long purple hair, light blue coat, cream knit scarf, white tights, sitting on bench, holding a white unicorn plush and a small white plush, seaside promenade, autumn leaves
semi-realistic anime painting, soft diffuse daylight, fine hair strands with gentle highlights, pale luminous skin, painterly pastel shading, chunky knit and plush-like texture
```
- 建议风格短语数：**6**

### 4.14 `p05_151854809_by_永世离香.png`

- **审核结果：`NEEDS_REVISION`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p05_151854809_by_永世离香.png`
- **风格描述准确性：** 基本准确。柔和冷调冬季感、短绿发柔软边缘、浅色皮肤与淡腮红、哑光外套/蕾丝纹理、低对比融合与细线均有依据；风格行无需强制修改。
- **内容描述准确性：** 人物与服饰描述清楚，但 `holding scarf` 未指明人物归属。原图男子手在女子颈侧抓握深红围巾，女子双手放在男子外套/胸前；多人属性描述需要明确。
- **需要修改的具体短语：** `holding scarf` → `man holding a dark red scarf around the girl's neck`。
- **修改理由：** 原图显示男子一只手位于女子颈侧握住/整理围巾，女子的手伏在男子外套前；当前短语无法确定谁持围巾，不符合多人属性清晰要求。
- **可见图像依据：** 原图及裁剪 `e3_content_review_key_crops.png` 的 #14 区域：男子手在女子颈侧围巾处，女子手指位于男子深色外套前方。
- **剩余不确定项：** 男子面部/眼部细节有限，不写眼睛；围巾具体纤维不鉴定；`winter` 是无雪环境的冷季语境概括，可在后续版本改为冷天气描述。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, 1boy, short green-haired cat-eared girl in dark navy coat and lace blouse, man in dark coat and peaked cap, man holding a dark red scarf around the girl's neck, waterfront promenade, winter
semi-realistic anime illustration, muted overcast winter light, short hair with soft layered edges, pale skin with subtle blush, matte fabric and lace texture, low-contrast painterly blending with fine linework
```
- 建议风格短语数：**6**

### 4.15 `p05_152158438_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p05_152158438_by_永世离香.png`
- **风格描述准确性：** 准确。暖金秋日逆光、头发细束高光、浅亮皮肤、发光分层黄眼、粗针织与衣褶及柔和暖光晕均可见；无未确认材质断言。
- **内容描述准确性：** 准确。棕色长发、兔耳、黄眼、红色宽袖外套、奶油色针织围巾、深色百褶裙、黑色裤袜、蹲姿、手持银杏叶、海滨步道与秋日均可观察。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图可见黄眼、兔耳、红色宽袖外衣与粗针织围巾，手持黄色银杏叶，蹲在秋叶步道上。
- **剩余不确定项：** 红色外衣的具体服饰品类/纤维不鉴定；保持概括描述。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long brown hair, rabbit ears, yellow eyes, red coat, cream knit scarf, dark pleated skirt, black tights, crouching, holding ginkgo leaf, seaside promenade, autumn
semi-realistic anime painting, golden autumn backlight, glossy hair strands, luminous pale skin, glowing layered eyes, chunky knit and fabric folds with soft warm bloom
```
- 建议风格短语数：**6**

### 4.16 `p06_151809312_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p06_151809312_by_永世离香.png`
- **风格描述准确性：** 准确。暖台灯与冷雨窗对比、细发丝高光、柔亮肤质（`porcelain-like` 为修辞而非材质鉴定）、带闪光的分层眼睛、柔和布料与散景可见。
- **内容描述准确性：** 准确。红发、猫耳、红眼、白色衬衫、蓝色背带裙、白色杯子、坐在桌前、窗、雨与室内均可观察。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图可见红发猫耳、双手捧杯、雨窗与台灯；蓝色背带裙和白色衬衫清楚。
- **剩余不确定项：** 杯子/桌面等具体材质不鉴定；`porcelain-like` 仅为可见肤质比喻。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, red hair, cat ears, red eyes, white blouse, blue apron dress, holding white mug, sitting at desk, window, rain, indoor
semi-realistic anime painting, warm lamp light against cool rainy window, glossy hair with fine strands, luminous porcelain-like skin, bright layered eyes with sparkle, soft fabric texture and gentle bokeh
```
- 建议风格短语数：**6**

### 4.17 `p06_151891635_by_永世离香.png`

- **审核结果：`NEEDS_REVISION`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p06_151891635_by_永世离香.png`
- **风格描述准确性：** 准确。叶隙暖阳、头发透亮高光、浅亮肤、可见分层眼睛、针织纹理与背景虚化均有依据；风格行无需强制修改。
- **内容描述准确性：** 姿态不准确。原图人物侧身倚在野餐垫上，以一只手臂支撑/向前伸，呈斜倚/半卧姿态，并非普通坐姿；其余绿发、黄眼、针织上衣、绿裙、篮子、露台、白栏杆、葡萄藤与海景均可观察。
- **需要修改的具体短语：** `sitting on picnic blanket` → `reclining on picnic blanket`。
- **修改理由：** 原图躯干倾斜、腿部收拢并依靠野餐垫，身体由手臂支撑，`sitting` 不能准确概括该姿势。
- **可见图像依据：** 原图及裁剪 `e3_content_review_key_crops.png` 的 #17 区域：人物侧靠、手臂撑地、腿部弯折在垫上。
- **剩余不确定项：** 精确姿态（侧卧/俯卧/半倚）不完全唯一；使用 `reclining` 概括可见姿态。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long green hair, yellow eyes, cream knit sweater, green skirt, reclining on picnic blanket, picnic basket, terrace, white balustrade, grapevine canopy, sea
semi-realistic anime rendering, dappled warm sunlight through leaves, translucent hair highlights, luminous skin, soft layered eyes, detailed knit texture with airy bokeh
```
- 建议风格短语数：**6**

### 4.18 `p08_151809312_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p08_151809312_by_永世离香.png`
- **风格描述准确性：** 准确。高调浅粉花色光、透亮发光发缘、柔亮浅肤与腮红、层叠蕾丝/薄纱、细轮廓和柔和散景均可见；无不可确认材质断言。
- **内容描述准确性：** 准确。白色长发、白色兽耳、白色露肩裙、蕾丝头纱、白色蕾丝手套、樱花均可观察；未声称闭眼/眼色的细节。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图可见白色兽耳、露肩白裙、蕾丝头纱和手套，背景为浅粉樱花；眼睛闭合/不明显，内容未写眼色。
- **剩余不确定项：** 眼睛状态不作为风格事实；具体纱/蕾丝纤维不鉴定。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long white hair, white animal ears, white off-shoulder dress, lace veil, white lace gloves, cherry blossoms
semi-realistic anime illustration, high-key pale pink blossom light, glowing translucent hair edges, luminous porcelain-like skin with soft blush, layered lace and sheer veil detail, delicate thin contours with airy bokeh
```
- 建议风格短语数：**6**

### 4.19 `p08_151854809_by_永世离香.png`

- **审核结果：`PASS`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p08_151854809_by_永世离香.png`
- **风格描述准确性：** 准确。低照度暖酒吧光与冷暮色窗、红发亮面高光、浅亮肤、发光分层红眼、亮面衣褶和蕾丝纹理均可见；无特定材质断言。
- **内容描述准确性：** 准确。红色长发、红眼、尖耳、暗红晚礼服、黑色蕾丝袖、黑色连裤袜、坐在吧凳、手持酒杯、酒吧内部、窗与黄昏均可观察。
- **需要修改的具体短语：** 无强制修改。
- **修改理由：** 无需修改。
- **可见图像依据：** 原图可见红发尖耳、手持酒杯、酒吧暖灯与窗外暮色；礼服有亮面褶皱和黑色蕾丝袖。
- **剩余不确定项：** 礼服/蕾丝的具体纤维不鉴定；暗部细节有限。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long red hair, red eyes, pointed ears, dark red evening dress, black lace sleeves, black pantyhose, sitting on bar stool, holding wine glass, bar interior, window, dusk
semi-realistic anime painting, low-key warm bar lighting with cool dusk window, glossy hair with bright speculars, luminous pale skin, glowing layered eyes, glossy fabric folds and lace texture
```
- 建议风格短语数：**6**

### 4.20 `p10_151891635_by_永世离香.png`

- **审核结果：`NEEDS_REVISION`**
- 原图：`D:\Pixiv 画师「永世离香」（ID：30533471）\p10_151891635_by_永世离香.png`
- **风格描述准确性：** 风格行整体基本准确：金色逆光秋叶、光柱与琥珀粉调、发光发丝、柔亮肤色与腮红、高光与蕾丝可见；但 `bright layered eyes` 按双眼高光描述不适用于单眼眨眼的画面，需删除。
- **内容描述准确性：** `purple eyes` 复数不准确：原图一眼闭起/眨眼，另一只紫色眼可见；`peace sign`、相机、服装和秋日步道等其余内容可观察。
- **需要修改的具体短语：** 内容行 `purple eyes` → `one visible purple eye, winking`；风格行删除 `bright layered eyes`。
- **修改理由：** 原图人物一侧眼闭起，另一侧眼可见紫色虹膜；删除双眼高光短语后风格行余 5 个短语，符合 4–6 规范。
- **可见图像依据：** 原图及裁剪 `e3_content_review_key_crops.png` 的 #20 区域：一眼闭合、一眼紫色可见，手指比 V 手势、另一手拿相机。
- **剩余不确定项：** 闭起眼的细节不评价；`winking` 描述可见动作，不推断眼部不可见部分。
- **建议最终 Caption（两行）：**

```text
yslx_style, 1girl, solo, long pink hair, one visible purple eye, winking, beige jacket, lace trim, black top, burgundy pleated skirt, black thigh-high stockings, holding camera, peace sign, autumn walkway, trees
semi-realistic anime rendering, golden backlit autumn canopy with painterly light shafts and amber-pink palette, glowing hair with fine windblown strands, luminous skin with warm blush, glossy highlight accents and lace texture
```
- 建议风格短语数：**5**

## 5. 统计与待处理条目

- 总条目：20；PASS：12；PASS_WITH_NOTES：2；NEEDS_REVISION：6。
- 需修订条目：**#2、#5、#13、#14、#17、#20**。
- 可选择性润色条目：**#10、#12**。
- 其余 12 条为 PASS。
- 审核阶段未应用上述建议；建议最终 Caption 仅为审核意见，不覆盖现有修订 JSON。进入正式 Caption-v2 数据集、训练或推理前需另行授权。

## 6. 数据保护核验

### 6.1 保护对象前后快照

本轮采用“文件名排序 + `文件名:SHA256` 行拼接后再 SHA-256”的聚合口径；审核前后一致。

| 对象 | 审核前/后一致的值 |
|---|---|
| Git 分支/HEAD | master / `b0592d37622583c6d9ba69e7a2b473d2aab30dd1` |
| Git `status --porcelain` 条数 | 162（审核前后均为 162） |
| Git porcelain 排序聚合 SHA-256 | `A6A9731FBBCE37A7AFB2617CCB622EBCEA78189085C951284961393AEB0A8928` |
| V1 manifest | `00BDCBA6F951CC2F98A57598D9A3477625FE9762CF078A62C940907F0F7AAFE3` |
| Bucket-v1 manifest | `857F637638CFE8EAD31A0054BA994A11BD5713A8AE297FD685A3103C5F3DE14E` |
| V1 20 张图片聚合 | `734C0A348BF19B05203FDA66F96656B931FD5ED1FA940A461BA93449ED16205C` |
| V1 20 份 Caption 聚合 | `542ED513F6E3F99E12EFE4FAE2BCFE8E30C66AC8E2170D3FCC80C87AB00DB6BC` |
| Bucket-v1 20 张图片聚合 | `8FA206F3EB064EB42A08C8DA3DD6042CF56BF70864F080B613EE82A280656ACD` |
| Bucket-v1 20 份 Caption 聚合 | `542ED513F6E3F99E12EFE4FAE2BCFE8E30C66AC8E2170D3FCC80C87AB00DB6BC` |
| 原始 20 张候选原图聚合 | `0C361260A55A45581A337450950DB99596851BEADA3509870159D9920DB1B6FC` |
| 原素材目录文件数 | 167 |
| B2 LoRA | `23022C332CD16427E3E3037FCDA4310BB9337D90B30763337E70CB2BA80FF6D1` |
| E1-100 LoRA | `346ABB4B2F962E0A743C20723E5A5B9C2EE60E3A6F91F20FBD41BFFDE9E0F4DC` |
| SDXL Base 1.0 | 大小 `6938078334` 字节；mtime_ns `1796390487177077000` |
| 输入 Caption-v2 JSON | `707D83F28B4237535738B27EA3BF3C3DFFF269955C6777D249FD134F0A6B4A6B` |
| 输入 E3 修订报告 | `689DEE149E43ECC1AB36CAA108711EB4A29DC9B759127F9504B5D1554094F706` |

### 6.2 写入边界

- 本轮新增：`C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-E3-CAPTION-V2-CONTENT-REVIEW-001.json` 及本报告。
- 未修改：原始图片、原始 Caption、V1、Bucket-v1、输入 Caption-v2 JSON、E3 修订报告、B2/E1 LoRA、底模、项目源码、配置、数据库、jobs.json。
- 未执行 Git commit/reset/checkout/clean/stash；未训练、未推理、未创建正式 Caption-v2 数据集；原素材目录保持只读。

## 7. 未完成事项与风险

- **未完成：** 本报告只完成审核，未应用 #2/#5/#13/#14/#17/#20 的修订；未创建正式 Caption-v2 数据集，未修改输入 JSON。
- **需要用户/负责人审核后再授权实施：** 批准修订建议，另行生成修订 JSON/数据集版本；本阶段不自行执行。
- **事实不确定性：** #5 被遮挡眼、#10 群像面部/服装品类、#12 围巾透明性、#14 冬季语境及次要材质、#16 `porcelain-like` 修辞等已在条目中注明；不使用这些不确定性推断不可见内容。
- **评价边界：** 本次仅做 Caption 内容和可见图像一致性审核；没有通过训练或推理验证 Caption-v2 的训练效果，不能将“审核通过”当作画风质量验收或最终训练效果证明。

## 8. 最终状态

- `E3_CAPTION_V2_CONTENT_REVIEW = COMPLETED`
- `E3_CAPTION_V2_DATASET = NOT_CREATED`
- `E3_TRAINING = NOT_AUTHORIZED`

等待项目所有者审阅和确认，不进入正式数据集构建、训练或推理。
