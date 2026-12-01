# Convenience store glossary

## Basic mappings

| Real term | Thing in the store | Note |
|---|---|---|
| The user | The owner | |
| The model (the AI itself, such as Claude, GPT, Gemini) | A clerk | Only thinks and talks; anything hands-on goes through the store's equipment |
| The AI assistant tool (the app the model works in, such as Claude Code, Codex, the ChatGPT app) | The chain itself: its stores, equipment and store system | Different tools are different chains; the same kind of clerk can work in any of them, and each chain names its notice and manuals its own way |
| A conversation (session) | One shift | The clerk forgets everything after the shift; the next shift's clerk is the same kind of clerk but knows nothing of the last shift, and picks the work up only from the manuals, the notice and the notebook |
| Context | Everything the clerk is holding in mind this shift | Gone over again on every reply; there is a limit to how much fits; the more the clerk holds, the higher the overtime pay |
| Usage (counted in tokens) | The clerk's pay | Counted by how much work is done; overtime and base pay are both part of it |
| A project (a folder, or a project in a chat app) | A branch | By default the clerk works only in this branch |
| Files, folders | A file is something on a shelf; a folder is a shelf | The project's folder is the whole store; the folders inside it are its shelves |
| Global (the layer shared by every project on this computer or account) | Headquarters | What headquarters issues, every branch has; a branch can add its own |
| Skill | An SOP manual | Kept in a drawer; taken out only for that task; headquarters' manuals are in every branch, and a branch can keep its own |
| The tool's settings | The store's operating rules | The store system enforces them, no clerk has to remember; a branch's rules can override headquarters' |
| Standing instructions (instruction file, custom instructions) | The notice on the wall | The owner's standing orders, read in full at the start of every shift; the clerk can still slip, so anything that must never fail goes to the operating rules or an alert beep |
| Memory | The store notebook | Facts and instructions the clerks noted down themselves; still there next shift |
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
| Subagent | A clerk brought in for one task | Called in by the clerk on shift, possibly of another grade; knows only what it is told, hands in a report when done and leaves |
| Custom assistant | A fixed post with its own job brief | Whoever stands at this post follows the brief every time; not a different clerk; a subagent is someone brought in once, this is a post |
| A skill's description | The manual's cover | Every task means scanning every cover, so covers stay short |
| Plugin, extension (`plugin`, `extension`; in Chinese write 插件, never 外掛 or 外挂) | A kit for one line of work, ordered from the catalog | Everything that line of work needs in one box: usually a manual at the centre, with the alert beeps, outside companies' machines and equipment that go with it; some kits have no manual; in together, out together |
| Marketplace (`marketplace`; in Chinese write 市場, Simplified 市场, never 市集) | Order catalog | Lists what kits there are and where to get them; the owner ticks one and it is delivered and set up, for headquarters or for one branch |
| Install | Unpacking the kit and setting it up | Manuals go into the drawer, alert beeps get set, outside companies' machines get put in the store; installing a lone skill is just putting the manual in the drawer |
| Git (version history) | The store's shelf album | Photos of the shelves kept in order of time |
| Commit | A photo of the shelves, filed | Goes into the album; any photo can be gone back to |
| GitHub | A warehouse the owner rents outside the store | Push a copy there, others take it from there, and a copy survives if the computer breaks |
| MCP server, connector | An outside company's machine in the store, like a bank's ATM or a multi-function printer that prints tickets and documents | The clerk goes over and operates it for you; one machine per company, with many buttons (withdraw, check balance, transfer); a step that needs you yourself, like entering a PIN, is left to you. MCP itself is the shared plug standard every such machine follows |
| A new conversation | A shift change | The longer one clerk stays, the easier earlier details slip; the next shift's clerk (same grade, knows nothing of the last shift) starts at base pay and picks the work up from what is written down |
| Compacting a conversation | The clerk writes this shift's work so far into a summary | Still the same clerk; the overtime pay for each task drops, but whatever the summary left out is forgotten |
| Old conversation records | The ledger roll in the back storeroom | Every word is there; nobody reads it unless asked |
| Several conversations at once | Several clerks on shift at the same time | Each works alone and cannot see the others, sharing only what is written down; two people tidying the same shelf at once mess it up, so never edit the same file from two at once |
| Computer use (`computer use`: the AI sees the screen and moves the mouse and keyboard) | The clerk operating equipment by hand: watching its screen, pressing its buttons | Anything with a screen and buttons will do, even ordering at another chain's counter; unlike an ATM, whose buttons are fixed and give a result at one press, the clerk has to watch the screen and work out what to press, so it is slower; the owner first writes on the permission card which machines it may touch |

## Fixed Chinese wording

When answering in Chinese, use these words for the store side (Traditional / Simplified are the same word, only the script differs). Anything not listed: translate once and keep it (SKILL.md rule 7). Chinese for the real terms plugin, marketplace and hook is in their rows above.

| Real term | Traditional Chinese | Simplified Chinese |
|---|---|---|
| The user | 老闆 | 老板 |
| The model | 店員 | 店员 |
| The AI assistant tool | 這家連鎖 | 这家连锁 |
| A conversation | 一班 | 一班 |
| A new conversation | 換班 | 换班 |
| Context | 這一班腦子裡裝著的所有東西 | 这一班脑子里装着的所有东西 |
| Usage | 店員的薪水（底薪＋加班費） | 店员的薪水（底薪＋加班费） |
| Token | 店員薪水的計價單位 | 店员薪水的计价单位 |
| Standing instructions | 牆上的告示 | 墙上的告示 |
| Skill | 抽屜裡的 SOP 手冊 | 抽屉里的 SOP 手册 |
| A skill's description | 手冊的封面 | 手册的封面 |
| Memory | 店裡的筆記本 | 店里的笔记本 |
| Hook | 提示音 | 提示音 |
| MCP server, connector | 外面公司放在店裡的機器（像 ATM、多功能打印機） | 外面公司放在店里的机器（像 ATM、多功能打印机） |
| Subagent | 為一件事叫來的店員 | 为一件事叫来的店员 |
| Plugin | 業務包 | 业务包 |
| Marketplace | 訂購目錄 | 订购目录 |
| Install | 拆包裝好 | 拆包装好 |
| A project | 一家分店 | 一家分店 |
| Files, folders | 文件是貨架上的東西，文件夾是貨架 | 文件是货架上的东西，文件夹是货架 |
| Global | 總部 | 总部 |
| The tool's settings | 店規 | 店规 |
| Permissions | 老闆給店員的許可卡 | 老板给店员的许可卡 |
| Computer use | 店員親手操作設備 | 店员亲手操作设备 |
