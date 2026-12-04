# Generate the list

This file is the maintainer guide. The public [`README.md`](../README.md) is the user-facing list only and does not include these generator instructions.

`README.md` is generated from one YAML file per entry in [`data/entries/`](../data/entries/). Edit the YAML files, then regenerate. Do not edit `README.md` by hand.

```bash
python3 scripts/generate_readme.py
```

Requires Python 3 and [PyYAML](https://pypi.org/project/PyYAML/) (`pip install pyyaml`).

Published entries are grouped by category. Each item shows the English blurb and a `推荐理由` line from `reason`. `stack`, `pricing`, and `notes` are included when set. Skill entries also include the full `prompt` in a fenced code block. Newlines in `prompt` are preserved; the generator does not fold that field the way it folds `blurb`, `reason`, and `notes`.

## Categories

Categories are job/intent based, not packaging. The generator accepts only these ten values. `design-tool`, `toolsite`, and `designer-site` are not valid and are not aliases.

| `category` | README heading | Intent |
| --- | --- | --- |
| `create` | Create | Products you open to make or iterate UI and prototypes (wireframe, hi-fi, edit). 创作工具. |
| `workspace` | Workspace | Canvas-first AI workspaces that route generation, tools, assets, and tasks. Not UI-specific design products. 画布工作台. |
| `components` | Components | Shippable kits or parts for a project or design file. 可交付组件. Static shippable parts belong here. |
| `font` | Fonts | Type libraries and font services. 字体库与字体服务. |
| `motion` | Motion | Cursor, scroll, transition, and micro-interaction. 动效与交互. |
| `inspiration` | Inspiration | Galleries, reference sites, and crafted experiential sites. 灵感与参考. |
| `portfolio` | Portfolios | Personal homepages and portfolios of individual designers or makers. 个人主页与作品集. |
| `learn` | Learn | Teaching sites and tutorial brands that systematically teach software or creative craft. 教学与课程. |
| `plugin` | Plugins | Figma, Framer, and Sketch host extensions. 宿主插件. |
| `skill` | Skills | Curated design prompts for agents and practitioners. 设计类提示词. |

`create` is for making or iterating UI and prototypes. `workspace` is for canvas-first AI workspaces that route generation, tools, assets, and tasks, and is not a UI-specific design product. Pure chat apps and one-shot image sites stay out of both.

`font` is for type libraries and font services you choose or self-host. Font preview and typesetting tools you open to inspect type stay in `create`.

`learn` is for teaching hubs and tutorial brands. `inspiration` stays galleries, crafted experiential sites, and aesthetic reference — not teaching channels, and not personal homepages or portfolios. Those go in `portfolio`. One-off blog posts and bare docs sites are not `learn`.

`skill` is the ninth category. It is for curated design prompts, not products. `url` is optional. `prompt` is required and non-empty, and the README prints that text in a fenced code block. The name is a markdown link only when `url` is set; a skill with no `url` is skipped by the duplicate-url check.

A collection expands to individual entries. Showcase sites are usually not entries unless they are inspiration sources.

## Fields

| Field | Required | Notes |
| --- | --- | --- |
| `name` | yes | Display name |
| `url` | yes, except `skill` | Canonical `https` URL. Required for every category other than `skill`, and must be `https` whenever it is set. Optional for `skill`: omit it to publish a prompt with no link. A skill with no `url` is not rendered as a markdown link and is skipped by the duplicate-url check. A skill that does set `url` keeps the usual link rendering and uniqueness rules. |
| `type` | yes | `single-tool`, `component`, `collection`, or `prompt`. `single-tool` is a single-purpose product (单一目的的产品). `prompt` is a reusable prompt. |
| `category` | yes | `create`, `workspace`, `components`, `font`, `motion`, `inspiration`, `portfolio`, `learn`, `plugin`, or `skill` |
| `blurb` | yes | Short English one-liner |
| `stack` | no | List of strings |
| `pricing` | no | Short note |
| `reason` | yes | Recommendation reason (Chinese or English) |
| `notes` | no | Risks or caveats |
| `prompt` | required for `skill` | Full prompt text. Required and non-empty when `category` is `skill`. Not allowed on other categories. Newlines are preserved. |
| `status` | yes | `published` |
| `updated` | yes | ISO date (`YYYY-MM-DD`) |
