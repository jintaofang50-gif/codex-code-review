# Codex Code Review

通过设计讨论推动代码审查：先看懂程序如何运行，再澄清会改变方案的条件，比较具体改法，并用匹配的证据验证结论。

本仓库的说明、结构和示例均重新编写。内容包括一个静态 Codex Skill 和一份合并的工程与爬虫实践指南，不包含原插件包、原章节笔记或企业内部配置。

## 安装

```sh
codex plugin marketplace add jintaofang50-gif/codex-code-review --ref main
codex plugin add code-review@codex-code-review
```

需要支持 `codex plugin` 的 Codex 版本。若已安装其他来源的同名插件，先选择本次要使用的来源，避免重复启用。

## 使用

在启用了插件的新会话中，指定审查对象：

```text
使用 $code-review 审查这个导入模块。重点讨论部分失败和重复提交时的行为。
```

审查会结合代码提出有依据的设计问题，说明候选方案的收益与成本。默认进行审查和讨论；实际修改、提交或发布依据当前任务已有授权执行。

## 文件

- [Skill 入口](skills/code-review/SKILL.md)：审查行为与交互方式。
- [设计判断视角](skills/code-review/references/decision-lenses.md)：规则归属、状态、契约、证据和改变成本。
- [自拟案例](skills/code-review/references/worked-examples.md)：缩略图任务与表格导入。
- [工程与爬虫实践指南](DEVELOPMENT_STANDARDS.md)：把两类规范的方法合并为一个可查阅文档。

插件无需运行服务，也没有第三方运行依赖。实践指南是阅读材料，不会额外安装其他 Skill。
