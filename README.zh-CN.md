# AI Headshot Generator Skill

[English](./README.md) | 简体中文 | [日本語](./README.ja.md)

> 👉 也看看 [Photo to Anime Skill](https://github.com/beatra-ai/photo-to-anime-skill)

把一张日常自拍变成专业形象照，换上新背景、职业着装和影棚光效，适用于职场社交主页、简历、公司官网和社交媒体，在 Claude Code、Cursor、Codex、Windsurf、Cline 或 OpenClaw 里直接完成。

> [!IMPORTANT]
> 生成需要 [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-headshot-generator-skill) 账号并消耗积分，安装本身不收费。

| 问题 | 回答 |
| --- | --- |
| **能做什么** | 将一张日常自拍转化为影棚级专业形象照，搭配全新背景、职业着装和影棚光效，适用于 LinkedIn、简历、公司官网和社交媒体。 |
| **底层模型** | Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Gemini Nano Banana 3 |
| **运行要求** | Python 3.10+，以及能加载 `SKILL.md` 的 Agent |
| **费用** | 安装免费。每次生成消耗 Beatra 账号积分，只有你明确要求这次生成或批准确认卡后才会付费。 |
| **支持的 Agent** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="一位虚构女性在咖啡馆的随手自拍（这张自拍本身也是为演示 AI 生成的），与据此生成的正装职业照和创业公司风格职业照并排，面部与发型保持一致。由 Beatra AI 生成。"></p>

*一位虚构女性在咖啡馆的随手自拍（这张自拍本身也是为演示 AI 生成的），与据此生成的正装职业照和创业公司风格职业照并排，面部与发型保持一致。由 Beatra AI 生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`ai-headshot-studio`](skills/ai-headshot-studio) | [SKILL.md](skills/ai-headshot-studio/SKILL.md) | 0.2.8 |

本仓库由 [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/ai-headshot-studio) 自动发布，问题请到那里反馈。

该 Skill 也常被称为 `ai-headshot-generator`（安装名为 `ai-headshot-studio`）。

## 安装

