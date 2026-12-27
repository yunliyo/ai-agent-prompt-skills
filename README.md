<div align="center">

# AI Agent Prompt & Skills

**自用的 AI 提示词与 Agent 技能集合 —— 把经过验证的写作方法论，沉淀为可复用的 `SKILL.md` 技能。**

面向诗词创作、技术写作、社媒创作与公文写作，开箱即用，持续打磨。

<p>
  <a href="https://github.com/yunliyo/ai-agent-prompt&skills/stargazers">
    <img src="https://img.shields.io/github/stars/yunliyo/ai-agent-prompt&skills?style=flat-square&logo=github&label=Stars" alt="GitHub Stars">
  </a>
  <a href="https://github.com/yunliyo/ai-agent-prompt&skills/forks">
    <img src="https://img.shields.io/github/forks/yunliyo/ai-agent-prompt&skills?style=flat-square&logo=github&label=Forks" alt="GitHub Forks">
  </a>
  <a href="https://github.com/yunliyo/ai-agent-prompt&skills/issues">
    <img src="https://img.shields.io/github/issues/yunliyo/ai-agent-prompt&skills?style=flat-square&logo=github&label=Issues" alt="GitHub Issues">
  </a>
  <a href="https://github.com/yunliyo/ai-agent-prompt&skills/commits/main">
    <img src="https://img.shields.io/github/last-commit/yunliyo/ai-agent-prompt&skills?style=flat-square&logo=git&label=Last%20Commit" alt="GitHub Last Commit">
  </a>
  <a href="https://github.com/yunliyo/ai-agent-prompt&skills/actions/workflows/validate.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/yunliyo/ai-agent-prompt&skills/validate.yml?branch=main&style=flat-square&logo=githubactions&label=CI" alt="CI Status">
  </a>
</p>

<p>
  <a href="https://www.npmjs.com/package/ai-agent-prompt&skills">
    <img src="https://img.shields.io/npm/v/ai-agent-prompt&skills?style=flat-square&logo=npm&label=npm" alt="npm Version">
  </a>
  <a href="https://www.npmjs.com/package/ai-agent-prompt&skills">
    <img src="https://img.shields.io/npm/dm/ai-agent-prompt&skills?style=flat-square&logo=npm&label=Downloads" alt="npm Downloads">
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-Apache--2.0-yellow?style=flat-square" alt="Apache-2.0 License">
  </a>
  <a href="./LICENCE-CC-BY-NC-SA">
    <img src="https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey?style=flat-square" alt="CC BY-NC-SA 4.0 License">
  </a>
  <a href="#技能结构与设计">
    <img src="https://img.shields.io/badge/Agent%20Skills-SKILL.md-6E56CF?style=flat-square" alt="Agent Skills">
  </a>
  <a href="./CONTRIBUTING.md">
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome">
  </a>
</p>

