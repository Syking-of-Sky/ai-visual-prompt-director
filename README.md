# AI Video Prompt Director

中文 | [English](#english)

## 中文介绍

`ai-video-prompt-director` 是一个面向 AI 视频生成的结构化提示词 skill。
它将角色设定、参考图、视觉风格和故事想法，转换为可直接用于视频生成模型的完整制作提示词。

适用于：

- 商业广告
- 角色 PV
- 动画短片
- 游戏宣传片
- 高速视觉宣传片
- 舒缓叙事片

### 核心能力

- 定义角色身份、外观、服装、配件、道具和参考图来源
- 分析必须保持一致的角色特征与设计关系
- 按精确时间码拆分连续镜头
- 描述景别、视角、动作、表情、摄像机运动和转场
- 设计画面媒介、色彩、光照、材质和运动节奏
- 设计环境音、动作音、UI 音、冲击音和转场音
- 设计包含 BPM、乐器和剪辑同步关系的非画面内音乐
- 控制角色连续性、物理惯性、遮挡关系和最终视觉落点
- 生成精简且有效的负面约束

### 标准输出结构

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

### 使用方式

将本仓库作为 Codex skill 安装到本地 skills 目录，然后直接提出视频提示词需求。例如：

> 根据这张角色参考图，写一段 15 秒、9:16、日式 2D 动画角色 PV 提示词。角色在雨夜街道中拔刀，最后定格在霓虹灯下。

当用户要求“写视频生成提示词”“扩写视频提示词”“优化视频提示词”或类似任务时，skill 会自动参与处理。

### 安装

```bash
git clone https://github.com/Syking-of-Sky/ai-video-prompt-director.git \
  ~/.codex/skills/ai-video-prompt-director
```

如果目标目录已存在，可以手动复制 `SKILL.md` 和 `agents/openai.yaml` 到对应的 skill 目录。

## English

`ai-video-prompt-director` is a structured prompt-writing skill for AI video generation.
It transforms character settings, reference images, visual direction, and story ideas into complete production prompts that can be used directly with video-generation models.

### Best For

- Commercial advertisements
- Character PVs and trailers
- Animated short films
- Game promotional videos
- Fast-paced visual promos
- Calm narrative sequences

### Core Capabilities

- Define subject identity, appearance, costume, accessories, props, personality, and reference-image roles
- Analyze character and design traits that must remain consistent
- Break the video into chronological shots with precise timecodes
- Specify shot size, viewpoint, subject action, expression changes, camera movement, and transitions
- Define the visual medium, animation type, color system, lighting, materials, and motion rhythm
- Design ambience, Foley, UI sounds, impacts, transition sounds, and final freeze-frame audio
- Design non-diegetic music with BPM, instrumentation, energy changes, and edit synchronization
- Preserve identity, costume, props, physics, occlusion, spatial relationships, and the final visual landing
- Produce concise and useful negative constraints

### Standard Output Schema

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

### Usage

Install this repository as a Codex skill, then ask for a video-generation prompt. For example:

> Based on this character reference image, write a 15-second 9:16 Japanese 2D animated character PV prompt. The character draws a sword on a rainy night street and ends in a freeze frame under neon lights.

The skill is intended to activate for requests such as “write a video-generation prompt,” “expand this video prompt,” or “optimize this video prompt.”

### Installation

```bash
git clone https://github.com/Syking-of-Sky/ai-video-prompt-director.git \
  ~/.codex/skills/ai-video-prompt-director
```

If the target directory already exists, copy `SKILL.md` and `agents/openai.yaml` into the corresponding skill directory.

## License

No license file has been added yet. Add a license before redistributing the repository.
