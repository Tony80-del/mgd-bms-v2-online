# MGD BMS v2 — 项目状态卡

> 给 AI / Agent 的第一入口。接手本项目时先读这一页，再读 `AGENTS.md`，然后才进具体目录。
> 本文件由 Tony 于 2026-11-26 建立，内容来自仓库现状、SETUP.md、PFU-REDESIGN-SPEC.md、git log 与 bms 技能文档，**只记录事实，不猜测意图**。

## 一句话

MGD 业务管理系统（BMS）**v2**：单文件 `index.html`（1.1M / 13,592 行）+ Firestore 云同步的越英双语业务仪表盘。是 v1（`~/Desktop/mgd-bms-github/`）的平行版本，**完工后才从 v1 迁数据**。

## 身份与边界

| 项 | 值 |
|---|---|
| 路径 | `/Users/tonycheong/Desktop/mgd-bms-v2` |
| Git | `https://github.com/Tony80-del/mgd-bms-v2-online.git`（public，分支 main） |
| 线上 | `https://tony80-del.github.io/mgd-bms-v2-online/`，密码 **`MGD0088`** |
| Firebase | 项目 `mgd-bms-v2`（Standard，asia-southeast1，公开读写），文档 `bms_data/master` |
| 访问密码 | `MGD0088`（写死在 index.html L912 / L6236 / L8160） |
| 云隔离开关 | `V2_CLOUD_READY`（index.html L7556）—— apiKey 非 `__PASTE` 时自动开云 |
| 与 v1 的关系 | **两套完全独立，别混**。v1 路径 `~/Desktop/mgd-bms-github/`，密码 `MGD2026`，Firebase `mgd-bms` |
| 与 ZH-System 的关系 | 无关。ZH-System 是中文教学系统（`~/Desktop/ZH-System`），别混 |

⚠️ **绝不把 v2 的 firebaseConfig 换回 `mgd-bms`**——会污染 v1 生产数据。

## 家底清单（2026-12-07 实测盘点）

> 全部为**实际读取**所得（Firestore REST 直读、线上 sha 比对、6 个测试套件实跑），非记忆。下次接手先看这一节，再决定要不要重新查。

### 代码资产
| 文件 | 大小 | 行数 | 作用 |
|---|---:|---:|---|
| `index.html` | 1.1M | 13,649 | 单文件主体，**655 个函数**，**18 个内联 script 块** |
| `pfu-verify.html` | 56K | 853 | PFU 五步验证 + MR-001 表单（iframe 嵌入，自包含） |
| `approve.html` | 11K | 228 | 董事审批页（手机） |
| `mr001.js` | 28K | 345 | MR-001 共享渲染器 |
| `mr001.css` | 10K | 146 | 共享主题 + 打印规则 |
| `manifest.json` | 450B | — | PWA manifest |

外部依赖仅 4 个 CDN：`firebase-app/auth/firestore 8.10.0`、`flatpickr`、`SheetJS 0.20.1`。

### 功能模块（顶栏 7 组）
📊 summary · 📋 bids · 👥 customers · 🎯 annualtarget · 📅 weeklyreport · 🗓 plan2026 · 📁 docstorage
- **bids 子页 6 个**：Table / Tracking(PFU) / Verify / Approvals / MOM / RFI
- **customers 子页 2 个**：Records / Calendar（Holidays 卡片 + Settings 卡片，均默认收起）
- **annualtarget 子页 2 个**：Quarter / Annual
- 三语：**53 处 `data-zh` / 53 处 `data-en` / 54 处 `data-vi`**

### 云端数据（Firestore `mgd-bms-v2` · `bms_data/master`）
`updatedBy: user`，最后写入 **2026-12-03T03:55:36Z**（越南时间 12-03 10:55）。

| 集合 | 条数 | 集合 | 条数 |
|---|---:|---|---:|
| customers | 414 | projectTracking (PFU) | **34** |
| projects（客户互动） | 62 | projectMOM | 6 |
| bids | 50 | meetingMinutes | 11 条 records |
| planTracking | 47 | weeklyReports | 3 人（tony/quoc/huong） |
| chambers | 28 | docSECTIONS | 9 段 / docCounter 55 |
| verify | 3 个项目 | projectRFI | **0** |

- `verify` 的 3 个 key：`BID-1790050585705`、`BID-1791794221342`、`B-1782825246729-kthdf0liwt`
- 其它集合：`approvals` **2 条**（Gainwell Phase 2 / Okia-Lg，都 approved）· `bms_commands` **3 条 `proposed`**（含 "hi what model are you" 测试残留，从未执行）· `doc_dc` 停在 **2026-09-24** · `bms_data/master/snapshots` **8 个**，最新 `20261005_130702`（10-05 后不再写）

