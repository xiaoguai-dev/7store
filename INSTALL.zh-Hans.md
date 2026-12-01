<!--
草稿，2026-11-29。只存本机，未发布。
在这台 Mac 上实测过：Claude Code（插件）、Codex（~/.agents/skills/）、WorkBuddy（~/.workbuddy/skills/）、ChatGPT 网页版的 Skills 页面（简体中文界面）。
按官方文档写、这里没实测：Gemini CLI、Cursor、GitHub Copilot、Qwen Code、Kiro、Gemini App、Claude App。
not verified yet（尚未确认）：
- 获取文件：Gitee 的下载按钮名称
- WorkBuddy：从“技能”页面导入的按钮；CodeBuddy Code 的个人文件夹 ~/.codebuddy/skills/（只有社区文章）
- ChatGPT：哪些套餐能上传 skill
- Kiro、Gemini App、Claude App、Cursor 的按钮：只确认了英文界面的名称，中文界面怎么写未确认
- 所有 Windows 命令和路径（只在 Mac 上测过）
-->

# 安装 7store

7store 是一本放进 AI 助手抽屉的小手册：你说“我是小白”“听不懂”，它就用便利店打比方讲给你听。
它只有说明文字，不会在你的电脑上运行任何程序。
在下面找到你用的工具，只按那一节做就行。

工具：Claude Code · ChatGPT Codex · Gemini CLI · Grok Build（原 Cursor） · GitHub Copilot · WorkBuddy / CodeBuddy Code · Qwen Code · Kiro · ChatGPT · Gemini App · Claude App

## 获取文件（除了 Claude Code 插件装法，其他都要先做这步）

1. 打开 https://github.com/xiaoguai-dev/7store 。GitHub 很慢或打不开，就改用镜像 https://gitee.com/xiaoguai-dev/7store 。
2. GitHub：点绿色的 **Code** 按钮，再点 **Download ZIP**。Gitee：找下载按钮（常写着“克隆/下载”），选 ZIP 下载（Gitee 的按钮名称尚未确认）。
3. 解压。Mac：在“下载”文件夹里双击那个 zip。Windows：在 zip 上点右键 →“全部解压缩”。
4. 这时你应该有 `下载/7store-main/skills/7store/SKILL.md`。要用的是里面那个 **`7store`** 文件夹（里面有 `SKILL.md`、`references`、`evals`）。

下面的命令都假设文件在这个位置。如果你的文件夹名字不一样（比如 `7store-master`），把命令里的 `7store-main` 改成你看到的名字。

- **命令输在哪里**：Mac：按 Cmd+空格，输入 `Terminal`（终端），按回车。Windows：打开开始菜单，输入 `PowerShell`，按回车。一次粘贴一行，按回车。没有返回任何信息就是成功了。
- **给上传型工具打 zip 包**（ChatGPT、Claude App）：打开 `7store-main/skills`，在 `7store` 文件夹上点右键。Mac：“压缩"7store"”。Windows：“发送到 → 压缩(zipped)文件夹”（Windows 11 要先点“显示更多选项”）。会得到 `7store.zip`。
- `~` 代表你自己的用户文件夹。以点开头的文件夹（比如 `.agents`）平时是隐藏的，这很正常。

## 1. Claude Code

**你需要先有**：装好的 Claude Code（https://docs.claude.com/en/docs/claude-code/setup），而且能连上 GitHub。

**一步一步做**
1. 在 Claude Code 的**对话框**里（不是终端），一次粘贴一行：
   ```
   /plugin marketplace add xiaoguai-dev/7store
   /plugin install 7store@7store
   ```
2. 弹出范围选项时，选 **Install for you**。

连不上 GitHub 的话，跳过上面两行。先“获取文件”（本页最上面），再在终端粘贴：
- Mac：`mkdir -p ~/.claude/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.claude/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.claude\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.claude\skills\"`

**怎么确认装好了**：开一个**新对话**，问“7store 怎么用？”。回答开头是加粗的 **7store**，用两三行回答你。

**常见问题**
- 粘贴了没反应：你粘贴到终端了，或者两行一起粘贴。要粘贴在对话框，一次一行。
- `marketplace add` 失败或卡住：连不上 GitHub。改用 Gitee 的 zip 和上面的复制命令。
- 装好了但旧对话不知道：开一个新对话。
- 两种装法只选一种（插件或复制文件夹），不要两种都做。

## 2. ChatGPT Codex

**你需要先有**：装好的 ChatGPT Codex（App、CLI 或编辑器插件都可以）；“获取文件”那一步的文件。

**一步一步做**：在终端粘贴：
- Mac：`mkdir -p ~/.agents/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.agents/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.agents\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.agents\skills\"`

