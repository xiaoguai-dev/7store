# Other manuals in HQ's catalog

Checked: 2026-11-29 (Matt Pocock rows against mattpocock/skills 6f7f783, plugin 1.3.2).

## How to recommend

- Skip a row whose "Works in" lacks the user's tool. Pick by the problem they describe; when rows fit equally, keep table order. If none fits, say so.
- For each pick: one store sentence on the problem it solves, the author, and how to install it.
- Not in this table: say it is not in the catalog. Do not search for it or install it.
- When they say yes: if you can run commands, first say what the install brings (Matt's whole pack is 27 manuals, mostly for programmers), install it, then ask them to restart and try the "First use" line. If you cannot run commands, walk them through it step by step.

| Manual | Author | In the store | Solves (what the user would say) | Works in | Install | First use |
|---|---|---|---|---|---|---|
| `grill-me` | Matt Pocock | The clerk quizzes the owner until the plan has no fuzzy spots | "I have an idea but can't explain it clearly" / "the AI built the wrong thing" | Claude Code, Codex, GitHub Copilot, Gemini CLI, Cursor, OpenCode, Devin, Windsurf, Amp, Pi | Matt's whole pack (below); needs `grilling` too | In Claude Code type `/grill-me`; elsewhere say "use grill-me". Then give your idea, such as "I want to build a small expense tracker"; it asks one question at a time, each with a suggested answer |
| `teach` | Matt Pocock | Turns one branch into a classroom, lesson after lesson | "I want to learn something from scratch and pick up where we left off" | Same as above (the clerk must be able to write files in the folder) | Matt's whole pack; it creates many files in the current folder, so open an empty folder for it first | In that empty folder, type `/teach` in Claude Code or say "use teach" elsewhere, then say what to learn, such as "teach me Excel pivot tables"; call it again in the same folder and it continues |
| `to-questionnaire` | Matt Pocock | A question sheet for someone outside the store to fill in | "I need to ask someone else; help me sort out what to ask" | Same as above | Matt's whole pack | Type `/to-questionnaire` in Claude Code or say "use to-questionnaire" elsewhere, then say who to ask about what, such as "I need to ask an accountant about taxes"; it writes a question sheet in the folder for you to pass on |

None of these three starts by itself: call it as in "First use".

## Installing Matt's whole pack

Use one method per tool; using two gives every manual twice. The whole pack also brings `handoff` and manuals for programmers.

- Claude Code (whole pack of 27, updates itself): `claude plugin install mattpocock-skills@claude-plugins-official`
- Codex (whole pack): `codex plugin marketplace add mattpocock/skills`, then `codex plugin add mattpocock-skills@mattpocock`
- GitHub Copilot (whole pack): `copilot plugin marketplace add mattpocock/skills`, then `copilot plugin install mattpocock-skills@mattpocock`
- Gemini CLI (only the everyday set of 7): `gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity`
- Cursor, OpenCode, Devin, Windsurf, Amp, Pi: `npx skills@latest add mattpocock/skills -a <agent>`, ticking only the manuals above

The programmers' manuals need an issue tracker and a one-time `/setup-matt-pocock-skills`; the three above do not. Matt's instructions name no install method for tools such as WorkBuddy or the ChatGPT app, so do not recommend these there.