### ⚠️ v1 ↔ v2 现存 3 处偏差（11-30 迁移后被真人写过）
| # | 位置 | v1 | v2 | 判断 |
|---|---|---|---|---|
| 1 | `projects[*].interactionCount` | 34 条**全为 1**（合计 62） | 2–5 不等（合计 **113**） | v2 更像真实累计，v1 像被重置过 —— **未定方向** |
| 2 | `bids[BID-1789625386898]` MY Phase 2 | stage 为空 | `6 · Result` | 未定 |
| 3 | `projectTracking` | 33 条 | **34 条**（多 `P1796270092816`，filledFromBid=MY Phase 2） | v2 独有 |

### 健康检查（2026-12-07 实跑）
- 线上 `index.html` sha **`fcfd6d6f` = 本地**（1,109,931 B）；4 个共享文件 `pfu-verify` `approve` `mr001.js` `mr001.css` **本地=线上**
- 测试：crossrealm **15/0** · approval-trace **100/0** · cloud-save **49/0** · pfu-verify-order **101/0** · nav-containers **13/0** = **278 通过 0 失败**
- ⚠️ `test-approve-page.js` **崩溃**（`els['apAct'].style` undefined，脚本 L144）—— **改动前即如此**，环境既有问题，不是回归

### 生态仓库（6 个，全部已推送）
| 仓库 | 可见性 | 最近推送 | 状态 |
|---|---|---|---|
| `mgd-bms-v2-online` | public | 12-02 | 主仓，HEAD `0c26119`，仅 `.memsearch/` 脏 |
| `mgd-bms-online`（v1） | public | 11-05 | 日常录入源，HEAD `c8b7b1b`，**24 个未提交** |
| `mgd-bms-knowledge` | private | 12-05 | 7 份知识文档，HEAD `ae803fe`，干净 |
| `mgd-bms-agent` | private | 12-02 | GitHub Actions 约每 6–8h 跑，最近 5 次全 success |
| `mgd-bms-console` | public | 12-02 | 手机指令台，单文件 `index.html` |
| `mgd-sales-strategy-2027` | private | 12-05 | 2027 大屏，HEAD `a7ea205`，干净 |

### 占盘
- 仓库本体 **39M**（`backups/` 8.1M + `index.html.bak.*` **15 个**）
- 桌面残留旧备份：`_bms-backup-2026-10-07-202357` **78M** + `_bms-backup-2026-10-07-215800-phase2` **78M** + `MGD-BMS-migration-20260928` 11M

## 当前阶段（2026-11-26）

**已上线运行**。最后提交 `0c26119`（2026-12-02）"memory: sync 2026-12-02 session log"，代码最后改动是 `0c2424f`（2026-12-02，PFU 加 Refuse 终态 + 可编辑决策日期）。本地 = 线上（sha `fcfd6d6f`）。

