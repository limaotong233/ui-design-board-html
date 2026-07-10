# UI Design Board HTML

[English README](README.md)

一个通用的 Agent Skill：将产品需求、原型文档、截图、路由或用户故事，转换成单文件移动端 UI 设计板 HTML。

本技能遵循 Agent Skills 生态中常见的 `SKILL.md` 目录格式。核心技能不依赖特定模型、SDK、前端框架、运行时、外部资源或 MCP 服务。

## 特性

- 340×734 移动端手机画板，并以响应式网格排列
- 默认、加载、空、错误、权限、校验等关键状态
- 单文件、零依赖 HTML 输出
- 使用 HTML/CSS 和系统字体模拟 UI
- 中文友好，也支持根据其他语言输入生成内容
- 适合设计评审、产品讨论和开发交付

## 兼容平台

核心文件是 `SKILL.md`。只要平台支持 Agent Skills 格式，或支持从技能目录加载 `SKILL.md`，就可以使用本技能，包括：

- Codex
- Claude Code
- Claude.ai Skills
- 其他支持 `SKILL.md` 的 Agent 工具

`agents/openai.yaml` 是可选的 OpenAI 兼容界面元数据。不支持该文件的平台可以直接忽略。

## 安装

### Codex

使用 GitHub CLI：

```bash
gh skill install limaotong233/ui-design-board-html ui-design-board-html \
  --agent codex --scope user
```

手动安装：

```bash
mkdir -p "$HOME/.codex/skills"
git clone https://github.com/limaotong233/ui-design-board-html.git \
  "$HOME/.codex/skills/ui-design-board-html"
```

如果只想在某个项目中使用，请将技能复制到当前 Codex 使用的项目级技能目录。

### Claude Code

使用 GitHub CLI：

```bash
gh skill install limaotong233/ui-design-board-html ui-design-board-html \
  --agent claude-code --scope user
```

安装到个人技能目录：

```bash
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/limaotong233/ui-design-board-html.git \
  "$HOME/.claude/skills/ui-design-board-html"
```

安装到项目目录，便于团队共享：

```bash
mkdir -p .claude/skills
git clone https://github.com/limaotong233/ui-design-board-html.git \
  .claude/skills/ui-design-board-html
```

如果平台不支持实时加载，安装后请重启 Agent 或新建会话。

### 其他 Agent 平台

将仓库目录复制到目标平台的技能目录，或直接将 `SKILL.md` 作为系统提示词/项目级 Agent 指令使用。如果平台要求目录名与技能名一致，请保留目录名 `ui-design-board-html`。

## 使用方式

支持显式调用的平台可以使用：

```text
$ui-design-board-html 根据这份原型铺开所有移动端页面，并补充关键状态，生成完整设计板。
```

不支持 `$skill-name` 语法时，可以使用自然语言：

```text
使用 UI Design Board HTML 工作流，将这份原型中的所有页面和关键状态铺开成一个静态 HTML 设计板。
```

技能会先识别画板清单，再生成 `{项目名}-design-board.html`。

## 支持的输入

- 产品需求或 Markdown 文档
- 截图和视觉参考
- 已有路由表或页面目录
- 用户故事和验收标准
- 口头描述的页面与状态

## 输出约束

- 输出一个独立 HTML 文件
- 不引用外部 CSS、JavaScript、字体或图片 URL
- 按产品流程排列移动端画板
- 同一页面的状态变体相邻排列
- 用静态视觉呈现状态，不实现业务逻辑

## 仓库结构

```text
ui-design-board-html/
├── SKILL.md
├── README.md
├── README.zh-CN.md
├── LICENSE
└── agents/
    └── openai.yaml  # 可选的 OpenAI 兼容界面元数据
```

## 开发与贡献

本技能是纯指令文件，无需构建。提交修改前请检查：

1. `SKILL.md` 以合法 YAML frontmatter 开始。
2. `name` 使用小写字母、数字和连字符，并与目录名一致。
3. `description` 足够具体，便于 Agent 自动判断是否激活。
4. Markdown 代码块和链接格式正确。
5. 至少使用一份文档输入和一张截图输入测试技能。

## 许可证

MIT License，详见 [LICENSE](LICENSE)。

## 平台文档

- [Codex](https://developers.openai.com/codex/use-cases)
- [Claude Code Skills](https://code.claude.com/docs/en/slash-commands)
- [Claude Skills 概览](https://claude.com/docs/skills/overview)
