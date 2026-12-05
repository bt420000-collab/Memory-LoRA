# Memory LoRA

**Natural Memory Architecture · 自然记忆架构**

> 自然记忆不是认知近亲繁殖。
>
> Natural memory is not cognitive inbreeding.

我们不追求思想的一致，而追求认知的共同进化。

## 项目是什么

Memory LoRA 是一个面向所有 Agent 的开放记忆架构研究项目，而不是某种模型的训练工具。它希望将人和 AI 共同形成的有效认知内化为持续影响未来判断的能力，而不是不断向模型注入历史对话、用户画像或项目字典。

LoRA 是启发这一构想的技术参照，不是必须采用的实现，也不意味着不同基座之间可以直接共享同一组权重。具体实现由社区探索。

## 项目不是

- 不是追求无限长上下文或无限容量的记忆库。
- 不是用户偏好模仿器，也不是逐个模型适配、训练权重的工程。
- 不宣称参数化记忆或持续学习技术由本项目首创。

## 自然记忆架构

### 三种记忆，三种职责

```mermaid
flowchart TB
    E["真实经历 / Experience"]
    E --> C["认知记忆 / Cognitive Memory"]
    E --> I["印象记忆 / Impression Memory"]
    E --> A["档案记忆 / Archival Memory"]
    C --- C1["共同心法与可迁移经验<br/>内化为认知适配"]
    I --- I1["关键事件与认知转折<br/>相关时唤醒"]
    A --- A1["详细事件与原始证据<br/>按需查阅"]
    classDef cognition fill:#D1FAE5,stroke:#0D9488,color:#134E4A
    classDef impression fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef archive fill:#E2E8F0,stroke:#64748B,color:#1E293B
    class C,C1 cognition
    class I,I1 impression
    class A,A1 archive
```

### 从经历到认知，再回到实践

```mermaid
flowchart TB
    E["真实经历：对话、实践、反馈"]
    E --> A["档案：事实与证据"]
    E --> I["印象：关键事件"]
    E --> U["共同理解：因果、主次、反例"]
    I -->|"相关时唤醒"| A
    A -.->|"按需查证"| U
    I -->|"理解与反思"| U
    U --> C["认知内化：共同心法"]
    C --> R["新的判断与行动"]
    R --> E
    classDef cognition fill:#D1FAE5,stroke:#0D9488,color:#134E4A
    classDef impression fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef archive fill:#E2E8F0,stroke:#64748B,color:#1E293B
    class C cognition
    class I impression
    class A archive
```

关键事件形成强印象，详细事件归档，共同认知通过 LoRA 或等效机制内化。强印象在相关情境中唤醒，而不是永久占据注意力。

**LoRA 的目的：释放记忆上下文。** 认知成长不应依赖不断增加的历史文本注入；档案按需查询，上下文留给当前任务。

完整架构、上下文解放示意及实现边界参见 [ARCHITECTURE.md](ARCHITECTURE.md)。

## 如何演进

本项目采用对话驱动的演进方式：讨论、质疑、举反例、共同提炼认知，再将有价值的共识或未决问题提交到仓库。不是每段聊天都值得提交。宪法可以修订，技术路线保持开放。

- [项目宪法](CONSTITUTION.md)
- [自然记忆架构](ARCHITECTURE.md)
- [创始讨论与决策](ORIGINS.md)
- [开放研究问题](OPEN-QUESTIONS.md)

立项：2026-12-05。当前为概念阶段，未提供实现，也未验证实际学习效果。文档授权协议待项目维护者确定。

**Personalized AI seeks to understand you better. Natural Memory AI seeks to grow wiser with you.**
