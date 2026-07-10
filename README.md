# UI Design Board HTML

一个遵循 `SKILL.md` 规范的通用 AI Agent 技能：根据原型文档、截图、现有路由或需求描述，生成单文件移动端 UI Design Board HTML。

本技能不绑定特定模型、客户端或 Agent 平台。只要平台支持类似 `SKILL.md` 的技能/提示词扩展机制，就可以将它作为工作流指令使用。

## 特性

- 340×734 手机画板网格
- 默认、加载、空、错误及其他关键状态
- 单文件、零依赖、纯 HTML/CSS
- 中文友好，适合评审和交付

## 安装

将本仓库目录复制到目标 Agent 平台的 skills 目录，并保持目录名为 `ui-design-board-html`。具体目录以目标平台的技能加载规则为准，例如：

```bash
# 以某个平台的 skills 目录为例
cp -R ui-design-board-html "$HOME/.agent/skills/ui-design-board-html"
```

安装后重启 Agent 或重新加载技能列表。也可以直接读取 `SKILL.md`，将其内容作为系统提示词或项目级 Agent 指令使用。

## 使用

```text
$ui-design-board-html 根据这份原型文档铺开所有页面和状态，生成设计板。
```

如果目标平台不支持 `$skill-name` 语法，可直接使用自然语言触发：

```text
根据这份原型文档，使用 UI Design Board HTML 工作流铺开所有页面和状态，生成单文件设计板。
```

技能会先确认画板清单，再输出一个 `{项目名}-design-board.html` 文件。

## 目录

```text
ui-design-board-html/
├── SKILL.md
├── README.md
├── LICENSE
└── agents/
    └── openai.yaml  # 可选的 OpenAI 兼容界面元数据
```

`SKILL.md` 是核心文件；`agents/openai.yaml` 仅供支持该元数据格式的平台使用，其他平台可以忽略。

## 许可证

MIT License，详见 [LICENSE](LICENSE)。
