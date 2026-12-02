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

## 当前阶段（2026-11-26）

**已上线运行**，最后提交 `1019c22`（2026-10-29）"Sync from v1: silent cloud writes now speak, DC search box renamed"。此后约 1 个月无新提交。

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

### 待办（来自 SETUP.md，仍未做）
- **⑤ 数据迁移（v2 完工后一次性）**：v1 Firestore `mgd-bms` 的 `master.data` payload → v2 `mgd-bms-v2` 的 `master.data`，核对条数一致。
  - 这是 v2 存在的最终目的。开工前必须确认 Tony 认为"v2 已完工"。
- git status 显示两个未跟踪项：`PFU-REDESIGN-SPEC.md`、`backups/` —— 需问 Tony 要提交还是保留本地。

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
