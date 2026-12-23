# spec-reviewer

[English](./README.md)

一个按需使用的 Spec 需求质量与验收审查 Skill。识别容易造成返工的歧义、验收缺口和需求追溯问题，并给出有证据的修改建议。它不是工作流门禁。

## 使用

在需要时主动提出，例如：

- 「评审 `docs/spec.md`，并给出评分。」
- 「快速审查这个设计文档，指出最大的风险。」
- 「只审查这份 PRD 的验收标准。」

完整评审采用可编辑的[百分制评分细则](./rubric.md)。局部评审不输出整体评分，除非你要求完整评审。每项问题包含严重程度、证据、影响和修改建议或待确认的问题。评分仅是启发式判断，并非经过校准的测量指标。

## 与 Superpowers 配合

Superpowers v7.1.0 已为完整项目提供 [Builder Check](https://github.com/obra/superpowers/blob/v7.1.0/skills/brainstorming/builder-check-prompt.md)。本 Skill 补充的是需求质量与验收审查，不重复承担计划或代码实施审查。

只有明确提出评审需求时才使用。创建、修改或批准 Spec 不再触发；不会阻塞 writing-plans、替代原有审批流程或自行改写 Spec。

## 安装（Claude Code）

```bash
git clone https://github.com/yanlinyi101/spec-reviewer-skill.git
mkdir -p ~/.claude/skills/spec-reviewer
cp spec-reviewer-skill/{SKILL.md,rubric.md} ~/.claude/skills/spec-reviewer/
```

升级时替换这两个运行文件即可。如果自定义工作流仍规定强制评审或引用旧 Prompt、模板，请同步删除；旧资源不再被使用。其他兼容 Agent Skill 的客户端可根据其安装方式加载这两个文件。

## 文件

- [SKILL.md](./SKILL.md)：触发条件、审查流程、报告格式。
- [rubric.md](./rubric.md)：评分权重与评级阈值的唯一来源。
- [中文示例](./examples/zh-CN/example.md)：示例评审与回归场景，不参与运行时加载。

评审结论是建议，修改和推进由你决定。
