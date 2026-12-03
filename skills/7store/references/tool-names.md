# What each tool calls things

The glossary uses generic terms; this file records what each tool actually calls them on screen. Each section lists only what differs from the generic term; read only the section for the tool the user is using.

These are facts that change: each section carries the date it was checked, and the older the date, the more likely it is out of date. For anything marked "Not found" or missing here, check the official docs or say you don't know; never guess.

## Claude Code (checked 2026-11-28)
- Standing instructions: `CLAUDE.md` (project root or `.claude/CLAUDE.md`); global at `~/.claude/CLAUDE.md`; reads `AGENTS.md` when the project has no `CLAUDE.md`
- Global layer: `~/.claude/`
- Settings: `settings.json` (`~/.claude/`, project `.claude/`); the project's override the personal ones
- Skills: `~/.claude/skills/`, project `.claude/skills/`
- Hooks: in `settings.json`
- Memory: auto memory, in `~/.claude/projects/<project>/memory/`; `MEMORY.md` is the index, read at the start of every session, other pages only when needed
- Subagents: `~/.claude/agents/`, project `.claude/agents/`
- Plugins, marketplace: plugin, marketplace
- MCP: project `.mcp.json`; personal in `~/.claude.json`
- Compacting: `/compact`
- Models: Fable, Opus, Sonnet, Haiku

## Codex (checked 2026-11-28)
- Standing instructions: `AGENTS.md`; global at `~/.codex/AGENTS.md`
- Global layer: `~/.codex/`
- Settings: `~/.codex/config.toml`, project `.codex/config.toml`
- Skills: `~/.agents/skills/`, project `.agents/skills/`
- Hooks: `hooks.json` (`~/.codex/`, project `.codex/`), or `[hooks]` in `config.toml`
- Memory: memories, off by default; generated automatically once on, set with `/memories`
- Subagents: `~/.codex/agents/`, project `.codex/agents/`
- Plugins, marketplace: plugin; the catalog is the Plugins Directory, browsed with `/plugins` in the CLI
- MCP: `[mcp_servers.<name>]` in `config.toml`
- Compacting: `/compact`
- Models: the GPT family (version names change often)

