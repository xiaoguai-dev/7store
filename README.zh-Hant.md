<p align="center">
  <img src="assets/hero.jpg" alt="7store：穿藍色圍裙的柴犬店員站在櫃檯後面" width="720">
</p>

<h1 align="center">7store</h1>

<p align="center">Claude Code、ChatGPT Codex、Gemini？想像一家便利店。</p>

<p align="center"><a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <b>繁體中文</b> · <a href="README.zh-Hans.md">简体中文</a></p>

> context、token、skill、MCP、hook 搞得你一頭霧水？想像一家便利店：你是老闆，活由店員來做。

7store 是一本放進抽屜的手冊（一個 skill）。它只教 AI 一件事：遇到你聽不懂的東西，就用這家便利店打比方給你聽。每次先直接回答，再用店裡的東西說明為什麼，最後把真正的名字還給你，下次在畫面上看到就認得。

## 一張表看懂這家店

| 你在 AI 工具裡看到的 | 在店裡是什麼 |
|---|---|
| 你（使用者） | 老闆 |
| 大模型（Claude、GPT、Gemini） | 店員 |
| 一個對話 | 一位店員從頭到尾服務你；開新對話就是找另一位店員來，一樣能幹，但不知道你跟前一位說過什麼 |
| context | 這位店員腦子裡裝著的所有東西；裝得越多，加班費越高 |
| 常駐指示（例如 `CLAUDE.md`） | 牆上的告示，每個店員開工前都先讀 |
| skill | 抽屜裡的 SOP 手冊，要用的時候才拿出來 |

完整的對照（插件、市場、子代理、MCP……）在 [`skills/7store/references/glossary.md`](skills/7store/references/glossary.md)（英文）。

## 安裝

各家工具一步步的安裝說明（Claude Code、ChatGPT Codex、ChatGPT、WorkBuddy 等）：[INSTALL.zh-Hant.md](INSTALL.zh-Hant.md)

**你需要先有**：裝好的 [Claude Code](https://docs.claude.com/en/docs/claude-code/setup)。

1. 在 Claude Code 的**對話框**裡，一次貼一行：

   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```

2. 跳出範圍選項時，選 **Install for you**（給你自己的所有專案用）。
3. 開一個新對話，打「7store 怎麼用？」。它用兩三行回答你，就是裝好了。

這個插件只有說明文字，不會在你的電腦上執行任何程式。

<details>
<summary>用的不是 Claude Code？</summary>

會讀 skill 資料夾的 AI 工具（例如 ChatGPT Codex），把 `skills/7store` 整個資料夾複製到那個工具的 skills 資料夾就好。各家工具把告示、手冊叫成什麼，寫在 [`tool-names.md`](skills/7store/references/tool-names.md)。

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

</details>

## 授權

[MIT](LICENSE)
