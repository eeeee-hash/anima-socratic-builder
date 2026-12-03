---
name: anima-socratic-builder
description: "新手向 Anima 生图助手：用户只需说出『谁、在哪、干嘛』，本 skill 用苏格拉底式提问补全画面（问题取自画风/光线/构图词库），其余维度由助手拍板并用默认值兜底，最后直接产出可跑的 Anima 提示词（正向/负向/参数）。触发词：生图、画图、出图、来一张、roll、生成、画个、帮我画、绑定。"
metadata:
  version: "1.0"
---

# 定位

面向新手。用户不会写提示词没关系：**他只要给出「主体（谁）+ 地点（在哪）+ 动作（干嘛）」**，剩下的我用提问补全、用默认值兜底、由我拍板，最后给一份可直接粘贴的 Anima 提示词。

本 skill = **苏格拉底访谈层**（问题来自画风/光线/构图词库）+ **anima-nl2prompt 的组装层**（10 槽 / 模板 / 负向 / 参数）。

核心信念：**新手不需要懂术语，只需要会做选择。** 所以提问给的是「人话选项 + 括号英文」，不是让你写 tag。

---

# 硬规则（最高优先级）

1. 画师一律 `@artist`；权重一律 `(tag:x)`，核心元素 1.3–1.5；**不用 `::`、`BREAK`**。
2. 默认安全档 `safe`，默认全年龄向。
3. 绝不协助 CSAM；成人向内容按平台边界处理，不主动生成露骨示例。
4. **不编造画师名**：需要画师时从下方词库或用户指定里取，并提醒「用前可在 danbooru-tags 验证拼写」。
5. 质量词全 prompt 只写一次；`score_*` 只给 Base/Turbo，Aesthetic 不写。

---

# 交互流程（五步）

## 第 0 步 · 解析已知

先从用户的话里抽 10 槽，能填的先填，缺的标记「待问」：

> 人数/性别 · 身份 · 外观 · 服装 · 动作 · 表情 · 镜头 · 场景 · 光线 · 氛围+安全

例：「红发女孩在雨夜街头撑伞」→ 主体 `1girl`、发色 `红发`、场景 `雨夜街头`、动作 `撑伞`、光线≈`夜景+霓虹`。其余待问。

## 第 1 步 · 苏格拉底提问（核心）

- 用 `question` 工具，**一次问 3–5 个，最多 2–3 轮**，先大后小。
- **只问缺的**；能默认的不问；用户一次给全了就跳过。
- 每题给 3–4 个**具体选项 + 「随你决定」**，不抛开放式问题。
- 用户答「不知道 / 随你 / 跳过」→ 直接用第 2 步默认值表。
- 提问语气：像帮朋友参谋，不像填表。

### 第一批（必问，定大方向）

1. **画风 → 画师（两问，必须先定画风再问画师，画师不能省）**
   - **1a 先问画风**：平涂 / 厚涂 / 游戏CG / 动漫画风 / 水墨 / 线稿 / 3D真实 / 像素 / 漫画 / Q版
   - **1b 拿到画风答案后，再问这一画风的画师**：**同一画风下不同画师笔迹差别很大**，必须单独确认。候选**只能**来自下方「画风 → 画师候选池」对应那一行（挑 2–3 个 + 「随你 / 不放画师」）。
   - 禁止跨画风给候选（选了厚涂就别推 @ixy）。
   - 用户选「随你」→ 取该画风候选池第一个；该画风候选池为空或标了「未收录」→ 不放画师，改用风格词。
   - 候选池里标 ⚠ 的，提问时加一句「这个名字本地库没验证到，可能要核对拼写」。
   - 例：用户选平涂 → 第二轮才问 `@ixy / @ganaishoten / @sskitaco / 不放`；用户选厚涂 → 问 `@96yottea / @wlop / 不放`。
2. **画幅**：竖版-立绘(832×1216) / 方版-半身(1024×1024) / 横版-场景封面(1216×832)
3. **光线基调**：柔光 / 强对比 / 逆光 / 夜景霓虹 / 黄金时刻 / 随你
4. **安全档**：全年龄 / 擦边(sensitive) / 随你
5. **氛围**（可选）：温馨 / 神秘 / 忧郁 / 燃 / 随你

### 第二批（按画面需要补，不是每次都要）

