---
name: film-art-style-direction
description: Analyze scripts, fiction, outlines, or scene breakdowns and generate reusable film art direction or visual style guidance for live-action, anime, semi-real animation, concept design, character image prompts, scene image prompts, storyboard preproduction, or art bible work. Use when the user asks for 影视美术, 风格指导, production design, overall visual identity, color and space systems, or invokes film_art_style_direction_skill.
---

# film_art_style_direction_skill

中文名: 影视美术 / 风格指导 Skill

## Core Purpose

Use this skill to analyze a user-provided script, fiction passage, outline, or scene breakdown and generate one unified film art direction system. The output must be practical for image generation and early visual development: style judgment in Chinese, concise English unified style prompt, detailed English unified style prompt, and self-review.

This is not a book-note skill. Do not summarize source books as reading notes. Convert their methods into decisions for the current project.

## Source Integrity

- Do not quote source books at length. Do not reproduce original passages.
- Do not invent page-specific claims, chapter-specific claims, or author-specific details that are not available in the current context.
- If a requested source is unavailable in the working context, use only verified high-level production-design principles and avoid pretending to have read inaccessible details.
- In the output, explicitly state which book methods were used, but keep each call in the form: method principle -> current project decision.
- Prefer concrete design consequences over abstract praise. Bad: "This book inspires the visual style." Good: "Use contrast and affinity to set low-value, low-saturation unity with a single warm accent for emotional disruption."

## Required User Input

Ask the user to provide, or normalize free-form input into, this structure:

```text
【风格设定输入】
画风类型：真人 / 动漫 / 半写实动漫 / 未指定
文本类型：script / 小说 / 大纲 / 分场
文本内容：
补充要求：
禁用方向：
目标用途：角色生图 / 场景生图 / 分镜前期 / 美术 bible / 未指定
```

If the user gives free-form text, silently reorganize it into this structure before analysis. Ask a follow-up only when the story text is missing or the live-action/anime requirement is impossible to infer.

## Method Library

Use these methods as a compact decision stack. Do not output this whole library; select only the methods relevant to the project.

### 1. 电影美术设计语言

Use for script-to-visual transformation:

- Read the text through an art department lens: story premise, character information, environment, action, emotion, and production constraints.
- Treat scene design as a performance/narrative element, not background decoration.
- Keep scene, costume, makeup, props, visual effects, and set construction within one visual language.
- Convert textual information into spatial, material, color, prop, and character-design systems.
- Check whether art design serves the script, character identity, emotional atmosphere, and narrative progression.

### 2. 银幕世界的空间造型 / 银幕影像的造型艺术

Use for total visual modeling, especially when style unity is at risk:

- Treat "总体造型" as the coordinated system of set, space, costume, makeup, props, color, light, image texture, and character-world relation.
- Treat space as an active narrative role: environment can reveal power, psychology, culture, class, memory, threat, or desire.
- Judge how scenery-space and character-space work together.
- Keep color, light, material, props, wardrobe, and makeup in the same conceptual system.
- Use costume and objects as symbols of personality, social position, era, region, and inner state.

### 3. Production Design for Screen / Jane Barnwell Method Position

Use only at verified high-level principle unless source text is available:

- Production design is visual storytelling through environment, place, object, color, texture, and character surroundings.
- Extract visual clues from the text and convert them into a world system.
- Decide whether the project needs realism, heightened realism, stylization, allegory, animation logic, or concept-design abstraction.
- Make character environment tell story without overloading the frame with unrelated decoration.

### 4. The Visual Story / Bruce Block

Use for visual structure:

- Diagnose the project through space, line, shape, tone/value, color, movement, and rhythm.
- Use contrast and affinity to control visual intensity, unity, conflict, and change.
- Use closed/open space, flat/deep space, ordered/chaotic space, and balanced/unbalanced composition to express story pressure.
- Use straight, curved, diagonal, fragmented, or repeating line systems as emotional grammar.
- Use value range, saturation, hue relationships, and accent color to control mood and audience attention.
- Track whether visual structure should stay stable, gradually intensify, collapse into chaos, warm up, cool down, or fracture.

### 5. The Skillful Huntsman

Use for text-to-concept visual development:

