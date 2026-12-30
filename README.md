<div align="center">
  <img src="https://raw.githubusercontent.com/gifts1912/WireDag/main/packages/vscode/images/icon.png" width="84" height="84" alt="WireDag Logo" />
  <h1>Visual Data Pipeline &amp; DAG Workflow · WireDag</h1>
  <p><strong>可视化工作流与数据管道增量重跑——告别脆弱胶水脚本与报错后全量重跑，把多语言脚本连成分层增量缓存的数据流水线</strong></p>
  <p><em>Visual data pipeline &amp; DAG workflow for coding agents: wire SQL, Python, C++, Rust, Go &amp; Shell modules with 0.0s Apache Arrow caching, 1s A/B node replay, and built-in contract/leakage auditing — 100% locally</em></p>

  <p>
    <a href="https://www.zhiyuanv.com/wiredag.html"><img src="https://img.shields.io/badge/🌐_官方网站与指南-WireDag-2563eb?style=for-the-badge" alt="Official Website" /></a>
    <a href="https://open-vsx.org/extension/wiredag/wiredag-vscode"><img src="https://img.shields.io/open-vsx/v/wiredag/wiredag-vscode?style=for-the-badge&label=Cursor%20%2F%20Open%20VSX&color=059669" alt="Open VSX" /></a>
    <a href="https://marketplace.visualstudio.com/items?itemName=wiredag.wiredag-vscode"><img src="https://img.shields.io/visual-studio-marketplace/v/wiredag.wiredag-vscode?style=for-the-badge&label=VS%20Code&color=0284c7" alt="VS Code Marketplace" /></a>
    <a href="https://www.npmjs.com/package/wiredag-mcp"><img src="https://img.shields.io/npm/v/wiredag-mcp?style=for-the-badge&label=npm%20MCP&color=cb3837" alt="npm wiredag-mcp" /></a>
  </p>

  <p>
    <a href="#简体中文"><strong>简体中文</strong></a> · <a href="#english"><strong>English</strong></a> · <a href="https://www.zhiyuanv.com/wiredag.html"><strong>产品主页</strong></a> · <a href="https://www.zhiyuanv.com/billing/purchase/wiredag-pro"><strong>开通 Pro</strong></a>
  </p>

  <p>
    <img src="https://www.zhiyuanv.com/gifs/demo-wiredag-zh.gif" width="880" alt="可视化工作流与数据管道增量重跑 · WireDag — 多语言模块画布、0.0s 增量缓存、跨语言契约体检与 1 秒单模块 A/B 回放演示" />
  </p>
</div>

---

<a id="简体中文"></a>

## 为什么 AI 编程与多步骤工程急需模块化工作流 WireDag？

用 **Cursor、Claude Code、Codex、DeepSeek Harness、Google Antigravity** 编写多步骤自动化任务、跨语言工程工具链、数据处理管道或实验流水线时，智能体往往堆砌几十个散乱的 Shell / Python 胶水脚本：下游最后一步报错或调个参数，整套脚本就得从头重跑十几分钟；更棘手的是，**跨语言 `uint64 → int64` 整数高位变负、模块间字段契约漂移、排序极性接反以及数据穿越**等隐蔽缺陷完全不会抛异常，却会导致下游结果悄然出错。

**WireDag** 将不同语言编写的功能模块在编辑器里连成可分层折叠的 `*.wiredag.yaml` 可视化有向无环图，**100% 纯本机运行、零源码与数据上传**：

## 功能与核心优势

- **7 大语言运行时混连编排**：在同一张 `*.wiredag.yaml` 试验图中原生编排 SQL（`SQLite`）、Python（`uv`）、C++（`CMake`）、Rust（`Cargo`）、Go、TypeScript（`Node` / `Bun`）与 Shell 模块，通过 **Apache Arrow IPC** 强类型列式数据表零拷贝交换（支持 64 位 `BigInt` 无损传输）。
- **`0.0s` 内容寻址增量缓存与早期截断（Early Cutoff）**：自动对模块源码、参数与输入端口哈希寻址存入 `.wiredag/cas`；未变更上游节点 `0.0s CACHED` 瞬时跳过，重跑输出不变时下游自动截断免重算，`wiredag explain` 透明列出每一次重跑原因。
- **4 层确定性流水线体检与 Ghost Diff 补丁**：运行前与运行期自动抓出 `PRE_SPLIT_GLOBAL_FIT_LEAKAGE`（切分前全局拟合穿越）、`UNGROUPED_ENTITY_SPLIT` / `RUNTIME_SPLIT_ENTITY_OVERLAP`（同一实体跨训练/评估集泄漏）、`TEMPORAL_JOIN_FUTURE_LEAKAGE`（时序穿越）、`POLARITY_CONFLICT`（极性冲突）与 `NUMERIC_OVERFLOW_RISK`（`uint64 → int64` 溢出），生成画布虚线预览补丁一键采纳。
- **1 秒跨语言单节点 A/B 回放与 50 行端口即点即看**：把 Python 慢模块 Fork 为 Rust / C++ 后，直接挂载上游只读缓存做单步回放，1 秒内核对行数、空值变化与 `maxAbsDiff`；点击画布任意连线端口即可直接预览 50 行样本表与列分布，免写临时 `print()` 脚本。
- **低 Token 渐进分层巡检与工业级进程隔离**：支持多层分组折叠避免撑爆 Agent 上下文；内置进程组级超时清理（不留后台孤儿孙进程）、环境变量白名单与线程数自动收敛（`OMP_NUM_THREADS=1`）及 MCP 异步进度流。

