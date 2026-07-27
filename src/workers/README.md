# Agent Workers

各类型 Agent 的 Harness 定义。

| Worker | 角色 | 工具集 |
|--------|------|--------|
| Planner | 任务拆解 | LLM, task-spec schema |
| Coding | 代码生成 | Git, Shell, File I/O, LSP |
| Review | 代码审查 | Git diff, Lint, Static analysis |
| Test | 测试执行 | Test runner, Coverage |
| Fix | 自动修复 | Git, Shell, File I/O |
| Merge | 代码合并 | Git merge, Conflict resolution |
| Report | 报告生成 | Template engine, Artifact reader |
| Research | 信息搜集 | Browser, Search, Read |

每个 Worker 的隔离策略参考：`docs/worker-design.md`