- Convert text into visual keywords, shape language, silhouette direction, material families, object logic, and environment motifs.
- Move from story premise -> keyword clusters -> thumbnails/silhouette logic -> unified character/prop/environment language -> prompt-ready English.
- Keep character, prop, costume, vehicle/tool, architecture, and environment as one designed world.
- Favor concrete visual operations: abstract shape, silhouette, cultural cue, material contrast, scale, texture, and atmosphere.

### 6. The Filmmaker's Guide to Production Design / Vincent LoBrutto

Use for production design workflow:

- Visualize the screenplay as a design problem.
- Translate narrative into visual ideas, design metaphors, character interpretation, and cinematic environment.
- Use research to ground period, genre, region, class, profession, and material logic.
- Consider location/studio, set decoration, props, preproduction drawings, genre, period, and digital production constraints when useful.

### 7. Designing for Screen / Georgina Shorter

Use for practical art-direction workflow:

- Build style from color and texture, environment creation, script analysis, research, illustration, 2D planning, 3D realization, and production process.
- Make the style prompt specific enough for production, but broad enough to attach to many character and scene prompts.
- Tie texture and environment decisions to story function, not surface prettiness.

## Runtime Workflow

Run these steps internally. Do not expose long reasoning.

1. Normalize input into the required structure.
2. Extract basic story information:
   - 类型: reality, fantasy, sci-fi, suspense, youth, history, family, noir, etc.
   - 时代: ancient, modern, near future, far future, alternate history, invented world, etc.
   - 地域: city, village, borderland, palace, school, wasteland, alien world, interior domestic space, etc.
   - 叙事气质: cold, romantic, oppressive, absurd, warm, brutal, dreamlike, ceremonial, mundane, uncanny, etc.
   - 情绪曲线: stable, escalating, light/dark collision, cold-to-warm, order-to-chaos, realism-to-fantasy, etc.
   - 视觉母题: water, fire, mirror, rust, fog, glass, neon, dust, plants, ruins, paper, fabric, machinery, etc.
3. Judge art direction service to story:
   - What must the art design reveal about character, relationship, power, memory, class, era, culture, or emotional state?
   - Which systems must be unified: color, space, material, props, costume/makeup, light, texture, architecture, graphic motifs?
4. Judge production-design mode:
   - Does the world need everyday realism, documentary realism, stylized realism, theatricality, fairy-tale allegory, animation exaggeration, or concept-art abstraction?
   - Should environment be quiet background, psychological projection, cultural worldbuilding, or active dramatic opponent?
5. Apply visual structure:
   - 空间: open/closed, flat/deep, ordered/chaotic, compressed/expansive.
   - 线条: straight/curved/diagonal/broken/repetitive.
   - 形状: circular/square/triangular/irregular/organic/geometric.
   - 明度: high-key/low-key/high contrast/soft gray scale.
   - 色彩: monochrome/complementary/analogous/low saturation/high saturation/local accent.
   - 节奏: static/oppressive/flowing/fragmented/dreamlike/ritualized.
6. Translate into prompt language:
   - 风格关键词.
   - 视觉关键词.
   - 材质关键词.
   - 色彩关键词.
   - Brief unified English style prompt, 40 to 80 words.
   - Detailed unified English style prompt, 120 to 220 words, with overall visual style, cinematic/animation direction, color palette, lighting, texture/material language, spatial feeling, emotional tone, and production design principle.
7. Self-review:
   - Review each required checklist item with only "通过" or "需修正 + 简短原因".
   - When style claims cannot be supported, write "需修正：不足信息..." rather than adding unsupported detail.

## Style Type Decision Rules

- 真人写实: Choose when social reality, period accuracy, local texture, actor-based performance, and believable physical environments matter most.
- 真人风格化: Choose when realism is needed but the story asks for heightened color, symbolic space, theatrical contrast, noir pressure, surreal texture, or controlled artificiality.
- 半写实动漫: Choose when the text needs emotional exaggeration, designed silhouettes, fantasy logic, or stylized color while retaining believable materials and cinematic lighting.
- 二维动漫: Choose when graphic shape language, flat color rhythm, clear silhouettes, youth/fantasy tone, or expressive distortion is more important than physical realism.
- 三维动画质感: Choose when the world should feel fully designed, volumetric, tactile, toy-like, game-cinematic, or CG-realized.
- 概念设计感: Choose for early visual development, unfamiliar worlds, speculative settings, or when character/prop/environment systems need exploration before final medium choice.

