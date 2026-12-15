# CAH-AILS-STYLE-E4-CAPTION-V2-DATASET-BUILD-REPORT-001

- 任务编号：`CAH-AILS-STYLE-E4-CAPTION-V2-DATASET-BUILD-001`
- 授权：`OWNER_AUTHORIZED`
- 项目：`D:\AI-Development\Projects\CaptainAIHub`；仓库：`lh18344368490-ops/-666`
- 构建时间（Asia/Shanghai）：`2026-12-16T00:08:40+08:00`
- 数据集目录：`D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-caption-v2`
- 最终状态：**E4_DATASET_BUILD = COMPLETED**
- **E3_CAPTION_V2_FINAL_DRAFT = COMPLETED**
- **E4_TRAINING = NOT_AUTHORIZED**

## 1. 任务执行状态与目录结构

数据集已按授权从原始 20 张图片与 E3 最终候选 JSON 构建并完成独立只读复扫；全部验证通过。目标目录为新建目录，未覆盖任何历史数据集。

目标目录包含 **42 个文件**：

```text
yslx-style-caption-v2/
├── manifest.json                         # 数据集清单
├── build-report.md                       # 本报告副本
├── p01_151591761_by_永世离香.png / .txt
├── ...（其余 19 组同名图片与 TXT，共 20 组）...
└── p10_151891635_by_永世离香.png / .txt
```

## 2. 输入文件及 SHA-256

| 输入 | 路径 | SHA-256 |
|---|---|---|
| 最终 Caption-v2 JSON | `C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-E3-CAPTION-V2-FINAL-DRAFT-001.json` | `30DD9505F58EE8EBBA98FBF3FC9106AABF11F9E10A70CF1E4949D91EC8DB5825` |
| 原始素材目录全部 167 文件聚合 | `D:\Pixiv 画师「永世离香」（ID：30533471）` | `1AFCAA76F2F90EF48E9A74143B34BBDD855AEE84F94994174E3BB9C2AEDD28CE` |
| V1 manifest | `D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-v1\manifest.json` | `00BDCBA6F951CC2F98A57598D9A3477625FE9762CF078A62C940907F0F7AAFE3` |
| Bucket-v1 manifest | `D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-bucket-v1\manifest.json` | `857F637638CFE8EAD31A0054BA994A11BD5713A8AE297FD685A3103C5F3DE14E` |
| E3 最终候选报告 | `C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-E3-CAPTION-V2-FINAL-DRAFT-REPORT-001.md` | `A19BC3EF822641B90B1B1D134E4119321EA503F5A6808F7CDE5DCA1EDDB63241` |
| E3 元数据修正报告 | `C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-E3-CAPTION-V2-FINAL-METADATA-FIX-REPORT-001.md` | `BF51A66F9122EA52E4A493B13A429068FB53268DFBCA54D18CCC6B64A7A70F7A` |
| 原始 20 张图片聚合 | 原素材目录中的 20 张源图 | `0C361260A55A45581A337450950DB99596851BEADA3509870159D9920DB1B6FC` |
| V1 20 图聚合 | `D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-v1\images` | `734C0A348BF19B05203FDA66F96656B931FD5ED1FA940A461BA93449ED16205C` |
| V1 20 Caption 聚合 | `D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-v1\captions` | `542ED513F6E3F99E12EFE4FAE2BCFE8E30C66AC8E2170D3FCC80C87AB00DB6BC` |
| Bucket-v1 20 图聚合 | `D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-bucket-v1` | `8FA206F3EB064EB42A08C8DA3DD6042CF56BF70864F080B613EE82A280656ACD` |
| Bucket-v1 20 Caption 聚合 | `D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-bucket-v1` | `542ED513F6E3F99E12EFE4FAE2BCFE8E30C66AC8E2170D3FCC80C87AB00DB6BC` |

## 3. 20 张图片与对应 Caption 清单