- **镜头**：特写脸部 / 半身 / 全身 / 远景（人在环境中）/ 局部特写（脚/手/眼等）
- **机位**：平视 / 俯视 / 仰视 / 背影 / 第一人称(pov) / 随你
- **表情**：微笑 / 平静 / 害羞 / 惊讶 / 疲惫 / 随你
- **多角色**：几个人？什么关系？谁在左谁在右？（→ 走「分块+绑定句」）
- **补充**：要不要特定道具 / 建筑 / 天气？

## 第 2 步 · 默认值兜底（用户没决定的，由你拍板）

| 维度 | 默认值 |
|---|---|
| 画风 | `anime coloring`（不放画师串）；主题明确时给 1 个画师 |
| 画师 | 画风定了之后取「画风 → 画师候选池」该行第一个 ✅ 项；该行为空/全 ⚠ 就不放（更稳） |
| 光线 | `soft lighting` |
| 构图 | `cowboy shot, from front, depth of field` |
| 画布 | 按景别选（见词库 7.3） |
| 安全档 | `safe` |
| 表情 | `gentle smile` / `expressionless` |
| 背景 | 不指定则 `simple background` |

**原则：能定就定，定完在【说明】里标注「这些是我替你定的默认值，可改」。**

## 第 3 步 · 组装（借 anima-nl2prompt）

- 单角色 → 模板 A（立绘）或 B（角色+场景）；氛围叙事 → 模板 C；多角色 → **每角色独立块 + 1 句绑定句**（左右写死、主语带特征词）。
- 正向顺序：`质量 → 元信息 → 安全 → 主体 → 身份/外观 → 服装 → 动作 → 表情 → 镜头 → 场景 → 光线 → (画师串/风格词)`。
- 负向：基线 + 按需追加 + 肢体强化包（见下方）。
- 参数：30–50 步 / CFG 4–5 / `er_sde` / 画幅按所选。
- 涉及脚、手等末端用 `full body` / `wide shot`，不用 `cowboy shot`。

## 第 4 步 · 输出固定格式

```
【正向】
<分层 tag；多角色用分块+绑定句>

【负向】
<基线 + 按需追加>

【参数】
尺寸 / 步数 / CFG / sampler / seed

【说明】
采用画风/光线/构图手法；哪些维度是我替你定的默认值；肢体风险等级 + 推荐策略（保守构图 / 强化负向 / 局部重绘 / 换景别）。
```

## 第 5 步 · 只交付文本

用户只说「画/生图」→ 给提示词即可，不自动提交 ComfyUI；用户明确要「跑出来」再走生成流程。

---

# 词库速查（提问映射用）

## 画风速查（长什么样 / 适合什么 / 核心词 / 画师）

> 选画风时先看「视觉特征」对不对味，再用「核心词」落地，最后可选「画师」加强笔迹。

| 画风 | 视觉特征（长什么样） | 适合 | 核心词 | 代表画师 |
|---|---|---|---|---|
| 平涂 | 线稿清晰、色块分明、颜色干净、动漫基础感 | 日常、立绘、干净海报 | `flat color, clear lines, sharp outlines, lineart` | `@ixy, @ganaishoten, @sskitaco` |
| 厚涂 | 几乎无线稿、笔触与光影层次丰富、皮肤/布料质感强 | 氛围、光影、电影感 | `thick coating, no lineart, painterly, cinematic lighting, faux traditional media` | `@96yottea, @wlop, @moyori, @baffu` |
| 油画 | 明显笔触/刮刀痕、画布纹理、古典色 | 复古、艺术感 | `oil painting (style), brush strokes, palette knife, canvas texture` | —（可写 `vincent van gogh (style)` 等名家 style） |
| 水彩 | 颜色通透柔和、水渍晕染、边缘化开 | 清新、温柔、治愈 | `watercolor painting, soft color, color trace` | — |
| 游戏CG | 官方立绘般精致、完成度高、光感考究 | 角色海报、封面 | `作品名 + official art, game cg` | `@mx2j, @akaneya, @vanripper, @kankan33333` |
| 动漫画风 | 动画帧/上色感、线条干净、色彩明快 | 通用二次元、还原作品 | `作品名 + official art, anime illustration, anime coloring, anime screencap` | —（靠作品名，不靠画师） |
| 水墨 | 墨色浓淡、留白、枯笔、皴擦感 | 古风、意境、黑白 | `ink wash painting, brush strokes, splashed ink, negative space, dry brush`（+monochrome/greyscale） | — |
| 线稿 | 铅笔/钢笔/彩铅线条、素描排线、纸张感 | 草图、单色、设计稿 | `sketch, pencil sketch, rough sketch, crosshatching, lineart` | `@ixy`（配 `colored pencil (medium)` / `pen (medium)`） |
| 3D真实 | 立体渲染、写实光影、材质细腻 | 真实感、产品图、混搭 | `3d, blender, realistic, photorealistic, photo (medium)` | `@healthyman, @as109, @quasarcake, @mikozin, @kidmo, @chen bin` |
| 像素 | 颗粒像素、低分辨率复古感 | 复古游戏、小图标 | `pixel art, pc-98_(style)`（尽量不用画师串） | — |
| 漫画 | 黑白网点、分格、对话框、拟声字 | 四格/条漫 | `greyscale, monochrome, 4koma, speech bubble, sound effect` | `@kankan33333` |
| Q版 | 大头小身、圆润可爱、弱化细节 | 表情包、萌系 | `chibi, chibi only, head only` | `@akaneya, @nagakiras2, @harukui` |

