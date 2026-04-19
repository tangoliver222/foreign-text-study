# Foreign Text Study — 外语文本学习助手

一个多维度的外语学习插件，支持英语和意大利语文本分析。

[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Skill-blue)](https://claude.ai)

## 功能

- **词汇提取** — 根据你的水平筛选生词，带音标、例句和记忆技巧
- **文章大意** — 快速把握文章核心内容和作者意图
- **文化注解** — 解释文化现象、历史典故、社会背景
- **地道表达** — 学习母语者常用的 idiom 和固定搭配
- **语法分析** — 时态、语态、从句等深度分析
- **风格解读** — 作者写作风格和修辞手法
- **意义启示** — 文章深层含义和延伸思考

## 支持的语言

- **English** — 英语
- **Italiano** — 意大利语

## 水平等级

### 英语

| 等级 | 说明 |
|------|------|
| A1-A2 | 初中级 — 基础词汇，简易时态 |
| B1 | 中级 — CET-4 水平 |
| B2 | 中高级 — CET-6 水平 |
| C1 | 高级 — 雅思 7.0+ |
| C2 | 母语级 |

### 意大利语

| 等级 | 说明 |
|------|------|
| A1-A2 | 初级 |
| B1-B2 | 中级 |
| C1 | 高级 |
| C2 | 母语级 |

## 安装方法

### 方法一：从 GitHub 安装

1. 克隆仓库：
```bash
git clone https://github.com/yourusername/foreign-text-study.git
```

2. 将插件文件夹复制到 Claude Code 插件目录：
```bash
cp -r foreign-text-study ~/.claude/plugins/
```

3. 重启 Claude Code

### 方法二：手动安装

1. 下载或克隆仓库
2. 将 `foreign-text-study` 文件夹放入 `~/.claude/plugins/` 目录
3. 确保目录结构如下：
```
~/.claude/plugins/foreign-text-study/
├── .claude-plugin/
│   └── plugin.json
└── skills/
    └── text-analyzer/
        └── SKILL.md
```

## 使用方法

1. **激活 Skill** — 在 Claude Code 中粘贴外语文章
2. **确认语言和水平** — 首次使用时 Claude 会询问：
   - 文章语言：英语 / 意大利语
   - 你的水平等级（如 B1、N2 等）
3. **获得分析结果** — Claude 会按照 7 个维度全面分析文章

## 分析框架

| 模块 | 内容 |
|------|------|
| 词汇表 | 生词+音标+例句+记忆技巧 |
| 文章大意 | 中文总结 |
| 文化注解 | 典故/文化现象 |
| 地道表达 | 惯用语 |
| 语法分析 | 时态/从句/特殊句式 |
| 风格解读 | 修辞/写作手法 |
| 意义启示 | 深层含义 |

## 示例

输入一篇英语或意大利语文章，指定你的水平（如"B1水平"），即可获得完整分析。

## 项目结构

```
foreign-text-study/
├── .claude-plugin/
│   └── plugin.json       # 插件配置
├── skills/
│   └── text-analyzer/
│       └── SKILL.md      # 核心 Skill 定义
├── LICENSE               # MIT 许可证
└── README.md             # 本文档
```

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！
# foreign-text-study-
# foreign-text-study-
# foreign-text-study-