- 2026-12-07 (家底盘点): Tony 要求"盘点 bmsv2 家底"。全部**实测**（Firestore REST 直读 v1+v2、线上 5 文件 sha 比对、6 个测试套件实跑、GitHub API 查 6 个生态仓与 Actions 记录），结论写成 `PROJECT.md` 新增的「家底清单」一节（代码资产 / 功能模块 / 云端数据 / 3 处 v1↔v2 偏差 / 健康检查 / 生态仓库 / 占盘）。核心结论：**已上线运行，278 项测试通过 0 失败**，`test-approve-page.js` 为环境既有崩溃（非回归）；v1↔v2 有 3 处偏差（`interactionCount` v2=113 vs v1=62、MY Phase 2 的 stage、v2 多 1 条 PFU）；`bms_commands` 3 条 `proposed` 残留；快照 10-05 后不再写；桌面 156M 旧备份。顺手修正 PROJECT.md 两处过时描述（"最后提交 1019c22/10-29" → `0c26119`/12-02；"待办⑤数据迁移未做" → 11-30 已完成）。**未 commit**（按 AGENTS.md 硬规则 3，等 Tony 发话）。
- 2026-11-30: 确立本会话为 BMS v2 唯一 in-house 大本营；AGENTS.md 加「工作台边界」+「技能自报」两条约定，建 `.dsh/skills/` 软链接接入 `bms`、`bms-v2-visual-qa`（`.gitignore` 已排除，不进 git）。纯配置，未动 `index.html` / 业务数据，未 commit。
- 2026-11-30 (阶段2/修记忆): 修复 MemSearch 摘要器（summarize.py 误把 `#!/bin/sh` wrapper 当 Python 解释器 → shell 执行源码报错；已加 Python shebang 校验 + 优先 `~/.memsearch-venv` 固定 venv，备份 `.bak.20261130`）。DeepSeek key 实测有效，索引健康、写入→搜索往返通过（score 1.0）。删除方向错的候选 `bms-v2-dashboard-builder`，候选仓 commit `be6868a`（ Tony 授权）。未动 v2 生产文件，主仓未 commit。
- 2026-11-30 (阶段3/知识库): 新建私有仓库 `https://github.com/Tony80-del/mgd-bms-knowledge`（PRIVATE），从 PROJECT/AGENTS/SETUP/PFU规格/.memsearch 记忆/WorkBuddy MEMORY 蒸馏出 7 份知识文档（身份红线/系统架构/数据字典/决议踩坑/岗位技能/指令契约/README），commit `a346b7c` 已推送。密钥扫描 CLEAN。此库供未来 GitHub Actions 里的 `dsh headless` agent 读取；主仓 v2 生产文件未动、未 commit。先建知识库，Manager+3专项随后。本地副本已从 `/tmp` 移到 `~/Desktop/mgd-bms-knowledge/`（与 v2 平级，含 .git，push 仍指向同一私有库，fsck clean、remote 可达）。
- 2026-11-30 (部署+全链路验证): 公开静态托管（用户选 A/公开 GitHub Pages）：公开仓库 `https://github.com/Tony80-del/mgd-bms-console`（commit `2863c64`），Pages URL `https://tony80-del.github.io/mgd-bms-console/`，HTTPS 实测 HTTP 200、页面正常运行（PIN/口令门/Firestore 实时读取全过）。加固：新增访问口令闸门——口令存 GitHub Secrets `CMD_TOKEN` + 手机运行时 localStorage，不进源码；无/错口令指令被拒。引擎在公开前连修 3 个致命 bug：`get_master` 解包错（返回原始 mapValue 包装）、`get_commands` 逐字段解包错、`PATCH` 无 updateMask 覆盖整文档；均已修并推送（agent 仓 commits `846e56a`/`183fa1b`/`23bb2e1`）。全链路实测：propose 阶段 agent 正确拒绝 no-op；execute 阶段 no-op 写云 status=done、数据零变化、sibling 字段保留；master 无变化（bids52/customers414）、指令队列已清空。口令值存 `/tmp/bms_cmd_token.txt`（需 Tony 抄走，重启会丢）。手机使用说明更新含真实 URL。
- 2026-11-30 (手机指令台): 全新手机应用 `mobile-chat.html` 写入私有知识库，commit `8b4de3e`（与旧版 mgd-bms-mobile.html 完全无关）。纯 REST + CORS（验证 `file://` null origin 可用），不嵌 Firebase SDK。发指令→pending、看提案+previewDiff、confirm=true 硬闸门、30s 轮询、本机 PIN 遮挡。CDP 实测全过：PIN 门/渲染/编解码往返/confirm 保字段。写 `手机使用说明.md`。手机 Web 托管待用户选（免费 GitHub 无私有 Pages，选项 A Cloudflare Pages / B 付费私有 Pages / C 家里 WiFi 本机服务）。
- 2026-11-30 (常开引擎): 新建私有仓库 `https://github.com/Tony80-del/mgd-bms-agent`（PRIVATE），commit `57e102f`。架构=Python `orchestrator.py` 包办全部 Firestore I/O + `dsh headless` 只把自然语言翻译成受限动作 JSON（allowlist `bid.update_field`/`bid.add`）；写云硬闸门 `confirm=true` + 备份→PATCH→回读验证。workflow cron `*/5` + workflow_dispatch，Node 24 + DSH 0.2.2-rc.3。GitHub Secrets `DEEPSEEK_API_KEY`/`V2_FB_KEY` 已配（密钥值不进文件）。本机基石验证 `dsh headless` 输出 PONG/退出码 0；云端冒烟测试 run `46368451385` 全部步骤 success（队列空、无写入）。手机聊天框尚未建，链路最后一环待补。引擎状态机与契约见知识库 `06-`。
- 2026-11-30 (知识库提交): 私有库 `mgd-bms-knowledge` commit `3fef588` 推送成功（新增 bms-manager/tender-manager 两技能 + 06 指令回执契约定稿，状态机 pending→proposed→running→done/failed，confirm=true 硬闸门）。local HEAD = remote HEAD = 3fef588，密钥扫描 CLEAN。授权仅知识库私有库，v2 主仓未 commit。
- 2026-11-30 (Manager+投标专项技能·第一步): 经 Tony 授权（顺序=先技能 / PFU·审批归 Manager / 真 subagent 汇报机制），在私有知识库 `~/Desktop/mgd-bms-knowledge/skills/` 下建 `bms-manager` + `tender-manager` 两份 SKILL.md，并软链进 `mgd-bms-v2/.dsh/skills/`（.gitignore 已排除）。只读试跑验证：bids 实测 52 条、字段名 `projectName`/`customerName`（非 project/client，已修进 SKILL.md）。写云四步写入 SKILL.md 但未执行；未写云、未改 index.html、未 commit/push。第一版自动执行"要确认"暂定，常开链路前复核。
- 2026-11-30 (v1→v2 数据迁移): **经 Tony 明确授权（选 A 整包覆盖 / v1 为准 / 删除 v2 独有商会 CHA-1791862776247 / 回 "go"）执行**。写前备份 `backups/v1_master_20261130-130736.json` + `backups/v2_master_PRE-MIGRATION_20261130-130736.json`；走 Firestore REST PATCH `updateMask.fieldPaths=data`（只动 data 字段，不碰页面 saveData）；回读逐键验证 FULL DATA EQUAL=True（bids 52 / customers 414 / projects 62 / chambers 28 / projectTracking 32 / projectMOM 6 / 其余 8 键同 v1）。v1 updateTime 仍 11-29 未变（只读）；v2 index.html mtime 仍 10-29 未动（本次只改云端数据）。⚠️ 开着旧版 v2 页面的标签页需刷新一次，否则下次保存会把旧数据盖回。主仓未 commit。

