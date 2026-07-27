# DAG Orchestrator

业务编排层 —— 基于 Temporal 的任务 DAG 引擎。

职责：
- 任务图解析与验证
- 节点依赖管理与拓扑排序
- 并发控制与 fan-out/fan-in
- 失败策略（重试、跳过、级联失败）
- Human-in-the-loop gate
- 结果汇总

参考：`docs/dag-design.md`
