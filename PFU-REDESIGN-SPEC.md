# PFU 重设计规格（2026-10-05）— 供移植到 BMS v1

> 来源：BMS v2 commit **`e7a3c84`**，已上线 `https://tony80-del.github.io/mgd-bms-v2-online/`（密码 `MGD0088`）
> 三方哈希一致：本地 = raw.githubusercontent = Pages = `5e176089f0b95fef…`
> 回滚点：`git checkout df39372 -- index.html` + `index.html.bak.pre-pfu-redesign.20261005-115200`
> 详细技术笔记见 `~/.workbuddy-ai/skills/bms/SKILL.md` 的「Project Follow-up（PFU）」节

---

## 0. v1 现状核对（只读 diff 结果）— 先看这段

对比文件：
- v1 = `~/Desktop/mgd-bms-github/index.html`（997,990 B / 12,137 行）
- v2pre = `~/Desktop/mgd-bms-v2/index.html.bak.pre-pfu-redesign.20261005-115200`（= `df39372`）
- v2now = `~/Desktop/mgd-bms-v2/index.html`（今天改完）

| 项 | 结论 |
|---|---|
| PFU 函数清单 | **v1 == v2pre，0 差异**（`pfuRenderDetail`/`pfuAddTask`/`pfuAddLogItem`/`pfuAddNote`/`pfuSetStage`/`pfuFinalizeStage`/`pfuToISO`/`pfuCollect`/`pfuBumpToTop` 全在） |
| PFU 主块行数 | v1 = **799 行**，v2pre = **799 行**（完全同长） |
| PFU 主块逐行 diff | **仅 31 行 / 3 处**，全是 v1 缺的 `lang` 分支（见下） |
| PFU CSS | 两边都是 **238 行**，选择器完全一致；**只差主题色值** |
| 今天新增的东西 | v1 **一个都没有**（`contactLog`/`pfuAddContact`/`pfu-dtin`/`data-clf` 等计数全为 0） |

**⇒ 结论：v1 的 PFU ≈ v2 改动前的 PFU，几乎可以照搬。** 移植时只需注意两处"v1 本来就不同"的地方：

1. **主题色值**：v1 用 `rgba(0,180,216,…)`，v2 用 `rgba(34,211,238,…)`。
   → **本次新增的 CSS 全部用 `var(--blue)` / `var(--muted)` / `var(--text2)`，不含任何硬编码色值，所以直接贴过去即可**，不用改。
2. **v1 少 3 处 `lang` 分支**（与本次改动无关，不用管）：
   - `pfuCongrats()` 里 `'PROJECT WON · 中标'`（v2 是 `'PROJECT WON'+(lang==='en'?'':' · 中标')`）
   - `pfuRenderDetail()` 里 Bid Stage 的 `title="From Bid Tracking / 投标追踪状态: "`（v2 按 lang 分支）
   - 结果原因标签 `'📝 Reason why CLOSED — quick note / 关闭原因（简）'` 等（v2 按 lang 分支）

---

## 1. 规格（5 条）

### ① `📌 Tasks` = 两层卡
- 一条记录 = `日期 · Title · Note`（第一层）＋ **它自己的明细表** `Task / PIC / Date / Dept / Status`（第二层）
- `＋ Add Task` 开一条新 agenda；`＋ Add row` 给这条加明细行
- 数据仍走 **`p.log[]`**（沿用原字段，形状不变）

### ② `🕓 Follow-up Log` = 两层卡
- 第一层 `＋ Add Log` 开 agenda（`日期 · Subject · Note`）
- 第二层 `＋ Add Note` 挂在该 agenda 下，**可一直追加**，纯文字、不带时间
- 数据存在**新字段 `p.contactLog[]`**：`{ date, title, note, notes:[], stage }`

### ③ 两张卡都按「正在看的阶段」显示
- 项目在哪个阶段，就只显示那个阶段的记录；**没进过的阶段是空的**
- ⚠️ **兜底必须有**：记录没写 `stage` 时按 `p.stage` 算，否则老数据会在所有阶段都看不见

### ④ 点阶段 = 只读视图
- 点 pipeline 步骤 / `Stage:` 下拉**只切视图**，**不改 `p.stage`**
- 推进阶段**只走 `✅ Finalize stage`**（只有它写 `p.stage` + 同步回投标追踪）

### ⑤ 两张卡都加折叠
- 默认**只展开最新一条**，其余收成 `▸ 日期 · 标题 · Stage N · n rows · ✕`
- 点箭头或收起态的标题折叠/展开；**同时只开一条**
- 折叠状态**只在内存**，不写数据、不推云

