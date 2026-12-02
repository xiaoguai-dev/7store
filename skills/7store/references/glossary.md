# Convenience store glossary

## Basic mappings

| Real term | Thing in the store | Note |
|---|---|---|
| The user | The owner | |
| The model (the AI itself, such as Claude, GPT, Gemini) | A clerk | Only thinks and talks; anything hands-on goes through the store's equipment |
| The AI assistant tool (the app the model works in, such as Claude Code, Codex, the ChatGPT app) | The chain itself: its stores, equipment and store system | Different tools are different chains; the same kind of clerk can work in any of them, and each chain names its notice and manuals its own way |
| A conversation (session) | One clerk serving you | The same clerk from start to end of this conversation; knows only what was said here and what is written down in the store (manuals, notice, notebook), never what you said to other clerks unless it was written down or passed on; leave and come back later, and the same clerk is still there |
| Context | Everything this clerk is holding in mind | Gone over again on every reply; there is a limit to how much fits; the more the clerk holds, the higher the overtime pay |
| Usage (counted in tokens) | The clerk's pay | Counted by how much work is done; overtime and base pay are both part of it |
| A project (a folder, or a project in a chat app) | A branch | By default the clerk works only in this branch |
| Files, folders | A file is something on a shelf; a folder is a shelf | The project's folder is the whole store; the folders inside it are its shelves |
| Global (the layer shared by every project on this computer or account) | Headquarters | What headquarters issues, every branch has; a branch can add its own |
| Skill | An SOP manual | Kept in a drawer; taken out only for that task; headquarters' manuals are in every branch, and a branch can keep its own |
| The tool's settings | The store's operating rules | The store system enforces them, no clerk has to remember; a branch's rules can override headquarters' |
| Standing instructions (instruction file, custom instructions) | The notice on the wall | The owner's standing orders, read in full by every clerk before starting work; the more rules on it, the more easily the important one gets lost among them, so keep it short; the clerk can still slip, so anything that must never fail goes to the operating rules or an alert beep |
| Memory | The store notebook | Facts and instructions the clerks noted down themselves; later clerks can read them too |
| A program (software, an app) | The store's equipment | Like the cash register or coffee machine; the tools and commands the clerk can use are some of these machines; the AI assistant tool itself is the whole store, not a machine in it |
| Code | The steps the equipment runs | A manual is written for the clerk to read; code is written for the equipment to run |
| Outside services, things on the internet | Suppliers outside the store | Reached only through an outside company's machine (like an ATM) or an order window |
| Permissions | The permission card the owner gives the clerk | Anything not on the card, ask the owner first |
| Hook (`hook`; in Chinese write 鉤子, Simplified 钩子, or keep the English word, never 掛鉤 or 挂钩) | An alert beep | When something happens, a machine beeps by itself and acts, without relying on a clerk to remember: the coffee machine beeps when the coffee is ready; some stop the action first, like the register beeping and showing an age check when it scans alcohol or cigarettes, so the sale goes through only once it is confirmed |

## How to derive a new mapping

1. Sort it first: a person, a place, a thing, a rule, a mechanism (acts by itself when something happens), or an outside supplier.
2. Grow it from the basic mappings; never open a second world.
3. One real term maps to one thing, and one thing to one real term: "the notice on the wall" is already standing instructions, so nothing else is called a notice.
4. If nothing fits well, do not force it; say it in plain words.

Common derivations, use them as they are:

| Real term | Derived | Note |
|---|---|---|
| Model tier (which model you pick, such as Opus, Sonnet, Haiku) | The clerk's grade | Senior, regular, junior: the more senior, the more capable and the higher the pay |
| Subagent | A clerk brought in for one task | Called in by the clerk serving you, possibly of another grade; knows only what it is told, hands in a report when done and leaves |
| Custom assistant | A fixed post with its own job brief | Whoever stands at this post follows the brief every time; not a different clerk; a subagent is someone brought in once, this is a post |
| A skill's description | The manual's cover | Every task means scanning every cover, so covers stay short |
| Plugin, extension (`plugin`, `extension`; in Chinese write 插件, never 外掛 or 外挂) | A kit for one line of work, ordered from the catalog | Everything that line of work needs in one box: usually a manual at the centre, with the alert beeps, outside companies' machines and equipment that go with it; some kits have no manual; in together, out together |
| Marketplace (`marketplace`; in Chinese write 市場, Simplified 市场, never 市集) | Order catalog | Lists what kits there are and where to get them; the owner ticks one and it is delivered and set up, for headquarters or for one branch |
| Install | Unpacking the kit and setting it up | Manuals go into the drawer, alert beeps get set, outside companies' machines get put in the store; installing a lone skill is just putting the manual in the drawer |
| Git (version history) | The store's shelf album | Photos of the shelves kept in order of time |
| Commit | A photo of the shelves, filed | Goes into the album; any photo can be gone back to |
| GitHub | A warehouse the owner rents outside the store | Push a copy there, others take it from there, and a copy survives if the computer breaks |
| MCP server, connector | An outside company's machine in the store, like a bank's ATM or a multi-function printer that prints tickets and documents | The clerk goes over and operates it for you; one machine per company, with many buttons (withdraw, check balance, transfer); a step that needs you yourself, like entering a PIN, is left to you. MCP itself is the shared plug standard every such machine follows |
| System prompt (the instructions the AI assistant tool itself gives the model before every conversation) | The briefing the chain gives every clerk | Written by the chain, not the owner (the owner's orders are the notice on the wall); every clerk holds it in mind from the moment work starts, so it always takes up some room, even right after a nap or with a new clerk |
| MCP server instructions | The instructions an outside company posts on its machine | One sheet per machine, telling the clerk how to use it; held in mind for as long as the machine is in the store, whether or not it gets used |
| A new conversation | Calling over another clerk | Just as capable (not a beginner), reads the same notice, manuals and notebook, but knows nothing of what you told other clerks; starts at base pay, holding nothing in mind yet; the earlier clerk does not leave: go back to that conversation and carry on with them |
| Compacting a conversation | The clerk takes a short nap, first writing the key points on a note | A long stretch of work wears the clerk out: the more it holds, the higher the overtime pay and the easier things get mixed up. It wakes up and carries on from the note: still the same clerk; the big picture is kept, small details that missed the note may be forgotten; anything written down in the store (notebook, files) is not affected |
| Old conversation records | The ledger roll in the back storeroom | Every word is there; another clerk reads it only when asked to |
| Several conversations at once | Several clerks working at the same time | Each works alone and cannot see what the others hold in mind; they share what is written down, and when needed they can pass messages to each other (only in tools that support it, such as the Claude desktop app); two people tidying the same shelf at once mess it up, so never edit the same file from two at once |
| Markdown file (`.md`, MD file) | A file on the shelf written in plain text with a few simple marks | Marks like `#` for a heading and `-` for a bullet point; the owner can read it as it is, so can the clerk, and many apps show it neatly laid out. The notice, the manuals and the notebook are usually MD files. To hand another clerk something longer, a clerk leaves an MD file in the store and passes a message saying where it is |
| Computer use (`computer use`: the AI sees the screen and moves the mouse and keyboard) | The clerk operating equipment by hand: watching its screen, pressing its buttons | Anything with a screen and buttons will do, even ordering at another chain's counter; unlike an ATM, whose buttons are fixed and give a result at one press, the clerk has to watch the screen and work out what to press, so it is slower; the owner first writes on the permission card which machines it may touch |
