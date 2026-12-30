# agent-fde-learn

从 0 到 1 系统构建生产级 AI Agent 与 FDE（Forward Deployed Engineer）交付能力的实战学习仓库。

核心主线：**手写底层 Agent Loop → 工程纲领精读 → 框架对比 → MCP 实战 → 带 Eval 的真实项目 → 生产级源码剖析**。

完整学习路线与进度跟踪见 [agent-fde-roadmap.md](./agent-fde-roadmap.md)。

## 阶段进度

| 阶段 | 主题 | 核心交付物 | 状态 |
|---|---|---|---|
| Phase 1 | 徒手造 Agent（无框架） | 评测结果目录巡检 Agent + 迷你 Eval + Loop 总结 | 进行中 |
| Phase 2 | 纲领材料精读 | 工程实践笔记与项目映射 | 未开始 |
| Phase 3 | Agent 框架深入 | 用选定框架重写 Phase 1 并输出对比分析 | 未开始 |
| Phase 4 | MCP 实战 | 自研 MCP Server 并完成客户端端到端接入 | 未开始 |
| Phase 5 | 真实项目（带 Eval） | ≥2 个端到端项目，每个含 Eval 集与自动评分 | 未开始 |
| Phase 6 | 生产级源码 + FDE 软技能 | 源码剖析笔记 + 需求拆解与交付模板 | 未开始 |

## 仓库规范

- **可复现与可评测**：每个项目均配套 Eval 集与自动评分脚本，不写无验收标准的玩具 Demo。
- **安全边界**：本仓库为公开学习与作品集仓库，**绝不提交**任何 API Key、内部数据、内部地址或真实业务日志；所有密钥通过本机环境变量注入。
