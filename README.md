# AI Visual Prompt Director

中文 | [English](#english)

## 中文介绍

`ai-video-prompt-director` 是一个统一的 AI 视觉提示词 skill，整合了：

- V6 图像提示词工程：生图、修图、重绘、超分、细节重建、去除还原、材质增强、场景重构、特效叠加和多图合成
- AI Video Prompt Director：图生视频、角色 PV、广告、动画短片、游戏宣传片和镜头脚本
- 图像到视频复合流程：先建立稳定的角色/场景参考图，再基于该图设计动作、运镜、连续性和声音

### 核心能力

- 根据任务自动分流到图像、视频或图像到视频复合流程
- 从参考图提取角色身份、脸部、发型、服装、配饰、道具、色彩和空间关系
- 使用 V6 的任务分类、正向操作指令、填空、滑块、结构锚定和精简负面约束
- 按精确时间码拆分视频镜头，描述景别、视角、动作、表情、运镜、转场和连续性
- 设计 2D 动画、二次元插画 PV、赛璐璐、材质、色彩、光照、视差和运动节奏
- 设计环境音、动作拟音、冲击音、转场音和包含 BPM 的非画面内音乐
- 保持图像阶段和视频阶段的角色设计一致，不复制参考图中的水印、文字、边框或无关背景

### 使用方式

将本仓库作为 Codex skill 安装到本地 skills 目录，然后直接提出图像或视频提示词需求。例如：

> 根据这张角色参考图，写一段 15 秒、16:9、二次元插画 PV 风格的图生视频提示词。角色是一位可爱的蓝发鲸鱼拟人萝莉，展示人物形象并在结尾定格。

也可以提出复合任务：

> 先根据角色设定生成一张统一的角色参考图，再基于这张图写一段 15 秒图生视频提示词。

当用户要求“写生图提示词”“优化修图提示词”“写视频生成提示词”“做图生视频提示词”或类似任务时，skill 会自动选择对应分支。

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

图像任务根据复杂度选择 V6 的 JSON、JSON+滑块、`//` 注释行或纯文本段落式格式。复合任务分为：

```text
image_generation_prompt:

image_to_video_prompt:
```

### 文件结构

```text
SKILL.md                         # 总路由、共享规则、视频流程和复合流程
references/image-prompt-v6.md   # V6 图像提示词完整规则
references/workflow.md          # 图像到视频的阶段交接规则
agents/openai.yaml              # Codex skill 界面信息
```

### 安装

```bash
git clone https://github.com/Syking-of-Sky/ai-video-prompt-director.git \
  ~/.codex/skills/ai-video-prompt-director
```

如果目标目录已经存在，可以更新 `SKILL.md`、`references/` 和 `agents/openai.yaml`。

## English

`ai-video-prompt-director` is a unified AI visual prompt skill combining image prompting, image editing, and video-generation workflows.

### Capabilities

- Route requests to image, video, or image-to-video composite workflows
- Apply the V6 image prompt framework for generation, editing, restoration, enhancement, compositing, and effects
- Define subject identity, appearance, costume, accessories, props, personality, and reference-image roles
- Break videos into time-coded shots with actions, expression changes, camera movement, transitions, and continuity
- Design 2D anime illustration, cel animation, color, lighting, materials, parallax, motion rhythm, ambience, Foley, and music
- Preserve the image anchor across image-to-video handoff without inheriting watermarks, labels, borders, or unrelated background details

### Usage

Install this repository as a Codex skill and ask for an image prompt, video prompt, or both. For example:

> Based on this character reference image, write a 15-second 16:9 anime illustration character PV prompt. The subject is a cute blue-haired whale humanoid girl; showcase her design and end on a held pose.

For a two-stage request:

> First create a consistent character reference image prompt, then write a 15-second image-to-video prompt based on that image.

### Installation

```bash
git clone https://github.com/Syking-of-Sky/ai-video-prompt-director.git \
  ~/.codex/skills/ai-video-prompt-director
```

## License

No license file has been added yet. Add a license before redistributing the repository.