**怎么确认装好了**：开一个**新对话**，问“7store 怎么用？”。回答开头是加粗的 **7store**，用两三行回答你。

**常见问题**
- ChatGPT Codex 一般会自己发现新的 skill；没发现的话，把 ChatGPT Codex 完全退出再打开。
- 文件夹多套了一层：Mac 输入 `ls ~/.agents/skills/7store`，要看到 `SKILL.md`。如果看到的是另一个 `7store`，就是变成了 `7store/7store/SKILL.md`；把外层那个移到废纸篓，再复制一次。
- 以后要更新：先把旧的 `~/.agents/skills/7store` 移到废纸篓，再复制一次（Windows 直接覆盖会变成上面那种多套一层）。

## 3. Gemini CLI

**你需要先有**：装好的 Gemini CLI；“获取文件”那一步的文件。（免费用户已被转到 Antigravity CLI，这份说明没有涵盖。）

**一步一步做**：在终端粘贴：
- Mac：`mkdir -p ~/.gemini/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.gemini/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.gemini\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.gemini\skills\"`

如果 Gemini CLI 已经开着，在里面输入 `/skills reload`。

**怎么确认装好了**：开一个**新对话**，问“7store 怎么用？”。回答开头是加粗的 **7store**，用两三行回答你。

**常见问题**
- Gemini CLI 也会读 `~/.agents/skills/`。如果你已经为 ChatGPT Codex 装在那里，它已经能用了，不要再复制一份。
- 还是没看到：把 Gemini CLI 退出再重新启动。
- 文件夹多套了一层：`ls ~/.gemini/skills/7store` 要看到 `SKILL.md`。

## 4. Grok Build（原 Cursor）

**你需要先有**：装好的 Grok Build；“获取文件”那一步的文件。

**一步一步做**：在终端粘贴：
- Mac：`mkdir -p ~/.cursor/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.cursor/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.cursor\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.cursor\skills\"`

然后把 Grok Build 完全退出再打开（它在启动时才找 skill）。

**怎么确认装好了**：在侧边栏打开 **Customize → Skills**，看看有没有 7store。再开一个**新对话**，问“7store 怎么用？”。回答开头是加粗的 **7store**，用两三行回答你。

**常见问题**
- 列表里没有：没有重启 Grok Build，或者文件夹多套了一层（`~/.cursor/skills/7store/7store/SKILL.md`）。
- Grok Build 也会读 `~/.agents/skills/`，放一份就够了。

## 5. GitHub Copilot

**你需要先有**：在 Copilot App、Copilot CLI，或 VS Code／Visual Studio／JetBrains 的 agent 模式里使用 Copilot（编辑器支不支持要看版本）；“获取文件”那一步的文件。

**一步一步做**：在终端粘贴：
- Mac：`mkdir -p ~/.copilot/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.copilot/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.copilot\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.copilot\skills\"`

**怎么确认装好了**：开一个**新对话**（在编辑器里就用 agent 模式），问“7store 怎么用？”。回答开头是加粗的 **7store**，用两三行回答你。

**常见问题**
- 编辑器里没用上：把对话切到 agent 模式，或者更新编辑器和 Copilot 插件。
- 还是没看到：把编辑器或 CLI 关掉再打开。
- Copilot 也会读 `~/.agents/skills/`，放一份就够了。

## 6. WorkBuddy / CodeBuddy Code（腾讯）

**你需要先有**：装好的 WorkBuddy 或 CodeBuddy Code；“获取文件”那一步的文件。

**一步一步做**：在终端粘贴你那个工具对应的一行：
- WorkBuddy，Mac：`mkdir -p ~/.workbuddy/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.workbuddy/skills/`
- WorkBuddy，Windows：`New-Item -ItemType Directory -Force "$HOME\.workbuddy\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.workbuddy\skills\"`
- CodeBuddy Code，Mac（尚未确认）：`mkdir -p ~/.codebuddy/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.codebuddy/skills/`

然后把 App 退出再打开。WorkBuddy 还有一个“**技能**”页面，可能有导入按钮；这条路尚未确认。

**怎么确认装好了**：打开“**技能**”页面，看看有没有 7store。再开一个新的“**任务**”，问“7store 怎么用？”。回答开头是加粗的 **7store**，用两三行回答你。

**常见问题**
- WorkBuddy 用的是 `~/.workbuddy/`，不是 `~/.codebuddy/`。放错地方是最常见的错误。
- CodeBuddy Code 的个人文件夹不起作用的话，改放到项目里：`.codebuddy/skills/7store/`。
- 旧任务看不到：开一个新任务。

## 7. Qwen Code