### 已完成（事实）
- 从 v1 复制改造，云隔离机制就位（真实 apiKey 已填入，`V2_CLOUD_READY = true`，云同步开启）
- PFU 重设计已上线（commit `e7a3c84`，三方哈希一致：本地 = raw.githubusercontent = Pages）
- PFU 验证页 `pfu-verify.html` 已从 v1 补齐并多次同步（最近一次 10-08）
- 共享层 `mr001.js` / `mr001.css`（MR-001，与 pfu-verify.html 共用）
- 6 个模块：bids、customers、annualtarget、weeklyreport、docstorage、summary

### 待办
- ~~**⑤ 数据迁移（v2 完工后一次性）**~~ —— ✅ **已完成 2026-11-30**（整包覆盖，FULL DATA EQUAL，详见下方「当前阶段」11-30 那条）。
- `PFU-REDESIGN-SPEC.md` 已被 git 跟踪；`backups/` 也已入库。此项已失效。
- **仍未处理的 6 项**（2026-12-07 盘点得出，见上方「家底清单」）：
  1. `bms_commands` 里 3 条 `proposed` 残留指令（含测试垃圾）—— 待 Tony 批准后清
  2. `test-approve-page.js` 崩溃（环境既有问题，非回归）
  3. v1 ↔ v2 三处数据偏差（尤其 `interactionCount`，v2 更像对的）
  4. 快照 10-05 后不再写入（`bms_data/master/snapshots` 仅 8 个）
  5. 本地 `.memsearch/` 4 个新日志 + `.archify/`（972K）未提交
  6. 桌面 156M 旧备份目录（`_bms-backup-2026-10-07-*` 两个 78M）

## 关键路径

| 用途 | 位置 |
|---|---|
| 核心文件（唯一源） | `index.html` —— 单文件，无构建步骤 |
| 共享渲染层 | `mr001.js` + `mr001.css`（pfu-verify.html 与 approve.html 共用） |
| PFU 验证页 | `pfu-verify.html`（自包含，无外部引用，通过 `window.__bmsVerifyBridge` 与父页通信） |
| 审批链接/邮件 | `approve.html`、`pfu-verify.html` |
| 设置说明 | `SETUP.md` — 初始搭建 + 迁移步骤 |
| 重设计规格 | `PFU-REDESIGN-SPEC.md` — 从 v2 移植 PFU 到 v1 的技术规格（未跟踪） |
| 视觉 QA 技能 | `~/.workbuddy-ai/skills/bms-v2-visual-qa/SKILL.md` |
| BMS 主技能 | `~/.workbuddy-ai/skills/bms/SKILL.md`（含 v1↔v2 同步标准动作） |
| 备份 | `backups/`、`index.html.bak.*`（多个回滚点） |

## ⚠️ 同步规则（v1 ↔ v2）

**每次改完 v1 的 `pfu-verify.html`，v2 那份不会自动跟着变。** 必须走标准动作：
```bash
cd ~/Desktop/mgd-bms-v2
cp -p pfu-verify.html "pfu-verify.html.bak.pre-v1sync.$(date +%Y%m%d-%H%M%S)"
cp -p ~/Desktop/mgd-bms-github/pfu-verify.html pfu-verify.html
shasum -a 256 pfu-verify.html   # 必须与 v1 相同
node ~/.workbuddy-ai/skills/bms/scripts/test-pfu-verify-order.js pfu-verify.html  # 101/0
git add -- pfu-verify.html && git commit -m "..." && git push origin main
```
推前：`grep -ciE "firebase|firestore|mgd-bms|Tony80-del" pfu-verify.html` 应为 0（注释例外）。
推后：线上 sha 与本地一致（Pages 60–95 秒才切版，别过早下结论）。

## 已知问题 / 陷阱

