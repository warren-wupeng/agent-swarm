# Agent Swarm

分布式 Agent 蜂群系统 —— 基于 Google AX Runtime 构建的多 Agent 协作平台。

## 核心思路

**AX 负责运行时可靠性：调度、恢复、Event Log、Worker 生命周期、审计。**
**DAG Orchestrator 负责业务编排：任务拆解、依赖管理、并发控制、Agent 角色分工。**

```
用户 / API / CLI
        |
Task Gateway       —— 任务入口，统一接入
        |
DAG Orchestrator   —— 任务图解析、依赖管理、并发控制、失败策略
        |
AX Controller      —— 执行调度、状态记录、恢复、审计
        |
Worker Pool        —— Coding / Review / Test / Research / Report Agent
        |
Sandbox            —— Docker / K8s Pod, MCP Tools, Git, DB, Browser
        |
Event Log + Artifact Store + Session Store
```

## 设计原则

1. **AX 不当完整业务框架用** —— 它管执行可靠性，不管 DAG 建模
2. **每个 Agent 实例独立 Pod** —— 高风险 Tool sidecar 隔离，blast radius 可控
3. **Human-in-the-loop 是必修课** —— Review / Merge 节点必须过确认
4. **LLM non-determinism 是现实** —— 恢复是语义级，不是 bit-exact replay
5. **不自己写状态机** —— DAG 层用 Temporal 或 Prefect，别造轮子

## 架构分层

| 层 | 职责 | 技术选型 |
|---|---|---|
| 业务编排层 | DAG 解析、依赖管理、并发、重试、超时、确认 | Temporal / Prefect |
| AX Runtime 层 | Event Log、恢复、Actor 生命周期、审计 | Google AX |
| 执行隔离层 | Worker Pod、Tool Sidecar、权限注入 | Docker / Kubernetes |
| 存储层 | 事件日志、产物、会话状态、向量知识库 | Postgres + S3 + Redis + Qdrant |

## 蜂群 DAG 示例

### 软件研发蜂群

```
需求输入 → Planner 拆任务 → Coding A/B/C 并行 → Review 交叉审查
         → Test 单测+集成 → Fix 自动修复 → Merge 汇总 → Report 输出
```

### Deep Research 蜂群

```
研究问题 → Planner 拆主题 → Search 并行搜索 → Reading 提取信息
         → Critic 交叉验证 → Synthesis 归纳 → Report 输出
```

## 项目状态

早期设计阶段。当前聚焦：
- [ ] 双节点 MVP：Code → Review，跑通 AX + Temporal 全链路
- [ ] 架构文档完善
- [ ] Worker 隔离方案验证

## 目录结构

```
agent-swarm/
├── docs/               # 架构与设计文档
├── src/
│   ├── orchestrator/   # DAG 编排层
│   ├── controller/     # AX Controller 封装
│   ├── workers/        # Agent Worker 定义
│   └── dag/            # DAG 图定义（各场景）
├── config/             # 配置示例
└── README.md
```
