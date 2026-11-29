<p align="center">
  <img src="assets/hero.jpg" alt="Ein Späti: Der Inhaber steht mit einem Klemmbrett im Gang, ein Shiba-Inu-Verkäufer wartet hinter der Theke" width="720">
</p>

<h1 align="center">7store</h1>

<p align="center">KI-Werkzeuge verstehen – mit einem kleinen Laden um die Ecke.</p>

<p align="center"><a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <b>Deutsch</b> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.zh-Hans.md">简体中文</a></p>

> Wenn dir KI-Werkzeuge Kopfschmerzen machen, stell sie dir als Wirtschaftssimulation vor. Du führst einen kleinen Laden. Du bist der Inhaber, die KI ist der Verkäufer.

7store ist ein Handbuch, das in der Schublade liegt (ein Skill). Es bringt der KI nur eines bei: Wenn du auf etwas stößt, das du nicht verstehst, erklärt sie es dir mit diesem Laden. Jede Antwort nennt zuerst die direkte Antwort, erklärt dann mit etwas aus dem Laden das Warum und gibt dir am Ende den echten Namen zurück, damit du ihn beim nächsten Mal auf dem Bildschirm wiedererkennst.

## Der Laden auf einen Blick

| Was du im KI-Werkzeug siehst | Was es im Laden ist |
|---|---|
| Du (der Nutzer) | Der Inhaber |
| Das Modell (Claude, GPT, Gemini) | Der Verkäufer |
| Ein Gespräch | Eine Schicht; ein neues Gespräch ist ein Schichtwechsel, und der nächste Verkäufer weiß nichts von der letzten Schicht |
| Context | Alles, was der Verkäufer in dieser Schicht im Kopf hat; je mehr, desto höher die Überstundenbezahlung |
| Dauerhafte Anweisungen (z. B. `CLAUDE.md`) | Der Aushang an der Wand, den jeder Verkäufer zu Schichtbeginn liest |
| Skill | Ein Arbeitshandbuch in der Schublade, das nur bei Bedarf herausgeholt wird |

Die vollständige Liste (Plugins, Marketplaces, Subagenten, MCP …) steht in [`skills/7store/references/glossary.md`](skills/7store/references/glossary.md) (auf Englisch).

## Installation

Schritt-für-Schritt-Anleitung für jedes Tool (auf Englisch): [INSTALL.md](INSTALL.md)

**Du brauchst**: ein bereits installiertes [Claude Code](https://docs.claude.com/en/docs/claude-code/setup).

1. Füge im **Chatfeld** von Claude Code jeweils eine Zeile ein:

   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```

2. Wenn nach dem Geltungsbereich gefragt wird, wähle **Install for you** (alle deine Projekte).
3. Starte ein neues Gespräch und tippe „Wie benutze ich 7store?“. Eine Antwort in zwei, drei Zeilen heißt: Es ist installiert.

Dieses Plugin besteht nur aus Text; es führt keine Programme auf deinem Computer aus.

<details>
<summary>Du nutzt nicht Claude Code?</summary>

Bei KI-Werkzeugen, die Skill-Ordner lesen (etwa Codex), kopiere den ganzen Ordner `skills/7store` in den Skill-Ordner des Werkzeugs. Wie jedes Werkzeug den Aushang und die Handbücher nennt, steht in [`tool-names.md`](skills/7store/references/tool-names.md).

</details>

## So rufst du es auf

Keine Befehle zum Auswendiglernen. Sprich einfach ganz normal:

- „Ich bin neu hier. Was ist ein Token?“
- „Das verstehe ich nicht. Gib mir einen Vergleich.“
- „Erklär es auf die 7store-Art.“
- „Wie benutze ich 7store?“

Wenn du in Fachbegriffen fragst oder genaue technische Details willst, zwingt es keinen Vergleich auf.

## Aktualisieren und entfernen

- **Aktualisieren**: Tippe im Chatfeld `/plugin`, dann Marketplaces → 7store → Update marketplace.
- **Entfernen**: Tippe im Chatfeld `/plugin` und entferne 7store unter Installed; oder im **Terminal** deines Computers (nicht im Chatfeld):

  ```
  claude plugin uninstall 7store@7store
  ```

<details>
<summary>Häufige Fragen</summary>

- **Nach dem Einfügen passiert nichts**: Prüfe, ob du ins Chatfeld von Claude Code eingefügt hast, nicht ins Terminal, und jeweils nur eine Zeile.
- **Installiert, aber kein Vergleich**: Sag „Erklär es auf die 7store-Art“ oder „Ich bin neu hier“.
- **Die Vergleiche weichen etwas vom Video ab**: Maßgeblich ist die Tabelle hier; das Video ist eine ältere Fassung.

</details>

## Lizenz

[MIT](LICENSE)
