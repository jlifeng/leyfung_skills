# leyfung_skills

[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skills-blue)](https://claude.ai/code)

> 我的 Claude Code 个人技能合集仓库

## 📖 简介

本仓库收录了我为 Claude Code 编写的自定义技能(skills)，用于扩展 Claude Code 的能力。

## 📁 技能列表

| 技能名称 | 描述 | 状态 |
|---------|------|------|
| [yzj-form-parser](./skills/yzj-form-parser/) | 云之家表单数据解析与构建技能，支持推送数据解析和审批发起数据构建 | ✅ 可用 |
| [agents-symlink-manager](./skills/agents-symlink-manager/) | 为 AGENTS.md 配置文件创建符号链接到多个 AI 工具目录，实现一处修改、多处生效的配置同步 | ✅ 可用 |

## 🚀 使用方法

### 方法一：直接复制到 Claude Code skills 目录

将需要的技能复制到 Claude Code 的 skills 目录：

```bash
# Windows
cp -r skills/yzj-form-parser ~/.claude/skills/

# macOS / Linux
cp -r skills/yzj-form-parser ~/.claude/skills/
```

### 方法二：克隆整个仓库

```bash
# 克隆仓库
git clone https://github.com/leyfung/leyfung_skills.git

# 复制技能到 Claude Code
cp -r leyfung_skills/skills/* ~/.claude/skills/
```

## ➕ 添加新技能

1. 在 `skills/` 目录下创建新的技能文件夹
2. 编写 `SKILL.md` 文件（技能定义）
3. 编写 `README.md` 文件（技能说明）
4. 更新本文件的技能列表

### 技能目录结构

```
leyfung_skills/
├── README.md           # 仓库说明
└── skills/
    ├── yzj-form-parser/
    │   ├── SKILL.md    # 技能定义
    │   ├── README.md   # 技能说明
    │   └── references/ # 参考文档
    ├── agents-symlink-manager/
    │   └── SKILL.md    # 技能定义
    └── your-new-skill/
        ├── SKILL.md
        └── README.md
```

## 📝 技能开发指南

### SKILL.md 基本格式

```markdown
---
name: your-skill-name
description: 技能描述，用于触发匹配
---

# 技能详细说明

## 概述
...

## 使用示例
...
```

### 最佳实践

1. **描述精准**：description 要能准确描述技能用途，便于 Claude 自动匹配
2. **文档完整**：提供清晰的使用示例和注意事项
3. **结构清晰**：使用 Markdown 标题层级组织内容
4. **参考分离**：复杂内容可拆分到 `references/` 目录

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License
