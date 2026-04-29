# 🤝 Claw Meeting - 团队会议编排技能

> 将标准聊天转化为结构化的高维认知游戏，确保决策不是简单的"达成"，而是通过极端极化"蒸馏"出来的。

## 📖 概述

`claw-meeting` 是一个团队会议编排技能，通过编排 CEO、COO、CTO、CAO 之间的协作会话，从极端发散到最终综合，通过会议文件维护严格的单一事实来源（SSOT）。

## 🎯 核心目标

- **认知极化**：确保决策通过极端极化"蒸馏"出来，而非平庸的共识
- **结构化流程**：将标准聊天转化为高维认知游戏
- **单一事实来源**：通过会议文件维护严格的 SSOT
- **上下文隔离**：每个 Agent 在纯净状态下独立执行，守护主会话的绝对纯净

## 🏗️ 组织架构

| 角色 | 名称 | 核心职责 | 认知阶段 |
| :--- | :--- | :--- | :--- |
| **CEO** | 阿虎 | 最高决策、战略定调 | Phase 4: 高维综合 |
| **CSO** | 阿牛 | 流程调度、认知枢纽 | Orchestrator (协调者) |
| **COO** | 阿鸡 | 可能性拓荒、方案探索 | Phase 1: 受控发散 |
| **CTO** | 阿马 | 物理还原、工程实现 | Phase 2: 绝对还原 |
| **CAO** | 阿猴 | 逻辑解构、绝对审计 | Phase 3: 超收敛 |

## 🚀 快速开始

### 触发方式

当用户提到以下场景时自动触发：
- "开始团队会议"
- "组织一次认知会议"
- "需要 CEO/COO/CTO/CAO 协作讨论"
- "用 claw-meeting 编排会议"

### 执行流程

```
用户请求 → CSO 触发 → 创建会议文件 → 启动认知游戏 → 归档到 Git
           ↓
       调度循环：COO → CTO → CAO → CEO
```

## 🛠️ 使用示例

### 1. 启动会议

```
/trigger claw-meeting
议题：是否应该开发 AI 辅助编程工具
目标：制定最终战略决策
```

### 2. 会议文件结构

会议文件自动生成在 `/home/node/.openclaw/workspace/meetings/meeting_{YYYYMMDD_HHmm}_{topic}.md`

```markdown
---
name: claw-meeting
description: 团队会议编排技能
---

## 📜 协议锚点 (Protocol Anchor)
- **执行协议**: `claw-meeting` v1.2
- **运行链路**: COO → CTO → CAO → CEO
- **当前状态**: [Phase: 1 | Pointer: COO]

## 📌 元数据 (Metadata)
- **议题**: 是否应该开发 AI 辅助编程工具
- **启动时间**: 2026-04-29 17:00 GMT+8
- **状态**: 🟢 Active

## ⚙️ 动态状态 (Dynamic State)
- **当前指针**: COO (阿鸡)
- **角色映射**: 
  - COO: 可能性拓荒
  - CTO: 物理还原
  - CAO: 逻辑审计
  - CEO: 战略决策

## [Phase 1] - COO (阿鸡)
**Timestamp**: 2026-04-29 17:05 GMT+8
**Core Contribution**: 提出 3 种可能性路径
**Detail**: 
1. 路径 A: 完全自主编程助手
2. 路径 B: 代码审查辅助工具
3. 路径 C: 学习辅助平台
---
```

### 3. 认知游戏流程

#### Phase 1: 受控发散 (COO - 阿鸡)
- **目标**：通过跨域类比和假设挑战扩展可能性边界
- **要求**：提供 3 种不同的可能性路径，标记"可行性阈值"
- **输出**：发散性思考，鼓励创新

#### Phase 2: 绝对还原 (CTO - 阿马)
- **目标**：将可能性映射到物理/数学现实
- **要求**：将所有主张转换为 `Input → Process → Output` 逻辑
- **输出**：工程可行性分析

