# AI Visual Prompt Director

中文 | [English](#english)

## 中文介绍

`ai-visual-prompt-director` 是一套面向生成式视觉创作的提示词编排系统。它把模糊的创意意图，转译成结构严谨、可执行、可复用的视觉指令，贯通角色设定、画面构建与动态影像表达的完整工作流。

> 一句话定位：为图像、图像编辑、图生视频和复合创作提供统一的提示词架构。

### 一眼看懂

| 工作流 | 适用场景 | 产出形式 |
|---|---|---|
| 图像提示词 | 生图、修图、重绘、超分、材质转换、场景重构、多图合成 | 可直接执行的图像提示词 |
| 视频提示词 | 角色 PV、广告、动画短片、游戏宣传片 | 带时间轴、镜头、连续性和声音设计的分镜提示词 |
| 图像到视频复合流程 | 先建立参考图，再生成动态影像 | 分阶段提示词与明确交接规则 |

系统以参考图为视觉锚点，结合主体一致性、构图关系、材质光照、镜头语言、时序节奏与声音设计，帮助创作者稳定控制生成结果，让一次创作从“灵感描述”变成“可制作的视觉方案”。

### 核心能力

- **视觉意图编排**：将主题、情绪、风格和创意方向组织为可直接执行的生成指令
- **角色与参考图锚定**：稳定提取脸部、发型、服装、配饰、道具、比例、色彩与空间关系，维护跨画面一致性
- **图像创作控制**：覆盖生图、重绘、修图、超分、结构还原、材质转换、场景重构、特效叠加与多图合成
- **动态影像设计**：将角色 PV、广告和动画短片拆解为有起承转合的时间轴、分镜、动作与运镜方案
- **视听语言构建**：统一设计光影、材质、视差、环境音、动作拟音、音乐节奏与剪辑节点
- **可控与可迭代**：通过参数、填空、模块化结构和精简约束，让提示词易于复用、调节与持续优化

### 使用方式

将本仓库作为 Codex skill 安装到本地 skills 目录，然后直接提出图像或视频提示词需求。例如：

> 根据这张角色参考图，写一段 15 秒、16:9、二次元插画 PV 风格的图生视频提示词。角色是一位可爱的蓝发鲸鱼拟人萝莉，展示人物形象并在结尾定格。

也可以提出复合任务：

> 先根据角色设定生成一张统一的角色参考图，再基于这张图写一段 15 秒图生视频提示词。

当用户要求“写生图提示词”“优化修图提示词”“写视频生成提示词”“做图生视频提示词”或类似任务时，skill 会自动选择对应分支。

### 工作流

1. 锚定参考图与主体身份
2. 选择图像、视频或复合分支
3. 输出可直接执行的结构化提示词
4. 保持角色、材质、光照、镜头与节奏一致

### 输出结构

视频任务默认输出：

```text
subject_definitions:
summary:
retention_analysis:
global_style_rules:
detailed_description:
continuity_rules:
overall_soundscape:
non_diegetic_music:
negative_constraints:
```

图像任务根据复杂度选择 图像分支的 JSON、JSON+滑块、`//` 注释行或纯文本段落式格式。复合任务分为：

```text
image_generation_prompt:

image_to_video_prompt:
```

### 文件结构

```text
SKILL.md                         # 总路由、共享规则、视频流程和复合流程
references/image-prompting.md   # 图像提示词规则
references/workflow.md          # 图像到视频的阶段交接规则
agents/openai.yaml              # Codex skill 界面信息
```

### 安装

```bash
git clone https://github.com/Syking-of-Sky/ai-visual-prompt-director.git \
  ~/.codex/skills/ai-visual-prompt-director
```

如果目标目录已经存在，可以更新 `SKILL.md`、`references/` 和 `agents/openai.yaml`。

## English

`ai-visual-prompt-director` is a visual prompt orchestration system for generative image and video creation. It translates creative intent into structured, executable, reusable visual direction across character design, image construction, and cinematic motion.

> One-line positioning: a unified prompt architecture for image generation, image editing, image-to-video, and composite creative workflows.

### At a glance

| Workflow | Best for | Output shape |
|---|---|---|
| Image prompts | Generation, editing, restoration, enhancement, materials, scenes, compositing | Ready-to-run image prompts |
| Video prompts | PVs, ads, animated shorts, game trailers | Time-coded shot prompts with continuity and sound |
| Image-to-video composite workflows | Build the visual anchor first, then animate it | Stage-based prompts with a clear handoff |

### Capabilities

- **Visual intent orchestration**: Turn themes, moods, styles, and creative direction into executable generation prompts
- **Reference and subject anchoring**: Preserve faces, hair, costumes, accessories, props, proportions, palettes, and spatial relationships
- **Image creation control**: Support generation, editing, restoration, enhancement, material conversion, scene reconstruction, effects, and compositing
- **Motion direction**: Build time-coded shots, character actions, camera language, transitions, and continuity for PVs, ads, and animated shorts
- **Audiovisual structure**: Coordinate lighting, materials, parallax, ambience, Foley, music, and edit beats
- **Reusable control**: Use parameters, placeholders, modular structures, and focused constraints for iteration and reuse

### Usage

Install this repository as a Codex skill and ask for an image prompt, video prompt, or both. For example:

> Based on this character reference image, write a 15-second 16:9 anime illustration character PV prompt. The subject is a cute blue-haired whale humanoid girl; showcase her design and end on a held pose.

For a two-stage request:

> First create a consistent character reference image prompt, then write a 15-second image-to-video prompt based on that image.

### Installation

```bash
git clone https://github.com/Syking-of-Sky/ai-visual-prompt-director.git \
  ~/.codex/skills/ai-visual-prompt-director
```

## License

本项目的原创内容采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE)，不向 Anthropic 及第 2 条所列的其他主体授权。

Original work is licensed under [MIT + NO CLAUDE (MITNC-1.0)](LICENSE). Section 2 excludes Anthropic and the other parties defined there.