## 安装

需要 **Node.js 22.13 或更新版本**（Python 模块需 `python3` 或 `uv`，原生模块需对应编译器）。一键接入 Cursor、Claude Code 或 DeepSeek Harness：

```bash
npx -y wiredag-mcp@latest install --cursor
npx -y wiredag-mcp@latest install --claude
dsh plugin --profile web add dsh-wiredag
```

| 所在平台 | 安装与启用方式 |
| :--- | :--- |
| **VS Code / Cursor / Windsurf / TRAE** | 扩展市场搜索 **`WireDag`** 安装（`wiredag.wiredag-vscode`），打开任意 `*.wiredag.yaml` 即显示可视化画布 |
| **Claude Code（完整本地 MCP + 技能）** | `npx -y wiredag-mcp@latest install --claude`（或从 Releases 下载 `wiredag-claude-<版本>.zip` 执行 `claude --plugin-dir`） |
| **Claude 官方插件目录（纯声明技能）** | `/plugin marketplace add gifts1912/WireDag` |
| **OpenAI Codex / ChatGPT** | `codex plugin marketplace add gifts1912/WireDag` 或在 `chatgpt.com/plugins` 上传 Release 中的 `wiredag-chatgpt-plugin.zip` |
| **Google Antigravity** | 解压 GitHub Release 中的 `wiredag-antigravity-<版本>.zip` 并运行 `node install.mjs`（右侧辅助栏直出画布） |
| **DeepSeek Harness** | `dsh plugin --profile web add dsh-wiredag`（右上角预览栏点击 `WireDag` 打开右侧栏画布） |
| **任意标准 MCP 客户端 / 独立浏览器** | MCP stdio：`npx -y wiredag-mcp@latest mcp`（官方 Registry：`com.zhiyuanv/wiredag`）；浏览器画布：`npx -y wiredag-mcp@latest serve` |

## 示例：流水线体检、增量续跑与重跑归因

在本地工作区对实验 DAG 执行 4 层特征穿越与溢出体检、启动增量缓存运行，并查看每个节点的缓存命中与重跑原因：

```bash
npx -y wiredag-mcp@latest diagnose --exp experiment.wiredag.yaml
npx -y wiredag-mcp@latest run --exp experiment.wiredag.yaml
npx -y wiredag-mcp@latest explain --exp experiment.wiredag.yaml
```

## 诚实边界

- 静态与运行期自动体检覆盖切分前全局拟合、实体重叠、时序拼接、极性冲突与跨语言整数宽度溢出；但**测试集反复调参复用（`test_set_reuse`）**与**业务语义违规特征（`illegitimate_features`）**仍需结合业务人工核对，画布清单会显式标出待人工确认项。
- 声明为 `deterministic: true` 的模块若读取了未在 `externalInputs` 声明的外部可变文件、系统时钟或网络接口，内容寻址缓存将无法感知外部变化（请显式声明 `externalInputs` 或设为 `deterministic: false`）。
- 100% 纯本机运行，源码、实验 YAML、Arrow 缓存表与运行日志均保存在本地工作区。

前 5 次免费使用，不用登录：两小时内在同一个工作区目录里看图、改图、运行、检查和回放算同一次，还没保存过的起步图不计次。之后处理新的试验图需要 **WireDag Pro**：一次买断终身有效，国内 ¥19.9（微信支付），海外 \$5（银行卡），无自动续费；同一账号多设备多 IDE 通用。画布里直接显示微信收款码，付款后立即开通，之后可以再绑定邮箱（在 Codex 里只提供登录）。详见 [LICENSE.md](LICENSE.md)。

