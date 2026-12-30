# Changelog

## 0.2.26 — 2026-12-30

改进推荐反馈统计，区分卡片展示位置与实际可见时长，并遵循推荐偏好设置。

Improve recommendation feedback measurement, including which suggestions were visible and for how long. Respect the selected recommendation preference.

## 0.2.25 — 2026-12-30

按当前工作场景推荐相关工具，支持服务端更新推荐内容。菜单卡片实际可见后才记录曝光，独立于任务提示的展示频率。

Improve related tool suggestions with workflow context and remotely managed recommendations. Keep menu impressions separate from task prompts.

## 0.2.24 (2026-12-30)

- Keep node selection during grouping and replay. The inspector moves below the graph in narrow panels, and the Run button has stronger contrast.
- Show the cache path when a workspace is read-only. Non-interactive runs skip the price catalog while retaining entitlement checks.

## 0.2.20 (2026-12-30)

- Show the product catalog once in the paid account panel. Keep the product website available before purchase and refresh the offer when the purchase dialog opens.

## 0.2.19 (2026-12-28)

- Fixed WeChat Pay QR codes getting cut off in short sidebars. A checkout view is counted only after the code loads and is visible.

## 0.2.18 (2026-12-26)

- Billing & Account UI: Remove legacy 7-day refund copy and in-plugin refund button across web panels, paywall banners, and skill guides.

## 0.2.17 (2026-12-25)

- DeepSeek Harness: the sign-in and sync page is now opened by the plugin's own local program. No visible change.

## 0.2.16 (2026-12-25)

- DeepSeek Harness: the "+" page in the right sidebar now has a card for this plugin that says what it does; a click opens the plugin.
- DeepSeek Harness: when a session moves into a Git worktree, the plugin follows it there.
- Fixed: the panel did not open in the DeepSeek Harness desktop app.
- Pro purchases made on the website can be synced into the plugin with one click, and members are counted correctly.

## 0.2.15 (2026-12-23)

- In DeepSeek Harness the AI can now use WireDag by itself: its tools are available in the conversation, with a skill that tells the AI when to call them. Before, WireDag was only a panel there.

## 0.2.14 (2026-12-23)

- Recommendations of our other tools look the same everywhere: one card with an icon, a title and a line of text. A click anywhere on the card opens the product's page.
- If signing in cannot be finished after the code was accepted, the message now says to ask for a new code instead of blaming the mail service.
- NoteHandoff is described as a notes app for everyone, not only developers.

## 0.2.13 (2026-12-22)

- The Pro window is shorter: it no longer links to the page of the plugin you already have.
- New users see one recommendation of NoteHandoff, our free AI notes app, the first time they open the panel. It appears once per computer, and "don't recommend this" turns it off.
- Recommendations of NoteHandoff share one card design.

## 0.2.12 (2026-12-22)

- Signing in to Pro now works where the home folder cannot be written, such as inside a sandboxed agent. The sign-in is kept in a temporary folder or in memory instead, and the panel says that you may need to sign in again later.

## 0.2.11 (2026-12-21)

- Recommendations: the panel offers other Yunfan tools at the same three moments as every Yunfan plugin: right after a task finishes, after a result has been on screen for a few seconds, and in the account panel's "More tools" list. One card at a time, dismissable with one click, never while you are typing or while a problem needs your attention.
- The card's slot now docks to the bottom of the window so a counted recommendation was really on screen.


## 0.2.10 (2026-12-21)

- VS Code: the card payment page opens beside the panel instead of over it, so paying no longer hides the panel (with two or more editor groups open it takes a tab as before).
- Narrow panels: the refund confirmation and error messages are no longer cut off.


## 0.2.9

- Buying by card (outside mainland China): the card form starts loading as soon as the Pro window or the account panel appears, comes back into the panel by itself when it was slow to load, and is drawn dark in a dark panel.
- VS Code: the card payment page opens in the editor's own browser tab (VS Code 1.109 or later) instead of sending you to the system browser.
- An account that already has Pro is no longer handed an unpaid order.


