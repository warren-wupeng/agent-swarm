# DAG 编排设计

## 为什么要自己设计 DAG 层

AX 的编排能力很薄——它更关心单个 Agent 的可靠执行，而非多个 Agent 之间的依赖关系、并发控制和业务语义。

DAG Orchestrator 负责的事：
- 把用户意图解析成 DAG 节点（Planner Agent 辅助）
- 管理节点间依赖（A 的输出是 B 的输入）
- 并发执行（同层无依赖节点并行跑）
- 失败传播策略（上游失败，下游是 skip 还是 fail）
- 部分重试（只重跑失败的子树）

## 为什么用 Temporal 而不是自己写

自己写分布式 DAG 状态机意味着你要处理：
- Worker 宕机后状态恢复
- 超时检测和心跳
- 并发写入的幂等性
- 长时间运行的 Activity（可能跨小时甚至跨天）
- 部分失败的回滚语义

Temporal 已经解决了这些问题。它在 Uber、Netflix、Snap 的生产环境跑了多年。

## DAG 定义 DSL

```yaml
# dag/software-dev.yaml
name: software-dev-swarm
version: "1.0"
description: 软件研发蜂群

params:
  - name: task_description
    type: string
    required: true
  - name: repo_url
    type: string
    required: true
  - name: base_branch
    type: string
    default: "main"

nodes:
  - id: planner
    agent: planner
    input: "{{ params.task_description }}"
    output: tasks[]

  - id: coding
    agent: coding
    input: "{{ nodes.planner.output }}"
    strategy: fan-out         # 每个 sub-task 一个实例
    concurrency: 3
    timeout: 3600
    retry: 3
    depends_on: [planner]

  - id: review
    agent: review
    input: "{{ nodes.coding.output }}"
    strategy: fan-out
    concurrency: 2
    depends_on: [coding]

  - id: approval
    type: human-gate         # 人工确认节点
    timeout: 86400           # 24h 超时
    depends_on: [review]

  - id: fix
    agent: fix
    input: "{{ nodes.review.output }}"
    condition: "nodes.approval.decision == 'reject'"
    depends_on: [approval]

  - id: test
    agent: test
    input: "{{ nodes.coding.output }}"
    depends_on: [fix, approval]  # fix 或 approval 之后
    join_strategy: any_success

  - id: merge
    agent: merge
    input: "{{ nodes.test.output }}"
    depends_on: [test]

  - id: report
    agent: report
    input: "{{ nodes.*.output }}"
    depends_on: [merge]
```

## 节点类型

| 类型 | 说明 |
|------|------|
| `agent` | 标准 Agent 节点，由 AX Controller 执行 |
| `human-gate` | 人工确认节点，阻塞等待 Signal |
| `parallel` | 并行执行组，内部子节点并发 |
| `condition` | 条件分支，基于上游输出路由 |
| `merge` | 汇总节点，等待多个上游后合并 |

## 失败策略

```
单个 Agent 失败
  ├── 可重试错误 → 重试（次数/退避由 AX Controller 处理）
  ├── 不可重试错误 → 标记节点 failed
  │     ├── 下游 skip_on_failure → 跳过
  │     ├── 下游 fail_on_failure → 级联失败
  │     └── 下游有 fallback → 走 fallback 路径
  └── 超时 → 终止节点，触发超时策略
```

## Temporal 与 AX 的分工

```
Temporal Activity = "运行一个 AX Agent"
  ├── Activity 开始时 → AX Controller 创建 Session
  ├── Activity 执行中 → AX 管理 Event Log + Checkpoint
  ├── Activity 心跳 → 长时间运行的 Agent 不超时
  ├── Activity 完成 → AX 标记 Session 完成，返回产物引用
  └── Activity 失败 → AX 尝试恢复，不可恢复则抛异常给 Temporal
```

Temporal 不需要知道 AX 内部细节——它只关心 Activity 的成功/失败/超时。