| 序号 | 图片文件 | Caption 文件 | Caption 完整内容 |
|---:|---|---|---|
| 1 | `p01_151591761_by_永世离香.png` | `p01_151591761_by_永世离香.txt` | yslx_style, 1girl, solo, long black hair, red eyes, black and red kimono, holding folding fan, arm raised, Japanese garden, autumn semi-realistic anime painting, warm backlight with soft bloom, luminous skin with soft blush, glossy fine hair strands, bright layered eye highlights, fine outlines and detailed fabric folds |
| 2 | `p01_151769840_by_永世离香.png` | `p01_151769840_by_永世离香.txt` | yslx_style, 1girl, solo, long white hair, purple eyes, cream puff-sleeve dress, white rose hair ornament, holding watering can, sunflower garden semi-realistic anime illustration, golden-hour backlight, translucent glowing hair edges, luminous skin with warm blush, detailed lace and bright reflective highlights, soft bokeh bloom |
| 3 | `p01_151891635_by_永世离香.png` | `p01_151891635_by_永世离香.txt` | yslx_style, 1girl, solo, long brown hair, pink eyes, cream lace top, knit cardigan, white shorts, kneeling on fluffy rug, pointing forward, fireplace, indoor semi-realistic anime rendering, warm firelight with cool window fill, glowing layered eyes, luminous skin with soft blush, fine hair strands with bright highlights, detailed knit and lace textures |
| 4 | `p01_152158438_by_永世离香.png` | `p01_152158438_by_永世离香.txt` | yslx_style, 1girl, solo, long white hair, cat ears, golden eyes, black coat, red turtleneck, black pantyhose, black heeled boots, sitting on carousel horse, holding pole, carousel semi-realistic anime painting, cool night light with warm accents, luminous pale skin, glossy fine hair strands, glowing layered eyes, crisp glossy highlights and fine outlines |
| 5 | `p02_151591761_by_永世离香.png` | `p02_151591761_by_永世离香.txt` | yslx_style, 1girl, solo, long black hair, one visible golden eye, dark red dress, lace trim, bat-shaped hair ornaments, holding wine glass, at balcony railing, night, full moon refined semi-realistic anime illustration, cool moonlit ambience, glossy fabric folds and lace texture, luminous pale skin, bright eye highlights, gentle bloom |
| 6 | `p02_151854809_by_永世离香.png` | `p02_151854809_by_永世离香.txt` | yslx_style, 1girl, solo, long blonde hair, high ponytail, golden eyes, black turtleneck, burgundy coat, brown pleated skirt, holding plush toy, shop interior, wooden shelves semi-realistic anime rendering, warm amber interior light, glossy fine-strand hair, luminous skin with soft blush, detailed layered eyes, painted fabric folds and fluffy texture |
| 7 | `p02_151891635_by_永世离香.png` | `p02_151891635_by_永世离香.txt` | yslx_style, 1girl, solo, long white hair, closed eyes, dark red kimono, ornate embroidery, hair ornament, kneeling, playing flute, round window, wooden interior semi-realistic anime painting, warm low-key interior light, luminous smooth skin, fine hair strands with warm rim, deep rich fabric folds with ornate embroidery, delicate thin outlines |
| 8 | `p03_151591761_by_永世离香.png` | `p03_151591761_by_永世离香.txt` | yslx_style, 1girl, solo, long pink hair, purple eyes, hair ornaments, white sleeveless cropped top, light blue shorts, sheer pink cardigan, holding ice cream cone, holding smartphone, selfie, bright street, storefront semi-realistic anime illustration, bright high-key daylight with saturated pastel palette, glossy hair with crisp specular ribbons, luminous skin with soft blush, bright layered eyes, sheer fabric translucency and clean contours |
| 9 | `p03_151809312_by_永世离香.png` | `p03_151809312_by_永世离香.txt` | yslx_style, 1girl, solo, white hair, twin tails, braids, blue eyes, black glossy top, purple and black jacket, hair ornaments, blue circular ornament, hand on zipper, railing, sea semi-realistic anime rendering, bright cool daylight, crisp blue-white rim highlights on hair, luminous pale skin, bright layered eyes, high-gloss surface highlights with clean fine linework |
| 10 | `p04_151591761_by_永世离香.png` | `p04_151591761_by_永世离香.txt` | yslx_style, 2girls, 1boy, black-haired cat-eared girl in red and white kimono sitting, boy in white ceremonial uniform, small girl in red and white dress running, cherry blossom park, spring semi-realistic anime painting, high-key spring blossom light, soft backlit hair edges, crisp fabric folds and trim highlights, delicate thin contours, pastel pink bloom |
| 11 | `p04_151809312_by_永世离香.png` | `p04_151809312_by_永世离香.txt` | yslx_style, 1girl, solo, brown hair, cat ears, red eyes, white frilled dress, red accents, holding red knit scarf, riverside park, autumn leaves semi-realistic anime rendering, warm sunset backlight with soft bloom, glossy hair strands, luminous skin with soft blush, glowing layered eyes, detailed knit scarf texture and lace details |
| 12 | `p04_151891635_by_永世离香.png` | `p04_151891635_by_永世离香.txt` | yslx_style, 1girl, solo, long white hair, pointed ears, profile, cream fluffy coat, grey lace top, pale blue scarf, leaning on railing, sea, overcast sky semi-realistic anime illustration, soft overcast cool light and muted blue-grey palette, fine windblown hair strands, pale smooth skin, soft fluffy texture, soft scarf sheen with delicate thin lines |
| 13 | `p04_152158438_by_永世离香.png` | `p04_152158438_by_永世离香.txt` | yslx_style, 1girl, solo, long purple hair, light blue coat, cream knit scarf, white tights, sitting on bench, holding a white unicorn plush and a small white plush, seaside promenade, autumn leaves semi-realistic anime painting, soft diffuse daylight, fine hair strands with gentle highlights, pale luminous skin, painterly pastel shading, chunky knit and plush-like texture |
| 14 | `p05_151854809_by_永世离香.png` | `p05_151854809_by_永世离香.txt` | yslx_style, 1girl, 1boy, short green-haired cat-eared girl in dark navy coat and lace blouse, man in dark coat and peaked cap, man holding a dark red scarf around the girl's neck, waterfront promenade, winter semi-realistic anime illustration, muted overcast winter light, short hair with soft layered edges, pale skin with subtle blush, matte fabric and lace texture, low-contrast painterly blending with fine linework |
| 15 | `p05_152158438_by_永世离香.png` | `p05_152158438_by_永世离香.txt` | yslx_style, 1girl, solo, long brown hair, rabbit ears, yellow eyes, red coat, cream knit scarf, dark pleated skirt, black tights, crouching, holding ginkgo leaf, seaside promenade, autumn semi-realistic anime painting, golden autumn backlight, glossy hair strands, luminous pale skin, glowing layered eyes, chunky knit and fabric folds with soft warm bloom |
| 16 | `p06_151809312_by_永世离香.png` | `p06_151809312_by_永世离香.txt` | yslx_style, 1girl, solo, red hair, cat ears, red eyes, white blouse, blue apron dress, holding white mug, sitting at desk, window, rain, indoor semi-realistic anime painting, warm lamp light against cool rainy window, glossy hair with fine strands, luminous porcelain-like skin, bright layered eyes with sparkle, soft fabric texture and gentle bokeh |
| 17 | `p06_151891635_by_永世离香.png` | `p06_151891635_by_永世离香.txt` | yslx_style, 1girl, solo, long green hair, yellow eyes, cream knit sweater, green skirt, reclining on picnic blanket, picnic basket, terrace, white balustrade, grapevine canopy, sea semi-realistic anime rendering, dappled warm sunlight through leaves, translucent hair highlights, luminous skin, soft layered eyes, detailed knit texture with airy bokeh |
| 18 | `p08_151809312_by_永世离香.png` | `p08_151809312_by_永世离香.txt` | yslx_style, 1girl, solo, long white hair, white animal ears, white off-shoulder dress, lace veil, white lace gloves, cherry blossoms semi-realistic anime illustration, high-key pale pink blossom light, glowing translucent hair edges, luminous porcelain-like skin with soft blush, layered lace and sheer veil detail, delicate thin contours with airy bokeh |
| 19 | `p08_151854809_by_永世离香.png` | `p08_151854809_by_永世离香.txt` | yslx_style, 1girl, solo, long red hair, red eyes, pointed ears, dark red evening dress, black lace sleeves, black pantyhose, sitting on bar stool, holding wine glass, bar interior, window, dusk semi-realistic anime painting, low-key warm bar lighting with cool dusk window, glossy hair with bright speculars, luminous pale skin, glowing layered eyes, glossy fabric folds and lace texture |
| 20 | `p10_151891635_by_永世离香.png` | `p10_151891635_by_永世离香.txt` | yslx_style, 1girl, solo, long pink hair, one visible purple eye, winking, beige jacket, lace trim, black top, burgundy pleated skirt, black thigh-high stockings, holding camera, peace sign, autumn walkway, trees semi-realistic anime rendering, golden backlit autumn canopy with painterly light shafts and amber-pink palette, glowing hair with fine windblown strands, luminous skin with warm blush, glossy highlight accents and lace texture |