## Gemini CLI (checked 2026-12-01)
Free users have moved to Antigravity CLI.
- Standing instructions: `GEMINI.md`; global at `~/.gemini/GEMINI.md`; the file name can be changed in settings (e.g. to `AGENTS.md`)
- Global layer: `~/.gemini/`
- Settings: `~/.gemini/settings.json`, project `.gemini/settings.json`; the project's override the personal ones
- Skills: `~/.gemini/skills/` or `~/.agents/skills/`; project `.gemini/skills/`
- Hooks: in `settings.json`, managed with `/hooks`
- Memory: no separate memory file; written straight into the instruction file (cross-project into `~/.gemini/GEMINI.md`, shared project memory into the project's `GEMINI.md`), so the notebook and the notice are the same sheet here; managed with `/memory`. There is also a private per-project memory folder; path not found
- Subagents: `~/.gemini/agents/`, project `.gemini/agents/`
- Plugins, marketplace: extension, `~/.gemini/extensions/`; the catalog is the Gemini CLI extension gallery
- MCP: `mcpServers` in `settings.json`
- Compacting: `/compress`
- Models: Gemini Pro, Flash

## Grok Build (formerly Cursor; renamed 2026-11-30, checked 2026-12-01; partly not found)
The editor is now the Grok Build desktop app, which still uses `.cursor/` paths; the old Cursor CLI is now the Grok Build TUI, which uses `~/.grok/`.
- Standing instructions: Rules. Project rules in `.cursor/rules/`, with the `.mdc` extension; there are also user rules; also reads `AGENTS.md`; the TUI also reads `.grok/rules/`
- Global layer: `~/.cursor/` (TUI: `~/.grok/`)
- Settings: TUI `~/.grok/config.toml`; desktop app settings file not found
- Skills: `~/.cursor/skills/`, `~/.agents/skills/`
- Hooks: `~/.cursor/hooks.json`
- Subagents: `~/.cursor/agents/`
- Memory: dynamic memory (desktop app); the TUI manages memories with `/memory`; where they are stored not found
- Plugins, marketplace: plugin, Grok Build Marketplace
- MCP: `~/.cursor/mcp.json`
- Compacting: `/compact` (TUI); desktop app not found
- Models: Grok, Composer, and models from Anthropic, Google and others

## GitHub Copilot (checked 2026-12-01)
- Standing instructions: `.github/copilot-instructions.md`, `AGENTS.md`; rules for specific paths in `.github/instructions/*.instructions.md`; personal in `~/.copilot/copilot-instructions.md`
- Settings (CLI): `~/.copilot/settings.json`, repository `.github/copilot/settings.json`, personal `.github/copilot/settings.local.json`; later ones override earlier ones
- Skills: `.github/skills/<name>/SKILL.md` (also reads `.claude/skills/`, `.agents/skills/`); personal in `~/.copilot/skills/`, `~/.agents/skills/`
- Custom assistants: custom agents, `.github/agents/<name>.md`; personal in `~/.copilot/agents/`
- Memory: Copilot Memory; kept on GitHub, not in a file; expires after 90 days by default
- Hooks: `.github/hooks/*.json`
- Plugins, marketplace: plugin, plugin marketplace
- MCP: `mcp.json`, location depends on the editor
- Compacting: `/compact` (CLI)

## WorkBuddy / CodeBuddy Code (Tencent, checked 2026-11-28; WorkBuddy folders 2026-11-29)
CodeBuddy Code uses the `.codebuddy/` folder; WorkBuddy keeps its own global layer in `~/.workbuddy/` (seen in 5.11.3). WorkBuddy's on-screen names are in parentheses.
- Project: 项目; a conversation: 任务 (WorkBuddy)
- Standing instructions: `CODEBUDDY.md`, `.codebuddy/rules/` (WorkBuddy: 指令); global at `~/.codebuddy/CODEBUDDY.md`; reads `AGENTS.md` when the project has no `CODEBUDDY.md`
- Global layer: `~/.codebuddy/` (WorkBuddy: `~/.workbuddy/`)
- Settings: `~/.codebuddy/settings.json` (WorkBuddy: `~/.workbuddy/settings.json`), project `.codebuddy/settings.json`
- Skills: 技能, `.codebuddy/skills/`; WorkBuddy's global ones in `~/.workbuddy/skills/`
- Custom assistants: 专家 (WorkBuddy)
- Subagents: `.codebuddy/agents/`
- Memory: CodeBuddy Code's auto memory is in `~/.codebuddy/memories/`, with `MEMORY.md` as the index, viewed with `/memory`. WorkBuddy's memory is on by default and tidies each day's conversations overnight; which file it is stored in was not found
- Hooks: in `settings.json`
- Plugins: `~/.codebuddy/plugins/`
- MCP: `~/.codebuddy/mcp.json`, project `.mcp.json`; WorkBuddy calls these 连接器
- Scheduling: 定时任务 (WorkBuddy)
- Custom slash commands: `.codebuddy/commands/`

## Qwen Code (Alibaba, checked 2026-12-01)
- Standing instructions: `QWEN.md` (global `~/.qwen/QWEN.md`, one in the project root), personal `.qwen/QWEN.local.md`; also reads `AGENTS.md`
- Global layer: `~/.qwen/`
- Settings: `~/.qwen/settings.json`, project `.qwen/settings.json`; the project's override the personal ones
- Skills: `.qwen/skills/`
- Memory: auto memory in `~/.qwen/projects/<project>/memory/`; managed with `/memory`
- MCP: `mcpServers` in the settings file
- Subagents: `~/.qwen/agents/`, project `.qwen/agents/`
- Hooks: in `settings.json`; view with `/hooks`
- Plugins: extension, `~/.qwen/extensions/`; can install Gemini CLI extensions and Claude Code plugins

## Kiro (AWS, checked 2026-12-01)
- Standing instructions: steering, `.kiro/steering/`, global `~/.kiro/steering/`; on conflict the project's win; also reads `AGENTS.md`
- Global layer: `~/.kiro/`
- Skills: `.kiro/skills/`, `~/.kiro/skills/`
- Hooks: `.kiro/hooks/`, `~/.kiro/hooks/`
- Custom assistants: custom agents, `.kiro/agents/`, `~/.kiro/agents/`
- MCP: `.kiro/settings/mcp.json`, `~/.kiro/settings/mcp.json`
- Its own: Powers, `~/.kiro/powers/` (global only)
- Settings (CLI): `~/.kiro/settings/cli.json`
- Memory: Memory, stored per user account in `~/.kiro/memories/`; off by default; `/memories` in the CLI
- Plugins, marketplace: the catalog is the Registry
- Specs: `.kiro/specs/` (project only; each has requirements, design and tasks files)

## ChatGPT (checked 2026-11-28)
- Project: Projects; instructions inside one are project instructions, apply only within it, and override the global custom instructions
- Standing instructions: custom instructions
- Memory: Memory; a project can be set to use only its own memory
- Custom assistants: GPTs, retired on 2026-12-11 in favor of plugins
- Skills: Skills
- Connectors: apps (connected apps)
- Plugins: plugin; one plugin can bundle apps and skills

## Gemini App (checked 2026-12-01)
- Project: notebooks; each notebook has its own instructions
- Custom assistants: Gems; Gems on personal accounts are becoming skills
- Memory, standing instructions: Saved info (called Personal context in settings)
- Connectors: Connected Apps

## Claude App (checked 2026-12-01; custom assistants not found)
- Project: Projects; instructions inside one are project instructions, its material is project knowledge
- Standing instructions: Instructions for Claude, applied to every conversation
- Memory: memory; each project can have its own
- Skills: Skills
- Connectors: connectors; custom ones go through remote MCP
- Plugins, marketplace: plugin, added in Customize > Plugins; the default marketplace is Anthropic's official catalog
- Not found: custom assistants

## Doubao Work / Doubao CLI (ByteDance, checked 2026-12-04; only the CLI is documented)
- Standing instructions: `AGENTS.md` in the project (source: https://www.doubao.com/work/docs/zh-cn/doubao-cli)
- Skills: pick them with `/skills`
- Resuming an earlier conversation: `/resume`
- Not found: whether the desktop app's Work mode (the window, not the CLI) reads `AGENTS.md`

## Not yet covered
Windsurf (may be renamed Devin Desktop; paths changing), Trae, Yuanbao, Tongyi Qianwen, Kimi, DeepSeek: add them once official docs are found.
