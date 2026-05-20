# Spec Quality Rubric (100 pts)

来源：根据《5人7天干完20人数周的活：Spec-Driven Development如何重新定义AI编程》（阿里技术，2026-05-09）提炼的 SDD 质量维度。

## Weights

可直接编辑下表调整权重；spec-reviewer 每次执行都会重读本文件。

| # | 维度 | 默认满分 | 当前满分 |
|---|---|---:|---:|
| 1 | 可测试性 (Testability) | 20 | 20 |
| 2 | 边界完整性 (Boundary Completeness) | 20 | 20 |
| 3 | 问题导向 (Problem Orientation) | 15 | 15 |
| 4 | 粒度适当性 (Right Granularity) | 15 | 15 |
| 5 | 原子性 (Atomicity) | 15 | 15 |
| 6 | 同步稳定性 (Sync Stability) | 10 | 10 |
| 7 | 完整信息结构 (Structural Completeness) | 5 | 5 |
| **合计** | | **100** | **100** |

> 修改"当前满分"列后，spec-reviewer 自动按新权重打分。请保证合计仍为 100，否则报告中的等级阈值会失真。

---

## 1. 可测试性 (Testability) — 20 pts

### 核心问题

1. 每个需求是否带有量化的成功指标 (e.g. P95 延迟 < 50ms，转化率 ≥ 3%)？
2. Acceptance Criteria 是否能写成自动化测试用例？
3. 是否避免了"快"、"美观"、"用户体验好"这类无法验证的形容词？
4. 是否标明了验证手段 (单元测试 / 集成测试 / 人工 demo / 监控指标)？

### 典型扣分模式

- 整篇 spec 只有"提升用户满意度"这种空洞目标 → 扣 8-15
- 有 Acceptance Criteria 但全是定性描述 → 扣 5-10
- 性能要求只写"系统应该足够快" → 扣 4-8

### 加分模式

- 关键路径都附带 metric + 阈值 + 测量方法
- 每条 Acceptance Criteria 都能直译为 `assert ...`

---

## 2. 边界完整性 (Boundary Completeness) — 20 pts

### 核心问题

1. 是否有明确的 **Non-Goals** 章节？
2. 输入 / 输出范围是否说清 (空输入、超大输入、非法输入怎么办)？
3. 异常路径与错误处理是否覆盖？
4. 是否列出已知约束 (兼容性、合规、性能上限)？
5. 是否说明当依赖系统不可用时的行为？

### 典型扣分模式

- 只写 happy path，对 error / empty / overflow 完全沉默 → 扣 8-15
- 没有 Non-Goals 章节，且其他地方也未说明边界 → 扣 5-10
- 提到"健壮性"但不定义 → 扣 3-6

### 加分模式

- 每个主要 use case 后跟 1-2 句 edge case 描述
- Non-Goals 写得具体到反面例子 ("本期不支持多租户隔离；多租户走 RFC-XXX")

---

## 3. 问题导向 (Problem Orientation) — 15 pts

### 核心问题

1. Problem Statement 是否说清"为什么现在做这件事"？
2. 是否包含至少一个具体的 User Story / 使用场景？
3. 现状 (Status Quo) 与目标状态 (Desired State) 是否对比清楚？
4. 是否有数据/事件支持立项 (e.g. 用户反馈数、故障次数)？

### 典型扣分模式

- 直接进入解决方案，跳过问题描述 → 扣 8-12
- "为了提升 XX" 之类的同义反复 → 扣 4-7
- 没有任何场景或角色 → 扣 3-6

### 加分模式

- 用 1 个真实的 user pain point 串起整个 motivation
- 引用了具体数据 / ticket / incident

---

## 4. 粒度适当性 (Right Granularity) — 15 pts

### 核心问题

1. 是否混入了 HOW (具体技术选型、数据结构、算法、库)？
2. 把 spec 中的实现细节抹掉，需求是否仍然完整可读？
3. 是否过度规格化成了伪代码 / 类图 / 表结构？
4. 是否反过来又过于抽象，连"做什么"都看不出来？

### 典型扣分模式

- 出现具体框架/库/服务名作为需求一部分 ("使用 Redis ZSET 排序") → 扣 4-8
- 写出 SQL / 类定义 / 接口签名 → 扣 5-10
- 只有一句话需求，缺少必要细节 → 扣 4-8

### 加分模式

- 用"系统应能…"、"用户能…"、"接口需提供…"这种 capability 描述
- 即使把 spec 给一个不同技术栈的团队，也能照做

---

## 5. 原子性 (Atomicity) — 15 pts

### 核心问题

1. 这份 spec 是否对应一个独立的、可单独验收的交付物？
2. 是否打包了多个本应拆分的特性？
3. 是否存在隐式依赖 (依赖另一个尚未规划的功能完成)？
4. 子任务之间是否可以并行实施？

### 典型扣分模式

- 一份 spec 同时定义了 3 个独立功能 → 扣 8-12
- 大量 "等 XX 上线后再…"，但 XX 没在依赖里写 → 扣 5-8
- 拆得过细，单看这份 spec 无法形成可用功能 → 扣 4-7

### 加分模式

- 顶部一句话能讲清"这次到底交付什么"
- 显式列出 Dependencies / Out-of-scope-but-related

---

## 6. 同步稳定性 (Sync Stability) — 10 pts

### 核心问题

1. 是否标注了 spec owner / 最后更新时间 / 版本号？
2. 是否说明 spec 与代码不一致时以哪一方为准？
3. 是否定义了 spec 何时需要更新 (e.g. 接口变更必须回写)？
4. 是否避免了"待定 / TBD / TODO"残留？

### 典型扣分模式

- 满文档 TBD / TODO / 待补充 → 扣 5-10
- 没有 owner 与版本，且无更新约定 → 扣 3-5
- 与已存在的相关 spec 冲突且未声明覆盖关系 → 扣 4-7

### 加分模式

- Frontmatter / 文首明确 owner、status、last-updated
- 明确写出 "代码与本 spec 不一致时以本 spec 为准，PR 必须同步更新"

---

## 7. 完整信息结构 (Structural Completeness) — 5 pts

### 核心问题

1. 是否包含 SDD 六要素：Problem · Metrics · User Stories · Acceptance Criteria · Non-Goals · Constraints？
2. 章节命名是否清晰、层级合理？
3. 是否能在 1 分钟内被一个新读者扫描出大致内容？

### 典型扣分模式

- 缺少 ≥3 个核心要素 → 扣 4-5
- 缺少 1-2 个核心要素 → 扣 2-3
- 章节顺序混乱、信息散落 → 扣 1-2

### 加分模式

- 顶部有 TL;DR 或 Summary
- 用清晰的 H2/H3 划分六要素，便于跳读

---

## 评级阈值

| 分数 | 等级 | 含义 |
|---|---|---|
| ≥ 90 | A | 可以直接进入 writing-plans |
| ≥ 75 | B | 建议按 Top 3 priorities 修订后再进入 |
| ≥ 60 | C | 应回到 brainstorming 或大改 spec |
| < 60 | D | spec 不达标，重写 |

阈值与 SKILL.md 报告模板中的 grade 划分保持一致；如调整请同步两处。
