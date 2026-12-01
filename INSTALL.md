<!--
DRAFT, 2026-11-29. Local only, not published.
Tested on this Mac: Claude Code (plugin), Codex (~/.agents/skills/), WorkBuddy (~/.workbuddy/skills/), ChatGPT web Skills page (Chinese screen).
From official docs, not tested here: Gemini CLI, Cursor, GitHub Copilot, Qwen Code, Kiro, Gemini App, Claude App.
Not verified yet:
- Get the files: Gitee's download button labels
- WorkBuddy: importing from the 技能 page (buttons); CodeBuddy Code's personal folder ~/.codebuddy/skills/ (community sources only)
- ChatGPT: the English button labels; which plans can upload skills
- All Windows commands and paths (only Mac was tested)
-->

# Installing 7store

7store is a small manual for your AI assistant: when you say "I'm new to this" or "you lost me", it explains things by comparing them to a convenience store.
It is text only and runs no programs on your computer.
Pick the tool you use below and follow only that section.

Tools: Claude Code · ChatGPT Codex · Gemini CLI · Grok Build (formerly Cursor) · GitHub Copilot · WorkBuddy / CodeBuddy Code · Qwen Code · Kiro · ChatGPT · Gemini App · Claude App

## Get the files (every tool except the Claude Code plugin route)

1. Open https://github.com/xiaoguai-dev/7store . If GitHub is slow or won't open, use the mirror https://gitee.com/xiaoguai-dev/7store .
2. GitHub: click the green **Code** button, then **Download ZIP**. Gitee: look for the download button (often labelled 克隆/下载) and choose the ZIP download (Gitee labels not verified yet).
3. Unzip it. Mac: double-click the zip in Downloads. Windows: right-click the zip → **Extract All**.
4. You should now have `Downloads/7store-main/skills/7store/SKILL.md`. The folder that matters is that inner **`7store`** folder (it holds `SKILL.md`, `references`, `evals`).

The commands below assume that place. If your folder has another name (for example `7store-master`), change `7store-main` in the command to what you see.

- **Where to type commands**: Mac: press Cmd+Space, type `Terminal`, press Enter. Windows: open the Start menu, type `PowerShell`, press Enter. Paste one line, press Enter. No message back means it worked.
- **Making a zip for upload tools** (ChatGPT, Claude App): open `7store-main/skills`, right-click the `7store` folder. Mac: **Compress "7store"**. Windows: **Send to → Compressed (zipped) folder** (on Windows 11, first click **Show more options**). You get `7store.zip`.
- `~` means your own user folder. Folders starting with a dot (like `.agents`) are hidden; that is normal.

## 1. Claude Code

