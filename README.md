# Embedded Skills

> 一套开源的嵌入式开发 Skill 集合，让 AI 编程助手更懂嵌入式。

## 这是什么？

Embedded Skills 是为 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)、[Cline](https://github.com/cline/cline) 等 AI 编程助手设计的 **Skill 包**。每个 Skill 是一个结构化的指令文件，教会 AI 如何高效完成嵌入式开发中的特定任务——从项目管理到编译调试。

**核心理念**：嵌入式开发有大量独特的工程实践（交叉编译、硬件调试、寄存器配置……），通用 AI 助手不懂这些。我们把这些知识封装成 Skill，让社区一起维护和迭代。

## Skills 列表

| Skill | 文件 | 说明 |
|-------|------|------|
| **project-context** | [`project-context/SKILL.md`](project-context/SKILL.md) | 项目上下文记忆库（Memory Bank）。基于 Cline Memory Bank 方法论，维护 `memory-bank/` 下的结构化记忆文件，解决跨会话连续性问题。 |
| **keil-build** | [`keil-build.md`](keil-build.md) | Keil MDK 编译自动化。自动检测 UV4 路径，代码修改后通过 hook 自动编译，回复前确认编译结果。 |

## 快速开始

### 1. 克隆或下载 Skill 文件

```bash
git clone https://github.com/ClingYang/Embedded_Skills.git
```

### 2. 复制到你的项目

将需要的 `.md` 文件复制到你的项目中，根据你使用的 AI 工具放到对应位置：

**Claude Code**：放到项目根目录或 `.claude/commands/` 下

**Cline**：放到 `.clinerules/` 或通过 Custom Instructions 引用

### 3. 开始使用

在对话中触发对应的 Skill 即可，例如说"初始化记忆库"来启动 project-context。

## 如何贡献

欢迎提交 PR！贡献方式：

1. **提交新 Skill**：在项目根目录创建 `skill-name.md`，按照现有格式编写
2. **改进现有 Skill**：直接修改对应的 `.md` 文件
3. **报告问题**：提 Issue 描述你遇到的场景

### Skill 编写规范

- 文件格式：Markdown，头部使用 YAML frontmatter（`name`、`description`）
- 内容风格：清晰的分步指令，配合 mermaid 流程图说明工作流
- 目标：让 AI 在读完 Skill 后，能像一个有经验的嵌入式工程师一样工作

## 项目结构

```
Embedded_Skills/
├── README.md              # 你在看的这个
├── project-context/       # 项目上下文记忆库 Skill
│   └── SKILL.md
└── keil-build.md          # Keil MDK 编译自动化 Skill
```

## 许可

MIT License - 自由使用、修改和分发。

---

**一起让 AI 更懂嵌入式！** 🔧