**你需要先有**：装好的 Qwen Code；“获取文件”那一步的文件。

**一步一步做**：在终端粘贴：
- Mac：`mkdir -p ~/.qwen/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.qwen/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.qwen\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.qwen\skills\"`

然后把 Qwen Code 退出再重新启动（它只在启动时加载 skill）。

**怎么确认装好了**：在新的会话里问“7store 怎么用？”。回答开头是加粗的 **7store**，用两三行回答你。

**常见问题**
- 没看到：没有重启 Qwen Code。
- 文件夹多套了一层：`ls ~/.qwen/skills/7store` 要看到 `SKILL.md`。

## 8. Kiro

**你需要先有**：装好的 Kiro；“获取文件”那一步的文件。

**一步一步做**（给你所有项目用）：在终端粘贴：
- Mac：`mkdir -p ~/.kiro/skills && cp -R ~/Downloads/7store-main/skills/7store ~/.kiro/skills/`
- Windows：`New-Item -ItemType Directory -Force "$HOME\.kiro\skills"; Copy-Item -Recurse "$HOME\Downloads\7store-main\skills\7store" "$HOME\.kiro\skills\"`

或者不用命令：在 Kiro 面板打开 **Agent Steering & Skills**，点 **+**，选 **Import a skill** → **Import skill from a folder**，选 `7store` 文件夹。（Kiro 的文档没说这样是导入给所有项目，还是只给当前项目。）

**怎么确认装好了**：开一个**新对话**，问“7store 怎么用？”。回答开头是加粗的 **7store**，用两三行回答你。

**常见问题**
- 选错文件夹：要选里面那个 `7store`（有 `SKILL.md` 的那个），不是 `7store-main`。
- 没看到：把 Kiro 退出再打开。

## 9. ChatGPT（网页版）

**你需要先有**：已登录的 ChatGPT 账号；`7store.zip`（见上面“打 zip 包”）。

**一步一步做**
1. 打开 https://chatgpt.com/skills 。
2. 点“**添加**”，再点“**从电脑上传**”。
3. 选 `7store.zip`。

**怎么确认装好了**：开一个**新对话**，问“7store 怎么用？”。回答开头是加粗的 **7store**，用两三行回答你。

**常见问题**
- 上传被拒：你压缩的是 `7store-main`，或者是文件夹里面的文件。要压缩 `7store` 这个文件夹本身。
- 找不到 Skills 页面：没登录，或者你的套餐没有这个功能（尚未确认）。
- 旧对话看不到：开一个新对话。

## 10. Gemini App（网页版或 Mac App）

**你需要先有**：个人 Google 账号、年满 18 岁，已登录 https://gemini.google.com 或 Gemini Mac App（手机 App 不能上传）；“获取文件”那一步的文件。

**一步一步做**（以下是英文界面的名称）
1. 在侧边栏点 **Customize**（看不到就先点 **More**）。
2. 在顶部点 **Skills**，再点 **Create** → **Upload**。
3. 选 `7store` 文件夹（或 `7store.zip`），点 **Open**，再点 **Upload**。
4. 看一下内容，点 **Create**。

**怎么确认装好了**：开一个**新对话**，问“7store 怎么用？”。回答开头是加粗的 **7store**，用两三行回答你。

**常见问题**
- Mac 上上传失败：可能是隐藏的 `.DS_Store` 文件造成的。在终端粘贴：`find ~/Downloads/7store-main/skills/7store -name .DS_Store -delete`，再上传一次。
- 公司或学校账号还不能用 skill；请用个人账号。
- 以后要更新，得把整个 skill 重新上传。

## 11. Claude App（claude.ai、桌面 App）

**你需要先有**：Claude 账号；打开**代码执行**：**Settings → Capabilities → Code execution and file creation**（新版设置页叫 **Create and edit files**）；`7store.zip`（见上面“打 zip 包”）。Enterprise 套餐要先由管理员开放 skill。

**一步一步做**（以下是英文界面的名称）
1. 进入 **Customize → Skills**（https://claude.ai/customize/skills）。
2. 点 **+**，再点 **+ Create skill**，再点 **Upload a skill**。
3. 选 `7store.zip`。确认列表里的 7store 是打开的。

**怎么确认装好了**：开一个**新对话**，问“7store 怎么用？”。回答开头是加粗的 **7store**，用两三行回答你。

**常见问题**
- 上传被拒：zip 里要是 `7store` 文件夹（`7store/SKILL.md`），不是散开的文件；文件夹不要改名。
- 找不到 Skills 页面，或者 skill 没用上：代码执行没打开。
- 这跟 Claude Code 是分开的；装在一边，另一边不会自动有。