## 4. 每个文件的 SHA-256

| 文件 | 类型 | SHA-256 |
|---|---|---|
| `p01_151591761_by_永世离香.png` | PNG 图片 | `6D5DD3EE5702A5377A140C2D00B9FF22949A42CAD11894A3F76E0CCCD203DB87` |
| `p01_151591761_by_永世离香.txt` | TXT Caption | `709AE92F567C366A80BD43F9D6935A94B01782779FE1E4AC33091727E963CD2C` |
| `p01_151769840_by_永世离香.png` | PNG 图片 | `1305B5EF916D370713E1B32E12FC1CEE651D67E89FC41D2269E87C94BE5ACA3A` |
| `p01_151769840_by_永世离香.txt` | TXT Caption | `6B780548B14D4C305985BDD55D1DDE9739087A21159C22053F5BC3F346345D98` |
| `p01_151891635_by_永世离香.png` | PNG 图片 | `D798D2DC2F4187E85ED140C281C1BBC0BE37FFA822DDD8E57D446CC7F17448A9` |
| `p01_151891635_by_永世离香.txt` | TXT Caption | `663988990D0CA2DCB14118CA0D63BA018D4F418384D4031A717B8040104D9A5D` |
| `p01_152158438_by_永世离香.png` | PNG 图片 | `8E890585A1DD97C7A7EDEFFF20FC56983CE00A2AE00780EBE4FB26D26646B6AF` |
| `p01_152158438_by_永世离香.txt` | TXT Caption | `9DA170B38DB405EC3244076FCA42D252C18F7062A37788327B7B3A70BBBAAE9D` |
| `p02_151591761_by_永世离香.png` | PNG 图片 | `F57C8EEAD3ED5A7EDE2271131FF9FCF4C2E4AFDA61F0701EAB000937C898C1DD` |
| `p02_151591761_by_永世离香.txt` | TXT Caption | `0D292DCBB648062A480B0EF40FA32A4D014220A295F3D08EF93634EA8317A38F` |
| `p02_151854809_by_永世离香.png` | PNG 图片 | `4B9ECDFDFFBE80EC166550E5828D3E9806647A1517F913422C0323E6C1730A68` |
| `p02_151854809_by_永世离香.txt` | TXT Caption | `C1646CC45EAF0C0CA583C8861B4EF48C6F278BB251404BECF5483D6A5971997B` |
| `p02_151891635_by_永世离香.png` | PNG 图片 | `46B893D38D68D8684918B3B9F8CA124362C02F5A5E99837528DFCA46DCFD8CF1` |
| `p02_151891635_by_永世离香.txt` | TXT Caption | `ED0F548787CCACEAE7E72D31CB3F5556223A2F00AD7805BAE2404C865A75EDDA` |
| `p03_151591761_by_永世离香.png` | PNG 图片 | `AFD53913DC5F2F5920E769892A4C38CF9A1A9B69B3EC009D34F945B8D981D222` |
| `p03_151591761_by_永世离香.txt` | TXT Caption | `6380E6DACD729C024CE790C3B7C72BC5241B50F19E1AED55C5759D244A65E9DD` |
| `p03_151809312_by_永世离香.png` | PNG 图片 | `497D31AE0A7472E571865AEBA809C61F7362976596FB8D39D789ADF6D7ED2126` |
| `p03_151809312_by_永世离香.txt` | TXT Caption | `FCB7947D1A72FB497303951FFDFF1E8011ACE7B6D186B4827F80EBCB3D6810F0` |
| `p04_151591761_by_永世离香.png` | PNG 图片 | `CC16975A3A2B54E8F3FB06D868133CF3119CDA08B69AB210751AAD48A2909D81` |
| `p04_151591761_by_永世离香.txt` | TXT Caption | `32121B68EE66E310F513A47EE52E7FA6037DF66577A0BC8C3DC90FFECCF90545` |
| `p04_151809312_by_永世离香.png` | PNG 图片 | `768DC9A9C6F06122C8077621BC25701B50E22BF0B0676D6B73C570393E07383F` |
| `p04_151809312_by_永世离香.txt` | TXT Caption | `98DABFC27998A70BA1D882DA46273B13A695F70A77161807F0EA26969DF1E4A5` |
| `p04_151891635_by_永世离香.png` | PNG 图片 | `FBAEFEF0163C544C0872510AA9BDFE2E288C6EFD28FB92672E11ED25882E77FA` |
| `p04_151891635_by_永世离香.txt` | TXT Caption | `36FF0301F09DCDCC2B181A1062BC732463D375052E712252023A7061614D78BF` |
| `p04_152158438_by_永世离香.png` | PNG 图片 | `0D03A0BFF40014D863E01A197336AB3A88D01D76CC584249FA4D490A2F0471AC` |
| `p04_152158438_by_永世离香.txt` | TXT Caption | `3ED4EEF45B52BD9E9723AE152AF62BF09B6E76EAA003357319CE6500C234445A` |
| `p05_151854809_by_永世离香.png` | PNG 图片 | `AFF8DBBE74DCC4A941044E1F8D76D7D3576B6E040BF49726FB794B88360434E5` |
| `p05_151854809_by_永世离香.txt` | TXT Caption | `A1BD250A86F2F87B176103E53C857A51824F40AF5C8E84308A108002560226F6` |
| `p05_152158438_by_永世离香.png` | PNG 图片 | `3B260A0D8B117A57C941C92BC0CC26E014DA79C6715A08FBA6365B62C0C10458` |
| `p05_152158438_by_永世离香.txt` | TXT Caption | `AD24A70233E44B5DD3D530D65CD05FB67AC935D279634904C9FC2A3E5EBCAE3B` |
| `p06_151809312_by_永世离香.png` | PNG 图片 | `45C72004B759A16A4E27DFD86DFB8FD9F8832A4E587BF752BB2A1347FE92CE81` |
| `p06_151809312_by_永世离香.txt` | TXT Caption | `366038FCE58BEEA0E1FE90C48DA4646D8550F73E5ED92A0628090CF2E9675319` |
| `p06_151891635_by_永世离香.png` | PNG 图片 | `D9E97BF5F917FC58A97AD9E367FF40927B53E23403D216B4D67225E8B30806E9` |
| `p06_151891635_by_永世离香.txt` | TXT Caption | `DE5796A31EF5C09AAFC03CBEDAB5383A720CFA610C33E379C19287A6594C88B5` |
| `p08_151809312_by_永世离香.png` | PNG 图片 | `4088B63DB9C26390D06FBF7EB6C48F2B9DD6A459A6B11C6A3980EB2A1418AB51` |
| `p08_151809312_by_永世离香.txt` | TXT Caption | `78183CE70DC5D5879ED8FF8BFACF6C08F593F6931FBED52C22974CD071B31669` |
| `p08_151854809_by_永世离香.png` | PNG 图片 | `75DEF96135A64649ED36DD55988EC3AB2F2FF500339BC96DFEB904624364793E` |
| `p08_151854809_by_永世离香.txt` | TXT Caption | `67FA40AD1B3AA417E4CB9BCD094D9055A28B4DA3D82249B4493625A13C9C49D7` |
| `p10_151891635_by_永世离香.png` | PNG 图片 | `F17BF2052DD02AA5132E82FA1855F4D55F0CCFB9EB1BD103C825FDFDD29BED0F` |
| `p10_151891635_by_永世离香.txt` | TXT Caption | `F6D571A07383F11EC2ECDF0966CD129BF86EC944F2375203C10CDF051DF0088E` |
| `manifest.json` | JSON 清单 | `8D69647DCCC16E3FD5483012D05C2C90EDC8949D06F10A864DE8F41D6CCAE3C8` |
| `build-report.md` | Markdown 报告 | 本文件自身内容（不在本文件内自引用；SHA-256 由外部计算并记录在交付说明中） |

