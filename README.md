# Codex Code Review

AI 协作开发中的代码审查方法与 Agent 约束，封装为 Codex Skill。

## 背景

摘引自团队文档《AI时代代码开发规范 (1)》：

> 我们一定是在用代码掌控率，换开发效率。

> 所以 AI 时代的经验值，不再体现在你能写出多少代码，而体现在三件事：能不能把模糊的需求问清楚、能不能判断 AI 给的方案对不对、能不能设计出不靠人逐行看也能卡住错误的机制。

原文提出三条对策：

1. **先把需求做确定，再让它写。**
2. **把上下文当预算来经营，文档就是那份预算。**
3. **把审视从「人看代码」改成「机制卡代码」。**

## Agent 审查约束

- **上下文**：读取变更、入口、调用方和接口契约，确认真实运行条件。
- **设计讨论**：对影响方案的歧义提问，说明不同选择的后果，等待关键回答。
- **问题核实**：检查触发路径、已有保护和反例，区分缺陷、条件性风险与设计偏好。
- **工程取舍**：比较具体改法、收益和维护成本；允许有依据地保留实现，避免迎合评论而扩大修改。
- **验证**：交代实际执行的检查、适用范围和未验证条件，区分自检与独立复审。
- **行动范围**：修改、提交和发布遵循当前任务授权。

完整规则见 [SKILL.md](skills/code-review/SKILL.md)。本仓库提供 Skill 文本约束；独立复审通过单独上下文组织，Hooks、测试和 CI 由接入项目提供。

## 项目文件

| 文件 | 内容 |
| --- | --- |
| [审查 Skill](skills/code-review/SKILL.md) | 审查流程、设计讨论、取舍与验证规则 |
| [设计判断](skills/code-review/references/decision-lenses.md) | 职责、状态、契约、证据与成本 |
| [案例](skills/code-review/references/worked-examples.md) | 缩略图任务、表格导入的自拟讨论案例 |
| [工程与爬虫实践指南](DEVELOPMENT_STANDARDS.md) | 合并后的开发规范与数据管道方法 |

## 安装

需要支持 `codex plugin` 的 Codex 版本：

```sh
codex plugin marketplace add jintaofang50-gif/codex-code-review --ref main
codex plugin add code-review@codex-code-review
```

已安装其他来源的同名插件时，选择一个来源启用。安装后新建会话：

```text
使用 $code-review 审查这个模块，重点检查重复提交和部分失败。
```
