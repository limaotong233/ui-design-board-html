# UI Design Board HTML

一个用于 Codex 的技能：根据原型文档、截图、现有路由或需求描述，生成单文件移动端 UI Design Board HTML。

## 特性

- 340×734 手机画板网格
- 默认、加载、空、错误及其他关键状态
- 单文件、零依赖、纯 HTML/CSS
- 中文友好，适合评审和交付

## 安装

将本仓库目录复制到 Codex 的 skills 目录，并保持目录名为 `ui-design-board-html`：

```bash
cp -R ui-design-board-html "$HOME/.codex/skills/ui-design-board-html"
```

安装后重启 Codex 或重新加载技能列表。

## 使用

```text
$ui-design-board-html 根据这份原型文档铺开所有页面和状态，生成设计板。
```

技能会先确认画板清单，再输出一个 `{项目名}-design-board.html` 文件。

## 目录

```text
ui-design-board-html/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## 许可证

MIT License，详见 [LICENSE](LICENSE)。