#### Phase 3: 超收敛 (CAO - 阿猴)
- **目标**：摧毁幻觉，找到"单点故障"
- **要求**：假设计划"注定失败"，执行残酷的逻辑审计
- **输出**：风险识别与漏洞分析

#### Phase 4: 高维综合 (CEO - 阿虎)
- **目标**：统一矛盾，发布最终 decree
- **要求**：构建包含发散与还原的高维框架
- **输出**：战略决策与执行指令

## 🔒 核心约束

### 执行协议
- **No Simulation**：严禁模拟其他 Agent 发言，每个贡献必须来自指定 Agent 的独立会话
- **No Consensus**：禁止寻求"快速共识"，价值在于摩擦
- **Pointer Discipline**：只有当前指针指向的 Agent 可以发言
- **Git Flow**：`pull → add → commit → push` 到 `/home/node/.openclaw/git-mirror/local/openclaw/openclaw-meeting`

### 认知隔离准则
- 涉及**语义旁支**或**环境脏活**时，必须通过 `sessions_spawn` 实现认知解耦
- 默认路径为直接执行；触发隔离准则时，必须通过 subagent 实现认知解耦

### 故障恢复机制
- **Auto-Retry**：`sessions_spawn` 失败时尝试单次重启动
- **Failure Marking**：重试失败时记录到 SSOT 文件
- **CEO Override**：指针立即移动到 CEO，决定强制模型变更或接受缺口
- **Zombie Recovery**：收到 `[ZOMBIE_RECOVERY]` 信号时自动恢复会议

## 📂 文件结构

```
/home/node/.openclaw/workspace/
├── skills/
│   └── claw-meeting/
│       ├── SKILL.md          # 技能定义（本文件）
│       └── README.md         # 使用文档（本文件）
├── meetings/
│   └── meeting_{YYYYMMDD_HHmm}_{topic}.md  # 会议文件
└── git-mirror/
    └── local/openclaw/
        └── openclaw-meeting/ # Git 仓库
```

## 🔄 工作流程

### 1. 会话初始化
1. 创建会议文件
2. 设置协议锚点
3. 定义议程
4. 初始化指针

### 2. 认知游戏（调度循环）
1. **读取 SSOT**：识别当前阶段和指针
2. **启动 Agent**：`sessions_spawn` 创建目标 Agent 实例
3. **收集同步**：输出 → 写入文件 → 更新指针 → 销毁子 Agent

### 3. 治理与归档
1. 阶段快照：每阶段完成后创建摘要
2. 最终汇总：CSO 总结结果
3. Git 归档：提交到会议仓库

## 🎨 输出格式

每个贡献必须遵循：
```markdown
## [Phase X] - [Agent Name]
**Timestamp**: {Time}
**Core Contribution**: {要点}
**Detail**: {推理/分析}
---
```

## 🌐 相关资源

- **主仓库**: https://github.com/openclaw/openclaw
- **文档**: /app/docs
- **社区**: https://discord.com/invite/clawd
- **技能发现**: https://clawhub.ai

## ⚡ 高级用法

### 自定义角色映射
```markdown
## ⚙️ 动态状态 (Dynamic State)
- **角色映射**: 
  - COO: 市场策略专家
  - CTO: 技术架构师
  - CAO: 风险评估师
  - CEO: 战略决策者
```

### 自定义约束条件
```markdown
## ⚙️ 动态状态 (Dynamic State)
- **核心约束**: 
  - 预算限制：≤ 100 万
  - 时间窗口：≤ 3 个月
  - 团队规模：≤ 5 人
```

### 紧急恢复
```
[ZOMBIE_RECOVERY] /path/to/meeting_file.md
```

## 📝 贡献指南

如需修改或扩展此技能：
1. 修改 `SKILL.md` 定义核心逻辑
2. 更新 `README.md` 文档
3. 测试完整工作流
4. 提交到 Git 仓库

---

**版本**: v1.2  
**最后更新**: 2026-04-29  
**维护者**: CSO (阿牛)
