# Worker 隔离设计

## 核心原则

**每个 Agent 实例 = 独立 Pod。每个高风险 Tool = 独立 Sidecar 容器。**

理由：

1. 一个 Coding Agent 拿到了 Shell 权限，不能污染 Review Agent 的文件系统
2. 网络隔离：Research Agent 能访问外网，但 Coding Agent 只能访问代码仓库
3. 资源隔离：Test Agent 跑测试可能吃满 CPU，不能影响其他 Agent
4. 凭证隔离：不同 Agent 挂载不同的 SSH Key 和 API Token

## Pod 拓扑

```
┌─────────────────────────────────────────────┐
│  Coding Agent Pod                           │
│                                             │
│  ┌─────────────┐  ┌──────────┐ ┌─────────┐ │
│  │ agent-harness│  │ git-tool │ │shell-tool│ │
│  │ (主容器)     │  │(sidecar) │ │(sidecar) │ │
│  │             │  │          │ │          │ │
│  │ - model call │  │ - clone  │ │ - npm    │ │
│  │ - prompt mgmt│  │ - branch │ │ - pip    │ │
│  │ - tool orche │  │ - commit │ │ - cargo  │ │
│  │ - context    │  │ - push   │ │ - go     │ │
│  └──────┬──────┘  └────┬─────┘ └────┬────┘ │
│         │              │            │       │
│         └──────────────┼────────────┘       │
│                        │                    │
│              ┌─────────▼────────┐           │
│              │  /workspace      │           │
│              │  (shared volume) │           │
│              └──────────────────┘           │
└─────────────────────────────────────────────┘
```

## 网络策略

```yaml
# 每个 Agent 类型的网络策略不同
networkPolicy:
  coding-agent:
    egress:
      - to: github.com        # 代码仓库
      - to: ai-gateway.internal # LLM API
    ingress: []               # 不接受外部连接

  research-agent:
    egress:
      - to: 0.0.0.0/0         # 外网搜索
      - to: ai-gateway.internal
    ingress: []

  test-agent:
    egress:
      - to: test-db.internal   # 仅测试数据库
      - to: ai-gateway.internal
    ingress: []
```

## 凭证注入

```
Secret Manager (Vault / K8s Secrets)
  │
  ├── Coding Agent → GitHub SSH Key (repo-scoped, read-write)
  │
  ├── Review Agent → GitHub SSH Key (repo-scoped, read-only)
  │
  ├── Research Agent → Search API Key + Browser Cookie (sandboxed)
  │
  └── Report Agent → No external secrets (reads Artifact Store only)
```

凭证最小权限原则：每个 Agent 只拿到完成自己任务最少的权限。

## 资源限制

| Agent 类型 | CPU Limit | Memory Limit | 典型运行时间 | Timeout |
|-----------|-----------|-------------|-------------|---------|
| Planner | 2 | 4Gi | 1-5 min | 10 min |
| Coding | 4 | 8Gi | 10-60 min | 2 h |
| Review | 2 | 4Gi | 5-15 min | 30 min |
| Test | 4 | 8Gi | 5-30 min | 1 h |
| Fix | 4 | 8Gi | 5-20 min | 1 h |
| Merge | 1 | 2Gi | 1-2 min | 5 min |
| Report | 2 | 4Gi | 2-10 min | 15 min |
| Research | 2 | 4Gi | 10-60 min | 2 h |

## 沙盒级别

```
Level 0 - 只读工具
  适用: Review Agent, Report Agent
  工具: read file, git diff, grep, search
  无网络出口（除 LLM API）

Level 1 - 隔离写工具
  适用: Coding Agent, Fix Agent
  工具: Level 0 + write file, git commit, git push
  网络: GitHub + LLM API

Level 2 - 隔离执行
  适用: Test Agent
  工具: Level 1 + shell exec (sandboxed), test runner
  网络: 测试环境 + LLM API

Level 3 - 开放研究
  适用: Research Agent, Planner Agent
  工具: browser, web search, arbitrary HTTP
  网络: 全外网 + LLM API
```

每个沙盒级别对应不同的 SecurityContext 和 NetworkPolicy。
