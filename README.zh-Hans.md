<p align="center">
  <img src="assets/hero.jpg" alt="7store：穿蓝色围裙的柴犬店员站在柜台后面" width="720">
</p>

<h1 align="center">7store</h1>

<p align="center">Claude Code、ChatGPT Codex、Gemini？想象一家便利店。</p>

<p align="center"><a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh-Hant.md">繁體中文</a> · <b>简体中文</b></p>

> context、token、skill、MCP、hook 搞得你一头雾水？想象一家便利店：你是老板，活由店员来做。

7store 是一本放进抽屉的手册（一个 skill）。它只教 AI 一件事：遇到你听不懂的东西，就用这家便利店打比方给你听。每次先直接回答，再用店里的东西说明为什么，最后把真正的名字还给你，下次在屏幕上看到就认得。

## 一张表看懂这家店

| 你在 AI 工具里看到的 | 在店里是什么 |
|---|---|
| 你（用户） | 老板 |
| 大模型（Claude、GPT、Gemini） | 店员 |
| 一个对话 | 一位店员从头到尾服务你；开新对话就是找另一位店员来，一样能干，但不知道你跟前一位说过什么 |
| context | 这位店员脑子里装着的所有东西；装得越多，加班费越高 |
| 常驻指令（例如 `CLAUDE.md`） | 墙上的告示，每个店员开工前都先读 |
| skill | 抽屉里的 SOP 手册，要用的时候才拿出来 |

完整的对照（插件、市场、子代理、MCP……）在 [`skills/7store/references/glossary.md`](skills/7store/references/glossary.md)（英文）。

## 安装

各家工具一步步的安装说明（Claude Code、ChatGPT Codex、ChatGPT、WorkBuddy 等）：[INSTALL.zh-Hans.md](INSTALL.zh-Hans.md)

**你需要先有**：装好的 [Claude Code](https://docs.claude.com/en/docs/claude-code/setup)。

1. 在 Claude Code 的**对话框**里，一次粘贴一行：

   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```

2. 弹出范围选项时，选 **Install for you**（给你自己的所有项目用）。
3. 开一个新对话，输入"7store 怎么用？"。它用两三行回答你，就是装好了。

这个插件只有说明文字，不会在你的电脑上运行任何程序。

<details>
<summary>用的不是 Claude Code？</summary>

会读 skill 文件夹的 AI 工具（例如 ChatGPT Codex），把 `skills/7store` 整个文件夹复制到那个工具的 skills 文件夹就好。各家工具把告示、手册叫成什么，写在 [`tool-names.md`](skills/7store/references/tool-names.md)。

</details>

## 怎么叫它

不用背命令。像平常一样说话就好：

- "我是小白，token 是什么？"
- "听不懂，打个比方。"
- "用 7store 的方式讲一遍。"
- "7store 怎么用？"

你用技术词提问、或要精确的技术细节时，它不会硬套比喻。

## 更新与卸载

- **更新**：在对话框输入 `/plugin`，选 Marketplaces → 7store → Update marketplace。
- **卸载**：在对话框输入 `/plugin`，到 Installed 找到 7store 卸载；或在电脑的**终端**（不是对话框）输入：

  ```
  claude plugin uninstall 7store@7store
  ```

<details>
<summary>常见问题</summary>

- **粘贴了命令没反应**：确认是粘贴在 Claude Code 的对话框，不是终端；一次粘贴一行。
- **装好了，但它没用比喻**：直接说"用 7store 的方式讲"或"我是小白"。

</details>

## 许可证

[MIT](LICENSE)