[项目简介](#项目简介) · [技能一览](#技能一览) · [快速开始](#快速开始) · [技能结构](#技能结构与设计) · [路线图](#路线图) · [参与贡献](#参与贡献) · [开源许可](#开源许可)

</div>

---

## 项目简介

**AI Agent Prompt & Skills** 是一个持续维护的 AI 提示词与 Agent 技能仓库。它记录了我在日常写作与内容生产中反复验证、不断迭代的工作流，并将其整理为结构化、可版本化、易于复用的 Agent Skills。

每个技能都是一个独立目录，以 `SKILL.md` 为入口，配套 `references/`、`assets/` 与 `scripts/`。它既可以被支持 Agent Skills 的工具直接加载，也可以作为普通提示词模板，复制到任意大模型中对话使用。

### 特性亮点

- **场景驱动**：围绕真实写作场景沉淀方法论，而不是堆砌零散提示词。
- **统一规范**：所有技能遵循一致的目录结构与文档格式，降低学习与迁移成本。
- **渐进式披露**：入口文件只保留核心流程与约束，细节按需加载，节省上下文窗口。
- **开箱即用**：通过 npm 获取版本化技能包，或直接克隆仓库复制所需技能。
- **开放协作**：欢迎提交新技能、优化现有提示词、补充真实使用案例。

## 技能一览

| 技能 | 目录 | 核心能力 | 典型场景 |
| --- | --- | --- | --- |
| 诗词创作 | [`poem-creation`](./poem-creation/) | 格律校验、意象经营、风格仿写与润色 | 绝句、律诗、词牌、现代诗 |
| 技术写作 | [`technical-writing`](./technical-writing/) | 面向开发者的结构化技术写作方法 | README、架构文档、API 文档、技术博客 |
| 社媒创作 | [`social-media-creation`](./social-media-creation/) | 适配平台语气、节奏与传播目标 | 小红书、微博、公众号、短视频脚本 |
| 公文写作 | [`official-writing`](./official-writing/) | 规范、得体、结构化的中文公文写作 | 通知、请示、报告、总结、讲话稿 |

## 快速开始

### 1. 通过 npm 安装

```bash
npm install ai-agent-prompt&skills
```

安装完成后，所有技能位于 `node_modules/ai-agent-prompt&skills/`。将需要的技能目录复制到你的 Agent 技能目录即可，例如 Claude Code：

```bash
mkdir -p .claude/skills
cp -r node_modules/ai-agent-prompt&skills/poem-creation .claude/skills/
```

其他支持 Agent Skills 的工具，请按照对应工具的官方文档放置技能目录。Windows PowerShell 可使用 `Copy-Item -Recurse` 完成复制。

也可以直接打开对应目录的 `SKILL.md`，将其中的提示词粘贴到任意大模型对话中复用。

### 2. 克隆仓库

```bash
git clone https://github.com/yunliyo/ai-agent-prompt&skills.git
cd ai-agent-prompt&skills
```

按需复制技能目录，或直接阅读各技能的 `SKILL.md`。

### 3. 使用示例

```text
请使用 poem-creation 技能，以「秋夜思乡」为主题创作一首七言绝句，并附上格律与意象说明。
```

```text
请使用 technical-writing 技能，把下面的功能说明整理成 README 的「功能特性」章节：……
```

## 技能结构与设计

每个技能遵循统一的目录约定：

```text
ai-agent-prompt&skills/
├── .github/                  # Issue / PR 模板与 GitHub Actions
├── official-writing/         # 公文写作技能
├── poem-creation/            # 诗词创作技能
├── social-media-creation/    # 社媒创作技能
├── technical-writing/        # 技术写作技能
├── CHANGELOG.md              # 版本更新记录
├── CODE_OF_CONDUCT.md        # 行为准则
├── CONTRIBUTING.md           # 贡献指南
├── LICENSE                   # Apache License 2.0
├── LICENCE-CC-BY-NC-SA       # CC BY-NC-SA 4.0
├── SECURITY.md               # 安全策略
├── package.json              # npm 包元数据
└── README.md
```

单个技能的内部结构：

| 文件 / 目录 | 说明 |
| --- | --- |
| `SKILL.md` | 技能入口，包含 YAML 元信息（`name`、`description`）、目标、工作流、输出规范与边界。 |
| `README.md` | 面向人的技能说明：适用场景、使用示例与注意事项。 |
| `references/` | 深入参考资料、风格指南、领域知识与检查清单。 |
| `assets/` | 可复用的模板、示例、图片等静态素材。 |
| `scripts/` | 可选的辅助脚本，用于格式校验、批量处理等增强能力。 |

这种「入口精简、按需引用」的组织方式符合 Agent Skills 的渐进式披露理念：模型只在需要时读取详细资料，避免一次性占用过多上下文。

## 路线图

- [x] 初始化项目结构与双许可协议
- [x] 配置 npm 包元数据、自动校验与发布工作流
- [x] 建立贡献指南、行为准则与安全策略
- [x] 完善 `poem-creation` 诗词创作技能
- [ ] 完善 `technical-writing` 技术写作技能
- [ ] 完善 `social-media-creation` 社媒创作技能
- [ ] 完善 `official-writing` 公文写作技能
- [ ] 提供技能使用示例与效果对比
- [ ] 新增更多高频场景技能（如代码评审、学习辅导、简历优化等）

## 参与贡献

欢迎任何形式的贡献，包括但不限于：

- 提出新技能或改进建议（[提交 Issue](https://github.com/yunliyo/ai-agent-prompt&skills/issues/new/choose)）
- 完善现有技能的提示词、示例与参考资料
- 修正文档错误、优化表达
- 分享真实使用案例与效果反馈

在开始之前，请阅读 [贡献指南](./CONTRIBUTING.md)，并遵守 [行为准则](./CODE_OF_CONDUCT.md)。如发现安全问题，请按照 [安全策略](./SECURITY.md) 私下报告，不要公开提交 Issue。

如果你喜欢这个项目，欢迎点亮 Star，或把它分享给需要的朋友。

## 开源许可

本项目采用双许可模式：

| 内容 | 许可协议 | 说明 |
| --- | --- | --- |
| 代码与可执行脚本 | [Apache License 2.0](./LICENSE) | 允许自由使用、修改与分发，需保留版权与许可声明。 |
| 提示词、技能文档与其他原创内容 | [CC BY-NC-SA 4.0](./LICENCE-CC-BY-NC-SA) | 允许署名、非商业性使用与相同方式共享。 |

如需商业授权或有其他疑问，欢迎联系作者。引用或转载请注明出处并附带许可链接。

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=yunliyo/ai-agent-prompt&skills&type=Date)](https://star-history.com/#yunliyo/ai-agent-prompt&skills&Date)

<div align="center">
  <sub>由 <a href="https://github.com/yunliyo">yunliyo</a> 与贡献者共同维护。</sub>
</div>
