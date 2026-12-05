# 自然记忆架构 / Natural Memory Architecture

2026-12-05 · 概念架构，持续讨论与修订

自然记忆不是认知近亲繁殖。我们不追求思想的一致，而追求认知的共同进化。

## 1. 三种记忆形态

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

| 记忆形态 | 职责 | 实现方向 |
| --- | --- | --- |
| 认知记忆 | 从共同经历中学会什么 | LoRA 或等效的认知适配机制 |
| 印象记忆 | 哪些关键经历值得留下强印象 | 相关情境可唤醒的记忆锚点，技术不限 |
| 档案记忆 | 具体发生过什么 | 外部文件等可查询记录 |

这三种形态按职责区分，不是固定的物理存储层，也不要求事件只能属于其中一种。

## 2. 自然记忆循环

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

详细事件作为档案保存；关键事件留下强印象；有价值的共同理解经过反思、纠错和检验，形成可以迁移的认知。新的行动又产生新的经历。

### 强印象原则

关键事件可以只发生一次，却值得形成强印象。印象强度依据其认知影响，而不是提及次数。某些事件尚未完全理解，也可以先留下印象，日后重新查证和反思。

强印象意味着高唤醒能力，不意味着永久占据注意力，更不意味着当时形成的判断不可推翻。无关情境下应保持沉默，以避免新的记忆污染。

## 3. 上下文解放原则

**自然记忆的增长，不应以持续增加上下文负担为代价。**

```mermaid
flowchart TB
    subgraph T["传统方案：历史与任务竞争上下文"]
        direction LR
        H["历史摘要与召回内容"] --> W["文本上下文"]
        Q["当前任务"] --> W
        W --> M["基础模型"]
    end
    subgraph N["自然记忆：释放上下文"]
        direction LR
        B["基础模型"] --> P["个体化推理"]
        C["认知适配：LoRA 或等效机制"] --> P
        I["印象锚点"] -->|"相关时唤醒"| X["工作上下文"]
        A["外部档案"] -->|"按需读取"| X
        S["当前任务"] --> X
        X --> P
    end
    classDef cognition fill:#D1FAE5,stroke:#0D9488,color:#134E4A
    classDef impression fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef archive fill:#E2E8F0,stroke:#64748B,color:#1E293B
    class C cognition
    class I impression
    class A archive
```

LoRA 的角色是让已内化的共同认知参与模型计算，而不必每轮重新注入大量历史文字。它并不承担精确事实回忆的全部职责。上下文是当前思考的工作台，而非长期记忆仓库。

认知适配仍存在参数、训练、推理和存储成本；按需查阅也会使用上下文。架构目标是减少不必要的历史文本注入，而不是宣称记忆零成本，或所有实现都能实现这一目标。

## 4. 记忆酿造与自然演化

**记忆不是信息的压缩，而是经历的转化。** 原始档案不因认知内化而缩水或被覆盖。

```mermaid
flowchart TB
    E["共同经历 / 原料"]
    E --> B["01 酿造 · Brewing<br/>对话、实践、思想碰撞"]
    B --> F["02 发酵 · Fermentation<br/>时间、新经历、反思与反例"]
    F --> D["03 蒸馏 · Distillation<br/>提炼因果、边界与可迁移认知"]
    D --> C["04 沉淀 · Consolidation<br/>认知内化：LoRA 或等效机制"]
    C --> P["新的判断与实践"]
    P --> E
    E --> A["原始档案：详细事件与证据"]
    E --> I["强印象：关键事件"]
    A -.->|"按需重新查阅"| F
    I -.->|"相关时唤醒"| F
    F -->|"尚未成熟"| F
    D -.->|"发现反例，重新理解"| F
    classDef cognition fill:#D1FAE5,stroke:#0D9488,color:#134E4A
    classDef impression fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef archive fill:#E2E8F0,stroke:#64748B,color:#1E293B
    classDef fermentation fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    class C cognition
    class I impression
    class A archive
    class F fermentation
```

酿造、发酵、蒸馏、沉淀描述认知形成的过程，而不是必须逐轮执行的摘要流水线。时间中的实践、反思、新证据与反例促成自然遗忘、强化、复苏与修正。短期与长期是自然演化的结果，而非预设分类。

详见 [记忆酿造循环与自然记忆动力学](LIFECYCLE.md)。

## 5. 生成性记忆与记忆考古

认知适配不仅旨在减少历史文本注入，也旨在引导相关知识的激活、组合与主动查询。记忆可以改变认知起点，但不能锁死认知终点。

```mermaid
flowchart LR
    E["经历与事实"] -->|"记忆酿造：形成可迁移认知"| C["内化认知"]
    C -->|"记忆考古：结合线索重构"| H["历史重构候选"]
    E --> A["档案与印象"]
    A --> H
    A -.->|"查证"| V["已验证事实"]
    H -->|"证据充分时"| V
    C -->|"生成性记忆"| N["新判断与行动"]
    N -->|"产生新的经历"| E
    classDef cognition fill:#D1FAE5,stroke:#0D9488,color:#134E4A
    classDef archive fill:#E2E8F0,stroke:#64748B,color:#1E293B
    classDef inference fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    class C,N cognition
    class A,E archive
    class H inference
```

生成性记忆利用内化认知构造新的答案，而非背诵成品。记忆考古利用认知、印象、档案和基础智力重构历史。重构候选与已验证事实必须区分；酿造与考古并非严格可逆。

详见 [生成性记忆与记忆考古](MEMORY-ARCHAEOLOGY.md)。

## 6. 实现中立与开放问题

本项目定义记忆的职责和目标，不规定采用哪个基座、如何训练 LoRA、如何生成印象锚点，也不要求跨模型直接共享同一组权重。社区可以用不同技术实现同样的认知目标。

这些图是概念架构，不是已经运行的工程或实测结果。具体实现和评价协议仍待探索，参见 [开放研究问题](OPEN-QUESTIONS.md)。

**档案让 AI 有过去，印象让 AI 知道什么值得铭记，认知让 AI 因过去而成长。**
