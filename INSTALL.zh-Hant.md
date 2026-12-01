<!--
草稿，2026-11-29。只存本機，未發布。
在這台 Mac 實測過：Claude Code（插件）、Codex（~/.agents/skills/）、WorkBuddy（~/.workbuddy/skills/）、ChatGPT 網頁版的 Skills 頁（簡體中文畫面）。
依官方文件寫、這裡沒實測：Gemini CLI、Cursor、GitHub Copilot、Qwen Code、Kiro、Gemini App、Claude App。
not verified yet（尚未確認）：
- 取得檔案：Gitee 的下載按鈕名稱
- WorkBuddy：從「技能」頁匯入的按鈕；CodeBuddy Code 的個人資料夾 ~/.codebuddy/skills/（只有社群文章）
- ChatGPT：哪些方案能上傳 skill
- Kiro、Gemini App、Claude App、Cursor 的按鈕：只確認了英文介面的名稱，中文介面怎麼寫未確認
- 所有 Windows 指令和路徑（只在 Mac 上測過）
-->

# 安裝 7store

7store 是一本放進 AI 助手抽屜的小手冊：你說「我是小白」「聽不懂」，它就用便利商店打比方講給你聽。
它只有說明文字，不會在你的電腦上執行任何程式。
在下面找到你用的工具，只照那一節做就好。

工具：Claude Code · ChatGPT Codex · Gemini CLI · Grok Build（原 Cursor） · GitHub Copilot · WorkBuddy / CodeBuddy Code · Qwen Code · Kiro · ChatGPT · Gemini App · Claude App

## 取得檔案（除了 Claude Code 插件裝法，其他都要先做這步）

1. 打開 https://github.com/xiaoguai-dev/7store 。GitHub 很慢或打不開，就改用鏡像 https://gitee.com/xiaoguai-dev/7store 。
2. GitHub：按綠色的 **Code** 按鈕，再按 **Download ZIP**。Gitee：找下載按鈕（常寫著「克隆/下载」），選 ZIP 下載（Gitee 的按鈕名稱尚未確認）。
3. 解壓縮。Mac：在「下載項目」裡雙擊那個 zip。Windows：在 zip 上按右鍵 →「解壓縮全部」。
4. 這時你應該有 `下載項目/7store-main/skills/7store/SKILL.md`。要用的是裡面那個 **`7store`** 資料夾（裡面有 `SKILL.md`、`references`、`evals`）。

下面的指令都假設檔案在這個位置。如果你的資料夾名稱不一樣（例如 `7store-master`），把指令裡的 `7store-main` 改成你看到的名字。

- **指令打在哪裡**：Mac：按 Cmd+空白鍵，打 `Terminal`（終端機），按 Enter。Windows：打開開始選單，打 `PowerShell`，按 Enter。一次貼一行，按 Enter。沒有回任何訊息就是成功了。
- **給上傳型工具做 zip**（ChatGPT、Claude App）：打開 `7store-main/skills`，在 `7store` 資料夾上按右鍵。Mac：「壓縮"7store"」。Windows：「傳送到 → 壓縮的 (zipped) 資料夾」（Windows 11 要先按「顯示其他選項」）。會得到 `7store.zip`。
- `~` 代表你自己的使用者資料夾。開頭是點的資料夾（像 `.agents`）平常是隱藏的，這很正常。

## 1. Claude Code

**你需要先有**：裝好的 Claude Code（https://docs.claude.com/en/docs/claude-code/setup），而且連得上 GitHub。

**一步一步做**
1. 在 Claude Code 的**對話框**裡（不是終端機），一次貼一行：
   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```
2. 跳出範圍選項時，選 **Install for you**。

連不上 GitHub 的話，跳過上面兩行。先「取得檔案」（本頁最上面），再在終端機貼：
- Mac：`mkdir -p ~/.claude/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.claude/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.claude\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.claude\skills\"`

**怎麼確認裝好了**：開一個**新對話**，問「7store 怎麼用？」。回答開頭是粗體的 **7store**，用兩三行回答你。

**常見卡關**
- 貼了沒反應：你貼到終端機了，或兩行一起貼。要貼在對話框，一次一行。
- `marketplace add` 失敗或卡住：連不上 GitHub。改用 Gitee 的 zip 和上面的複製指令。
- 裝好了但舊對話不知道：開一個新對話。
- 兩種裝法只選一種（插件或複製資料夾），不要兩種都做。

## 2. ChatGPT Codex

**你需要先有**：裝好的 ChatGPT Codex（App、CLI 或編輯器插件都可以）；「取得檔案」那一步的檔案。

**一步一步做**：在終端機貼：
- Mac：`mkdir -p ~/.agents/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.agents/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.agents\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.agents\skills\"`

