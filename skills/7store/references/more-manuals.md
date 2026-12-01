# Other manuals in HQ's catalog

Checked: 2026-12-01 (Matt Pocock rows against mattpocock/skills fe3b143, plugin 1.3.2).

## How to recommend

- Skip a row whose "Works in" lacks the user's tool. Pick by the problem they describe; when rows fit equally, keep table order. If none fits, say so.
- When they want the AI to build a small program or feature from start to finish, recommend the "Start-to-finish workflow" below as one pick, and tell them to call its five manuals one after another in that order.
- When they have no idea which kind they want, look at what they are doing in this conversation and pick the three most useful right now, one sentence each on why it fits now; if you cannot tell, recommend the first three rows.
- For each pick: one store sentence on the problem it solves, the author, and how to install it.
- Not in this table: say it is not in the catalog. Do not search for it or install it.
- When they say yes: if you can run commands, first say what the install brings (Matt's whole pack is 27 manuals, mostly for programmers), install it, then ask them to restart and try the "First use" line. If you cannot run commands, walk them through it step by step.

| Manual | Author | In the store | Solves (what the user would say) | Works in | Install | First use |
|---|---|---|---|---|---|---|
| `grill-me` | Matt Pocock | The clerk quizzes the owner until the plan has no fuzzy spots | "I have an idea but can't explain it clearly" / "the AI built the wrong thing" | Claude Code, Codex, GitHub Copilot, Gemini CLI, Grok Build (formerly Cursor), OpenCode, Devin, Windsurf, Amp, Pi | Matt's whole pack (below); needs `grilling` too | In Claude Code type `/grill-me`; elsewhere say "use grill-me". Then give your idea, such as "I want to build a small expense tracker"; it asks one question at a time, each with a suggested answer |
| `to-spec` | Matt Pocock | Writes what was agreed onto an order spec: what is wanted, and what counts as delivered right | "We've talked it through; turn it into what to build" | Same as above, except Gemini CLI (it installs only the everyday set) | Matt's whole pack; before first use, type `/setup-matt-pocock-skills` once and, when asked where tickets live, choose "Local markdown" | After grill-me, type `/to-spec` in Claude Code or say "use to-spec" elsewhere; it turns what you discussed into a spec |
| `to-tickets` | Matt Pocock | Splits a big order into small delivery slips, marking which goes first | "This is too big; break it into steps" | Same as to-spec | Same as to-spec | Type `/to-tickets` (or say "use to-tickets"); it splits the spec into tickets, each saying which others must be done first |
| `implement` | Matt Pocock | The clerk fills the slips one by one, checking each item as it goes on the shelf | "Start building from that spec" | Same as to-spec | Same as to-spec | Type `/implement` with the ticket to do (or say "use implement on the first ticket"); it tests as it builds and calls code-review itself when done |
| `code-review` | Matt Pocock | The manager inspects the delivery: does it follow the store rules (standards), does it match the order (requirements) | "It's done; check whether it's right" | Same as to-spec | Same as to-spec | Type `/code-review` and say where to start from (such as "from main"); two helpers check standards and requirements separately, then one report |
| `teach` | Matt Pocock | Turns one branch into a classroom, lesson after lesson | "I want to learn something from scratch and pick up where we left off" | Same as grill-me (the clerk must be able to write files in the folder) | Matt's whole pack; it creates many files in the current folder, so open an empty folder for it first | In that empty folder, type `/teach` in Claude Code or say "use teach" elsewhere, then say what to learn, such as "teach me Excel pivot tables"; call it again in the same folder and it continues |
| `to-questionnaire` | Matt Pocock | A question sheet for someone outside the store to fill in | "I need to ask someone else; help me sort out what to ask" | Same as grill-me | Matt's whole pack | Type `/to-questionnaire` in Claude Code or say "use to-questionnaire" elsewhere, then say who to ask about what, such as "I need to ask an accountant about taxes"; it writes a question sheet in the folder for you to pass on |

Except code-review, none of these starts by itself: call it as in "First use".

## Start-to-finish workflow

Recommend the whole set together and tell them to call these one after another in this order:

1. `grill-me`: get the idea clear
2. `to-spec`: write it up as a spec
3. `to-tickets`: break it into tickets
4. `implement`: build ticket by ticket; it calls code-review itself when done
5. `code-review`: inspect the result: does it follow the standards, does it match the requirements

Use it inside a project folder managed with git.

## Installing Matt's whole pack

Use one method per tool; using two gives every manual twice. The whole pack also brings `handoff` and manuals for programmers.

- Claude Code (whole pack of 27, updates itself): `claude plugin install mattpocock-skills@claude-plugins-official`
- Codex (whole pack): `codex plugin marketplace add mattpocock/skills`, then `codex plugin add mattpocock-skills@mattpocock`
- GitHub Copilot (whole pack): `copilot plugin marketplace add mattpocock/skills`, then `copilot plugin install mattpocock-skills@mattpocock`
- Gemini CLI (only the everyday set of 7): `gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity`
- Grok Build (formerly Cursor), OpenCode, Devin, Windsurf, Amp, Pi: `npx skills@latest add mattpocock/skills -a <agent>`, ticking only the manuals above; `<agent>` is the tool's name in lower case, and for Grok Build it is `cursor` (desktop app) or `grok` (TUI)

The programmers' manuals need an issue tracker and a one-time `/setup-matt-pocock-skills`; the four workflow manuals from to-spec on do too, and choosing "Local markdown" means no GitHub is needed; grill-me, teach and to-questionnaire do not. Matt's instructions name no install method for tools such as WorkBuddy or the ChatGPT app, so do not recommend these there.