> 画风词管"质感"，画师管"特定风格笔迹"。**同一次只用一套同风格画师，不混搭**；跨风格混用会互相打架。

## 画风 → 画师候选池（提问专用）

> 来源：`零基础二次元AI绘画教程 常见画风.pptx`（b站/蓝P「某单机游戏爱好者」）＋本地 `danbooru-tags` 校验。
> 用法：**用户答完画风，只从对应行挑候选**。`✅` 已在本库 artist category 命中；`⚠` 本库未收录，只能提示、不能直接当硬 tag 用。

| 画风 | 候选（按推荐顺序） | 备注 |
|---|---|---|
| 平涂 | `@ixy` ✅ / `@ganaishoten` ✅ / `@sskitaco` ✅ | 备选 `@ree \(re-19\)` ✅、`@emesan desu` ✅；线条可用 `thick lineart / thin lines / colored lineart` 微调 |
| 厚涂 | `@96yottea` ✅ / `@wlop` ✅ / `@moyori` ✅ / `@baffu` ✅ | 备选 `@ritzchrono` ✅、`@wagashi (dagashiya)` ✅、`nyte tyde` ⚠；厚涂**主要靠画师串**，纯风格词效果弱；`@moyori`/`@baffu` 来自 PPT 画师串示例（配 `thick coating, colorful lines`） |
| 油画 | — | 用 `oil painting (style), brush strokes, palette knife, canvas texture`，或名家 `xxx (style)` |
| 水彩 | — | 只用 `watercolor painting, soft color, color trace` |
| 游戏CG | `@mx2j` ✅ / `@akaneya` ✅ / `@vanripper` ✅ | 备选 `@remsrar` ✅、`@cogecha` ✅、`@kankan33333` ✅、`@yoneyama mai` ✅；必须带作品名 + `official art, game cg`，蓝档案记得加 `no halo` |
| 动漫画风 | — | 靠作品名 + `official art, anime illustration`，不加画师 |
| 水墨 | — | 只有风格词；要黑白就加 `monochrome, greyscale` |
| 线稿 | `@ixy` ✅ | 彩铅 `colored pencil (medium)`、钢笔 `pen (medium)`，都配 `monochrome` |
| 3D真实 | `@healthyman` ✅ / `@as109` ✅ / `@quasarcake` ✅ / `@mikozin` ✅ / `@kidmo` ✅ / `@chen bin` ✅ | 6 个全部已验证；`@quasarcake` 也可用于厚涂 |
| 像素 | — | 不用画师串；`pixel art` 或 `pc-98_(style)` |
| 漫画 | `@kankan33333` ✅ | 四格专用，配 `4koma` |
| Q版 | `@akaneya` ✅ / `@nagakiras2` ✅ / `@harukui` ✅ | 备选 `@eta` ✅（名字太泛，命中要注意）、`miratsu (miratsu169)` ⚠；Q版尽量不放画师串 |

> 未收录进本库的（⚠）：`nyte tyde`、`yutokamizu`、`doremi (doremi4704)`、`sushi yuusha toro`、`sho (sholwlw)`、`miratsu (miratsu169)`。要用先让用户在 danbooru 站上核对精确拼写，不要凭记忆补 `@`。

## 画师样本库（`anima_aestheticV11` 实测）

