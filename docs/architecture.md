# Agent Swarm 架构设计

## 1. 系统全景

```
                          ┌─────────────────────────────────┐
                          │         Task Gateway             │
                          │   REST API / CLI / Webhook       │
                          └─────────────┬───────────────────┘
                                        │
                          ┌─────────────▼───────────────────┐
                          │      DAG Orchestrator            │
                          │  ┌───────────────────────────┐   │
                          │  │ Temporal / Prefect Engine │   │
                          │  │  - DAG 解析                │   │
                          │  │  - 依赖管理                │   │
                          │  │  - 并发控制                │   │
                          │  │  - 超时 & 重试             │   │
                          │  │  - Human-in-the-loop       │   │
                          │  └───────────────────────────┘   │
                          └─────────────┬───────────────────┘
                                        │
                          ┌─────────────▼───────────────────┐
                          │        AX Controller             │
                          │  ┌───────────────────────────┐   │
                          │  │  - Agent 调度               │   │
                          │  │  - Event Log 写入            │   │
                          │  │  - 执行恢复                  │   │
                          │  │  - Actor 生命周期管理        │   │
                          │  │  - 审计追踪                  │   │
                          │  └───────────────────────────┘   │
                          └─────────────┬───────────────────┘
                                        │
              ┌─────────────────────────┼─────────────────────────┐
              │                         │                         │
    ┌─────────▼────────┐    ┌──────────▼──────────┐    ┌─────────▼────────┐
    │  Coding Agent     │    │   Review Agent       │    │   Test Agent      │
    │  ┌──────────────┐ │    │   ┌──────────────┐   │    │   ┌─────────────┐ │
    │  │ Agent Harness│ │    │   │ Agent Harness│   │    │   │Agent Harness│ │
    │  │ Model Client │ │    │   │ Model Client │   │    │   │Model Client │ │
    │  │ Git Tool     │ │    │   │ Diff Tool    │   │    │   │Test Runner  │ │
    │  │ Shell Tool   │ │    │   │ Lint Tool    │   │    │   │Coverage Tool│ │
    │  │ File Tool    │ │    │   └──────────────┘   │    │   └─────────────┘ │
    │  └──────────────┘ │    │                      │    │                   │
    └───────────────────┘    └──────────────────────┘    └───────────────────┘
              │                         │                         │
              └─────────────────────────┼─────────────────────────┘
                                        │
                          ┌─────────────▼───────────────────┐
                          │         Storage Layer            │
                          │  ┌──────────┐ ┌──────────────┐   │
                          │  │ Postgres │ │ S3 / MinIO   │   │
                          │  │ Event    │ │ Artifacts    │   │
                          │  │ Session  │ │ Logs, Code   │   │
                          │  └──────────┘ └──────────────┘   │
                          │  ┌──────────┐ ┌──────────────┐   │
                          │  │  Redis   │ │  Qdrant      │   │
                          │  │  Queue   │ │  Vector DB   │   │
                          │  └──────────┘ └──────────────┘   │
                          └───────────────────────────────────┘
```

## 2. 三层架构详解

### 2.1 业务编排层 (DAG Orchestrator)

**不自己写。** 用 Temporal 或 Prefect。

选择理由：
- 分布式 DAG 状态机是已验证的难题，Temporal 在这个领域已经踩了十年的坑
- Saga 模式天然支持部分失败回滚
- 内置 retry、timeout、cron 调度
- Human-in-the-loop 通过 Signal/Query 机制原生支持

Temporal Workflow 示例（软件研发蜂群）：

```python
@workflow.defn
class CodeReviewWorkflow:
    @workflow.run
    async def run(self, task_spec: TaskSpec) -> WorkflowResult:
        # Step 1: Planner 拆任务
        subtasks = await workflow.execute_activity(
            plan_tasks, task_spec, start_to_close_timeout=timedelta(minutes=5)
        )

        # Step 2: Coding Agents 并行
        code_results = []
        for subtask in subtasks:
            result = await workflow.execute_activity(
                run_coding_agent, subtask,
                start_to_close_timeout=timedelta(hours=1),
                retry_policy=RetryPolicy(maximum_attempts=3)
            )
            code_results.append(result)

        # Step 3: Review (并行)
        reviews = await asyncio.gather(*[
            workflow.execute_activity(run_review_agent, r)
            for r in code_results
        ])

        # Step 4: Human approval gate
        approved = await workflow.wait_for_signal("approve_review")

        # Step 5: Fix if needed
        if not approved.approved:
            fixes = await workflow.execute_activity(run_fix_agent, reviews)

        # Step 6: Test
        test_result = await workflow.execute_activity(run_test_agent, code_results)

        # Step 7: Merge
        await workflow.execute_activity(run_merge_agent, code_results)

        return WorkflowResult(...)
```