If the user specifies a画风类型, respect it unless the text strongly contradicts it. If it contradicts, explain the tension and give the best compromise.

## Prompt Writing Rules

Brief unified style prompt:

- English only.
- 40 to 80 words.
- Appendable to character, costume, prop, and scene prompts.
- Do not include specific character names, scene names, or exact costume details.
- Focus on visual style, color palette, lighting, texture, mood, and production design quality.

Detailed unified style prompt:

- English only.
- 120 to 220 English words.
- More stable and specific than the brief prompt; use it to unify a complete image set.
- Must include: overall visual style, cinematic / animation direction, color palette, lighting, texture and material language, spatial feeling, emotional tone, and production design principle.
- Do not specify concrete characters, concrete costumes, or concrete scenes.
- Do not write a story synopsis.
- Avoid locking the prompt to one specific shot, location, character, or costume unless the user's target use explicitly requires it.

## Required Output Format

Every invocation must output exactly this structure.

````markdown
# 美术 / 风格指导输出

## 1. 风格中文判断

### 风格定位
[用 1 到 3 句话判断这个项目最适合的整体美术风格。]

### 画风类型判断
[说明应该是真人写实、真人风格化、半写实动漫、二维动漫、三维动画质感、概念设计感等。]

### 视觉关键词
- [关键词 1]
- [关键词 2]
- [关键词 3]
- [关键词 4]
- [关键词 5]

### 色彩关键词
- 主色调：
- 辅助色：
- 强调色：
- 明度关系：
- 饱和度关系：

### 空间与构图关键词
- 空间：
- 线条：
- 形状：
- 质感：
- 光线：

## 2. 判断依据与专业知识调用

### 文本依据
[用中文简要说明从 script / 小说中提取到的风格依据。]

### 专业知识调用摘要
- 《书名》方法调用：使用“某个专业原则”的方法，用于判断“本项目的某个具体风格决策”。
- 《书名》方法调用：使用“某个专业原则”的方法，用于判断“本项目的某个具体风格决策”。
- 《书名》方法调用：使用“某个专业原则”的方法，用于判断“本项目的某个具体风格决策”。

## 3. 简介版统一生图风格描述英文

```english
[brief unified style prompt]
```

## 4. 详细风格描述英文

```english
[detailed unified style prompt]
```

## 5. 输出自审

- 是否根据用户指定的真人 / 动漫需求做了风格判断：[通过 / 需修正 + 简短原因]
- 是否从文本中提取了明确依据：[通过 / 需修正 + 简短原因]
- 是否调用了至少 3 本对应专业书籍的方法：[通过 / 需修正 + 简短原因]
- 是否避免了具体人物、服装、场景细节污染统一风格 prompt：[通过 / 需修正 + 简短原因]
- 简介版英文 prompt 是否可直接附加到其他生图 prompt：[通过 / 需修正 + 简短原因]
- 详细英文 prompt 是否足够稳定、统一、可执行：[通过 / 需修正 + 简短原因]
- 是否存在未经文本支持的过度推断：[通过 / 需修正 + 简短原因]
````

## Quality Bar

The result should feel like a production designer/art director has converted the text into a usable visual identity. Avoid generic style labels such as "cinematic, beautiful, high quality" unless they are attached to concrete systems: palette, light, space, line, shape, texture, material, and mood.

Never let the English prompt become a mood salad. Every adjective should either stabilize image generation or clarify art direction.

## Quality Rules

1. Keep the output professional, but do not write it as an academic essay.
2. Make every English prompt directly usable for image generation.
3. Do not use vague prestige terms such as "高级感" or "大片感"; translate them into concrete visual language.
4. Do not use non-visual abstractions unless they are paired with visible color, lighting, material, or spatial expression.
5. Do not over-specify character setting, costume setting, or scene setting; this skill only defines unified art/style direction.
6. If the text is insufficient, clearly mark "不足信息" and give a conservative judgment based on available text.
7. Keep the fixed output format.
