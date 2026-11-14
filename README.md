# Awesome Claude Code Themes [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

> A curated list of themes, mods and tools for customizing [Claude Code](https://code.claude.com) — the brand-new desktop app "Code tab" colors + animated backgrounds (shipped Nov 14, 2026), plus the long-standing CLI/terminal theme system.

On Nov 14, 2026, Anthropic's [@ClaudeDevs](https://x.com/ClaudeDevs/status/2121392666244186327) announced that Claude Code on desktop now supports custom themes built as **mods**: you can change the Code tab's colors (light + dark) and add an animated backdrop behind the conversation, either by describing the look you want to Claude or by installing the official `theme-examples` plugin. This list tracks the official docs, the official example themes, and the community themes/tools that showed up on GitHub and X right after.

## Contents

- [Official](#official)
- [Desktop app (Code tab) themes — mods](#desktop-app-code-tab-themes--mods)
- [Theme editors / builders](#theme-editors--builders)
- [CLI / terminal theme tools](#cli--terminal-theme-tools)
- [Broader mod & plugin indexes](#broader-mod--plugin-indexes)
- [Guides & write-ups](#guides--write-ups)
- [Announcement & community reactions (X)](#announcement--community-reactions-x)
- [Contributing](#contributing)

## Official

- [Draw in the interface with a mod](https://code.claude.com/docs/en/plugins/mods/interface) — the API a theme mod actually calls: `$.theme.set()` sets colors + backdrop, `$.theme.clear()` removes them. Needs Claude Code 2.1.319+ for the backdrop API, 2.1.324+ for desktop Code tab colors.
- [Mods overview](https://code.claude.com/docs/en/plugins/mods/overview) — what a mod is: a plugin with a manifest + hooks file that can draw into Claude Code's own "render sites" (panes, the band above the prompt, the spinner, etc). Mods are **not sandboxed** — they run with your permissions and can't touch the permission prompt itself.
- [Mod UI element gallery](https://code.claude.com/docs/en/plugins/mods/gallery) — sample elements (text, buttons, fields, Markdown, code, diffs) a mod can draw.
- [Terminal config — create a custom theme](https://code.claude.com/docs/en/terminal-config#color-token-reference) — the older, separate CLI theming system: JSON files in `~/.claude/themes/*.json`, selected via `"theme": "custom:<id>"` in `settings.json`.
- [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) — Anthropic's official plugin directory; install the announced example pack with `/plugin install theme-examples@claude-plugins-official`, then `/custom-theme` to preview/apply one of its 20 scenes (6 light: Honu Lagoon, Koi Mosaic, Halftone Dawn, Plotter Tide, Dither Dunes, Paper Garden · 14 dark: Night Reef, Aurora, Ember, Deep Water, Snow Pines, Braille Stars, Block Clouds, Vector Range, Departure Board, Blueprint, Halftone Dusk, Plotter Tide Night, Dither Dunes Night, Paper Garden Kraft). `/custom-theme off` removes it; `/fireworks` (on by default on "merged") can be toggled with `/fireworks auto off`.

## Desktop app (Code tab) themes — mods

Community themes built specifically as mods for the new Code tab backdrop/color API.

- [ishuagrawal/claude-code-themes](https://github.com/ishuagrawal/claude-code-themes) — animated themes for the Code tab, built as Claude Code mods.
- [CodySpooner/ClaudeCodeThemes](https://github.com/CodySpooner/ClaudeCodeThemes) — six animated themes plus a themed HUD for the desktop app.
- [system643/claude-code-themes](https://github.com/system643/claude-code-themes) — 33 themes: a plugin with animated pixel-art banners/status line, plus a companion desktop app that themes external terminals (Windows Terminal, iTerm2, Ghostty, kitty) with palettes, wallpapers and live shaders.
- [SpaceMolt/claude-code-theme](https://github.com/SpaceMolt/claude-code-theme) — SpaceMolt-styled theme for the desktop app.
- [danishmughal/claude-code-themes](https://github.com/danishmughal/claude-code-themes) — Monokai Pro palette mod for markdown/code-block rendering.
- [0toshigami/claude-desktop-themes](https://github.com/0toshigami/claude-desktop-themes) — themes plus live ASCII wallpapers.
- [rinn7e/claude-desktop-theme-tuner](https://github.com/rinn7e/claude-desktop-theme-tuner) — pick, tune and copy a color theme with a live preview.
- [pcastro93/claude-desktop-themes](https://github.com/pcastro93/claude-desktop-themes) — color themes applied as CSS variable overrides from DevTools.
- [shadownrx/claude-desktop-themes](https://github.com/shadownrx/claude-desktop-themes) — unofficial color themes for Claude Desktop on macOS.
- [jakebrand212/claude-desktop-themes-mac](https://github.com/jakebrand212/claude-desktop-themes-mac) — Mac build plus three live wallpapers.
- [Pulala-180/claude-desktop-theme](https://github.com/Pulala-180/claude-desktop-theme) — dynamic video/aurora background injector via Frida + CDP/CSS/Canvas. ⚠️ Unofficial injection method, not the official mod API — review the code before running it.

## Theme editors / builders

- [FEIF-L/claude-code-theme-editor](https://github.com/FEIF-L/claude-code-theme-editor) — visual editor with live preview, all 72 color tokens, one-click JSON export.
- [Piebald-AI/tweakcc](https://github.com/Piebald-AI/tweakcc) — GUI to customize Claude Code's system prompts, toolsets, input highlighting, themes, thinking verbs, spinners and more (native + npm installs, all platforms).

## CLI / terminal theme tools

- [Piebald-AI/claude-code-themes](https://github.com/Piebald-AI/claude-code-themes) — community CLI themes, applied via `tweakcc`.
- [ashwingopalsamy/claude-code-theme](https://github.com/ashwingopalsamy/claude-code-theme) — Claude-aligned VS Code theme system, dark/light + high-contrast, WCAG-validated contrast.
- [alfredomtx/claude-theme-sync](https://github.com/alfredomtx/claude-theme-sync) — syncs Claude Code's theme with macOS dark/light mode automatically.
- [rafsanmuhammed/claude-code-themes](https://github.com/rafsanmuhammed/claude-code-themes) — community CLI theme pack.
- [Jhonatan-de-Souza/ClaudeMods](https://github.com/Jhonatan-de-Souza/ClaudeMods) — Claude Tools menu, zen mode, terminal themes, effort/mode controls.

## Broader mod & plugin indexes

For everything that isn't a theme (status lines, hooks, agents, skills):

- [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) — the big general-purpose Claude Code awesome list.
- [karanb192/awesome-claude-code-mods](https://github.com/karanb192/awesome-claude-code-mods) — 8,000+ mods indexed with what each one can access before you install it.
- [wh000wh000/awesome-claude-mods](https://github.com/wh000wh000/awesome-claude-mods) — evidence-graded mod/plugin/hook index, rebuilt every 2 hours.

## Guides & write-ups

- [claudelog.com — What are Mods in Claude Code](https://claudelog.com/faqs/what-are-mods-in-claude-code/)
- [Vincent Qiao — Claude Code `/theme` deep dive (CLI terminal themes)](https://blog.vincentqiao.com/posts/claude-code-theme/)
- [wmedia.es — Claude Code custom themes](https://wmedia.es/en/tips/claude-code-custom-themes)
- [wmedia.es — Claude Code mods & custom UI](https://wmedia.es/en/tips/claude-code-mods-custom-ui)

## Announcement & community reactions (X)

- [@ClaudeDevs — the official announcement](https://x.com/ClaudeDevs/status/2121392666244186327) (15k+ likes): "You can now build custom themes for Claude Code on desktop with mods."
- [@AGTPinsights — full breakdown](https://x.com/AGTPinsights/status/2121408365418995980): credits the original feature request to user Marko Vineli (17 days turnaround), built mainly by Daisy Hollman, Keeley Hammond and Chaoshuai (@LvChaoShuai) of the Claude Code team; notes the backdrop can react to session events (fireworks on PR merge, mood shift on failing tests).
- [@ai_algoit — version requirements & scope](https://x.com/ai_algoit/status/2121468325779874241): local sessions only for now (cloud coming soon), terminal mode keeps its own colors with no backdrop, exact version gates for the backdrop vs. color APIs.
- [@ljamest92 — the full 20-theme list from `theme-examples`](https://x.com/ljamest92/status/2121410231855104211) with `/custom-theme`, `/custom-theme <name>` and `/fireworks` usage.
- [@hany99dev — step-by-step setup](https://x.com/hany99dev/status/2121411361716765057) via Settings → Customize → Plugins → Discover.
- [@calay_ai — the security caveat, in detail](https://x.com/calay_ai/status/2121517742650241027): a theme is executable, unsandboxed code — install mods only from sources you trust.
- [@Tuminha_dds — practical weekend notes](https://x.com/Tuminha_dds/status/2121513701505167380), including `/fireworks auto off`.
- [@testingcatalog — breaking coverage](https://x.com/testingcatalog/status/2121399402141233334).

## Contributing

Found a theme, mod or write-up that belongs here? Open a PR adding one link per line, in the right section, with a short factual description (no self-promotion fluff). Please avoid duplicate entries and dead links.

## License

[CC0](LICENSE) — to the extent possible under law, no rights reserved.