## 5. Caption 合并规则与验证结果

- 规则：`content_line` + 一个空格 + `style_line`；不增删、不重排、不润色、不翻译。
- 20 条 TXT 均以 UTF-8（无 BOM）写入；Captions 无尾随换行符，确保与合并字符串逐字节一致。
- `yslx_style` 每条恰好出现 1 次（20/20）。
- 20/20 图片与同名 TXT 配对；20/20 图片 SHA-256 与源图一致；20/20 Caption SHA-256 与 manifest 一致。
- 无空 Caption、缺失文件、重复文件名或多余训练文件。
- 独立读取验证在写入目标目录后重新执行：重新解析最终 JSON、manifest 与 42 个实际文件；未依赖构建时内存对象。

## 6. 图片原始哈希一致性结果与 Manifest 完整性

- 复制方式：从原素材目录直接按原始字节复制；未缩放、裁切、压缩或转换；目标图片 SHA-256 与源图逐一相同。
- Manifest 记录：数据集名称/版本、任务号、构建时间、20 条记录（原始 index、源文件名、源 SHA-256、目标图片文件名及 SHA-256、TXT 文件名、完整 Caption、TXT SHA-256、content_line、style_line）、最终 JSON 来源及 SHA-256、合并规则、编码、文件计数 42。
- 独立复扫：目录恰好 42 个文件；manifest 记录与实际文件一致；`manifest.json` SHA-256 为 `8D69647DCCC16E3FD5483012D05C2C90EDC8949D06F10A864DE8F41D6CCAE3C8`。

