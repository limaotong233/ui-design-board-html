# UI Design Board HTML

[中文说明](README.zh-CN.md)

A portable Agent Skill that turns product requirements, prototypes, screenshots, routes, or user stories into a single-file mobile UI design board in HTML.

It follows the `SKILL.md` format used by Agent Skills-compatible tools. The core skill does not require a specific model, SDK, framework, runtime, external asset, or MCP server.

## Features

- 340×734 mobile phone artboards arranged in a responsive grid
- Default, loading, empty, error, permission, validation, and other key states
- Single-file, zero-dependency HTML output
- Pure HTML/CSS UI mockups with a system-font stack
- Chinese-friendly copy and layout, while supporting any language in the input
- Static visual output for review, handoff, and product discussion

## Compatibility

The core file is `SKILL.md`. It can be used by any Agent platform that supports the Agent Skills format or a compatible prompt/skill directory, including:

- Codex
- Claude Code
- Claude.ai Skills
- Other tools that load a folder containing `SKILL.md`

Platform-specific metadata in `agents/openai.yaml` is optional. Platforms that do not use it can ignore the file.

## Installation

### Codex

Using GitHub CLI:

```bash
gh skill install limaotong233/ui-design-board-html ui-design-board-html \
  --agent codex --scope user
```

Manual installation:

```bash
mkdir -p "$HOME/.codex/skills"
git clone https://github.com/limaotong233/ui-design-board-html.git \
  "$HOME/.codex/skills/ui-design-board-html"
```

For project-local use, place the skill in the project skill directory supported by your Codex surface.

### Claude Code

Using GitHub CLI:

```bash
gh skill install limaotong233/ui-design-board-html ui-design-board-html \
  --agent claude-code --scope user
```

Manual user-level installation:

```bash
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/limaotong233/ui-design-board-html.git \
  "$HOME/.claude/skills/ui-design-board-html"
```

For a project-shared installation, clone it to:

```bash
mkdir -p .claude/skills
git clone https://github.com/limaotong233/ui-design-board-html.git \
  .claude/skills/ui-design-board-html
```

Restart the Agent or start a new session after installation if the platform does not support live skill reloads.

### Other Agent platforms

Copy the repository directory into the platform's skill directory, or provide `SKILL.md` as a reusable system/project instruction. Keep the directory name as `ui-design-board-html` when the platform requires the folder name to match the `name` field.

## Usage

If the platform supports explicit skill invocation:

```text
$ui-design-board-html Generate a complete mobile UI design board from this prototype, including all important page states.
```

Natural-language invocation also works:

```text
Use the UI Design Board HTML workflow to lay out every page and important state from this prototype as a single static HTML design board.
```

The skill first identifies the artboard list, then produces `{project-name}-design-board.html`.

## Expected input

The skill can work from:

- Product requirements or Markdown documents
- Screenshots and visual references
- Existing route tables or page directories
- User stories and acceptance criteria
- A concise verbal page/state description

## Output rules

- One standalone HTML file
- No external CSS, JavaScript, fonts, or image URLs
- Mobile artboards ordered by product flow
- Each page's variants grouped together
- Key states represented visually rather than implemented as business logic

## Repository structure

```text
ui-design-board-html/
├── SKILL.md
├── README.md
├── README.zh-CN.md
├── LICENSE
└── agents/
    └── openai.yaml  # Optional OpenAI-compatible UI metadata
```

## Development

The skill is instruction-only and has no build step. Before submitting a change:

1. Check that `SKILL.md` starts with valid YAML frontmatter.
2. Keep `name` lowercase, hyphenated, and consistent with the directory name.
3. Keep the description specific enough for automatic activation.
4. Check Markdown code blocks and links.
5. Test the skill with at least one document-based input and one screenshot-based input.

## License

MIT License. See [LICENSE](LICENSE).

## Platform documentation

- [Codex](https://developers.openai.com/codex/use-cases)
- [Claude Code skills](https://code.claude.com/docs/en/slash-commands)
- [Claude Skills overview](https://claude.com/docs/skills/overview)
