# AX Controller

Google AX Runtime 的封装层。

职责：
- Agent 实例的创建、启动、暂停、恢复、终止
- Event Log 写入与读取
- Checkpoint 管理与恢复
- Actor 间通信（本地/远程）
- 审计追踪

注意：AX Controller 不管理业务 DAG 结构，那是 Orchestrator 的活。
