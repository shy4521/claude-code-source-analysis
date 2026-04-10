# Claude Code 源码综合分析

> **Claude Code 2.1.88 源码 + 系统化分析文档**
> 
> 原始泄露来源：[@anthropic-ai/claude-code v2.1.88](https://www.npmjs.com/package/@anthropic-ai/claude-code/v/2.1.88)
> 
> 分析基于 2026.03.31 泄露的完整 TypeScript 源码（70w+ 行，1902 个源文件）

---

## 📚 内容概览

本仓库整合两个开源项目：

| 来源 | 内容 | 说明 |
|------|------|------|
| **liuup/claude-code-analysis** | 分析文档（20+篇） | 系统化架构、安全、Memory分析 |
| **ponponon/claude_code_src** | 完整源码（70w行） | 可直接阅读研究 |

---

## 📁 目录结构

```
claude-code-source-analysis/
├── README.md                    # 本文件（综合索引）
├── analysis-docs/              # 分析文档（liuup整理）
│   ├── 01-architecture-overview.md
│   ├── 02-security-analysis.md
│   ├── 04-agent-memory.md
│   ├── 04b-tool-call-implementation.md
│   ├── 04c-skills-implementation.md
│   ├── 04d-mcp-implementation.md
│   ├── 04e-sandbox-implementation.md
│   ├── 05-differentiators-and-comparison.md
│   └── ...
└── src/                       # 完整源码（ponponon还原）
    ├── entrypoints/           # CLI入口
    ├── commands/              # 命令系统（200+命令）
    ├── components/            # React+Ink终端UI
    ├── services/             # 核心业务逻辑
    ├── hooks/                # 状态管理
    ├── utils/                # 工具函数
    └── ink/                  # 终端渲染
```

---

## 🎯 学习路径建议

### 第一步：看分析文档（快速理解架构）

推荐顺序：

1. **[01-architecture-overview.md](analysis-docs/01-architecture-overview.md)** - 整体架构
2. **[04-agent-memory.md](analysis-docs/04-agent-memory.md)** - Memory机制
3. **[04b-tool-call-implementation.md](analysis-docs/04b-tool-call-implementation.md)** - Tool调用
4. **[04d-mcp-implementation.md](analysis-docs/04d-mcp-implementation.md)** - MCP集成
5. **[04e-sandbox-implementation.md](analysis-docs/04e-sandbox-implementation.md)** - 安全隔离

### 第二步：查源码（深入实现细节）

根据分析文档中提到的关键文件和函数，在 `src/` 目录下定位具体实现。

---

## 📖 分析文档索引（来自liuup/claude-code-analysis）

| 文档 | 主题 |
|------|------|
| `01-architecture-overview.md` | 软件架构设计与启动路径 |
| `02-security-analysis.md` | 安全分析 |
| `02-user-data-and-usage.md` | 用户数据收集 |
| `03-privacy-avoidance.md` | 隐私风险防范 |
| `04-agent-memory.md` | Agent Memory机制 |
| `04b-tool-call-implementation.md` | Tool Call实现 |
| `04c-skills-implementation.md` | Skills扩展机制 |
| `04d-mcp-implementation.md` | MCP集成实现 |
| `04e-sandbox-implementation.md` | Sandbox隔离机制 |
| `04f-context-management.md` | 上下文管理 |
| `04g-prompt-management.md` | Prompt管理 |
| `04h-multi-agent.md` | 多Agent支持 |
| `04i-session-storage-resume.md` | Session存储恢复 |
| `05-differentiators-and-comparison.md` | 差异化特性 |
| `06-extra-findings.md` | 其他发现 |
| `08-competitive-comparison.md` | 竞品对比（Codex/Gemini CLI/Aider/Cursor） |

---

## 🔍 源码结构（来自ponponon/claude_code_src）

### 核心模块

| 目录 | 说明 |
|------|------|
| `src/entrypoints/` | CLI入口点（cli.tsx, main.tsx） |
| `src/commands/` | 命令实现（200+个命令） |
| `src/components/` | React+Ink终端UI组件 |
| `src/services/` | 核心服务（策略、同步、远程能力） |
| `src/hooks/` | 交互式状态管理 |
| `src/ink/` | 定制终端渲染基础设施 |

### 关键文件

| 文件 | 说明 |
|------|------|
| `src/QueryEngine.ts` | 查询执行引擎 |
| `src/Task.ts` | 任务管理 |
| `src/Tool.ts` | 工具调用 |
| `src/context.ts` | 上下文管理 |
| `src/history.ts` | 历史记录 |

---

## ⚠️ 免责声明

- **非官方项目**：本仓库为源码整合，不属于Anthropic官方
- **版权说明**：原始代码版权归Anthropic所有
- **研究用途**：仅供架构研究和学习

---

## 📚 参考来源

- 源码还原：[ponponon/claude_code_src](https://github.com/ponponon/claude_code_src)
- 分析文档：[liuup/claude-code-analysis](https://github.com/liuup/claude-code-analysis)

---

*本仓库由AI助手整理，用于Claude Code架构研究*