---

## 2. 精确改动清单

### 2.1 CSS — 新增 24 行（v2pre → v2now 唯一新增的 CSS）

插在 `.pfu-inp[type=date]{...}` 之后、`@media(max-width:960px){.pfu-layout…}` 之前：

```css
    /* ---- PFU 2026-10-05: Tasks 两层 / Follow-up Log 轻量 ---- */
    .pfu-dtin{width:auto;display:inline-block;vertical-align:middle}
    .pfu-tl-d .pfu-del{float:right;margin-left:6px}
    .pfu-tl-d .pfu-stagetag{margin-left:6px}
    .pfu-tl-d .pfu-auto-tag{margin-left:4px}
    .pfu-subtop{width:120px;display:inline-block;vertical-align:middle;margin-left:8px;font-size:11px;font-weight:400}
    .pfu-tl-t:empty:before,.pfu-tl-n:empty:before{content:'\2014';color:var(--muted);font-weight:400}
    /* ---- PFU 2026-10-05: Follow-up Log 第二层 notes ---- */
    .pfu-notes{margin:5px 0 0 0;padding-left:2px}
    .pfu-notes-empty{font-size:11px;color:var(--muted);padding:2px 0}
    .pfu-note{display:flex;align-items:flex-start;gap:6px;font-size:12px;color:var(--text2);padding:1px 0}
    .pfu-note-dot{color:var(--muted);flex:none}
    .pfu-note-t{flex:1;min-width:0;white-space:normal}
    .pfu-note-t:empty:before{content:'\2014';color:var(--muted)}
    .pfu-note .pfu-del{flex:none;opacity:.5;float:none;margin:0}
    .pfu-note .pfu-del:hover{opacity:1}
    /* ---- PFU 2026-10-05: 折叠（Tasks / Follow-up Log 共用） ---- */
    .pfu-fold{display:inline-block;width:11px;flex:none;text-align:center;color:var(--muted);cursor:pointer;font-size:11px;user-select:none;vertical-align:middle}
    .pfu-fold:hover{color:var(--blue)}
    .pfu-foldhead{cursor:pointer;font-weight:500;margin-left:6px}
    .pfu-foldhead:empty:before{content:'\2014';color:var(--muted);font-weight:400}
    .pfu-tl-i.folded .pfu-foldbody{display:none}
    .pfu-tl-i.folded{padding-bottom:2px}
    .pfu-foldbody{margin-top:3px}
```

> 全部用 CSS 变量，**不含硬编码色值** ⇒ v1 的主题色不同也不影响。

### 2.2 JS 状态 — 新增（放在 `var pfuCurId=null;` 之后）

```js
var pfuViewStage=null;   /* null = 跟随项目当前阶段。点阶段 / Stage 下拉只切视图，不改 p.stage */
var pfuOpenTask={i:0};   /* Tasks 折叠：同时只开一条（下标 0 = 最新那条） */
var pfuOpenLog={i:0};    /* Follow-up Log 折叠：同上 */
function pfuCurStage(p){
  var v=pfuViewStage;
  if(v&&PFU_STAGES.indexOf(v)>=0)return v;
  return (PFU_STAGES.indexOf(p&&p.stage)>=0)?p.stage:PFU_STAGES[0];
}
function pfuResetView(){pfuViewStage=null;pfuOpenTask={i:0};pfuOpenLog={i:0};}
function pfuToggleTask(i){pfuCollect();pfuOpenTask.i=(pfuOpenTask.i===i?-1:i);pfuRenderAll();}
function pfuToggleLog(i){pfuCollect();pfuOpenLog.i=(pfuOpenLog.i===i?-1:i);pfuRenderAll();}
```

### 2.3 JS 函数 — 新增 5 个 / 修改 6 个

