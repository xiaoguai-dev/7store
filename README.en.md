# 7store

[繁體中文](README.md) · **English**

A skill that explains AI assistant tools (such as Claude Code) and other technical ideas to people who don't code, through one convenience store: the model is the clerk, a conversation is a shift, a skill is an SOP manual in the drawer, `CLAUDE.md` is the notice on the wall. Every answer leads with the plain answer, uses the same store throughout, and brings back the real term so it is recognised next time.

## Install

In Claude Code's chat box, one line at a time:

```
/plugin marketplace add xiaoguai-dev/7store
/plugin install 7store@7store
```

When asked for a scope, choose **Install for you**.

Other tools that read skill folders: copy `skills/7store` into that tool's skills folder.

## Use

No commands to remember. Say "I'm new to this", "you lost me", "give me an analogy" or "explain it the 7store way", and the clerk takes the manual out. Ask "how do I use 7store?" for a two-line intro.

The analogies live in `skills/7store/references/glossary.md`; what each tool calls things is in `skills/7store/references/tool-names.md`.

## Remove

In Claude Code's chat box, type `/plugin` and remove 7store under Installed; or in your computer's terminal (not the chat box):

```
claude plugin uninstall 7store@7store
```
