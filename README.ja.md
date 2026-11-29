<p align="center">
  <img src="assets/hero.jpg" alt="コンビニの店内：クリップボードを持ったオーナーが立ち、柴犬の店員がカウンターの奥にいる" width="720">
</p>

<h1 align="center">7store</h1>

<p align="center">AI ツールの言葉を、一軒のコンビニでわかりやすく。</p>

<p align="center"><a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.ko.md">한국어</a> · <b>日本語</b> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.zh-Hans.md">简体中文</a></p>

> AI を使っていて頭が痛くなったら、経営シミュレーションゲームだと思ってみてください。あなたはコンビニを開きました。あなたはオーナー、AI は店員です。

7store は、引き出しにしまっておくマニュアル（skill）です。AI に教えることはひとつだけ。あなたがわからない言葉に出会ったら、このコンビニにたとえて説明すること。毎回まず答えを言い、店の中のものを使って理由を説明し、最後に本当の名前を返します。次に画面で見かけたとき、わかるように。

## ひと目でわかる店の地図

| AI ツールで見かけるもの | 店でいうと |
|---|---|
| あなた（ユーザー） | オーナー |
| モデル（Claude、GPT、Gemini） | 店員 |
| ひとつの会話 | ひとつのシフト。新しい会話はシフト交代で、次の店員は前のシフトのことを何も覚えていない |
| context | 店員がこのシフトで頭に入れているものすべて。多いほど残業代が高くなる |
| 常設の指示（例：`CLAUDE.md`） | 壁の貼り紙。どの店員もシフトの始めにまず読む |
| skill | 引き出しの SOP マニュアル。必要なときだけ取り出す |

全部の対応表（プラグイン、マーケットプレイス、サブエージェント、MCP など）は [`skills/7store/references/glossary.md`](skills/7store/references/glossary.md) にあります（英語）。

## インストール

ツールごとの詳しいインストール手順（英語）：[INSTALL.md](INSTALL.md)

**必要なもの**：インストール済みの [Claude Code](https://docs.claude.com/en/docs/claude-code/setup)。

1. Claude Code の**チャット欄**に、1 行ずつ貼り付けます：

   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```

2. 範囲を聞かれたら **Install for you**（自分のすべてのプロジェクトで使う）を選びます。
3. 新しい会話を開いて「7store の使い方は？」と入力します。2〜3 行で答えが返ってきたら、インストール完了です。

このプラグインは説明文だけで、あなたのパソコンでプログラムを実行することはありません。

<details>
<summary>Claude Code 以外を使っている場合</summary>

skill フォルダを読める AI ツール（Codex など）なら、`skills/7store` フォルダごと、そのツールの skills フォルダにコピーしてください。各ツールで貼り紙やマニュアルを何と呼ぶかは [`tool-names.md`](skills/7store/references/tool-names.md) にあります。

</details>

## 呼び出し方

コマンドを覚える必要はありません。ふつうに話しかけるだけです：

- 「初心者です。token って何？」
- 「よくわからない。たとえで説明して。」
- 「7store のやり方で説明して。」
- 「7store の使い方は？」

専門用語で質問したときや、正確な技術的な説明がほしいときは、無理にたとえを使いません。

## 更新と削除

- **更新**：チャット欄で `/plugin` と入力し、Marketplaces → 7store → Update marketplace を選びます。
- **削除**：チャット欄で `/plugin` と入力し、Installed から 7store を削除します。または、パソコンの**ターミナル**（チャット欄ではありません）で：

  ```
  claude plugin uninstall 7store@7store
  ```

<details>
<summary>よくある質問</summary>

- **貼り付けても何も起きない**：ターミナルではなく Claude Code のチャット欄に、1 行ずつ貼り付けているか確認してください。
- **インストールしたのに、たとえを使ってくれない**：「7store のやり方で説明して」や「初心者です」と言ってみてください。
- **動画のたとえと少し違う**：ここの対応表が正しい内容です。動画は以前のバージョンです。

</details>

## ライセンス

[MIT](LICENSE)