使用 [`skills`](https://skills.sh) CLI：

```bash
npx skills add beatra-ai/ai-headshot-generator-skill
```

作为 Claude Code 插件：

```bash
claude plugin marketplace add beatra-ai/ai-headshot-generator-skill
claude plugin install ai-headshot-studio@ai-headshot-generator-skill
```

作为 Codex 插件：

```bash
codex plugin marketplace add beatra-ai/ai-headshot-generator-skill
codex plugin add ai-headshot-studio@ai-headshot-generator-skill
```

作为 GitHub Copilot CLI 插件：

```bash
copilot plugin marketplace add beatra-ai/ai-headshot-generator-skill
copilot plugin install ai-headshot-studio@ai-headshot-generator-skill
```

作为 Gemini CLI 扩展：

```bash
gemini extensions install https://github.com/beatra-ai/ai-headshot-generator-skill
```

作为 Antigravity CLI 插件：

```bash
agy plugin install https://github.com/beatra-ai/ai-headshot-generator-skill
```

使用 GitHub CLI：

```bash
gh skill install beatra-ai/ai-headshot-generator-skill ai-headshot-studio
```

也可以克隆本仓库，把 `skills/ai-headshot-studio` 复制到 `~/.claude/skills/`（Claude Code）、`~/.cursor/skills/`（Cursor）、`~/.agents/skills/`（Codex）、`~/.codeium/windsurf/skills/`（Windsurf）、`~/.cline/skills/`（Cline）或 `~/.openclaw/skills/`（OpenClaw）。

或者把下面这段话发给你的 Agent：

```text
从 https://github.com/beatra-ai/ai-headshot-generator-skill 安装 ai-headshot-studio skill（目录 skills/ai-headshot-studio），然后按它的 SKILL.md 连接我的 Beatra 账号。
```

干净环境实测通过：Antigravity CLI (2026-11-09)。

## 输入与输出

| | 类型 | 格式 | 规格 |
| --- | --- | --- | --- |
| **输入** | 图片：日常自拍或人像照，可附一张背景参考图 | JPG、PNG、WEBP | — |
| **输出** | 图片：影棚级专业形象照 | PNG | 单次 1 张；2K；画幅 1:1、3:4、4:5 |

## 技术规格与输出限制

截至 2026-12-09。实时列表：https://docs.beatra.ai/zh/docs/models

- **上传** — 单个文件最大 100 MB；同时适用下方各模型的输入限制
- **图生图** — 11 个模型（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 10–20 MB；BMP、GIF、JPEG、PNG、TIFF、WEBP
- **图片编辑** — 8 个模型（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 10–20 MB；BMP、GIF、JPEG、PNG、TIFF、WEBP

## 为什么用 Beatra，而不是直接调用模型 API

- **一个账号用到本 skill 的全部模型** — 图生图 11；图片编辑 8（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Gemini Nano Banana 3）（截至 2026-12-09），一次 Beatra 登录即可使用，不必分别管理各家模型的 key。
- **花不花钱由你决定** — 只有你明确要求这次生成，或批准显示实时积分估算的确认卡后才会付费。
- **先策划，再生成** — skill 先帮你规划、指导和检查，再在 Beatra 上生成。
- **文件可以核验** — `skills/` 下的每个文件都与 cdn.beatra.ai 上的发布归档逐字节一致，每次推送前用 SHA-256 校验；另外只多一个 `install-source.json`，标明这份来自 GitHub。
- **更新由你掌控** — 不含自更新程序；用安装时的工具更新。
- **在你的 Agent 里运行** — Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw。

## 你能得到什么

- **按行业匹配风格** — 企业金融搭配西装和深色背景，科技公司搭配商务休闲和现代办公，医疗行业搭配白大褂和干净背景。形象照自动匹配你的行业视觉语言。
- **保持人物身份** — 人物的脸型、肤色、瞳色和发型在变换后依然清晰可辨，背景、着装和光效升级到影棚级别。
- **适配平台格式** — 方形 1:1 输出，面部居中以适配 LinkedIn 圆形裁剪，也可输出竖版用于简历和印刷——每个专业场景都能直接使用。

## 适用场景

- **企业金融形象照** — 西装革履，纯色深色或白色背景，经典影棚光效搭配自信沉稳的表情——适合高管主页和投资人材料。
- **科技创业人像** — 商务休闲着装，现代办公或柔和灰色背景，明亮自然光效搭配亲切表情——适合团队页面和路演材料。
- **学术医疗证件照** — 正式或临床着装，中性背景搭配均匀柔和光效——适合教师名录、科研主页和医疗平台展示。
- **创意行业人像** — 艺术造型搭配影棚背景、侧逆光和个性表达——适合设计师作品集和个人品牌形象。

## 常见问题

### 能把日常自拍变成 LinkedIn 形象照吗？

可以。上传自拍，选择企业或科技风格，工具会将其转化为精致的专业形象照——干净背景、职业着装和影棚光效，专为 LinkedIn 圆形裁剪优化。

### 形象照会参照我的哪些特征？

形象照以你的自拍为基础生成：脸型、肤色、瞳色和发型都参照自拍，背景、着装和光效是新做的。

### 能用指定的背景或办公场景吗？

可以。把自拍作为第一张图上传，背景参考作为第二张图，形象照就放在那个场景里。

### 能修改做好的形象照的光效或背景吗？

可以。上传这张形象照，说明要怎么调，比如提亮光效、平滑背景或均衡曝光，编辑只改这一处。

## 更新与安全

自 2026 年 10 月的版本起，本 skill 不再包含自更新程序：它只运行你安装的文件，从不自行替换。
请用安装时的工具更新——`npx skills update ai-headshot-studio` 或 `gh skill update ai-headshot-studio`。
详见 skill 内的 `references/updates-and-security.md`。

## 许可证

本仓库的 Skill 文件（`SKILL.md`、参考文档和脚本）与本 README 采用 [MIT-0](LICENSE) 许可：可自由使用、修改和再分发，包括商用，无需署名。

内容生成在 Beatra 云端完成，适用 [Beatra 服务条款](https://www.beatra.cn/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-headshot-generator-skill)。

## 相关链接

- Skill 详情页 — https://www.beatra.cn/skills/ai-headshot-studio?utm_source=github&utm_medium=flagship&utm_campaign=ai-headshot-generator-skill
- 官网 — https://www.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-headshot-generator-skill
- 文档 — https://docs.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-headshot-generator-skill
- 控制台 — https://console.beatra.cn
- 给 AI Agent 读的说明 — https://www.beatra.cn/llms.txt （索引）· https://www.beatra.cn/llms-full.txt （全部 skill 合成一个文件）

- 微信小程序 — 国内用户微信扫码使用

<img src="assets/beatra-mini-program-qr.jpg" alt="Beatra 微信小程序码" width="160">
