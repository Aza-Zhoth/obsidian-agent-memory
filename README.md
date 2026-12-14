# Obsidian Agent Memory

一套基于 **Obsidian + 纯本地 Markdown** 的跨智能体共享本地记忆模板，适用于同时使用 **Antigravity、Claude Code、Codex、Cursor** 等多个 AI 编程/对话智能体的个人用户。

## 解决什么问题

- **多智能体记忆割裂**：不同 AI 工具各自为战，换个工具就要重新交代背景、偏好和项目现状。
- **上下文腐烂与额度浪费**：把所有历史文档一次性塞给模型既费 Token 又降智；后台定时自动总结任务容易偷跑额度。
- **重型方案维护成本高**：不需要向量数据库、不需要常驻后台服务，纯本地 Markdown 人类可直接用 Obsidian 读写，AI 可原生检索。

> **架构说明**：本模板的记忆分层分类（`user` / `feedback` / `project` / `reference` + 轻量 `MEMORY.md` 索引）借鉴自 Claude 的记忆分层实践，并结合 Obsidian 双链语法与多智能体权限隔离做了本地化落地。

## 目录结构

```text
obsidian-agent-memory/
├── AGENTS.md                        # 通用跨智能体规则入口（Antigravity / Codex / Cursor 等读取）
├── CLAUDE.md                        # Claude Code 入口（指向 AGENTS.md）
├── .gitignore                       # 默认忽略 .obsidian/ 与 attachments/
├── 00_AI_Memory/                    # AI 共享记忆区（可读写）
│   ├── MEMORY.md                    # 全局轻量索引（严格 ≤ 150 行，所有对话第一入口）
│   ├── user.md                      # 个人背景、能力基线与沟通偏好
│   ├── feedback.md                  # 纠偏与踩坑记录（高优先级约束）
│   ├── reference.md                 # 常用本地路径、开发环境与外部资料索引
│   ├── projects/                    # 活跃主线与短期项目（建议严控 2～3 个）
│   │   └── _template.md             # 新建项目模板
│   └── archive/                     # 已完成或废弃项目归档（平时不加载）
└── 10_Notes/                        # 个人日常笔记区（默认 AI 不读不改，仅明确提及时只读）
```

## 核心设计原则

1. **按需加载（省额度）**：每次新对话只强制读 `00_AI_Memory/MEMORY.md`（≤ 150 行），再根据任务按需读取对应子文件，严禁全库扫描。
2. **目录权限隔离**：`00_AI_Memory/` 允许 AI 读写；`10_Notes/` 为个人笔记区，未经明确提及不读不改；`.obsidian/` 与 `attachments/` 绝对忽略。
3. **手动口令驱动（防偷跑额度）**：不配置后台自动整理任务，仅在需要时手动触发：
   - **“更新记忆”**：提炼本次对话的结论、进度变化与纠偏规则，写入对应文件并同步 `MEMORY.md`。
   - **“整理记忆”**：检查 `00_AI_Memory/` 中的重复、冲突与过时内容，合并精简，将已完成/废弃项目移至 `archive/`。

## 3 分钟上手

1. **克隆或下载本仓库**，用 Obsidian 打开该文件夹作为你的本地知识库（Vault）。
2. **填写你的基础记忆**：按需修改 `00_AI_Memory/` 下的 `user.md`、`feedback.md`、`reference.md`，并复制 `projects/_template.md` 创建你的活跃项目。
3. **接入你的 AI 工具**：
   - 将该目录作为工作区（或跨工作区记忆入口）接入 Antigravity、Claude Code、Codex 或 Cursor。
   - 在你的全局规则中指向本目录的 `00_AI_Memory/MEMORY.md` 与 `AGENTS.md`。
4. **日常使用**：正常对话推进任务；阶段性收尾时发一句 **“更新记忆”**，每隔 1～2 周发一句 **“整理记忆”** 即可。

## 隐私提醒

如果你基于本模板填写了自己的真实个人信息、学习/工作记录或本地路径，**请务必将个人仓库设为 Private（私有）或仅保存在本地**，严禁将密码、API Key、服务器 IP 等凭据写入记忆文件。