| 动作 | 函数 | 要点 |
|---|---|---|
| 新增 | `pfuToday()` | 返回 `"2026-10-05"`，给 `<input type=date>` 用 |
| 新增 | `pfuDelAgenda(li)` | 删一条 task agenda（带 confirm） |
| 新增 | `pfuAddContact()` | `p.contactLog.unshift({date:pfuToday(),title:'',note:'',notes:[],stage:pfuCurStage(p)})` + `pfuOpenLog={i:0}` |
| 新增 | `pfuDelContact(i)` | 删一条 log agenda |
| 新增 | `pfuDelContactNote(ci,ni)` | 删一条 note |
| **改** | `pfuAddNote()` → `pfuAddNote(ci)` | **语义翻转**：原来跟 `pfuAddTask` 一模一样（开 agenda）；现在改成「往 `contactLog[ci].notes` push 一条」。**故意不调 `pfuBumpToTop`**（sub-item 改动不该把项目顶到最前） |
| **改** | `pfuAddTask()` | `stage:pfuCurStage(p)`（落在**正在看的**阶段，不是 `p.stage`）+ `pfuOpenTask={i:0}` |
| **改** | `pfuPick(id)` | 加 `pfuResetView()` |
| **改** | `pfuSetStage(i)` | **删掉写 `p.stage` 的 4 行**，只设 `pfuViewStage=s` + 复位折叠 + 重渲染。**不再 `saveData()` / `pfuSyncStageToBid()`** |
| **改** | `pfuFinalizeStage()` | `pfuRenderAll()` 前加 `pfuResetView()` |
| **改** | `pfuCollect()` | 新增 `[data-clf]/[data-cli]`（contactLog 一层）与 `[data-cnote="<ci>:<ni>"]`（notes 二层）；**log/items 的日期要原样回写**（见 §3 坑 1） |
| **改** | `pfuGetData()` | 加 `if(!Array.isArray(p.contactLog))p.contactLog=[];` —— **故意不设 `_mig`**（见 §3 坑 3） |
| **改** | `window.*` | 导出 `pfuDelAgenda` / `pfuAddContact` / `pfuDelContact` / `pfuDelContactNote` / `pfuToggleTask` / `pfuToggleLog` |

### 2.4 渲染块 — `pfuRenderDetail()`

- 头部：`_curS=pfuCurStage(p)`（原来是 `PFU_STAGES[curIdx]`）；新增 `_curV`；`Stage:` 下拉的 `selected` 跟 `_curV` 走。
- **Tasks 卡**：先按 `((l.stage)||p.stage)===_curS` 过滤出 `_agVis`；每条渲染成「折叠行 + `.pfu-foldbody`」；空态文案 `— nothing recorded in this stage yet —`。
- **旧版平任务**：同样过滤（`(t.stage||p.stage)===_curS`）—— ⚠️ **v1 原代码没有 `||p.stage` 兜底，必须补上**。
- **Follow-up Log 卡**：同样过滤 + 折叠；每条 log 下的 `notes[]` 渲染成 `·` 点 + 可编辑文字 + ✕，末尾 `＋ Add Note`。

### 2.5 规模参考

| | v2pre | v2now |
|---|---|---|
| PFU 主块 | 799 行 | **942 行**（+143） |
| PFU CSS | 238 行 | **262 行**（+24） |
| 主块 diff 总量 | — | 366 行 / 10 个 hunk |

---

## 3. 三个必须带过去的坑

1. **`pfuToISO` 解析不了 `"09 Sep 2026 · 14:20"`**
   旧正则 `/^([0-9]{1,2})\s+([A-Za-z]{3,})\.?\s*([0-9]{4})?$/` 遇到 `· HH:MM` 直接失败 → `<input type=date>` 空白 → 更糟的是 `pfuCollect()` 会把空值写回，**变成一个静默的日期格式改写器**，把老日期全改成 `2026-09-09`。
   修法（**两个都要**）：
   ```js
   var m=v.match(/^([0-9]{1,2})\s+([A-Za-z]{3,})\.?\s*([0-9]{4})?(?:\s*\u00b7.*)?$/);
   ```
   ```js
   if(f==='date'){var _raw=p.log[i].date||''; if(pfuToISO(_raw)===v)v=_raw;}
   ```
   （渲染时也要写 `data-keep="<原串>"` 作为第二道保险。）

2. **折叠的"全收起"必须用哨兵 `-1`**
   ```js
   var _agOpen=-1;
   if(pfuOpenTask.i!==-1){                 /* ← 不写这句就会踩坑 */
     _agOpen=_agVis.length?_agVis[0].i:-1;
     for(var _k=0;_k<_agVis.length;_k++){ if(_agVis[_k].i===pfuOpenTask.i){_agOpen=pfuOpenTask.i;break;} }
   }
   ```
   不写这个判断 → 把唯一展开的那条点掉后，兜底逻辑又把它**强制打开** → **永远收不起来**。
   （这个 bug 是探针抓出来的，肉眼看不见。）