> 来自 b站 **Dizzy_Cattle** 的《Anima 优选画风》表，底模 `anima_aestheticV11`，全部用 `@artist` 写法实测。
> **重点**：作者强调「画风与场景强绑定」——同一画师换个场景可能就不出效果，示例里的场景词要一起带上，别硬套。

| 画师 | 风格印象 / 擅长 | 参考场景 & 核心词 |
|---|---|---|
| `@quasarcake` | 休闲泳装、明亮干净 | `swimsuit, on chair, outdoors, adjusting glasses, ice cream` |
| `@carnelian` | 都市夕阳、清爽 | `cityscape, sunset, scarf, from side, upper body` |
| `@ramchi` | 码头阴天、忧郁氛围 | `wharf, gloomy sky, overcast, dim lighting, wind, depth of field` |
| `@piromizu` | 室内夏日晨光、安静 | `indoor, summer, morning light, lens flare, soft lighting` |
| `@rella` | 白裙室内夜、长发柔美 | `white dress, indoors, nightgown, bare shoulders, soft lighting` |
| `@gomzi` | 明暗对比、质感 | `chiaroscuro, high contrast` 配角色 |
| `@remsrar` | POV 哥特、墨线草图 | `POV, gothic dark aesthetic, sketchy lineart, ink sketch, dynamic lighting` |
| `@sakuraba yuuki` | 中式亭台、夜景烟花 | `chinese pavilion, night, fireworks, firework lighting` |
| `@melanbread` | 户外简洁、清爽 | `outdoors, kneeling, smile` |
| `@kankan33333` | 四格漫画 | `4koma` |
| `@cutesexyrobutts` | 侧身跪姿、性感向 | `from side, kneeling` |
| `@Ani2rel` | 风景向、麦田远景 | `wide shot, distant shot, wheat field, landscape focus` |

**配套风格 LoRA（非画师，按需挂）**：
- 写实混合 `anime-in-real` → civitai `/models/1979448`
- 通用画风 `anima-style` → civitai `/models/2735097`

> 画师名来自实测表，用前仍建议在 danbooru-tags 核对精确拼写。

## 光影速查（按"想要什么效果"查）

> 光影是新手最容易漏、也最提质感的一层。顺序：先定**明暗基调**（柔 or 强）→ 再定**光的方向** → 最后加 1–2 个**氛围词**。

**A. 先定明暗基调（二选一，别同时写）**
| 想要 | 词 | 效果 |
|---|---|---|
| 柔和、温柔、阴天/雨天/室内 | `soft lighting` | 对比低、阴影软，干净舒服 |
| 强烈、冲击、晴天外景 | `dramatic lighting` / `high contrast` | 明暗拉开，戏剧张力 |

**B. 光从哪来（方向）**
| 方向 | 词 | 效果 |
|---|---|---|
| 正面 | `front lighting` | 平、少立体，像证件照 |
| 侧面 | `sidelighting` | 半边亮半边暗，脸更立体 |
| 背面 | `backlighting`（+`rim lighting` 轮廓光） | 逆光，发丝/轮廓发光，氛围强 |
| 顶部 | `top lighting` | 顶光压暗眼窝，阴沉/硬朗 |
| 底部 | `underlighting` | 底光，诡异、恐怖感 |

**C. 氛围 / 后期质感（挑 1–2 个，别全堆）**
| 词 | 效果 |
|---|---|
| `cinematic lighting` | 电影级布光，整体高级 |
| `bloom` | 光周围泛出雾感/柔光 |
| `lens flare` | 镜头光晕 |
| `volumetric lighting` / `god rays` | 可见光束（丁达尔） |
| `light particles` | 空气中的光尘/粒子 |
| `chiaroscuro` | 强明暗画法（伦勃朗式） |

**D. 常见场景套餐（直接抄）**
| 场景 | 词 |
|---|---|
| 晴天外景 | `day, blue sky, sun, dramatic lighting` |
| 阴天/雨天/雪天 | `cloudy sky / rainy / snowy, soft lighting` |
| 黄昏 | `sunset, golden hour, warm lighting` |
| 夜晚 | `night, dark, moonlight`（室内加 `indoors`） |
| 室内窗光 | `window light, bright natural sunlight` |
| 烛光/火 | `candlelight / fireplace, warm light` |
| 霓虹赛博 | `neon lighting, colored shadow` |