## 0.2.8 (2026-12-17)

- Fixed: the WireDag panel did not open in newer DeepSeek Harness versions (0.3.0 and its previews).

## 0.2.7 (2026-12-17)

- Update public repository and issue tracker links to `https://github.com/gifts1912`.

- Free for your first 5 workspaces, without sign-in. Everything done in the same workspace folder within two hours is one use; the starter graph never counts until you save it.
- Buying shows the WeChat Pay code at once, also inside Claude and Antigravity. Pro unlocks on payment; linking an email comes afterwards. In Codex the canvas only offers signing in.
- Fixed: Google Antigravity rejected the `wiredag_propose_patch` tool because its input schema was not valid JSON Schema 2020-12.

## 0.2.6 (2026-12-15)

- Domestic edition detection now selects Domestic (¥3.9 / month, WeChat Pay) whenever Chinese appears anywhere in the OS preferred language list (macOS `AppleLanguages`, Windows `User Profile\Languages` / `LocaleName`, Linux `LANGUAGE`), even when not the primary language, with `navigator.languages` fallback in client scripts.
- Replaced the paywall and account panel bundle link with NoteRecall cross-promotion (`https://www.zhiyuanv.com/noterecall.html`).

## 0.2.5 (2026-12-14)

- Migrate Official MCP Registry namespace to `com.zhiyuanv/wiredag` and mirror public repo on GitLab.

## 0.2.4 (2026-12-14)
- WireDag Pro is now a subscription: ¥3.9 / month in mainland China (WeChat Pay) or $19.9 / year elsewhere (card), with a 7-day free trial for first-time subscribers (nothing is charged on the day you sign up; cancel any time). The one-time purchase is no longer sold; earlier one-time purchases remain valid forever.
- The 7-day trial without an account is gone: WireDag's features need Pro from the first use. Without Pro, commands exit with code 2 and print `proRequired` (was `trialExpired`), the canvas API answers 402 `{"error":"proRequired"}`, and MCP tools say that WireDag needs Pro instead of "the trial has ended".

## 0.2.3 (2026-12-11)

- New store title "Visual Data Pipeline & DAG Workflow · WireDag", with a description and search keywords picked by what people type in each store.
- Refreshed demo GIFs and social preview.

## 0.2.2

- Read-only tools no longer initialise the workspace.
- Store listings now share one source (`listing.json`): the title "Visual Modular Workflow & DAG · WireDag", core capabilities, and the same search keywords on every host.
- Entry points are easier to find in DeepSeek Harness, Antigravity and Cursor.

## 0.2.1

- New store title and description: "Visual Modular Workflow & DAG · WireDag", with search keywords and GitHub topics to match.
- New icon, demo GIFs and social preview.

## 0.2.0

Trustworthy incremental runs.

