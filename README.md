# OBRA — Obsidian Theme

Dark and light themes for **Oxford Brookes Racing Autonomous (OBRA)**, the Formula Student UK driverless team. Colours come from the team's brand guidelines and match the [OBRA VS Code theme](https://github.com/switchblade34/Oxford-Brookes-Racing-Autonomous-VS-Code-Theme).

![OBRA dark theme](images/dark.png)

![OBRA light theme](images/light.png)

## Themes

| Mode | Description |
| :--- | :--- |
| **Dark** | True black (`#000000`) background, sidebars, menus and settings, so it works well on OLED screens. |
| **Light** | White editor with neutral grey surfaces and deeper brand colours that stay readable on light backgrounds. |

Switch between them in **Settings → Appearance → Base color scheme**.

## Brand colours

| Colour | Hex | Used for |
| :--- | :---: | :--- |
| Racing Pink | `#CD214D` | Accent (dark mode), odd headings, light-mode pane lines |
| Neo Turquoise | `#00ADAF` | Accent (light mode), even headings, links, tags, dark-mode pane lines |
| Ash | `#C0C0C0` | Text selection and highlights (dark mode) |
| Carbon Grey | `#5B6066` | Comments and muted text (light mode), won't-do checkbox |
| Glacier White | `#FFFFFF` | Editor background (light mode) |

Headings alternate between pink (levels 1, 3, 5) and turquoise (levels 2, 4, 6). Code blocks use the same syntax colours as the VS Code theme.

## Won't-do tasks

Put a `-` in the box to mark a task as cancelled:

```markdown
- [ ] open
- [x] done
- [-] won't do
```

A won't-do task has a grey box with an X, and its text is struck through and greyed. It works in Live Preview and Reading view. Clicking the box clears it, the same as for a done task.

## Install

**From the community themes list** (once approved): **Settings → Appearance → Themes → Manage**, search for *OBRA*, then **Install and use**.

**Manually:**
1. Download `manifest.json` and `theme.css` from this repo.
2. Put them in `<your vault>/.obsidian/themes/OBRA/`.
3. In **Settings → Appearance → Themes**, refresh the list and choose **OBRA**.

## Tips

- **Context menus:** turn off **Settings → Appearance → Advanced → Native menus** so right-click menus use the theme. Native menus are drawn by the operating system and cannot be themed.
- **Accent colour:** the theme defaults to pink (dark) and turquoise (light). Choosing your own under **Settings → Appearance → Accent colour** overrides it.
- **Callouts** use Obsidian's default colours.

## Licence

Copyright (c) 2026 Mihir Gohad. Licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). See [LICENSE](LICENSE).

The Oxford Brookes Racing Autonomous name, logo and brand colours belong to the team.