- v2 是从 v1 复制的，**v1 目录里的非 index.html 文件可能没跟过来**（历史：2026-09-28 漏了 `pfu-verify.html`）。加功能要留意。
- `file://` 沙盒下 pfu-verify iframe 跨源、bridge 不通，显示 "Standalone mode" —— **这是沙盒假象**，线上 https 同源正常。判断要截图。
- `index.html.bak.*` 有十几个回滚点，别误当现行文件编辑。
- `V2_CLOUD_READY` 是个字符串前缀判断（`indexOf('__PASTE') !== 0`），不要改成布尔开关。

## 协作约定

- 改任何东西前先问：这是 v1 的改动要同步过来，还是 v2 专属改动？
- 云数据迁移（v1 → v2）是**一次性、需 Tony 明确批准**的动作，不要自作主张执行。
- 双语：中文 / EN 并存，改文案要两边一起改（参考 v1 的 `lang` 分支写法）。
- 改完跑 `~/.workbuddy-ai/skills/bms-v2-visual-qa/SKILL.md` 的 6 处改写 + 哈希校验。
- 完成一轮工作后，在「当前阶段」追加一行 `- YYYY-MM-DD: 做了什么 + commit hash`，让下一个 Agent 不用翻 git log。
- 2026-11-30 (MemSearch 摘要切免费 Hy3): 起因=排查"9点烧 DeepSeek API"，确认真正消耗来自 memsearch 每轮自动摘要（`~/.memsearch/config.toml` 的 `[plugins.dsh.summarize] provider=deepseek`），今天写了 329 条。ZH-System 无本地 config、共用全局配置，且 11-26~11-29 摘要 245 条全失败（旧 key 401 + summarize.py bug，11-30 已修），今天换有效 key 后两套系统摘要才真正开始消耗。用户决定改用 DSH 已有的免费模型 Hy3。方案=不改 headless（workbuddy 插件有重 UI peer deps，headless 缺 key），改为把 memsearch 的 custom-llm 指到本机 DSH OpenAI 网关 `http://127.0.0.1:8326/v1`（key 读自 `~/.dsh/openai-gateway/api-key`，不进聊天）：新增 `[llm.providers.hy3-gateway]`（model=`workbuddy-global/hy3`，x0.00 免费），`[plugins.dsh.summarize]` 改 provider=hy3-gateway/model=workbuddy-global/hy3。实测：网关 /v1/models 有 hy3、chat completion 返回 HY3_OK、summarize.py 直测成功产出 3 条摘要；DeepSeek 余额切换前 CNY 48.02→一次残留 47.97→20 秒后仍 47.97（稳定，停止消耗）。备份：`~/.memsearch/config.toml.bak.hy3-20261130-151844`、headless cordis.patch.yml/package.json 同戳备份（后者未改动）。生效范围=全局（ZH+v2 一起切）。注意：依赖本机 DSH 网关（端口 8326）运行，网关关掉则摘要回退 unavailable（不再烧 DeepSeek，属安全失败）。
- 2026-11-30 (修复摘要配置缓存/重启网关): 用户在 DeepSeek 后台看到 15:00-16:00 标签「Bmsv2」扣 0.05，怀疑手机页每5分钟烧钱。排查确认：①手机页 mobile-chat.html 无 deepseek 引用、唯一端点 Firestore、30秒轮询只读；②引擎 orchestrator.py 的 process_pending() 有闸门 status!=pending 跳过，队列空不调 AI，GitHub cron 至今仅 2 次手动触发从未自动跑——手机链路不是元凶。真凶=本窗口每轮对话的 memsearch 后台摘要（虽主模型是免费 Hy4 Flash，但摘要独立于主模型走「Bmsv2」key），15:20 前的回合逐轮扣费。15:20 已把摘要切到免费 Hy3（见上一条）。但余额仍微降：根因=memsearch 插件在网关启动时缓存 provider，运行中的旧网关（pid 685，12:02 启动）仍用缓存的 deepseek。解决=重启 DSH web 网关使新配置生效：用延迟8秒+脱离会话脚本 /tmp/dsh-restart.sh（env 从 /tmp/dsh-restart-env.sh 读取，密钥不落脚本/聊天），旧 pid 685→新 pid 11159（15:55 启动），3080+8326 均正常监听，Hy3 可用，summarize.py 默认配置实测成功产出摘要。重启后余额 15:57 两次查询均稳定 CNY 47.91，journal 无新写入=扣费停止。备份仍在 .bak.hy3-20261130-151844。
- 2026-11-30 (引擎加 PFU 支持): 范围 Bid Tracking + Project Follow-up（PFU）两页，MOM 暂不做。经 Tony 授权走路线 A（引擎端链接、零改 v2 生产）。改 `/Users/tonycheong/Desktop/mgd-bms-agent/agent/orchestrator.py`（commit `b263b33` 已推送私仓 mgd-bms-agent）：新增 `build_pfu_index` 用 `filledFromBid==bid.projectName` 链接（保留 PFU 自己的 `P...` id，不编造）、`match_pfu`（显式id→项目名链接→PFU名兜底）、三个白名单操作 `pfu.update_field`(stage/progress) / `pfu.append_log` / `pfu.append_task`（只碰 projectTracking）；提示词带实时 bid+PFU 索引与确定性 pre-match；回读按 op 类型核对。只读验证：真实数据 52 bids / 32 PFU，30 条 PFU 链接成功（2 条老数据对不上：Construction Package 的 bid.projectName 为空、Sembcorp BD EV Charging 无 filledFromBid）；"HP-VSIP3 PFU"→唯一 P1789108880263；负向测试（非白名单字段/非法阶段/不存在id）全拒绝；云端未写、未调 DeepSeek。v2 index.html mtime 仍 10-29。引擎仓库已从 /tmp 移到 `~/Desktop/mgd-bms-agent/`（与 v2 平级，HEAD=b263b33、remote 指向同一私仓、git clean），避免重启丢失。
- 2026-11-30 (PFU 手机指令端到端实测通过): 走完整链路 pending→proposed→(confirm=true)→running→done。写真实测试指令 "HP-VSIP3 PFU 更新进度到 84" 到 bms_commands，GitHub Actions 手动触发 propose（run 46402523971，success）：引擎正确经 filledFromBid 链接定位到 PFU P1789108880263，生成 action `pfu.update_field progress=84`，previewDiff 说明整条链接链，risks 4 条。confirm=true 后触发 execute（run 46402812557，success）：progress 83→84、自动备份 master_PRE-20261130-104613.json、回读 OK、log/tasks 数量不变、sibling 数据完整（bids52/projectTracking32）。测试后已把 progress 回滚到 83、删除测试指令文档；云端 PFU 恢复原值（stage=Result/progress=83/log=11/tasks=7），队列剩 2 条旧 proposed（confirm=false，不执行）。证明"手机喊项目名→PFU 更新"整条链可用。
- 2026-12-02 (PFU 点阶段不再改阶段 + 引擎 4 操作): 起因=Tony 指出点 PFU 阶段卡片时只有 Stage done 才显示 completed，切走再回来看就变回 pending。根因=`index.html:11147` 的 `pfuViewStage` 是死代码（只声明/读取/重置，从未被赋阶段名），真正的 onclick 走 `pfuSetStage()`（L11857）——点一下就改 p.stage、写回 Bid、整包推云。修法=①流水线 onclick 改 `pfuViewStageOnly(i)`，只切「看哪个阶段」，不碰 p.stage、不调 saveData；②三种状态并存：completed / current(真实阶段) / viewing(正在看)；③Stage 下拉框改跟 `curIdx`（真实阶段）而不是正在看的阶段，不再与徽章打架；④`pfuSetStage()` 本身未动，下拉框仍能改阶段。commit `556464b` 已推 `mgd-bms-v2-online`，线上 sha `c24992e8` = 本地（1105339B）。同时把 Okia（仅 `P1790841908200`）PFU stage 从 PQ 改回 Bidding（用户此前误点导致 PFU/Bid 不一致），progress 重算 33，bid `BID-1790050585705` 写回 `3 · Bidding`；备份 `index.html.bak.20261202-100529` + `/tmp/bms-agent-backups/master_PRE-20261202-100507.json`。引擎 `orchestrator.py` 同步重做（commit `bec0e39` 已推 `mgd-bms-agent`）：删掉会产出页面永不生成形状的 `pfu.update_field`/`pfu.append_log`/`pfu.append_task`，换成镜像页面按钮的 4 个操作 `pfu.set_stage`/`pfu.finalize_stage`/`pfu.add_task`(→log[])/`pfu.add_log`(→contactLog[])；阶段名可省略（省略=当前阶段），支持 `3`/`3 · Bidding`/`bid`/`nego` 等写法；`ALLOWED_PFU_PROJECTS={P1790841908200}` 代码层 + 提示词层双锁，其他项目一律拒绝。QA：11 个内联 script `node --check` 全绿；5 个测试脚本 15/100/49/101/13 全 0 failed（`test-approve-page.js` 7 pass/7 fail 为环境既有问题，改动前后逐行一致）；推后拉线上比 sha、四个共享文件 pfu-verify/approve/mr001.js/mr001.css 本地=线上。
- 2026-12-02: 手机指令台改版 —— 加顶部三页签（Project Log / Project MOM / Weekly Report，后两页占位）+ 结构化 Follow-up Log 表单（项目/阶段/自动日期/日志名/多行 Task-Discussion），提交走 pfu.add_log_batch 完全不经过 AI；引擎新增结构化通道 + 字段掩码 GET（367KB 而非 2.3MB）+ Asia/Saigon 时区修正（避免 UTC runner 把凌晨写入记成昨天）。端到端实测通过（写入后已回滚，云端 contactLog 回到 8 条）。agent 仓 commit 67613b3；console 仓 c37e9fc；知识库 87fabdf。
- 2026-12-08: interactionCount 反向覆盖 v2→v1（**只改 v1 云数据，未动两端代码/仓库**）。起因 Tony 报 v1 Summary「Interactions」=187、v2=238 不对；根因 `index.html` L3483(v1)/L3771(v2) 数字 = 写死常数 125 + 各项目 interactionCount 之和，v1 被迁移逻辑压成 62 个 1，v2 是真实累计 113。Tony 拍板「v2 覆盖 v1、只动这个字段、4 条 v2=0 的保留 v1 的 1（CTP Park Makers/Ha lan Agro/Sagen/Sembcorp(Sing)）」。执行：PATCH `mgd-bms/bms_data/master` 的 `data` 字段（updateMask.fieldPaths=data，fields 原样搬运），改 30 条项目，v1 合计 62→117，页面 125+117=**242**（v2 仍 238，差 4 因那 4 条保留）。备份 `~/Desktop/MGD-BMS-migration-20260928/v1_master_PREWRITE_20261208-102347.json`，台账 `SYNC-LEDGER-20261208-1024.md`。写后复核 data 逐字节=预期、4 条保留值=1、v1 updateTime 前进到 03:24:15Z。⚠️ 注意本次**反转**了「v1 是主、v1 绝不改」的旧规矩（Tony 明确授权仅此字段）；原 v1→v2 全量迁移计划仍未执行（3 处分歧待决）。
- 2026-12-08 (PFU 数据修正 + v1 Refuse 按钮): Tony 拍板②——A: v1 云 PFU 三处差异跟 v2，但 **DPW reason 保留 v1**；Muyuan 独有条目搬到 v1。B: v1 `index.html` 加 Refuse 按钮 + 日期框（跟 v2）。数据：PATCH `mgd-bms/bms_data/master` 的 `data`，改 2 个 result.date（Giao Hang Nhanh→`2026-04-08`、Phytopahrma→`2026-04-18`）+ 追加 Muyuan `P1796270092816`（Refused/2026-10-14/filledFromBid=MY Phase 2）→ v1 PFU 33→34 条，DPW reason `Small scale project .` 保留；写后 data 逐字节=预期、interactionCount 合计仍 117、updateTime 03:24:15Z→04:15:57Z；备份 `v1_master_PREWRITE_PFU_20261208-111521.json`，台账 `SYNC-LEDGER-20261208-1115-PFU.md`。代码（v1 index.html）：手工从 v2 移植 Refuse 按钮 + 日期弹窗（v1 只有 zh/en 去 vi 分支）——CSS `.pfu-resbtn.refuse`/`.pfu-resdate-*`、`PFU_RESULT_LABEL`+`pfuResultLabel()`、`pfuSetResult()` 改弹日期框、新增 `pfuCloseResultDate`/`pfuApplyResult(v,iso)`（写 `enteredAt`）、`pfuResetResult` 清 enteredAt、Result 卡片按钮数组+⛔REFUSED+拒绝原因框+window 导出。备份 `~/Desktop/mgd-bms-github/index.html.bak.pre-refuse.20261208-110217`（dc6c78b4…）。验证：17 内联 script `node --check` 全绿、cloud-save 46/0 · nav-containers 13/0 · approval-trace 100/0 · crossrealm 15/0 · pfu-order 101/0（与改前基线相同）；`test-approve-page.js` 改前备份同样崩 L144（既有问题）。`pfu-verify.html` 两边 sha `a50545df` 相同未动。⚠️ 未动 MY Phase 2 bid stage（v1 空/v2 `6 · Result`，原迁移第②分歧）；v2 一个字节没写。
  - 2026-12-08 (推送上线): v1 `index.html` 提交 **`96743eb`** 已推 `mgd-bms-online` main；v2 `PROJECT.md` 提交 **`b9e9f88`** 已推 `mgd-bms-v2-online` main。线上 `https://tony80-del.github.io/mgd-bms-online/` HTTP 200，线上 SHA-256 `3a8ed42fa9d5d131…` 与本地完全相同，含 `PFU_RESULT_LABEL`/`pfuApplyResult`/`⛔ REFUSED`/`pfu-resdate-mask`。两个仓库都只提交了指定那 1 个文件（未碰其他未跟踪项）；**整个推送没有写 Firestore 一个字节**。