- Cache keys now include the toolchain (interpreter or compiler, major.minor, plus platform), and whatever a module declares under `externalInputs` in `module.yaml`: files and directories by content, environment variables by a digest of their value. `deterministic: false` makes a module run every time. `wiredag run --force` (and `force` on `wiredag_run`) ignores the cache for one run. Existing caches are recomputed once after upgrading.
- A composite module's whole-group cache shortcut now covers its members' code, lockfiles, toolchain and external inputs, and is skipped when a member is a sink or nondeterministic. Before, changing a member's implementation still returned the old result for the whole group.
- Only source files of a known language are hashed with comments removed; data files and binaries in a module directory are hashed byte for byte.
- Every node that runs records why it was not a cache hit (`code`, `params: k`, `inputs: …`, `toolchain: … → …`, `external files: …`, `env: …`, first run, forced, retry, cache evicted). Shown on the canvas, as `why` in `wiredag_inspect_dag`, and by the new `wiredag explain` command.
- A module's output is checked against the columns its `module.yaml` declares. A missing column, a wrong type, or a null in a `nullable: false` column fails the node with `CONTRACT_VIOLATION`; nothing is cached and nothing downstream runs. `wiredag_smoke_test` reports the same. The built-in writer no longer coerces text to NaN, truncates decimals in integer columns, or fills in a declared column the query did not return.
- After a splitter runs, its real output is checked for entities or rows that are on both the training and the evaluation side (`RUNTIME_SPLIT_ENTITY_OVERLAP`, `RUNTIME_SPLIT_ROW_OVERLAP`). `wiredag_diagnose` returns a leakage checklist that says which classes were checked and which are left to the agent.
- Experiment lockfile `<name>.wiredag.lock` (`wiredag lock`, `wiredag_lock`): the exact content, tap commit and contract of every shared module. A changed module shows up as `MODULE_LOCK_DRIFT`, an error when its contract change is breaking.
- Publishing a module to a tap refuses to overwrite a published version and decides from the contract diff how far the version must move.

0.2.0：可信增量。缓存键加入工具链、模块声明的外部文件与环境变量，支持非确定性声明与强制重跑；每个真正执行的节点记下重跑原因；模块输出按 `module.yaml` 核对，不符则节点失败且不入缓存；切分节点跑完后在真实输出上检查训练侧与评估侧的重叠，诊断附检查清单；试验锁文件与 `MODULE_LOCK_DRIFT`；发布模块时不可覆盖已有版本，并按契约变更判定版本号要升多少。升级后旧缓存会重算一次。

## 0.1.1

WireDag on every platform.

- npm package `wiredag-mcp`: `npx -y wiredag-mcp@latest mcp` for any MCP client, `install --claude` / `install --cursor` to set up a project, `serve` for the browser canvas. Listed in the official MCP Registry.
- VS Code / Open VSX extension: the canvas opens as the editor for `*.wiredag.yaml`.
- DeepSeek Harness plugin `dsh-wiredag` (canvas in the right sidebar) and an Antigravity plugin (canvas in the side panel).
- Cursor plugin manifest.
- Python and native modules now find the Arrow bridge when WireDag runs inside another app (editor, Harness, Antigravity) or through an npm symlink.

0.1.1：全平台发布——npm 包 `wiredag-mcp`（任意 MCP 客户端、`install --claude/--cursor`、浏览器画布）并登记官方 MCP Registry；VS Code / Open VSX 扩展；DeepSeek Harness 插件 `dsh-wiredag`；Antigravity 插件；Cursor 插件清单。另外，WireDag 运行在其他应用里或经 npm 符号链接启动时，Python 和原生模块也能找到 Arrow 桥接。

## 0.1.0

First release, for Claude Code.

- Wire modules written in SQL, Python, C++, Rust, Go, TypeScript and Shell into one layered experiment DAG (`*.wiredag.yaml`); tables pass between them as Apache Arrow files.
- Content-addressed cache with early cutoff: after a fix, only the affected downstream nodes run again.
- Deterministic checks for cross-language numeric overflow, pre-split data leakage, ungrouped entity splits and score polarity conflicts, with dashed "Ghost Diff" suggestions on the canvas.
- Agent workflows through the MCP tools: create, fork and smoke-test modules, replay one node on cached inputs and diff its output, read a failed node's context, run incrementally or as a canary.
- Interactive canvas inside Claude (MCP App) or in the browser.
- 7-day free trial, then WireDag Pro (¥59.9 / $29.9, one-time purchase).

首个版本，支持 Claude Code：多语言模块连成分层试验图、内容寻址缓存与早期截断增量重跑、数据穿越与跨语言溢出等确定性体检、Agent 模块开发与失败修复工具、对话内或浏览器画布。试用 7 天，之后需要 WireDag Pro（¥59.9 / $29.9，一次买断）。
