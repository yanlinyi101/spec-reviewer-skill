# spec-reviewer — Claude Code Skill

[English](./README.md)

一个 Claude Code Skill，在你动笔写实现计划之前，先对 SDD 规格文档进行 **100 分制评审**，从 7 个维度打分，并给出有原文引用支撑的具体修改建议。

---

## 它能做什么

读取你的 spec 文件，套用[可自定义的评分细则](./rubric.md)，生成一份结构化报告：

- **分维度得分** — 7 个 SDD 质量维度各自打分
- **问题清单** — 每条扣分都锚定 spec 中的原文引用，绝不凭空指责
- **Top 3 优先级** — 按"能挽回的分数 × 修复难度"排序
- **结论** — 直接告诉你：可以进入规划阶段、先按建议修订、还是重写

这是一个**软质量门禁**：Claude 给出报告，你来决定下一步。

---

## 在 Superpowers 工作流中的位置

`spec-reviewer` 专为插入 [Superpowers](https://agentskills.io) 技能链设计，作为写完 spec、进入实现计划之前的必经环节：

```
superpowers:brainstorming
        ↓
  生成 docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md
        ↓
spec-reviewer          ← 本 Skill
  对 spec 打分，输出报告
        ↓
superpowers:writing-plans
        ↓
superpowers:executing-plans
```

以下情况会自动触发：

- 对话中刚写完或修改了 spec 文件（尤其是 `docs/superpowers/specs/` 下的文件）
- 说出 "review my spec" / "评审一下 spec" / "给 spec 打分" / "score my design doc" 等

---

## 7 个评分维度

| # | 维度 | 满分 | 要点 |
|---|---|---:|---|
| 1 | 可测试性 | 20 | 成功标准能否被自动化验证 |
| 2 | 边界完整性 | 20 | Non-Goals / 输入输出范围 / 边界情况是否覆盖 |
| 3 | 问题导向 | 15 | "为什么"是否清晰，是否有用户故事和场景 |
| 4 | 粒度适当性 | 15 | 是否避免实现细节，换技术栈仍然有效 |
| 5 | 原子性 | 15 | 是否对应独立可验证的交付物，无隐式依赖 |
| 6 | 同步稳定性 | 10 | 是否标注 owner / 版本 / 更新机制 |
| 7 | 完整信息结构 | 5 | 是否包含 SDD 六要素 |

权重可直接编辑 `rubric.md`，Skill 每次执行都会重读。

**评级阈值：** A ≥ 90 · B ≥ 75 · C ≥ 60 · D < 60

---

## 安装

```bash
git clone https://github.com/yanlinyi101/spec-reviewer-skill.git
cp -r spec-reviewer-skill ~/.claude/skills/spec-reviewer
```

Claude Code 会自动加载 `~/.claude/skills/` 下的所有 Skill，无需额外配置。

---

## 文件结构

```
spec-reviewer/
  SKILL.md                          # Skill 定义，由 Claude Code 自动加载
  README.md                         # 英文说明
  README.zh-CN.md                   # 本文件（中文说明）
  rubric.md                         # 分维度评分细则（可编辑权重）
  examples/
    en/example.md                   # 完整英文示例报告
    zh-CN/example.md                # 完整中文示例报告
  templates/
    en/output_template.md           # 英文报告模板
    zh-CN/output_template.md        # 中文报告模板
  prompts/
    system.md                       # 评分规则、铁律、常见错误
    language_policy.md              # 输出语言检测规则
    workflow.md                     # 执行流程与 spec 定位逻辑
```

---

## 核心原则

- **有据可查** — 每条扣分必须引用 spec 原文，不发表无根据的意见
- **评 WHAT，不评 HOW** — 惩罚 spec 里泄露的实现细节，而非缺少技术选型
- **软门禁** — 结论是建议，不是阻塞
- **可操作** — 每条问题都附带可直接复制粘贴的改写示例
- **权重可调** — 编辑 `rubric.md` 即可调整各维度权重
