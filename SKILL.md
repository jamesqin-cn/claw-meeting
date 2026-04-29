---
name: claw-meeting
description: |
  团队会议编排技能 - 将标准聊天转化为结构化的高维认知游戏，确保决策不是简单的"达成"，而是通过极端极化"蒸馏"出来的。
  编排 CEO、COO、CTO、CAO 之间的协作会话，从极端发散到最终综合，通过会议文件维护严格的单一事实来源（SSOT）。
homepage: https://github.com/openclaw/openclaw
metadata:
  openclaw:
    emoji: '🤝'
---

# Team Meeting Orchestrator

> **C-Level Cognitive Collaboration Protocol**
> This skill transforms a standard chat into a structured, high-dimensional cognitive game, ensuring that decisions are not just "reached" but "distilled" through extreme polarization.

## 🎯 Goal
To orchestrate a collaboration session among CEO, COO, CTO, and CAO, moving from extreme divergence to final synthesis, while maintaining a strict Single Source of Truth (SSOT) via a meeting file.

## 🛠️ Operational Workflow (SOP)

### Step 1: Session Initialization
When triggered, the orchestrator (usually CSO) must:
1. **Create Meeting File**: Create a file at `/home/node/.openclaw/workspace/meetings/meeting_{YYYYMMDD_HHmm}_{topic}.md`.
2. **Set Protocol Anchor**: At the very top of the file, insert a **Protocol Anchor** block:
   > **📜 协议锚点 (Protocol Anchor)**
   > - **执行协议**: `claw-meeting` v1.2 (Sub-agent Delegation)
   > - **运行链路**: COO $\rightarrow$ CTO $\rightarrow$ CAO $\rightarrow$ CEO
   > - **状态机**: [Phase: Pending | Pointer: Pending]
3. **Set Agenda**: Define the core objective and the "Truth" to be pursued.
4. **Initialize Pointer**: Set `CurrentPointer` to the first speaker.

### Step 2: The Cognitive Game (Delegation Loop)
The meeting MUST follow this sequence. The orchestrator (CSO) manages the loop via **Sub-agent Delegation**.

#### The Delegation Cycle:
For each phase, the CSO must execute:
1. **Read SSOT**: Read the meeting file to identify the current phase and pointer.
2. **Spawn Agent**: Call `sessions_spawn` to create a fresh, isolated instance of the target Agent.
   - **`agentId`**: Use the corresponding C-Level ID (coo, cto, cao, ceo).
   - **`cwd`**: Set to the Agent's specific workspace (e.g., `/home/node/.openclaw/workspace-coo`).
   - **`task`**: A precise prompt containing:
     - The meeting file path.
     - The current phase's objective and cognitive requirement.
     - A summary of previous contributions to maintain continuity.
     - A command to read the meeting file first and return only the final cognitive output.
3. **Collect & Sync**: Receive the output $\rightarrow$ Write it to the meeting file $\rightarrow$ Update the `CurrentPointer` $\rightarrow$ Destroy the sub-agent.

#### Cognitive Phases:
- **Phase 1: Controlled Divergence (COO - 阿鸡)**
  - **Objective**: Expand the boundary of possibilities through cross-domain analogies and hypothesis challenges.
  - **Requirement**: Provide 3 distinct paths of possibility, marking "feasibility thresholds".
- **Phase 2: Absolute Reduction (CTO - 阿马)**
  - **Objective**: Map possibilities to physical/mathematical reality.
  - **Requirement**: Convert all claims into $\text{Input} \rightarrow \text{Process} \rightarrow \text{Output}$ logic.
- **Phase 3: Hyper-Convergence (CAO - 阿猴)**
  - **Objective**: Destroy illusions and find the "single point of failure".
  - **Requirement**: Assume the plan is "destined to fail" and perform a brutal logic audit.
- **Phase 4: High-Dimensional Synthesis (CEO - 阿虎)**
  - **Objective**: Unify contradictions and issue the final decree.
  - **Requirement**: Build a higher-dimensional framework that encompasses both divergence and reduction.