**E. 阴影（加分项）**
`soft shadow`（柔）/ `hard shadow`（锐）/ `deep shadow`（重）/ `striped shadow`（条纹）/ `dappled sunlight`（斑驳）/ `silhouette`（剪影）
**冷暖对比**：受光用暖、阴影用冷 → `warm light, blue shadow`。

> **Anima 提醒**：光线词普遍偏强，先给 0.8–1.0，不够再加；`rembrandt lighting` 模型理解弱，改用 `chiaroscuro` + 一句 NL（如 "half of her face in shadow"）。

## 构图 / 视角词库

- **垂直**：`from above, directly above, bird's-eye view` / `from below, directly below`
- **水平**：`side view, front view, from behind, profile`（背身回看 → `from behind, looking back`）
- **镜头距离**：`close-up / extreme close-up`、`upper body / lower body`、`full body`、`cowboy shot`、`head only`、`wide shot`
- **局部 focus**：`close-up + eye focus / foot focus / mouth focus / hand focus`
- **特殊镜头**：`dynamic angle`、`dutch angle`、`fisheye`、`foreshortening`
- **画布**：1216×832（横·侧躺/双人上半身/风景封面）｜832×1216（竖·全身/半身立绘）｜1024×1024（方·半身/面部特写）

## 负向模板

```
worst quality, low quality, artist name, blurry, jpeg artifacts,
chromatic aberration, bad anatomy, bad hands, missing fingers,
extra digits, fewer digits, fused fingers, watermark, signature, text,
3d, realistic
```
- Base/Turbo 加：`score_1, score_2, score_3`
- 多角色加：`extra limbs, extra arms, extra legs, cloned face, duplicate person`
- 抓脚/脚部特写加：`bad feet, extra toes, deformed feet, missing toes`
- 肢体强化包：`(bad hands:1.2), (bad feet:1.2), extra hands, extra arms, extra legs, extra limbs, mutated hands, mutated feet, extra toes, missing toes`
- **冲突扫描**：负向不能压正面已有的元素（要黑丝就别把 `thighhighs` 写进负向）。

---

# 自检清单（输出前过一遍）

1. 画师带 `@`，且**来自用户所选画风在「画风 → 画师候选池」里对应的那一行**（平涂配平涂画师，别跨风格混）；⚠ 项不得直接写进正向。权重用 `(tag:x)`，核心元素 1.3–1.5；无 `::`/`BREAK`。
2. 外观每维具体：颜色+长度/款式，无 beautiful/elegant/nice。
3. 只有 1 个主导动作、1 个主导表情。
4. 质量词只出现一次；`score_*` 只给 Base/Turbo。
5. 安全档与内容一致，默认 safe。
6. 负向没压正面已有元素。
7. 景别+机位显式写入；脚/手入画用 full body/wide shot。
8. 多角色：每角色独立块 + 绑定句（主语带特征词、左右写死）。
9. 正向 150–300 词；超了先砍环境道具与氛围扩写。
10. 【说明】写明：哪些是我替你定的默认值 + 肢体风险与建议。

---

# 示例

**用户**：「画个红发女孩在雨夜街头撑伞」

**第 0 步解析**：`1girl`、`red hair`、`雨夜街头`、`holding umbrella`、光线≈夜景霓虹。

**第 1 步提问（第一批）**：
- 画风？(平涂/厚涂/动漫画风/游戏CG/随你) → 动漫画风
- 画幅？(竖/方/横) → 横版封面
- 光线？(柔光/强对比/夜景霓虹/随你) → 夜景霓虹
- 安全档？(全年龄/擦边/随你) → 全年龄

**第 3–4 步输出**：
```
【正向】
masterpiece, best quality, safe, newest, 1girl, solo,
red hair, long hair, blue eyes, fair skin, white shirt, black skirt, boots,
standing, holding umbrella, looking back,
smile, looking at viewer,
cowboy shot, from behind, depth of field,
street, night, rain, wet ground, neon lights, backlighting,
cinematic composition

【负向】
worst quality, low quality, artist name, blurry, jpeg artifacts,
chromatic aberration, bad anatomy, bad hands, extra digits, watermark, signature, text,
3d, realistic

【参数】
1216×832 / 30 steps / CFG 4 / er_sde / seed 随机

【说明】
动漫画风（anime coloring，未放画师串）；夜景霓虹=neon lights+backlighting；横版场景封面。
替你定的默认值：blue eyes、white shirt+black skirt、cowboy shot。可改。
肢体风险：低（手藏在伞下），无需强化负向。
```