**怎麼確認裝好了**：開一個**新對話**，問「7store 怎麼用？」。回答開頭是粗體的 **7store**，用兩三行回答你。

**常見卡關**
- ChatGPT Codex 通常會自己發現新的 skill；沒發現的話，把 ChatGPT Codex 完全關掉再打開。
- 資料夾多包了一層：Mac 打 `ls ~/.agents/skills/7store`，要看到 `SKILL.md`。如果看到的是另一個 `7store`，就是變成 `7store/7store/SKILL.md` 了；把外層那個丟到垃圾桶，再複製一次。
- 以後要更新：先把舊的 `~/.agents/skills/7store` 丟到垃圾桶，再複製一次（Windows 直接蓋過去會變成上面那種多一層）。

## 3. Gemini CLI

**你需要先有**：裝好的 Gemini CLI；「取得檔案」那一步的檔案。（免費使用者已被移到 Antigravity CLI，這份說明沒有涵蓋。）

**一步一步做**：在終端機貼：
- Mac：`mkdir -p ~/.gemini/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.gemini/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.gemini\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.gemini\skills\"`

如果 Gemini CLI 已經開著，在裡面打 `/skills reload`。

**怎麼確認裝好了**：開一個**新對話**，問「7store 怎麼用？」。回答開頭是粗體的 **7store**，用兩三行回答你。

**常見卡關**
- Gemini CLI 也會讀 `~/.agents/skills/`。如果你已經為 ChatGPT Codex 裝在那裡，它已經能用了，不要再複製一份。
- 還是沒看到：把 Gemini CLI 關掉再重新啟動。
- 資料夾多包了一層：`ls ~/.gemini/skills/7store` 要看到 `SKILL.md`。

## 4. Grok Build（原 Cursor）

**你需要先有**：裝好的 Grok Build；「取得檔案」那一步的檔案。

**一步一步做**：在終端機貼：
- Mac：`mkdir -p ~/.cursor/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.cursor/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.cursor\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.cursor\skills\"`

然後把 Grok Build 完全關掉再打開（它在啟動時才找 skill）。

**怎麼確認裝好了**：在側邊欄打開 **Customize → Skills**，找找看有沒有 7store。再開一個**新對話**，問「7store 怎麼用？」。回答開頭是粗體的 **7store**，用兩三行回答你。

**常見卡關**
- 清單裡沒有：沒有重開 Grok Build，或資料夾多包了一層（`~/.cursor/skills/7store/7store/SKILL.md`）。
- Grok Build 也會讀 `~/.agents/skills/`，放一份就夠。

## 5. GitHub Copilot

**你需要先有**：在 Copilot App、Copilot CLI，或 VS Code／Visual Studio／JetBrains 的 agent 模式裡使用 Copilot（編輯器支不支援要看版本）；「取得檔案」那一步的檔案。

**一步一步做**：在終端機貼：
- Mac：`mkdir -p ~/.copilot/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.copilot/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.copilot\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.copilot\skills\"`

**怎麼確認裝好了**：開一個**新對話**（在編輯器裡就用 agent 模式），問「7store 怎麼用？」。回答開頭是粗體的 **7store**，用兩三行回答你。

**常見卡關**
- 編輯器裡沒用上：把對話切到 agent 模式，或更新編輯器和 Copilot 插件。
- 還是沒看到：把編輯器或 CLI 關掉再打開。
- Copilot 也會讀 `~/.agents/skills/`，放一份就夠。

## 6. WorkBuddy / CodeBuddy Code（騰訊）

**你需要先有**：裝好的 WorkBuddy 或 CodeBuddy Code；「取得檔案」那一步的檔案。

**一步一步做**：在終端機貼你那個工具的那一行：
- WorkBuddy，Mac：`mkdir -p ~/.workbuddy/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.workbuddy/skills/`
- WorkBuddy，Windows：`New-Item -ItemType Directory -Force "$HOME\.workbuddy\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.workbuddy\skills\"`
- CodeBuddy Code，Mac（尚未確認）：`mkdir -p ~/.codebuddy/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.codebuddy/skills/`

然後把 App 關掉再打開。WorkBuddy 還有一個「**技能**」頁，可能有匯入按鈕；這條路尚未確認。

**怎麼確認裝好了**：打開「**技能**」頁，找找看有沒有 7store。再開一個新的「**任务**」，問「7store 怎麼用？」。回答開頭是粗體的 **7store**，用兩三行回答你。

**常見卡關**
- WorkBuddy 用的是 `~/.workbuddy/`，不是 `~/.codebuddy/`。放錯地方是最常見的錯。
- CodeBuddy Code 的個人資料夾沒用的話，改放到專案裡：`.codebuddy/skills/7store/`。
- 舊任務看不到：開一個新任務。

