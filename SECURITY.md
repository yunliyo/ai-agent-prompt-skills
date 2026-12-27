# 安全策略

## 支持的版本

| 版本 | 支持状态 |
| --- | --- |
| 1.x | 支持 |
| < 1.0 | 不再支持 |

## 报告漏洞

请不要通过公开 Issue 报告安全漏洞。请使用以下任一方式私下报告：

1. 通过 GitHub 的 [Security Advisories](https://github.com/yunliyo/ai-agent-prompt&skills/security/advisories/new) 提交私密报告；
2. 发送邮件至 [yunliyo777@gmail.com](mailto:yunliyo777@gmail.com)，主题请注明 `[SECURITY] ai-agent-prompt&skills`。

报告中请尽量包含：

- 问题描述与受影响的文件或技能；
- 复现步骤、示例输入或 PoC；
- 潜在影响与攻击场景；
- 如有可能，请提供修复建议。

我们会在 48 小时内确认收到报告，并在评估后尽快发布修复。修复发布后，我们会在 `CHANGELOG.md` 中致谢报告者（除非你希望匿名）。

## 安全提示

本仓库的技能可能包含提示词、参考文档与可选脚本：

- 运行 `scripts/` 中的任何脚本前，请先审阅其内容，不要在不信任的环境中执行未经验证的脚本。
- 提示词内容同样可能受到 Prompt Injection 影响，请对关键输出保持必要的人工复核。
- 从第三方渠道获取的技能副本可能被篡改，建议优先通过本仓库或 npm 官方包获取。
