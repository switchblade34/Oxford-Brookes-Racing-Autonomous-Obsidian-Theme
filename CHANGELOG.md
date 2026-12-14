# Change Log

All notable changes to the **OBRA** Obsidian theme are recorded here.

## [1.1.1]

- The X on won't-do checkboxes is now drawn with CSS gradients instead of a mask, which the community review flagged as only suported on Obsidian 1.4.5+. It looks almost the same.

## [1.1.0]

New feature: tasks can now be shown as "won't do".

- Write `- [-] task` to mark a task as cancelled.
- The checkbox is filled with Carbon Grey and shows an X, and the task text is struck through and greyed.
- Works in Live Preview and Reading view, in both light and dark mode.
- Open and done tasks are unchanged, including subtasks nested under a won't-do task.

## [1.0.5]

- Removed the `license` field from `manifest.json`, which the community review flagged as unknown. The licence is unchanged and stays in `LICENSE`.

## [1.0.4]

- Bold and italic text now use the normal text colour in both light and dark themes.
- The status bar in dark mode now has a pink top border and a turquoise side border, the reverse of light mode.

## [1.0.3]

- Restored the theme name to `OBRA` in `manifest.json`. Theme names cannot be changed once listed, so the `obra` rename in 1.0.1 and 1.0.2 had hidden the theme from the directory.

## [1.0.2]

- Fixed the file info popout (last modified and created) being white text on a white background in the light theme.

## [1.0.1]

- Fixed both community review warnings: the theme name is no longer all caps (now `obra`), and the licence name is set in `manifest.json`.

## [1.0.0]

First release.

- Dark theme with a pure black (`#000000`) background for OLED screens.
- Light theme with white and neutral grey surfaces.
- Racing Pink and Neo Turquoise from the team brand guidelines for headings, links, tags and accents.
- Code block syntax colours matched to the OBRA VS Code theme.
- Accent colour follows Settings → Appearance → Accent colour. The defaults are pink in dark mode and turquoise in light mode.