---

<a id="english"></a>

## English Guide — Visual Data Pipeline &amp; DAG Workflow · WireDag

<p align="center">
  <img src="https://www.zhiyuanv.com/gifs/demo-wiredag-en.gif" width="880" alt="Visual Data Pipeline & DAG Workflow · WireDag — Layered polyglot module DAG, 0.0s Arrow CAS caching, contract/leakage audit & 1s single-node A/B replay" />
</p>

When building multi-step workflows, polyglot toolchains, data pipelines, or analytical jobs with AI coding agents, fragile glue scripts force slow full reruns on every downstream bug — while silent cross-module defects like **`uint64 → int64` integer overflow, column schema drift, score polarity inversions, and pre-split data leakage** corrupt results without throwing a single exception.

**WireDag** wires polyglot modules into layered, cacheable `*.wiredag.yaml` visual DAGs — **running 100% locally with zero code or data uploads**:

## Features

- **7 Polyglot Runtimes in One DAG**: Combine SQL (`SQLite`), Python (`uv`), C++ (`CMake`), Rust (`Cargo`), Go, TypeScript (`Node` / `Bun`), and Shell modules in one graph, exchanging typed tables over **Apache Arrow IPC** with lossless 64-bit `BigInt` fidelity.
- **`0.0s` Content-Addressed Caching & Early Cutoff**: Hashes module code, parameters, and upstream port digests in `.wiredag/cas`. Unchanged stages skip in `0.0s CACHED`, unchanged outputs trigger Early Cutoff, and `wiredag explain` reports exact rerun causes.
- **4-Layer Deterministic Leakage & Contract Audit**: Catches `PRE_SPLIT_GLOBAL_FIT_LEAKAGE`, `UNGROUPED_ENTITY_SPLIT`, `RUNTIME_SPLIT_ENTITY_OVERLAP`, `TEMPORAL_JOIN_FUTURE_LEAKAGE`, `POLARITY_CONFLICT`, and `NUMERIC_OVERFLOW_RISK` with 1-click **Ghost Diff** patches on the canvas.
- **1-Second Single-Node A/B Replay & 50-Row Data Tap**: Fork a Python hotspot into Rust or C++, replay against read-only cached upstream Arrow inputs in under 1 second (`maxAbsDiff`, null delta, row count), and inspect 50 cached rows on any edge port with zero throwaway `print()` scripts.
- **Progressive Token-Saving Canvas & Hardened Process Isolation**: Collapse nested groups so agents inspect pipelines in `< 280 tokens`, backed by POSIX/Windows process-group timeout cleanup, strict env allowlists (`OMP_NUM_THREADS=1`), and non-blocking MCP progress notifications.

## Install

```bash
npx -y wiredag-mcp@latest install --cursor
npx -y wiredag-mcp@latest install --claude
dsh plugin --profile web add dsh-wiredag
```

## Example: Incremental Rerun &amp; Leakage Audit

```bash
npx -y wiredag-mcp@latest diagnose --exp experiment.wiredag.yaml
npx -y wiredag-mcp@latest run --exp experiment.wiredag.yaml
npx -y wiredag-mcp@latest explain --exp experiment.wiredag.yaml
```

## Honest limits

- Automated checks catch pre-split global fits, entity overlap, temporal join leaks, polarity inversions, and integer width overflow; **repeated test-set tuning (`test_set_reuse`)** and **domain-specific illegitimate features** remain explicit manual checklist items on the canvas.
- Modules marked `deterministic: true` must declare any out-of-band file or env dependencies in `externalInputs` (or set `deterministic: false`) so content-addressed cache hits stay sound.
- Runs 100% locally; zero code, YAML, or dataset rows are ever uploaded.