**What you need first**: Claude Code installed (https://docs.claude.com/en/docs/claude-code/setup), and GitHub reachable.

**Step by step**
1. In Claude Code's **chat box** (not the terminal), paste one line at a time:
   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```
2. When asked for a scope, choose **Install for you**.

If GitHub can't be reached, skip the two lines above. Get the files (top of this page), then in Terminal:
- Mac: `mkdir -p ~/.claude/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.claude/skills/`
- Windows: `New-Item -ItemType Directory -Force "$HOME\.claude\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.claude\skills\"`

**How to check it worked**: start a NEW conversation and ask "How do I use 7store?". The reply starts with a bold **7store** and answers in two or three lines.

**Common snags**
- Nothing happens after pasting: you pasted into the terminal, or both lines at once. Paste into the chat box, one line at a time.
- `marketplace add` fails or hangs: GitHub isn't reachable. Use the Gitee zip and the copy command above.
- Installed but the old conversation doesn't know it: start a new conversation.
- Use one route only (plugin or copied folder), not both.

## 2. ChatGPT Codex

**What you need first**: ChatGPT Codex installed (app, CLI or editor extension); the files from "Get the files".

**Step by step**: in Terminal, paste:
- Mac: `mkdir -p ~/.agents/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.agents/skills/`
- Windows: `New-Item -ItemType Directory -Force "$HOME\.agents\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.agents\skills\"`

**How to check it worked**: start a NEW conversation and ask "How do I use 7store?". The reply starts with a bold **7store** and answers in two or three lines.

**Common snags**
- ChatGPT Codex usually notices new skills by itself; if it doesn't, quit ChatGPT Codex and open it again.
- Folder one level too deep: Mac `ls ~/.agents/skills/7store` must show `SKILL.md`. If it shows another `7store`, you have `7store/7store/SKILL.md`; move the outer folder to the Trash and copy again.
- To update later, move the old `~/.agents/skills/7store` to the Trash first, then copy again (on Windows, copying over an existing folder creates the nested mistake above).

## 3. Gemini CLI

**What you need first**: Gemini CLI installed; the files from "Get the files". (Free users have been moved to Antigravity CLI, which this guide doesn't cover.)

**Step by step**: in Terminal, paste:
- Mac: `mkdir -p ~/.gemini/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.gemini/skills/`
- Windows: `New-Item -ItemType Directory -Force "$HOME\.gemini\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.gemini\skills\"`

If Gemini CLI is already open, type `/skills reload` in it.

**How to check it worked**: start a NEW conversation and ask "How do I use 7store?". The reply starts with a bold **7store** and answers in two or three lines.

**Common snags**
- Gemini CLI also reads `~/.agents/skills/`. If you already installed 7store there for ChatGPT Codex, it is already available; don't copy it twice.
- Still not seen: quit Gemini CLI and start it again.
- Folder one level too deep: `ls ~/.gemini/skills/7store` must show `SKILL.md`.

## 4. Grok Build (formerly Cursor)

**What you need first**: Grok Build installed; the files from "Get the files".

**Step by step**: in Terminal, paste:
- Mac: `mkdir -p ~/.cursor/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.cursor/skills/`
- Windows: `New-Item -ItemType Directory -Force "$HOME\.cursor\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.cursor\skills\"`

Then quit Grok Build and open it again (it looks for skills when it starts).

**How to check it worked**: in the sidebar open **Customize → Skills** and look for 7store. Then start a NEW chat and ask "How do I use 7store?". The reply starts with a bold **7store** and answers in two or three lines.

**Common snags**
- Not in the list: you didn't restart Grok Build, or the folder is nested (`~/.cursor/skills/7store/7store/SKILL.md`).
- Grok Build also reads `~/.agents/skills/`; one copy is enough.

## 5. GitHub Copilot

**What you need first**: Copilot in the Copilot app, Copilot CLI, or agent mode in VS Code / Visual Studio / JetBrains (editor support depends on your version); the files from "Get the files".

**Step by step**: in Terminal, paste:
- Mac: `mkdir -p ~/.copilot/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.copilot/skills/`
- Windows: `New-Item -ItemType Directory -Force "$HOME\.copilot\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.copilot\skills\"`

**How to check it worked**: start a NEW chat (in agent mode, if you use an editor) and ask "How do I use 7store?". The reply starts with a bold **7store** and answers in two or three lines.

**Common snags**
- Not used in the editor: switch the chat to agent mode, or update the editor and the Copilot extension.
- Still not seen: close and reopen the editor or the CLI.
- Copilot also reads `~/.agents/skills/`; one copy is enough.

## 6. WorkBuddy / CodeBuddy Code (Tencent)

**What you need first**: WorkBuddy or CodeBuddy Code installed; the files from "Get the files".

**Step by step**: in Terminal, paste the line for your tool:
- WorkBuddy, Mac: `mkdir -p ~/.workbuddy/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.workbuddy/skills/`
- WorkBuddy, Windows: `New-Item -ItemType Directory -Force "$HOME\.workbuddy\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.workbuddy\skills\"`
- CodeBuddy Code, Mac (not verified yet): `mkdir -p ~/.codebuddy/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.codebuddy/skills/`

Then quit the app and open it again. WorkBuddy also has a **技能** (Skills) page that may offer an import button; that route is not verified yet.

**How to check it worked**: open the **技能** page and look for 7store. Then start a NEW **任务** (task) and ask "How do I use 7store?". The reply starts with a bold **7store** and answers in two or three lines.

**Common snags**
- WorkBuddy uses `~/.workbuddy/`, not `~/.codebuddy/`. Putting it in the wrong one is the most common mistake.
- If the CodeBuddy Code personal folder doesn't work, put the folder in your project instead: `.codebuddy/skills/7store/`.
- Old task doesn't see it: start a new task.

## 7. Qwen Code

**What you need first**: Qwen Code installed; the files from "Get the files".

**Step by step**: in Terminal, paste:
- Mac: `mkdir -p ~/.qwen/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.qwen/skills/`
- Windows: `New-Item -ItemType Directory -Force "$HOME\.qwen\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.qwen\skills\"`

Then quit Qwen Code and start it again (it only loads skills at startup).

**How to check it worked**: in the new session, ask "How do I use 7store?". The reply starts with a bold **7store** and answers in two or three lines.

**Common snags**
- Not seen: you didn't restart Qwen Code.
- Folder one level too deep: `ls ~/.qwen/skills/7store` must show `SKILL.md`.

## 8. Kiro

**What you need first**: Kiro installed; the files from "Get the files".

**Step by step** (for all your projects): in Terminal, paste:
- Mac: `mkdir -p ~/.kiro/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.kiro/skills/`
- Windows: `New-Item -ItemType Directory -Force "$HOME\.kiro\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.kiro\skills\"`

Or, without commands: in the Kiro panel open **Agent Steering & Skills**, click **+**, choose **Import a skill** → **Import skill from a folder**, and pick the `7store` folder. (Kiro's docs don't say whether this imports for all projects or only the current one.)

**How to check it worked**: start a NEW chat and ask "How do I use 7store?". The reply starts with a bold **7store** and answers in two or three lines.

**Common snags**
- Picked the wrong folder: pick the inner `7store` (the one holding `SKILL.md`), not `7store-main`.
- Not seen: close and reopen Kiro.

## 9. ChatGPT (website)

**What you need first**: a signed-in ChatGPT account; `7store.zip` (see "Making a zip" above).

**Step by step**
1. Go to https://chatgpt.com/skills .
2. Click **Add**, then **Upload from computer** (on a Chinese screen: 添加 → 从电脑上传; English labels not verified yet).
3. Choose `7store.zip`.

**How to check it worked**: start a NEW chat and ask "How do I use 7store?". The reply starts with a bold **7store** and answers in two or three lines.

**Common snags**
- Upload refused: you zipped `7store-main` or the files inside. Zip the `7store` folder itself.
- No Skills page: you are not signed in, or your plan doesn't include it (not verified yet).
- Old chat doesn't see it: start a new chat.

## 10. Gemini App (website or Mac app)

**What you need first**: a personal Google account, age 18 or over, signed in at https://gemini.google.com or the Gemini Mac app (upload doesn't work in the phone app); the files from "Get the files".

**Step by step**
1. In the sidebar, click **Customize** (if you don't see it, click **More** first).
2. At the top, click **Skills**, then **Create** → **Upload**.
3. Select the `7store` folder (or `7store.zip`), click **Open**, then **Upload**.
4. Look over the skill and click **Create**.

**How to check it worked**: start a NEW chat and ask "How do I use 7store?". The reply starts with a bold **7store** and answers in two or three lines.

**Common snags**
- Upload fails on a Mac: a hidden `.DS_Store` file may be the cause. In Terminal: `find ~/Downloads/7store-main/skills/7store -name .DS_Store -delete`, then upload again.
- Work or school accounts don't have skills yet; use a personal account.
- To update later, the whole skill must be uploaded again.

## 11. Claude App (claude.ai, desktop app)

**What you need first**: a Claude account; **code execution** turned on: **Settings → Capabilities → Code execution and file creation** (called **Create and edit files** in the newer layout); `7store.zip` (see "Making a zip" above). On Enterprise, an owner must allow skills first.

**Step by step**
1. Go to **Customize → Skills** (https://claude.ai/customize/skills).
2. Click **+**, then **+ Create skill**, then **Upload a skill**.
3. Choose `7store.zip`. Make sure 7store is switched on in the list.

**How to check it worked**: start a NEW chat and ask "How do I use 7store?". The reply starts with a bold **7store** and answers in two or three lines.

**Common snags**
- Upload refused: the zip must contain the `7store` folder (`7store/SKILL.md`), not loose files; don't rename the folder.
- Skills page missing or skill unused: code execution is off.
- This is separate from Claude Code; installing in one doesn't install in the other.