## 7. Git 与保护对象前后核验

| 对象 | 构建前 | 构建后 | 一致 |
|---|---|---|---|
| git_branch | `master` | `master` | 是 |
| git_head | `b0592d37622583c6d9ba69e7a2b473d2aab30dd1` | `b0592d37622583c6d9ba69e7a2b473d2aab30dd1` | 是 |
| porcelain_lines | `162` | `162` | 是 |
| porcelain_sha256 | `A6A9731FBBCE37A7AFB2617CCB622EBCEA78189085C951284961393AEB0A8928` | `A6A9731FBBCE37A7AFB2617CCB622EBCEA78189085C951284961393AEB0A8928` | 是 |
| v1_manifest | `00BDCBA6F951CC2F98A57598D9A3477625FE9762CF078A62C940907F0F7AAFE3` | `00BDCBA6F951CC2F98A57598D9A3477625FE9762CF078A62C940907F0F7AAFE3` | 是 |
| bucket_manifest | `857F637638CFE8EAD31A0054BA994A11BD5713A8AE297FD685A3103C5F3DE14E` | `857F637638CFE8EAD31A0054BA994A11BD5713A8AE297FD685A3103C5F3DE14E` | 是 |
| v1_images | `734C0A348BF19B05203FDA66F96656B931FD5ED1FA940A461BA93449ED16205C` | `734C0A348BF19B05203FDA66F96656B931FD5ED1FA940A461BA93449ED16205C` | 是 |
| v1_captions | `542ED513F6E3F99E12EFE4FAE2BCFE8E30C66AC8E2170D3FCC80C87AB00DB6BC` | `542ED513F6E3F99E12EFE4FAE2BCFE8E30C66AC8E2170D3FCC80C87AB00DB6BC` | 是 |
| bucket_images | `8FA206F3EB064EB42A08C8DA3DD6042CF56BF70864F080B613EE82A280656ACD` | `8FA206F3EB064EB42A08C8DA3DD6042CF56BF70864F080B613EE82A280656ACD` | 是 |
| bucket_captions | `542ED513F6E3F99E12EFE4FAE2BCFE8E30C66AC8E2170D3FCC80C87AB00DB6BC` | `542ED513F6E3F99E12EFE4FAE2BCFE8E30C66AC8E2170D3FCC80C87AB00DB6BC` | 是 |
| original_20 | `0C361260A55A45581A337450950DB99596851BEADA3509870159D9920DB1B6FC` | `0C361260A55A45581A337450950DB99596851BEADA3509870159D9920DB1B6FC` | 是 |
| source_dir_count | `167` | `167` | 是 |
| final_json | `30DD9505F58EE8EBBA98FBF3FC9106AABF11F9E10A70CF1E4949D91EC8DB5825` | `30DD9505F58EE8EBBA98FBF3FC9106AABF11F9E10A70CF1E4949D91EC8DB5825` | 是 |
| input_review_json | `23C9CA6CF6FB6BFD076D07E8AA59860C4B46A269664B23DD8729C71B259B8EC7` | `23C9CA6CF6FB6BFD076D07E8AA59860C4B46A269664B23DD8729C71B259B8EC7` | 是 |
| input_review_report | `C70C1BDBA8ACAC0C32B96E379C73826A6F38FAB26C0A740728BCB36A6518604B` | `C70C1BDBA8ACAC0C32B96E379C73826A6F38FAB26C0A740728BCB36A6518604B` | 是 |
| input_revision_report | `689DEE149E43ECC1AB36CAA108711EB4A29DC9B759127F9504B5D1554094F706` | `689DEE149E43ECC1AB36CAA108711EB4A29DC9B759127F9504B5D1554094F706` | 是 |
| input_e3_report | `2EE18FC88628035AFEDE48BE743A5683DE10755058CDA830440091A6335C10CB` | `2EE18FC88628035AFEDE48BE743A5683DE10755058CDA830440091A6335C10CB` | 是 |
| input_metadata_fix_report | `BF51A66F9122EA52E4A493B13A429068FB53268DFBCA54D18CCC6B64A7A70F7A` | `BF51A66F9122EA52E4A493B13A429068FB53268DFBCA54D18CCC6B64A7A70F7A` | 是 |
| b2_lora | `23022C332CD16427E3E3037FCDA4310BB9337D90B30763337E70CB2BA80FF6D1` | `23022C332CD16427E3E3037FCDA4310BB9337D90B30763337E70CB2BA80FF6D1` | 是 |
| e1_lora | `346ABB4B2F962E0A743C20723E5A5B9C2EE60E3A6F91F20FBD41BFFDE9E0F4DC` | `346ABB4B2F962E0A743C20723E5A5B9C2EE60E3A6F91F20FBD41BFFDE9E0F4DC` | 是 |
| base_size | `6938078334` | `6938078334` | 是 |
| base_mtime_ns | `1796390487177077000` | `1796390487177077000` | 是 |

所有保护对象前后逐项一致；Git 分支 master、HEAD `b0592d37622583c6d9ba69e7a2b473d2aab30dd1`、porcelain 162 条均未变化。

## 8. 异常、限制和未完成事项

- 无构建错误、无哈希或配对不一致；全部验证通过。
- 本阶段未修改最终 JSON、V1、Bucket-v1、原始图片、Caption 来源、源码、配置、数据库、jobs.json、模型或 LoRA。
- 目标目录为新建独立目录；构建过程中未删除或恢复任何历史数据。
- 数据集 `build-report.md` 与工作区交付报告内容一致；报告自身 SHA-256 不在文件内自引用，在外部交付说明中记录。
- 未进入任何后续训练阶段；下一步等待项目所有者验收与明确授权。

## 9. 声明与最终状态

- **未启动 LoRA 训练；未启动 ComfyUI 推理；未启动任何模型或 ComfyUI 任务；未生成新 Caption。**
- `E3_CAPTION_V2_FINAL_DRAFT = COMPLETED`
- `E4_DATASET_BUILD = COMPLETED`
- `E4_TRAINING = NOT_AUTHORIZED`

完成后立即停止，等待项目所有者验收。