Your first 5 uses are free, without sign-in: everything done in the same workspace folder within two hours is one use, and the starter graph never counts until you save it. After that, working on a new experiment needs **WireDag Pro**, a one-time lifetime purchase: ¥19.9 in mainland China (WeChat Pay) or \$5 elsewhere (card), with no subscription. The canvas shows the WeChat Pay code at once and Pro unlocks on payment; linking an email comes afterwards (in Codex the canvas only offers signing in). One account covers unlimited devices and editors. https://zhiyuanv.com/wiredag.html

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & To-Do for Focus · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — AI笔记·待办·任务交接 · NoteHandoff
- **[Markdown Mindmap · Inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap)** — Markdown 思维导图 · Inkmap
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[AI Slop UI Linter & WCAG Contrast · DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)** — 前端去AI味与UI规范检查 · DomCraft
- **[Git Diff Review & Split Commit · ClaimDiff](https://github.com/gifts1912/ClaimDiff)** — AI代码审查与Git拆分提交 · ClaimDiff
- **[AI Chat History & Session Handoff · WarmPass](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)** — AI 对话历史续聊与会话迁移 · WarmPass

<details>
<summary>All 64 plugins · 全部 64 个插件</summary>

- **[i18n Missing Keys & Locale Sync · GlotGrid](https://github.com/gifts1912/GlotGrid)** — 国际化漏翻检查与硬编码扫描 · GlotGrid
- **[Visual Regression & E2E Testing · ProofStage](https://github.com/gifts1912/ProofStage)** — 视觉回归测试与截图对比 · ProofStage
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Secret Scan & SBOM License Check · ShipShield](https://github.com/gifts1912/ShipShield)** — 密钥泄露检查与代码安全扫描 · ShipShield
- **[Codebase Graph & Blast Radius · ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens)** — 代码依赖图与改动影响分析 · ArchLens
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Research Paper & PDF Translator · PaperLucid](https://github.com/gifts1912/pdf-translator-research-paper-translation-bilingual-paperlucid)** — 英文论文翻译与PDF文献翻译 · PaperLucid
- **[Journal Figure & Three-Line Table · PaperPlot](https://github.com/gifts1912/scientific-figure-three-line-table-paperplot)** — 论文作图与三线表 · PaperPlot
- **[Thesis Format & Word Template · ThesisFit](https://github.com/gifts1912/thesis-format-word-template-thesisfit)** — 毕业论文排版与论文格式调整 · ThesisFit
- **[Resume Optimizer & JD Match · CVTailor](https://github.com/gifts1912/resume-optimizer-jd-match-cvtailor)** — 简历优化与JD岗位匹配 · CVTailor
- **[Payslip Generator & Payroll Split · PaySlice](https://github.com/gifts1912/payslip-payroll-split-payslice)** — 工资条拆分与工资表加密 · PaySlice
- **[Exam Paper Maker & Quiz Builder · ExamPress](https://github.com/gifts1912/exam-paper-quiz-builder-exampress)** — 试卷排版与题库组卷 · ExamPress
- **[Official Document Format & Gongwen · RedMast](https://github.com/gifts1912/gongwen-official-document-format-redmast)** — 公文排版与公文格式检查 · RedMast
- **[Tender Compliance & Bid Checker · BidMatch](https://github.com/gifts1912/tender-bid-checker-bidmatch)** — 标书检查与投标文件响应核对 · BidMatch
- **[Grade Analysis & Student Comments · GradeNote](https://github.com/gifts1912/grade-analysis-student-comments-gradenote)** — 成绩分析与学生评语生成 · GradeNote
- **[Shenlun Essay Grading & Feedback · ScoreLens](https://github.com/gifts1912/shenlun-essay-grading-scorelens)** — 申论批改与采分点分析 · ScoreLens
- **[WeChat Markdown & Article Format · WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout)** — 公众号排版与Markdown转公众号 · WeLayout
- **[Content Repurpose & Cross-Post · CrossPost](https://github.com/gifts1912/multi-platform-content-repurpose-crosspost)** — 一稿多发与公众号转小红书 · CrossPost
- **[Banned Words & Ad Compliance · PostGuard](https://github.com/gifts1912/banned-words-ad-compliance-postguard)** — 违禁词检测与广告法极限词 · PostGuard
- **[Writing Style & Content Analytics · PenPrint](https://github.com/gifts1912/writing-style-content-analytics-penprint)** — 写作风格学习与账号复盘 · PenPrint
- **[Sponsored Script & Brief Checker · BriefCheck](https://github.com/gifts1912/sponsored-script-brief-checker-briefcheck)** — 商单脚本检查与Brief核对 · BriefCheck
- **[Video to Notes & Lecture Notes · LectureTrace](https://github.com/gifts1912/video-to-notes-lecture-notes-course-summary-lecturetrace)** — 网课笔记与视频转讲义 · LectureTrace
- **[PDF, Word, Excel & PPT Viewer · DocPeek](https://github.com/gifts1912/pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek)** — Office文档预览与PDF预览 · DocPeek
- **[Image Viewer & GIF Player · PixPeek](https://github.com/gifts1912/image-photo-viewer-gif-player-psd-raw-pixpeek)** — 图片查看器与动图播放 · PixPeek
- **[Video Player & Audio Player · PlayPeek](https://github.com/gifts1912/video-audio-music-media-player-preview-playpeek)** — 视频播放器与音乐播放器 · PlayPeek
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[AI Refactor & Regression Guard · KeepFix](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)** — AI代码重构防回归与Bug修复保护 · KeepFix
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg
- **[Figma to Code & Design QA · MockMend](https://github.com/gifts1912/figma-to-code-design-qa-mockmend)** — 设计稿还原度检查与Figma转代码 · MockMend
- **[PDF Binder & Bookmarks · DossierKit](https://github.com/gifts1912/pdf-binder-bookmarks-dossierkit)** — 职称评审材料组卷与PDF合并 · DossierKit
- **[Grant Proposal & Checklist · GrantProof](https://github.com/gifts1912/grant-proposal-review-grantproof)** — 基金申请书检查与形式审查 · GrantProof
- **[Research Flowchart & PPTX · ResearchMap](https://github.com/gifts1912/research-flowchart-pptx-researchmap)** — 科研技术路线图与可编辑PPT · ResearchMap
- **[Manuscript Data & Excel Check · DataProof](https://github.com/gifts1912/manuscript-data-check-dataproof)** — 论文数据核对与表文一致性检查 · DataProof
- **[Grant Budget & Justification · GrantBudget](https://github.com/gifts1912/grant-budget-calculator-grantbudget)** — 科研经费预算与预算说明 · GrantBudget
- **[Grant Number & Funding Check · GrantTrack](https://github.com/gifts1912/grant-number-funding-check-granttrack)** — 基金号核对与科研成果核验 · GrantTrack
- **[Statistics Check & P-value Review · StatProof](https://github.com/gifts1912/p-value-statistics-check-statproof)** — 论文统计复核与p值复算 · StatProof
- **[Scheduled Task Monitor · RunWatch](https://github.com/gifts1912/runwatch)** — 定时任务巡检 · RunWatch
- **[Word Mail Merge · BatchDoc](https://github.com/gifts1912/batchdoc)** — Word 批量套打 · BatchDoc
- **[Disk Space Monitor · DiskRadar](https://github.com/gifts1912/diskradar)** — 磁盘空间监控 · DiskRadar
- **[Assignment Submission Tracker · CollectCheck](https://github.com/gifts1912/collectcheck)** — 作业收交统计 · CollectCheck
- **[Manuscript Revision Review · RevisionCheck](https://github.com/gifts1912/revisioncheck)** — 论文返修核查 · RevisionCheck
- **[MCP Configuration Audit · ToolScope](https://github.com/gifts1912/toolscope)** — MCP 工具配置诊断 · ToolScope
- **[Agent Approval Inbox · ActionInbox](https://github.com/gifts1912/actioninbox)** — 智能体审批收件箱 · ActionInbox
- **[Demo Video Maker & Screen Recorder · DemoRedo](https://github.com/gifts1912/product-demo-video-maker-screen-recorder-demoredo)** — 产品演示视频制作与自动录屏 · DemoRedo
- **[Citation Impact Report · CiteFolio](https://github.com/gifts1912/citation-impact-report-citefolio)** — 论文查引与引用报告 · 引证簿 CiteFolio
- **[Next Prompt & Tab Completion · PromptWake](https://github.com/gifts1912/next-prompt-prediction-tab-completion-promptwake)** — 提示词预测与Tab补全 · PromptWake
- **[Lab Reports & Word Templates · LabReport](https://github.com/gifts1912/labreport)** — 实验报告整理与Word模板回填 · LabReport
- **[Equation Numbers & References · FormulaCheck](https://github.com/gifts1912/formulacheck)** — 公式编号与交叉引用检查 · FormulaCheck
- **[Thesis Consistency & Abstracts · ThesisSync](https://github.com/gifts1912/thesissync)** — 论文一致性检查与中英文摘要核对 · ThesisSync
- **[Mermaid to PPT & SVG · FigureBridge](https://github.com/gifts1912/figurebridge)** — Mermaid转PPT与流程图 · FigureBridge
- **[Project Defense & Code Map · ProjectDefense](https://github.com/gifts1912/projectdefense)** — 毕业设计答辩与源码核对 · ProjectDefense
- **[Reviewer Replies & Revisions · TutorReply](https://github.com/gifts1912/tutorreply)** — 盲审意见回复与论文修改说明 · TutorReply
- **[Research Code Packaging · ReproPack](https://github.com/gifts1912/repropack)** — 数学建模提交与科研代码打包 · ReproPack

</details>
<!-- related-plugins:end -->
