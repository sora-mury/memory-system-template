---
name: memory-system-template
description: 双层记忆系统模板 - LanceDB结构化记忆 + QMD文档检索。适用于团队协作知识管理。
---

# Memory System Template

双层记忆系统模板，提供开箱即用的记忆管理框架。

## 概述

本模板提供一套分工明确的记忆体系：

| 层级 | 组件 | 用途 |
|------|------|------|
| 短期 | LanceDB Pro | 结构化长期记忆（偏好、事实、决策） |
| 长期 | QMD + Markdown | 文档型记忆（任务记录、技术方案、SOP） |

## 核心特性

- **自动双写**：LanceDB写入自动同步Markdown
- **Scope隔离**：支持global、project、user、agent多级别
- **检索互补**：向量+关键词混合检索
- **任务落盘**：协作任务可追溯

## 文件结构

```
your-agent/
├── memory/                    # 本地记忆目录
│   ├── YYYY-MM-DD.md         # 每日工作日志
│   └── IMPORTANT_MEMORIES.md # 重要记忆汇总
├── skills/                    # 技能目录
└── ...

shared/
├── tasks/                     # 协作任务目录（可选）
│   ├── pending/              # 待接取任务
│   ├── in-progress/          # 进行中任务
│   └── completed/            # 已完成任务
└── ...
```

## 快速开始

### 1. 安装依赖

```bash
# 安装 QMD（用于文档检索）
npm install -g qmd

# 安装 LanceDB Pro（用于向量记忆）
# 参考：https://github.com/MemTensor/memory-lancedb-pro
```

### 2. 配置Scope

根据团队情况设置记忆Scope：

| Scope | 用途 |
|-------|------|
| `global` | 团队共享知识 |
| `project:<name>` | 项目级记忆 |
| `user:<name>` | 用户个人偏好 |
| `agent:<id>` | Agent私有记忆 |

### 3. 初始化QMD索引

```bash
# 添加记忆目录到索引
qmd collection add /path/to/agent/memory --name agent-memory --mask "**/*.md"

# 生成向量
qmd embed
```

## 使用规范

### 记忆写入规则

| 信息类型 | 推荐存储 |
|----------|----------|
| 短而稳定（偏好、事实、决策） | LanceDB |
| 长而复杂（方案、记录、文档） | Markdown |

### Scope使用指引

- **user:xxx** - 用户个人偏好
- **global** - 团队共享规范
- **agent:xxx** - Agent个人经验
- **project:xxx** - 项目级知识

### 任务落盘（可选）

在飞书/Discord群聊接任务时：

```markdown
shared/tasks/in-progress/[日期]-[负责人]-[任务名].md
```

```markdown
---
owner: agent-name
collaborators: []
status: in-progress
created: 2026-03-15
---

## 任务描述
一句话描述

## 执行记录
- [2026-03-15 14:00] 开始执行
```

## API参考

### LanceDB

```javascript
// 存储记忆
memory_store({
  text: "记忆内容",
  category: "fact|decision|preference",
  scope: "global|agent:xxx|user:xxx",
  importance: 0.7
})

// 召回记忆
memory_recall({
  query: "搜索关键词",
  scope: "global"
})

// 查看统计
memory_stats()
```

### QMD

```bash
# 搜索文档
qmd query "关键词"

# 添加集合
qmd collection add /path --name name --mask "**/*.md"

# 更新索引
qmd update && qmd embed
```

## 注意事项

1. **条文化**：LanceDB单条不超过500字符
2. **原子化**：每条记忆只表达一件事
3. **定期审计**：每月运行记忆质量检查
4. **命名规范**：日期格式统一 YYYY-MM-DD.md

## 扩展建议

- 定时任务自动整理每日记忆
- 重要决策自动打标
- 跨Agent记忆同步机制
- NAS备份策略

---

*基于 OpenClaw 记忆系统实践*