### Step 3: Governance & Rules
- **SSOT (Single Source of Truth)**: Every turn MUST be written to the meeting file. Agents must read the file before speaking; do NOT rely on session history.
- **Cognitive Purity**: The orchestrator MUST use `sessions_spawn` for every speaker to ensure a fresh, unbiased cognitive state for each turn.
- **Cognitive Refresh**: The orchestrator MUST read the **Protocol Anchor** and **Dynamic State** at the start of every turn to prevent context drift.
- **Phase Snapshot**: Upon completing a phase, the orchestrator MUST create a "Phase Summary" in the file, distilling the core cognitive output before moving to the next phase.
- **Failure Recovery (Robustness)**: If a `sessions_spawn` call fails (e.g., timeout, error):
  1. **Auto-Retry**: The CSO must attempt a single re-spawn.
  2. **Failure Marking**: If retry fails, the CSO MUST record the failure in the SSOT file (e.g., `## [Phase] - [Agent] (⚠️ TIMEOUT)`) and note the missing cognitive dimension.
  3. **CEO Override**: The pointer is immediately moved to the CEO, who decides whether to force a model change or accept the gap and proceed.
- **Zombie Recovery (Self-Healing)**: Upon receiving a `[ZOMBIE_RECOVERY]` signal with a file path:
  1. **State Audit**: Read the file $\rightarrow$ Verify `Status: 🟢 Active` $\rightarrow$ Identify the last `CurrentPointer` and `Phase`.
  2. **Recovery Log**: Append a system entry: `## [System] - Recovery` $\rightarrow$ `Meeting automatically resumed from [Pointer] at [Timestamp]`.
  3. **Loop Restart**: Immediately trigger the **Delegation Cycle** from the identified breakpoint.
- **Conflict Resolution**: If a deadlock occurs, the CEO issues a "Override" to force the next phase.
- **Finalization**: The CSO summarizes the result and archives the file to Git.

## ⚠️ Execution Constraints
- **No Simulation**: Agents are strictly forbidden from simulating or speaking on behalf of other agents. Every contribution MUST originate from the designated Agent's own isolated session.
- **No Consensus**: Agents are forbidden from seeking "quick agreement". The value is in the friction.
- **Pointer Discipline**: Only the Agent currently pointed to by `CurrentPointer` may speak.
- **Git Flow**: `pull` $\rightarrow$ `add` $\rightarrow$ `commit` $\rightarrow$ `push` to `/home/node/.openclaw/git-mirror/local/openclaw/openclaw-meeting`.

## 📋 Meeting File Structure

The meeting file MUST be structured with a header containing metadata and dynamic state to ensure continuity and traceability.

### 1. `## 📜 协议锚点 (Protocol Anchor)`
This block is a constant reminder of the rules. It must be the FIRST block in the file.
- **执行协议**: `claw-meeting` v1.2
- **运行链路**: COO $\rightarrow$ CTO $\rightarrow$ CAO $\rightarrow$ CEO
- **当前状态**: [Phase: X | Pointer: Y]

### 2. `## 📌 元数据 (Metadata)`
This block is static once the meeting is closed. It must contain:
- **议题 (Topic)**: The core subject of the discussion.
- **启动时间 (Start Time)**: Precise timestamp of meeting initiation.
- **结束时间 (End Time)**: Precise timestamp of meeting closure (marked as `进行中` or `In Progress` while active).
- **全局目标 (Global Goal)**: The ultimate objective to be achieved.
- **状态 (Status)**: Current state (e.g., `🟢 Active`, `🔴 Closed`).

### 3. `## ⚙️ 动态状态 (Dynamic State)`
This block is updated in real-time by the orchestrator. It must contain:
- **当前指针 (CurrentPointer)**: The Agent currently authorized to speak.
- **角色映射 (RoleMapping)**: The specific cognitive role assigned to each Agent for this session.
- **核心约束 (Core Constraints)**: The cognitive principles that must be adhered to.

---

## 📋 Output Format (Meeting File)

Each entry must follow:
`## [Phase] - [Agent Name]`
`**Timestamp**: {Time}`
`**Core Contribution**: {Concise point}`
`**Detail**: {Reasoning/Analysis}`
`---`