- 2026-12-08 (v1→v2 全量数据迁移 **已执行**): Tony 明确授权「now transfer the firestore from v1 to v2」（m17971）。执行前全新只读 diff（快照 `/tmp/mig_v1_20261208-115155.json` / `/tmp/mig_v2_20261208-115155.json`）：14 key 中 11 个已相同，4 个有差异共 19 处（bids 2 条含 MY Phase 2 stage 空↔`6 · Result`；projects 4 条 12-08 早些时候保留的 interactionCount；projectTracking 13 处含 DPW reason/2 日期的 enteredAt/progress integer↔string/Okia log/Muyuan result）。规则 v1 主、v2 跟随，v1 **一字未写**。执行：备份 v2 整份 `v2_master_PREWRITE_v1transfer_20261208-115452.json`，PATCH `mgd-bms-v2/bms_data/master`（updateMask.fieldPaths=data）用 v1 的 `data` 原样替换 v2 的 `data`（655,378 B，字段类型零转换）。写后独立复核：两端 `data` 排序序列化后**逐字节相同**、14 key 逐一 OK、DPW reason=`Small scale project .`、Muyuan date=`2026-10-14`、interactionCount=117→Summary 242、MY Phase 2 bid stage=`''`。v2 updateTime `04:50:24Z`→`04:54:56Z`，v1 `04:53:08Z` 未变。台账 `SYNC-LEDGER-20261208-1154-v1-to-v2-full.md`。⚠️ 原 3 处分歧全部按 v1 为准解决；approvals 独立集合不在 14 key 内，未碰。

