# 贡献指南

感谢你愿意为 **AI Agent Prompt & Skills** 做贡献！无论是新增技能、优化提示词、补充示例，还是修正文档中的错别字，对我们来说都非常有价值。

在参与之前，请先阅读本指南与 [行为准则](./CODE_OF_CONDUCT.md)。

## 你可以如何贡献

- **新增技能**：为你熟悉的高频场景设计一套结构完整、可复用的 Agent Skill。
- **完善现有技能**：改进提示词流程、补充边界条件、增加示例与参考资料。
- **改进文档**：修正错误、优化表达、补充使用说明与最佳实践。
- **分享反馈**：提交 Issue 反馈问题，或分享真实使用案例与效果对比。

## 开发前准备

1. Fork 并克隆仓库：

   ```bash
   git clone https://github.com/<your-name>/ai-agent-prompt&skills.git
   cd ai-agent-prompt&skills
   ```

2. 创建独立分支：

   ```bash
   git switch -c feat/<skill-name>
   # 或
   git switch -c fix/<issue-summary>
   ```

3. 完成修改后，运行打包检查，确认 npm 包内容符合预期：

   ```bash
   npm run check
   ```

## 新增或修改技能

### 目录结构

每个技能使用独立目录，并遵循统一结构：

```text
<skill-name>/
├── SKILL.md          # 必需：技能入口与核心工作流
├── README.md         # 必需：面向人的技能说明与示例
├── assets/           # 可选：模板、示例、图片等静态素材
├── references/       # 可选：参考资料、风格指南与检查清单
└── scripts/          # 可选：辅助脚本
```

### 命名约定

- 技能目录使用小写 `kebab-case`，例如 `poem-creation`、`technical-writing`。
- `SKILL.md` 顶部使用 YAML frontmatter，至少包含 `name` 与 `description`：

  ```yaml
  ---
  name: poem-creation
  description: 用于古体诗、近体诗与词牌创作的格律、意象与风格控制。当用户需要写诗、改诗或分析诗词格律时使用。
  ---
  ```

- `name` 仅使用小写字母、数字与连字符，建议不超过 64 个字符；`description` 用简洁的文字说明「做什么」与「何时使用」，建议不超过 1024 个字符。

### 内容质量要求

- **目标明确**：说清楚技能解决什么问题、适用于哪些场景、不适用于哪些场景。
- **流程可执行**：给出清晰的步骤、输入要求与输出格式，避免空泛描述。
- **按需引用**：`SKILL.md` 保持精简，详细资料放入 `references/` 并在需要时引用。
- **以例服人**：至少在 `README.md` 中提供一个真实示例与预期输出。
- **尊重版权**：不要提交未获授权的受版权保护内容、个人隐私信息或密钥凭证。

## 提交规范

提交信息请遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/v1.0.0/) 规范：

```text
<type>(<scope>): <subject>
```

常见类型：

| 类型 | 说明 |
| --- | --- |
| `feat` | 新增技能或功能 |
| `fix` | 修正提示词、文档或配置问题 |
| `docs` | 仅文档变更 |
| `refactor` | 不改变功能目标的结构调整 |
| `chore` | 工程配置、依赖或元数据变更 |

示例：

```text
feat(poem-creation): 新增七言绝句格律校验流程
docs: 补充 npm 安装与复制技能目录说明
fix(social-media-creation): 修正平台语气适用条件
```

## Pull Request 流程

1. 确认分支基于最新的 `main`。
2. 填写 PR 模板，说明变更内容、动机与验证方式。
3. 如涉及提示词或技能流程调整，请附上修改前后的示例输出或对比说明。
4. 确保 `npm run check` 通过，且未包含无关文件或敏感信息。
5. 等待维护者 Review，并根据反馈进行调整。

## 维护者发布流程

1. 更新 `CHANGELOG.md`，记录本次变更。
2. 更新版本号并创建对应标签：

   ```bash
   npm version patch --no-git-tag-version
   git tag v<version>
   git push origin main --tags
   ```

3. 在 GitHub 创建 Release 并发布；仓库已配置 `.github/workflows/publish.yml`，将通过 `NPM_TOKEN` 自动发布到 npm。
4. 首次发布前，请在仓库的 **Settings → Secrets and variables → Actions** 中配置具有发布权限的 `NPM_TOKEN`。

## 许可

向本仓库提交贡献，即表示你同意你的贡献按照本项目的双许可协议发布：

- 代码与可执行脚本：Apache License 2.0
- 提示词、技能文档与其他原创内容：CC BY-NC-SA 4.0

感谢你的贡献！
