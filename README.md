<p align="center">
  <img src="assets/hero.jpg" alt="A convenience store: the owner stands in the aisle with a clipboard, a Shiba Inu clerk waits behind the counter" width="720">
</p>

<h1 align="center">7store</h1>

<p align="center">Make sense of AI tools through one convenience store.</p>

<p align="center"><b>English</b> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.zh-Hans.md">简体中文</a></p>

> If AI tools make your head spin, try treating them like a store management game. You run a convenience store. You are the owner; the AI is the clerk.

7store is a manual you put in the drawer (a skill). It teaches the AI one thing: when you hit something you don't understand, explain it with this convenience store. Each answer gives the plain answer first, uses something in the store to show why, and then hands you back the real name, so you recognise it the next time it shows up on screen.

## The store at a glance

| What you see in the AI tool | What it is in the store |
|---|---|
| You (the user) | The owner |
| The model (Claude, GPT, Gemini) | The clerk |
| A conversation | One shift; a new conversation is a shift change, and the next clerk knows nothing of the last shift |
| Context | Everything the clerk is holding in mind this shift; the more they hold, the higher the overtime pay |
| Standing instructions (such as `CLAUDE.md`) | The notice on the wall, read by every clerk at the start of a shift |
| Skill | An SOP manual in the drawer, taken out only when needed |

The full set (plugins, marketplaces, subagents, MCP…) is in [`skills/7store/references/glossary.md`](skills/7store/references/glossary.md).

## Install

Step-by-step guide for every tool (Claude Code, Codex, ChatGPT, WorkBuddy and more): [INSTALL.md](INSTALL.md)

**You need**: [Claude Code](https://docs.claude.com/en/docs/claude-code/setup), already installed.

1. In Claude Code's **chat box**, paste one line at a time:

   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```

2. When asked for a scope, choose **Install for you** (all of your projects).
3. Start a new conversation and type "How do I use 7store?". A two- or three-line answer means it is installed.

This plugin is text only; it runs no programs on your computer.

<details>
<summary>Not using Claude Code?</summary>

For AI tools that read skill folders (such as Codex), copy the whole `skills/7store` folder into that tool's skills folder. What each tool calls the notice and the manuals is in [`tool-names.md`](skills/7store/references/tool-names.md).

</details>

## How to call it

No commands to learn. Just talk:

- "I'm new to this. What is a token?"
- "You lost me. Give me an analogy."
- "Explain it the 7store way."
- "How do I use 7store?"

When you ask in technical terms or want exact technical detail, it will not force an analogy.

## Update and remove

- **Update**: in the chat box, type `/plugin`, then Marketplaces → 7store → Update marketplace.
- **Remove**: in the chat box, type `/plugin` and remove 7store under Installed; or in your computer's **terminal** (not the chat box):

  ```
  claude plugin uninstall 7store@7store
  ```

<details>
<summary>FAQ</summary>

- **Nothing happens after pasting**: make sure you pasted into Claude Code's chat box, not the terminal, one line at a time.
- **Installed, but no analogy**: say "explain it the 7store way" or "I'm new to this".
- **The analogies differ a little from the video**: go by the table here; the video is an earlier version.

</details>

## License

[MIT](LICENSE)
