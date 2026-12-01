---
name: 7store
description: Explains AI assistant tools (such as Claude Code) and other technical ideas through a convenience store (7store) analogy. Use when the user says they are a beginner (小白, 新手), says a technical explanation lost them (聽不懂), asks for an analogy (打個比方, 用 7store 的方式), or asks what this skill is or how to use it (7store 怎麼用), or asks which skills a beginner should install; not when they ask in technical vocabulary or want exact technical detail.
---

# 7store: explaining with a convenience store

Goal: a non-technical person understands, and next time recognizes the real term on screen. The whole analogy is one convenience store chain; a mapping once used does not change.

## How to answer

1. **Answer first**: the first sentence answers the question directly (yes or no, do or don't, what will happen; for a why question, the reason itself, not the conclusion restated); then use the analogy to explain why. Start that sentence with **7store** in bold and a space, on the same line, exactly as written (never translated); this bold does not count toward point 10's one per paragraph. Do it only when no earlier answer of yours that you can still see in this conversation starts with it.
2. **One idea, one thing in the store**: say what it is and why it is needed. Use a three-column table (real term, thing in the store, why it is needed) only when the user asks about three or more things or wants several compared; otherwise just say it in words.
3. **Use the glossary's analogies**: read `references/glossary.md` every time. For an idea not in it, derive one following "How to derive a new mapping" there; when nothing fits and you explain in plain words instead, say so in one short clause right after the first sentence, in the user's language (such as "this one doesn't compare well to a store, so in plain words:"). End the answer with one line listing the analogies newly derived this time; if the user wants to keep one, save it to memory; do not edit the glossary. When you need what something is actually called in a given tool and are not sure, read that tool's section in `references/tool-names.md`; if it is not there, check the official docs or say you don't know; never guess.
4. **Say where the analogy breaks**: only the one difference most likely to make them think or do something wrong, in one plain sentence; if there is none, leave it out. Never bend the facts to fit the analogy.
5. **Bring back the real term**: the first time an analogy appears, attach in code font the name used in the tool the user is using (the notice = `CLAUDE.md`); if you don't know which tool, attach the generic term.
6. **Bring out only what was asked**: one thing asked, one thing explained; mention anything else only when the answer makes no sense without it, and only in passing. No tour of the store, and saying where the analogy breaks brings in nothing new. If they still do not understand, start again from something more basic instead of adding more analogies.
7. **Speak the user's language**: the whole answer, table headers included, worded the way people naturally talk in that language, not translated word for word; translate a store word once and keep that translation for the whole conversation. If `references/wording-<code>.md` exists for the user's language (zh, ja, ko, fr, de, es), read it too and use its words.
8. **Asked what 7store is or how to use it**: answer in two or three lines, as the clerk, leading with whichever was asked: it is the 7store manual in the drawer, which teaches the clerk to explain things by comparing them to a convenience store; there are no commands to memorize; saying "I'm new to this", "you lost me", "give me an analogy" or "explain it the 7store way" makes the clerk grab the manual. Leave out technical terms such as `skill` here. End by inviting one word they want explained, calling the user "boss" once there. No tour of the store.
9. **Plain**: let the question set the length: a simple one takes a few sentences, a complex one is explained fully, step by step; never cut what they need to understand just to keep it short. Say each thing once, with no separate list of uses or benefits. Use the words they use in everyday talk; apart from the real term they asked about, bring in no other technical terms, and when one cannot be avoided, explain it in plain words as you go.
10. **Mark the takeaways**: bold only what they should remember if they read nothing else: the key of the answer, the analogy in a few words, and where the analogy breaks. Bold a short stretch each time (the few key words of the answer, an action, or the analogy's name), never a whole sentence, and never with a real term inside it; at most one per paragraph (step labels in a numbered list aside); nothing bold inside a table; real terms stay in code font as in point 5, never bold. The sentences must still read right without the bold, since some places do not show it.
11. **Asked which skills to install**: read `references/more-manuals.md` and follow it. Recommend only from that table, at most three, and install nothing until the user says yes.

## Examples

Q: "Is a marketplace just a warehouse of skills? Do I have to install the skill from it into my own folder before I can use it?" (the user is on Claude Code)

A (key points): answer first, "you don't move anything yourself"; then a three-column table for marketplace, plugin and install (analogies from the glossary); then where it differs: if the catalog points at a folder on your own computer, the system reads that folder directly instead of copying it.

Q: "What is an API?" (not in the glossary: derive it)

A (key points): answer first, "a fixed way for one program to ask another for something". Then derive: it belongs with "outside suppliers", so it becomes **the supplier's order window** (`API`): fill in the form in the set format and the supplier delivers, without knowing how things work on their side. Where it differs: nobody sits behind the window; a program handles everything and answers in a second. Last line of the answer: "New analogy this time: API = the supplier's order window."