## 7. Qwen Code

**你需要先有**：裝好的 Qwen Code；「取得檔案」那一步的檔案。

**一步一步做**：在終端機貼：
- Mac：`mkdir -p ~/.qwen/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.qwen/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.qwen\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.qwen\skills\"`

然後把 Qwen Code 關掉再重新啟動（它只在啟動時載入 skill）。

**怎麼確認裝好了**：在新的工作階段裡問「7store 怎麼用？」。回答開頭是粗體的 **7store**，用兩三行回答你。

**常見卡關**
- 沒看到：沒有重新啟動 Qwen Code。
- 資料夾多包了一層：`ls ~/.qwen/skills/7store` 要看到 `SKILL.md`。

## 8. Kiro

**你需要先有**：裝好的 Kiro；「取得檔案」那一步的檔案。

**一步一步做**（給你所有專案用）：在終端機貼：
- Mac：`mkdir -p ~/.kiro/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.kiro/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.kiro\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.kiro\skills\"`

或者不用指令：在 Kiro 面板打開 **Agent Steering & Skills**，按 **+**，選 **Import a skill** → **Import skill from a folder**，選 `7store` 資料夾。（Kiro 的文件沒說這樣是匯入給所有專案，還是只給目前這個專案。）

**怎麼確認裝好了**：開一個**新對話**，問「7store 怎麼用？」。回答開頭是粗體的 **7store**，用兩三行回答你。

**常見卡關**
- 選錯資料夾：要選裡面那個 `7store`（有 `SKILL.md` 的那個），不是 `7store-main`。
- 沒看到：把 Kiro 關掉再打開。

## 9. ChatGPT（網頁版）

**你需要先有**：已登入的 ChatGPT 帳號；`7store.zip`（見上面「做 zip」）。

**一步一步做**
1. 打開 https://chatgpt.com/skills 。
2. 按「**添加**」，再按「**从电脑上传**」（這是簡體中文畫面上的名稱；其他語言畫面的名稱尚未確認）。
3. 選 `7store.zip`。

**怎麼確認裝好了**：開一個**新對話**，問「7store 怎麼用？」。回答開頭是粗體的 **7store**，用兩三行回答你。

**常見卡關**
- 上傳被拒：你壓縮的是 `7store-main`，或是資料夾裡面的檔案。要壓縮 `7store` 這個資料夾本身。
- 找不到 Skills 頁：沒登入，或你的方案沒有這個功能（尚未確認）。
- 舊對話看不到：開一個新對話。

## 10. Gemini App（網頁版或 Mac App）

**你需要先有**：個人 Google 帳號、年滿 18 歲，已登入 https://gemini.google.com 或 Gemini Mac App（手機 App 不能上傳）；「取得檔案」那一步的檔案。

**一步一步做**（以下是英文介面的名稱）
1. 在側邊欄按 **Customize**（看不到就先按 **More**）。
2. 在上方按 **Skills**，再按 **Create** → **Upload**。
3. 選 `7store` 資料夾（或 `7store.zip`），按 **Open**，再按 **Upload**。
4. 看一下內容，按 **Create**。

**怎麼確認裝好了**：開一個**新對話**，問「7store 怎麼用？」。回答開頭是粗體的 **7store**，用兩三行回答你。

**常見卡關**
- Mac 上上傳失敗：可能是隱藏的 `.DS_Store` 檔造成的。在終端機貼：`find ~/Downloads/7store-main/skills/7store -name .DS_Store -delete`，再上傳一次。
- 公司或學校帳號還不能用 skill；請用個人帳號。
- 以後要更新，得把整個 skill 重新上傳。

## 11. Claude App（claude.ai、桌面 App）

**你需要先有**：Claude 帳號；打開**程式碼執行**：**Settings → Capabilities → Code execution and file creation**（新版設定頁叫 **Create and edit files**）；`7store.zip`（見上面「做 zip」）。Enterprise 方案要先由管理者開放 skill。

**一步一步做**（以下是英文介面的名稱）
1. 到 **Customize → Skills**（https://claude.ai/customize/skills）。
2. 按 **+**，再按 **+ Create skill**，再按 **Upload a skill**。
3. 選 `7store.zip`。確認清單裡的 7store 是打開的。

**怎麼確認裝好了**：開一個**新對話**，問「7store 怎麼用？」。回答開頭是粗體的 **7store**，用兩三行回答你。

**常見卡關**
- 上傳被拒：zip 裡要是 `7store` 資料夾（`7store/SKILL.md`），不是散開的檔案；資料夾不要改名。
- 找不到 Skills 頁，或 skill 沒用上：程式碼執行沒打開。
- 這跟 Claude Code 是分開的；裝在一邊，另一邊不會自動有。