- 2026-12-09 **3D 地图精确居中**（Tony m18808「地图必须挪到正中间」）：关键教训——`readPixels` 在 WebGL `preserveDrawingBuffer:false` 下读到噪声/不可靠，必须用 CDP `Page.captureScreenshot` 真截图 + PIL 像素 bbox 分析。用 Chrome CDP（headless swiftshader，9222 端口 + `--remote-allow-origins=*`）+ `/tmp/cdp_shot.py`（websocket-client）截图，PIL 检测青色/琥珀/绿像素算绘制 bbox。迭代校准 `viewControl.center`（注意：center[0] 增大→地图左移，center[1] 负得更多→地图上移）。**最终值 `center:[-8,-60,0]`**：内容中心 (190,181) vs 画布中心 (191,188)，dx=-1/dy=-7，四周留白 top/bottom/left/right=28/42/90/92px，完全在卡内且基本正中。**未 push**。
- 2026-12-11 **年度目标改为云端单一真相源 `settings/targets`**（Tony m00743 批准；起因=「Annual Target 的 1400/250/16/16/160/14/100/600 全是硬编码，BMS v2 和大屏各写一份，改一处两边就打架」）。做法：Firestore 建 `projects/mgd-bms-v2/databases/(default)/documents/settings/targets`，字段 `year/revenue/sales/bidA/bidB/newContacts/events/bms/interactions/revenueQuarters[4]`。v2 `index.html` 把散落的常量收成 `var MGT = window.MGD_TARGETS = {...}` 一个对象（ANCHOR/COMPARE/CORE 的 2026 段全部改读 `MGT.*`），配 `mgtGet()`（只认正有限数，否则回落默认表）与 `mgtTicks()`（仪表盘刻度随目标缩放）；新增 `window.atApplyTargets(t)`（校验→就地改 `MGT`→重推 ANCHOR/COMPARE/CORE→`renderAll()`）和 `window.atFetchTargets(force)`（`fdb.collection('settings').doc('targets').get()`，**只读、best-effort、任何失败都保留默认值**），挂在 `listenToCloud()` / `syncFromCloud()` / 切到 `annualtarget` 页签三处；`atSaveTargets(patch)` 白名单写回备用。顺手修了个假承诺：Core Blocks 副标题原来写死「Annual target ÷ 4 → even split」，现在 `revenueQuarters` 非均分时自动改口「custom Q1–Q4 split」。备份 `index.html.bak.pre-cloudtargets.20261211-101519`（改前 sha `fcfd6d6f…`）。QA：11 个内联 script 全编译 0 错；离线探针验证默认值/云端覆盖/脏数据拒绝/刻度缩放四组场景；5 个套件 15/49/100/13/101 全 0 failed（`test-approve-page.js` L144 崩溃为既有环境问题，改前改后一致）。**踩坑**：`money()` 是后置 `const`，在 `MGT` 声明处调用会 TDZ 崩溃，改回字符串拼接。**未 push**。
  - 同日推送上线：`index.html` + `PROJECT.md` 提交 **`aa498cd`** 已推 `mgd-bms-v2-online` main（d44c71a..aa498cd）。线上 `https://tony80-del.github.io/mgd-bms-v2-online/` HTTP 200，线上 SHA-256 `0e11306e13db392484e0755d4b0d3ea9a4d2771f74f66e95a978fc774cd53853` 与本地**完全相同**，`MGD_TARGETS`/`atApplyTargets`/`atFetchTargets`/`coreSplitNote` 四组新代码在线上共出现 18 处。`.memsearch/`、`.archify/`、备份文件照惯例未纳入提交。
