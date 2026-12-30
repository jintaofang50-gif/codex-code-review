# Codex Code Review

AI 协作开发中的代码审查方法与 Agent 约束，封装为 Codex Skill。

## 背景

AI 协作开发需要同时管理代码生成效率、理解成本和维护风险。CR 要确认需求是否清楚、方案是否合理、实现是否守住边界，以及验收能否证明预期行为。

审查中的 trade-off 包括正确性、交付速度、实现复杂度和长期维护成本。审查意见需要经过事实核对，替代方案也需要计算代价；有依据地接受当前实现，同样是有效的审查结果。

## 方法

1. **需求与验收前置**：实现前明确目标、边界和成功条件。
2. **上下文按需组织**：维护架构、接口和约束的事实来源，读取当前问题需要的材料。
3. **可验证约束交给机制**：格式、类型、测试和 CI 承担确定性检查，人工评审聚焦方案取舍、业务边界和架构影响。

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
