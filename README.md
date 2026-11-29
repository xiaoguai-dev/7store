<p align="center">
  <img src="assets/hero.jpg" alt="一家便利店：老闆拿著板夾站在店裡，柴犬店員在櫃檯後面" width="720">
</p>

<h1 align="center">7store</h1>

<p align="center">用一家便利店，聽懂 AI 工具在說什麼。</p>

<p align="center"><b>繁體中文</b> · <a href="README.en.md">English</a></p>

> 如果用 AI 讓你頭很大，試試把它當成一個模擬經營遊戲。你開了一家便利店。你是老闆，AI 是店員。

7store 是一本放進抽屜的手冊（一個 skill）。它只教 AI 一件事：遇到你聽不懂的東西，就用這家便利店打比方給你聽。每次先直接回答，再用店裡的東西說明為什麼，最後把真正的名字還給你，下次在畫面上看到就認得。

<p align="center">
  <img src="assets/demo.gif" alt="影片開頭：幾個 AI 術語飄過，接著出現一家便利店，標出「你＝老闆」「AI＝店員」" width="640">
</p>

## 一張表看懂這家店

| 你在 AI 工具裡看到的 | 在店裡是什麼 |
|---|---|
| 你（使用者） | 老闆 |
| 大模型（Claude、GPT、Gemini） | 店員 |
| 一個對話 | 一班；開新對話就是換班，下一班的店員不記得上一班的事 |
| context | 店員這一班腦子裡裝著的所有東西；裝得越多，加班費越高 |
| 常駐指示（例如 `CLAUDE.md`） | 牆上的告示，每個店員一上班就先讀 |
| skill | 抽屜裡的 SOP 手冊，要用的時候才拿出來 |

| | |
|---|---|
| <img src="assets/scene-03-context.jpg" alt="店員頭上的記事泡泡越塞越滿，櫃檯上的硬幣越疊越高"> | <img src="assets/scene-04-new-shift.jpg" alt="小柴下班，黑柴接班，頭上的泡泡是空的"> |
| 記得越多，加班費越高 | 開新對話＝換一班 |
| <img src="assets/scene-05-wall-notice.jpg" alt="店員抬頭看牆上的告示"> | <img src="assets/scene-07-drawer-manual.jpg" alt="店員從抽屜拿出 SOP 手冊"> |
| 牆上的告示 | 抽屜裡的手冊 |

完整的對照（外掛、市集、子代理、MCP……）在 [`skills/7store/references/glossary.md`](skills/7store/references/glossary.md)。

## 安裝

**你需要先有**：裝好的 [Claude Code](https://docs.claude.com/en/docs/claude-code/setup)。

1. 在 Claude Code 的**對話框**裡，一次貼一行：

   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```

2. 跳出範圍選項時，選 **Install for you**（給你自己的所有專案用）。
3. 開一個新對話，打「7store 怎麼用？」。它用兩三行回答你，就是裝好了。

這個外掛只有說明文字，不會在你的電腦上執行任何程式。

<details>
<summary>用的不是 Claude Code？</summary>

會讀 skill 資料夾的 AI 工具（例如 Codex），把 `skills/7store` 整個資料夾複製到那個工具的 skills 資料夾就好。各家工具把告示、手冊叫成什麼，寫在 [`tool-names.md`](skills/7store/references/tool-names.md)。

</details>

## 怎麼叫它

不用背指令。像平常一樣說話就好：

- 「我是小白，token 是什麼？」
- 「聽不懂，打個比方。」
- 「用 7store 的方式講一次。」
- 「7store 怎麼用？」

你用技術詞發問、或要精確的技術細節時，它不會硬套比喻。

## 更新與移除

- **更新**：在對話框打 `/plugin`，選 Marketplaces → 7store → Update marketplace。
- **移除**：在對話框打 `/plugin`，到 Installed 找到 7store 移除；或在電腦的**終端機**（不是對話框）打：

  ```
  claude plugin uninstall 7store@7store
  ```

<details>
<summary>常見問題</summary>

- **貼了指令沒反應**：確認是貼在 Claude Code 的對話框，不是終端機；一次貼一行。
- **裝好了，但它沒用比喻**：直接說「用 7store 的方式講」或「我是小白」。
- **比喻跟影片裡說的不太一樣**：以這裡的對照表為準，影片是較早的版本。

</details>

## 授權

[MIT](LICENSE)
