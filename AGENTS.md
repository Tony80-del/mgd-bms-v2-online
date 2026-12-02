# MGD BMS v2 — Agent 工作规则

> DSH 会自动加载本文件作为项目级指令。配合 `PROJECT.md`（项目状态卡）使用：**先读 PROJECT.md，再读本文件**。

## 接手流程（每次新会话第一步）

1. 读 `PROJECT.md` — 知道 v2 是什么、与 v1 的边界、当前阶段、待办。
2. 读本文件 — 知道操作红线。
3. 需要细节时，按 `PROJECT.md` 的「关键路径」表直接跳到对应文件，**不要全盘遍历** `index.html`（13,592 行）。

## 工作台边界（in house 约定 · Tony 2026-11-30 定）

- **这里就是 BMS v2 的唯一大本营**：凡涉及 BMS v2 的文件、技能、系统、记忆与讨论，一律在当前 DSH 会话（cwd = `/Users/tonycheong/Desktop/mgd-bms-v2`）内完成，不另开第二个聊天窗口、不跑到别的项目会话处理 BMS v2 的事。
- 独立项目 `~/Desktop/数据大屏项目/` 只处理大屏本身；它与 BMS v2 的数据桥接是单向只读快照，不在此处改动。
- ZH-System 只是工作平台的参照，不是代码来源、不共享数据、不混用 Firebase（`mgd-bms-v2` ≠ `hsk-class-v1` ≠ `mgd-bms`）。

## 硬规则

1. **绝不把 v2 的 firebaseConfig 改成 `mgd-bms`。** v1 与 v2 的 Firebase 项目完全独立，改错会污染 v1 生产数据。
2. **不擅自做 v1 → v2 数据迁移。** 这是一次性动作，必须 Tony 明确批准。
3. **不擅自 commit / push。** `PROJECT.md` 记录的未跟踪项（PFU-REDESIGN-SPEC.md、backups/）先问 Tony。
4. **改 v1 的 `pfu-verify.html` 后，v2 那份必须按标准动作同步**（备份 → 复制 → sha 校验 → 101/0 测试 → 只提交该文件 → 推后核对线上 sha）。步骤见 `PROJECT.md`。
5. **不把 `index.html.bak.*` 当现行文件编辑**——那是十几个回滚点，现行只有 `index.html`。
6. **`V2_CLOUD_READY` 是字符串前缀判断**，别改成布尔开关。apiKey 填真实值才开云，这是刻意设计的隔离机制。
7. **`file://` 下 pfu-verify iframe 的 "Standalone mode" 是沙盒假象**，线上 https 同源正常——判断要截图，别只看 `contentDocument`。

## 软规则

- 动 BMS 前读 `~/.workbuddy-ai/skills/bms/SKILL.md`（含 v1 / v2 全部约定与 PFU 同步方法）；改完跑 `bms-v2-visual-qa` 技能的 6 处改写 + 哈希校验。
- 先分清改动归属：v1 的改动要同步过来，还是 v2 专属改动？改完只提交对应仓库。
- 单文件 `index.html` 巨大，用 grep 定位（如 `grep -n 'function xxx' index.html`）再读局部，别整文件读进上下文。
- 双语（中文 / EN）文案要两边一起改，参考 v1 的 `lang` 分支写法。
- `pfu-verify.html` 自包含、无外部引用，只通过 `window.__bmsVerifyBridge` 与父页通信——不要给它加 Firebase / 项目名硬编码。
- **技能自报**（Tony 2026-11-30 定）：本项目技能通过 `.dsh/skills/` 软链接接入（本机配置，不进 git），指向 `~/.workbuddy-ai/skills/` 下的 `bms`（BMS 维护主技能）与 `bms-v2-visual-qa`（改完 UI 的自查）。任务涉及某技能覆盖的板块时，动手前先读对应 SKILL.md，并在回复开头亮明「🔧 本次使用 <技能名> 技能」——让 Tony 看得见哪个岗位技能在工作范围内。技能是文档、不是后台进程，亮身份不等于技能自己在跑。

## 状态更新约定

完成一轮工作后，在 `PROJECT.md` 的「当前阶段」追加一行：
`- YYYY-MM-DD: 一句话说明做了什么 + commit hash`
让下一个接手的 Agent 不用翻 git log 就知道最近发生了什么。