3. **`saveData()` 是整包 `.set()` 推云**
   `pfuGetData()` 里给 `contactLog` 补空数组时**不要设 `_mig`**，否则"只是打开看一眼"就会触发保存，把新字段写进云端，回滚就不安全了。
   新字段必须**只增不改**（`p.log[]`/`p.tasks[]` 形状一个字不动），老代码忽略 `contactLog` ⇒ 代码回滚或回灌 `master` 都安全。

---

## 4. 建议的移植步骤

1. **先备份**：`cd ~/Desktop/mgd-bms-github && cp index.html index.html.bak.pre-pfu-redesign.$(date +%Y%m%d-%H%M%S)`
2. 按 §2.1 贴 CSS（24 行）
3. 按 §2.2 加状态块
4. 按 §2.3 逐条改函数（**先做 §3 坑 1 的 `pfuToISO` 修正，它是独立的前置修复**）
5. 按 §2.4 改渲染块
6. **语法闸门**：抽出所有内联 `<script>` 逐块 `node --check`
7. **探针断言**（见 §5），不要只看截图
8. 本地给 Tony 看 → 确认后 push

> ⚠️ v1 是**日常录入源**，v2 只接收。改 v1 前务必先备份，且**不要动 Firestore 数据**（本次改动只新增字段，不需要迁移）。

---

## 5. 验收清单（探针断言，照抄即可）

| 断言 | 期望 |
|---|---|
| 点阶段后 `p.stage` | **不变**（只有 `pfuViewStage` 变） |
| 切视图后可见条数 | 随阶段变化；无记录的阶段显示空态 |
| 无 agenda 时 `＋ Add Note` 按钮数 | 0（按钮是"每条 agenda 一个"） |
| `＋ Add Log` 后 `notes` 初始值 | `[]` |
| 连加 3 条 note → 删中间那条 | 剩 2 条，顺序正确 |
| 输入文字 → `pfuCollect()` 回读 | **原样返回**（含 `"09 Sep 2026 · 14:20"` 这种带时分的） |
| 折叠后 `pfuCollect()` | 标题/明细行**不丢** |
| 全收起 | `folded` 数 = 总数，箭头变 `▸` |
| 加 note | **不重排** `projectTracking` 顺序 |
| 三语切换 | 卡片副标题不报错、`EN` 下无残留中文 |

---

## 6. 相关产物

| 文件 | 用途 |
|---|---|
| `~/.workbuddy-ai/skills/bms/SKILL.md` | PFU 节：完整规格 + 回滚契约 + 坑 |
| `~/.workbuddy-ai/skills/bms-v2-visual-qa/scripts/make_preview.py` | 生成断网安全预览（云端全断 + 注入真实数据）给 Tony 看 UI |
| `~/.workbuddy-ai/skills/bms-v2-visual-qa/SKILL.md` 第 1b 步 | 预览/探针用法 + 沙盒坑（Chrome 被回收但 DOM 已落盘） |
| `~/Desktop/mgd-bms-v2/_preview_pfu.html` | 本地预览副本（已在 `.gitignore`） |

---

## 7. v1 移植结果（2026-10-05 14:10，已完成）

### 7.1 做法：三方合并，不做手工逐行改

v1 的 PFU ≈ v2 改动前的 PFU（799 行逐行只差 3 处 `lang` 分支），所以**不用手抄**：

```bash
# 抽出三方的 PFU 区域（CSS：首个 .pfu- 行 → 末个 .pfu- 行；JS：var PFU_STAGES= → 末个 window.pfu 行）
# base = v2pre（df39372 的备份）、ours = v1、theirs = v2now
git merge-file -p v1.css v2pre.css v2now.css > merged.css   # exit=0 零冲突
git merge-file -p v1.js  v2pre.js  v2now.js  > merged.js    # exit=0 零冲突
```

结果**精确符合预期**：
- `merged.css` vs `v2now.css` 只差**主题色值**（v1 的 `rgba(0,180,216,…)` 保住了）
- `merged.js` vs `v2now.js` 只差**那 3 处 `lang` 分支**（v1 的无 lang 版本保住了）

⇒ **不需要**把 v2 的 3 处 `lang` 分支带进 v1（那是另一件事，不在本次范围）。

### 7.2 拼接与验证