### 2.2 AX Runtime 层 (AX Controller)

职责边界明确：

**AX 管的事：**
- Agent 实例的启动、暂停、恢复、终止
- Event Log 记录（每个 Agent 的执行轨迹）
- 从上次 Checkpoint 恢复执行（语义级，非 bit-exact）
- Actor 间通信（本地/远程）
- 审计追踪

**AX 不管的事：**
- 任务 DAG 结构（那是 Orchestrator 的活）
- 业务级别的重试策略（Temporal 管）
- 跨 Worker 的结果汇总（Orchestrator 管）
- Human-in-the-loop 逻辑（Orchestrator 管）

AX Controller 封装：

```python
class AXController:
    """封装 AX Runtime，暴露给 Temporal Activity 调用"""

    def __init__(self, ax_config: AXConfig):
        self.runner = ax.Runner(ax_config)

    async def execute_agent(
        self,
        agent_type: AgentType,
        input_spec: AgentInput,
        session_id: str,
    ) -> AgentResult:
        """执行单个 Agent 节点，带恢复能力"""
        agent = self._build_agent(agent_type)

        try:
            result = await self.runner.run(
                agent=agent,
                input=input_spec,
                session_id=session_id,
                checkpoint_interval=timedelta(seconds=30),
            )
            return result
        except RecoverableError:
            # AX 内部通过 Event Log 恢复到最近 checkpoint
            result = await self.runner.resume(session_id=session_id)
            return result
```

### 2.3 执行隔离层 (Worker Pool)

每个 Agent 实例 = 独立 K8s Pod：

```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
    # 主容器：Agent Harness
    - name: agent
      image: agent-swarm/coding-agent:latest
      resources:
        limits:
          cpu: "4"
          memory: "8Gi"
      env:
        - name: AGENT_TYPE
          value: "coding"
        - name: SESSION_ID
          value: "{{ .SessionID }}"

    # Sidecar: Git 操作
    - name: git-tool
      image: agent-swarm/tool-git:latest
      volumeMounts:
        - name: workspace
          mountPath: /workspace

    # Sidecar: Shell (高风险，独立容器)
    - name: shell-tool
      image: agent-swarm/tool-shell:latest
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
      resources:
        limits:
          cpu: "1"
          memory: "512Mi"

  volumes:
    - name: workspace
      emptyDir: {}
```

## 3. 关键设计决策

### 3.1 LLM Non-Determinism 与恢复

AX 的 Event Log 恢复假设 "replay events = same state"。这对 LLM 调用不成立。

**处理方式：**
- 恢复粒度是 "节点级别"，不是 "prompt 级别"
- 已完成的 Agent 节点不重跑，直接读 Artifact Store 里的产物
- 正在执行的 Agent 从最近的 checkpoint 语义续跑（上次输出作为上下文，但不保证一致）

### 3.2 Human-in-the-Loop Gateway

不是可选的附加组件，是架构的必须部分：

```
DAG Node (Review) → Approval Queue → Human Review → Signal back to Temporal
                                          |
                                     Reject → Fix Agent → Re-review
```

Approval Queue 实现：
- Temporal Signal + Activity heartbeat
- 超时自动升级（24h 无响应 → notify channel）
- 审批决策记录到审计日志

### 3.3 存储分层

| 数据类型 | 存储 | 说明 |
|---------|------|------|
| Event Log | Postgres | AX 执行轨迹，不可变追加 |
| Session State | Postgres | DAG 状态、节点状态 |
| Artifacts | S3/MinIO | 代码、报告、日志文件 |
| Work Queue | Redis | Temporal Task Queue |
| Vector Knowledge | Qdrant | 长期研究材料、代码索引 |
| Secrets | Vault/SealedSecrets | API Key、SSH Key |

## 4. MVP 范围

第一个里程碑：**双节点 Code → Review**

```
目标：
- 输入：一个 GitHub issue 或需求描述
- Coding Agent 生成代码 diff
- Review Agent 审查 diff 并输出意见
- Human 确认
- 全链路 Event Log 可审计

不做的：
- 多 Agent 并行
- 自动 Fix/Merge
- Deep Research 蜂群
- 复杂 DAG 拓扑
```

MVP 之后根据实际跑出来的问题迭代——分布式系统的坑，猜是猜不完的。
