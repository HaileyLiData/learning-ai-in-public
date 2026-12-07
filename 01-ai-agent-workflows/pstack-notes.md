# pstack 学习笔记

> 日期：2026-12-06
> 来源：Lauren Tan (poteto) - AI Engineer CODE 大会 2026.11

## Lauren Tan 是谁？

- **现任**: SpaceX AI - Grok Bot 负责人
- **曾任**: Meta React 团队, Cursor
- **特别之处**: 大学学金融，用 Excel 学会编程
- **成就**: 一周内调用 agent 10,000 次，启动了约 112,400 个 agent 实例

## 核心理念

### "Verification is the most important step"

验证是最重要的步骤。代码审查不再逐行看代码，而是看**验证证据**：
- 截图
- 视频
- 测试输出

这就是为什么她能让 AI 一夜合并 20 个 PR。

## pstack 架构

```
┌─────────────────────────────────────────┐
│          /poteto-mode (入口)             │
│    根据任务类型路由到正确的 Playbook      │
└──────────────────┬──────────────────────┘
                   ▼
┌─────────────────────────────────────────┐
│           Playbooks (剧本)               │
│  bug-fix / feature / refactor /         │
│  investigation / perf                   │
└──────────────────┬──────────────────────┘
                   ▼
┌─────────────────────────────────────────┐
│        23 Principles (原则)              │
│    约束 agent 在每一步如何行为            │
└─────────────────────────────────────────┘
```

## 三层结构详解

### 1. Workflow Layer (工作流层)
- `/poteto-mode` 是入口命令
- 自动分析任务类型并路由到对应 Playbook

### 2. Playbooks Layer (剧本层)
核心剧本类型：
| Playbook | 用途 |
|----------|------|
| bug-fix | 修复 bug |
| feature | 新功能开发 |
| refactor | 代码重构 |
| investigation | 问题调查 |
| perf | 性能优化 |
| autonomous-run | 自主运行 |
| swarm | 群体验证模式 |
| arena | 竞技场模式 |
| architect | 架构设计 |

### 3. Principles Layer (原则层)
23 个原则技能，约束 agent 在每一步的行为方式。

## 两个子 Agent

1. **poteto-agent** - 后台运行，执行 playbook
2. **Comment Sicko** - 专门处理代码注释

## 项目结构

```
pstack/
├── agents/           ← 主 agent 定义
├── skills/           ← 23 个原则技能
├── automations/      ← 自动化组件
├── docs/guide/       ← 入门指南
├── hookify/          ← 配置守卫规则
├── mcp-server/       ← MCP 服务器
└── tests/            ← 测试
```

## 支持平台

| 平台 | 支持情况 |
|------|----------|
| Cursor | 原生支持 (Lauren 自己用) |
| Claude Code | 有移植版本 |
| ChatGPT | 有移植版本 |
| Codex | 有移植版本 |

## 我的思考

### 对 MLE 求职的启发

1. **验证优先**: 在做项目时，要留下可验证的证据（截图、测试结果、性能指标）
2. **结构化工作流**: 把复杂任务拆解成 playbook，每个 playbook 有明确的步骤
3. **原则约束**: 建立自己的工程原则，确保一致性

### 可以应用到我的项目

- NLP 项目可以建立类似的评估工作流
- LLM Evaluation 可以用 verification-first 的思路
- Healthcare AI 更需要严格的验证机制

## 下一步学习

- [ ] 详细阅读 `docs/guide/README.md`
- [ ] 研究 23 个 principles 的具体内容
- [ ] 在自己的项目中尝试 playbook 思维
- [ ] 写一篇 LinkedIn 帖子分享这个学习

## 参考资料

- [pstack Claude Code 移植版](https://github.com/ahmedbenaw/pstack)
- [pstack 深度解析](https://daily.dev/posts/a-deep-dive-into-pstack-evqbnto9j)
- [Lauren Tan 每月 2000+ PR 指南](https://agmazon.com/blog/articles/technology/202610/pstack-poteto-mode-guide-en.html)