| 项 | 结果 |
|---|---|
| v1 行数 / 大小 | 12,137 行 / 997,990 B → **12,304 行 / 1,008,123 B** |
| PFU CSS | 237 行 → **261 行**（+24） |
| PFU JS 主块 | 799 行 → **942 行**（+143） |
| 改动是否只落在 PFU 区域 | ✅ 唯一"区域外"的是 §2.1 那 24 行 CSS 的插入点（285/286 之间），属预期 |
| 语法闸门 | 10/10 内联 `<script>` 块 `node --check` **PASS** |
| 探针 | **39 ok / 0 FAIL**（改动前基线 8 ok / 10 FAIL ⇒ 探针有区分力） |
| SHA-256 | `04e9efb80ea364bbcd9bb058831a9c02fe934cdc7d642d44ceff0651b6a979fc` |
| 备份 | `index.html.bak.pre-pfu-redesign.20261005-135254`（997,990 B / `77d12a30…`，`*.bak.*` 已 gitignore） |

**v1 专属缺陷已一并修掉**：legacy 平任务的筛选原本没有 `||p.stage` 兜底 → 已补（探针 `J1_legacyFallback` 断言）。

### 7.3 v1 与 v2 的差异（移植时必须注意）

| | v2 | v1 |
|---|---|---|
| 皮肤 | `data-skin` + `setSkin()`（暗/亮） | **无**，单一暗色 |
| 云开关 | `V2_CLOUD_READY` | **无**，靠 `bms_logged_in` / `fauth.currentUser` |
| Firestore 项目 | `mgd-bms-v2` | **`mgd-bms`** |
| 语言 | zh / en / vi（`#lzh`/`#len`/`#lvi`） | **只有 zh / en**（`#lzh`/`#len`） |
| 外部脚本 | 3 个 firebase | 3 个 firebase + **flatpickr / xlsx / tailwindcss** |
| 其它文件 | — | `pfu-verify.html` / `sw.js` / `version.json` / `manifest.json` / `mgd-bms-mobile.html` |

### 7.4 ⚠️ 顺带发现的两个 v1 **既有**缺陷（本次未修，等 Tony 拍板）

**现象**：全新 origin（新设备 / 新浏览器）首次打开 v1 时，控制台报
`TypeError: Cannot read properties of undefined (reading 'f1')`（还有一处 `reading 'nd'`），
`updateUI()` **中途中断**。

**根因链**（已用 error 事件拿堆栈定位，非猜测）：

1. 内嵌种子脚本写的是 `localStorage.setItem('bms_lang', decodeURIComponent(escape(atob("ImVuIg=="))))`
   —— `atob("ImVuIg==")` = **`"en" `（带双引号 + 尾空格，5 个字符）**，不是 `en`。
2. `loadData()`（v1 第 3160-3161 行）`const sl=localStorage.getItem('bms_lang'); if(sl)lang=sl;` —— **不收白名单**。
3. `t()`（v1 第 3071 行）`function t(k){return i18n[lang][k]||k;}` —— **没有 `||i18n.zh` 守卫**
   ⇒ `i18n['"en" ']` = `undefined` ⇒ `undefined['f1']` → TypeError。

**触发路径**：`sm('bids')` → `bidsApplyView()` → `setBidsFilter()` → `renderTable()` → `getFields()` → `t('f1')` → 抛错。

**影响面**：只在 **localStorage 为空**（全新 origin）时发生。Tony 本机 `bms_lang` 是 `sl()` 写的正常值，所以日常用不到。
但**换新电脑 / 新浏览器 / 清过缓存后首次打开就会踩**。

**建议修法（2 行，等 Tony 同意再动）**：
```js
function t(k){var _b=i18n[lang]||i18n.zh;return _b[k]||k;}          // 加守卫
if(sl==='zh'||sl==='en')lang=sl;                                    // loadData 收白名单
```
（外加把种子那行改成 `localStorage.setItem('bms_lang','en');`）

### 7.5 给 Tony 看 UI 的安全预览（v1 版）

```sh
python3 ~/.workbuddy-ai/skills/bms-v2-visual-qa/scripts/make_preview_v1.py
# → ~/Desktop/mgd-bms-v1-preview/index.html   （打开即落在 Project Follow-up 页）
```

⚠️ **千万不要直接用 `file://` 打开仓库里的 `index.html` 看**：
v1 内嵌种子会把 `bms_logged_in` 设成 `1`，而 file:// 的 origin 与线上 https 不同 ⇒ localStorage 空 ⇒ 跑的是**样本数据**；
`window.saveData` 被包装过，只要 `bms_logged_in==='1'` 就整包 `.set()` 推 `mgd-bms/bms_data/master`
⇒ **一样本数据就会盖掉真实云端数据**（PFU 页一进去 `pfuGetData()` 就会调 `saveData()`）。
预览脚本把云端 100% 断开 + `bms_logged_in='0'` + 顺带纠正坏掉的 `bms_lang`。

