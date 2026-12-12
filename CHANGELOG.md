# Changelog

## [0.9.3]

### Fixed
- **所有会话都看过了，角标仍卡着一个「1」清不掉**。
  卡住的是 `mnemon-run-v1-afecb67c-…`。从会话日志查到它的真实身份：

  ```json
  { "id": "mnemon-run-v1-afecb67c-…",
    "parentSession": "session-fa6b3878-…",
    "origin": "subagent", "delegationDepth": 1 }
  ```

  它是 mnemon 插件用 `withReservedChild` 派生的**保留子会话**（mnemon 自己也有
  `isTaskRecord` 正则认这一类）。这类会话**根本不出现在导航里**，也就永远无法被"打开即已读"
  ——所以一旦被计数，数字就永久钉在那里。

  三个原因叠加：
  1. 判据只认「裸 UUID」，`mnemon-run-v1-…` 不是裸 UUID，直接漏过；
  2. `known` 用了 `Object.keys(byId)`。而 DSH 的 store 明确写着
     **`byId` = Host/catalog 行 + retained subagent fallbacks，只有 `ids` 才表达 Host 列表成员**。
     因为它在 `byId` 里，就通过了「不在列表就清理」那一关，永远清不掉；
  3. 它也没有 `mainView` 保留计数，所以永远不会被标为已读。

  修复（两侧都用**结构判据**，不再猜 id 形态）：
  - **Client**：`known` 改用 `snapshot.ids`，并过滤掉 `origin === 'subagent'` 或有 `parentId` 的行。
    这样上面那个已卡住的条目会在下一次上报时被「不在列表 → 清理」自动清掉。
  - **Host**：新增 `isChildAgent(agent)`，按 DSH 自己的判据
    （`session.header.origin === 'subagent'` / `parentSession` / `delegationDepth > 0`）
    在 `agent/status` 与 `agent/error` 处直接拒掉子会话。
  - 保留 `mnemon-(task|run)-v1-<uuid>` 形态作为**兜底**（老客户端也会被拦住）。

### Added
- `test/child-session.test.mjs` 21 → **24 项**：新增 mnemon 子会话 ID、以及 `isChildAgent` 的
  六种结构情况（origin / parentSession / delegationDepth / 根会话 / 缺 header / getter 抛错）。
- `test/foreground-read.test.mjs` 13 → **17 项**：新增「`known` 跟随 `ids` 而非 `byId` 键」
  「未列出的 mnemon 子会话不在 known」「已列出但 origin=subagent 的行也不在 known」。
  对新旧两版分别跑过：旧版准确失败 5 项 / 3 项。

## [0.9.2]

### Fixed
- **0.9.1 的改名没生效，插件列表仍显示裸包名**。加了 `locale/*.json` 还不够。

  真正的根因是 **`package.json` 的 `exports` 没放行 locale 子路径**。
  DSH 取标题走的是包自身的模块解析：

  ```
  optionalResourcePath(`${specifier}/locale/en.json`, parentURL)
  ```

  而 **一旦声明了 `exports`，Node 就拒绝所有未列出的子路径**——`dsh-badge-notify/locale/en.json`
  直接抛 `ERR_PACKAGE_PATH_NOT_EXPORTED`，字典为空，标题静默回退到 `package.json` 的 `name`。

  对比 `dsh-header-modify`（列表里正常显示「标题栏按钮」）才发现差异，它的 `exports` 里有：

  ```json
  "./locale/*.json": "./locale/*.json"
  ```

  现在补上同一条。实测解析：

  ```
  OK  dsh-badge-notify/locale/en.json -> ...\locale\en.json
  OK  dsh-badge-notify/locale/zh.json -> ...\locale\zh.json
  ```

### Added
- `test/display-meta.test.mjs` 增加两条断言：`exports` 必须声明 `./locale/*.json`，
  并且用 `createRequire().resolve('dsh-badge-notify/locale/en.json')` **实际解析一次**。
  去掉那条 exports 再跑，测试会准确失败 2 项——正是这次 bug 的形态。

## [0.9.1]

### Changed
- **插件列表里的名字改成「任务状态徽标（dsh-badge-notify）」**（英文 `Task Status Badge (dsh-badge-notify)`）。
  插件列表和插件详情页顶部显示的是同一处标题。

  这里踩了个坑，记一下机制：DSH 的 `readPluginMeta`（`@deepseek-ai/dsh-app-boot`）取标题的顺序是
  **`locale/en.json` 的 `meta.title` → 回退到 `package.json` 的 `name`**。
  我们之前没有 `locale/` 目录，所以列表里一直显示裸包名 `dsh-badge-notify`；
  而面板内部那个「任务徽标」只是插件自己的文案，跟列表标题无关。

  现在新增 `locale/zh.json` 与 `locale/en.json`（`meta.title` + `meta.description`），
  并把 `locale` 加进 `package.json` 的 `files`——否则 npm 安装后标题会退回包名。

### Added
- `test/display-meta.test.mjs`：9 项断言，锁住「locale 文件存在且可解析」「中文标题是
  `任务状态徽标（dsh-badge-notify）`」「用的是全角括号 U+FF08/U+FF09」「`files` 含 `locale`」
  「标题不等于裸包名（等于就说明回退了）」。最后一条正是这次 bug 的形态。

## [0.9.0]

### Changed
- **设置页移除，说明搬到插件自己的页面**。原来在「设置」里占一个独立条目
  （`settings.section`，id `badge-notify`），设置列表本来就挤，而这个插件其实没什么可配置的。
  现在注册到 **`plugins.bundle.config`**（key = 包名），也就是「设置 → 插件 → 任务徽标」
  这个插件页里，作为一段只读说明。
- **去掉启动/停止开关**。浮层的生死现在完全由插件本身决定：
  - **启用插件 → 自动显示**（`apply()` 里部署并拉起浮层）
  - **禁用插件 → 自动消失**（`ctx.effect` 的清理函数里 `stop()` 杀掉浮层）
  不再有第二种控制方式，也就不会出现「开关说开着、其实没跑」这种不同步。
- 移除 `POST /api/dsh-badge-notify/start` 与 `/stop` 路由（保留 `status` / `clear` / `read`）。
  旧版本留下的 `stopped.flag` 会在启动时清除——否则从「按过停止」的旧版升级上来，
  徽标会永远不出现，而界面上已经没有按钮可以救回来。
- 插件页的面板改成纯说明：状态点 + 四种标记的图解 + 行为说明 + 数据目录路径，无任何按钮。
  同时支持 `view: 'summary'`（折叠时只显示一行）。

### Verified
- 实测「禁用即消失」：关闭插件后日志出现 `stop: unloaded, overlay left=0`，
  `Get-CimInstance` 查不到任何 `BadgeNotify.ps1` 进程；重新启用后浮层自动回来。
- 槽位核对（`cordis_inspect_query`）：`settings.section` 的 occupants 里已无 `badge-notify`；
  `plugins.bundle.config` 的 occupants 里出现 `tk / dsh-badge-notify`。
- `test/client-static.test.mjs` 新增四条契约断言：面板不得渲染 button/onClick、
  客户端不得调用 start/stop、必须注册在 `plugins.bundle.config`、不得再注册 `settings.section`。

## [0.8.1]

### Changed
- **失败红点不再自动过期**。之前 30 分钟就消失，但红点的意义正是「一直提醒到你把问题处理掉」。
  现在只在这两种情况下清除：
  - **打开该会话**（错误已经显示在对话里）
  - 该会话**后续成功完成**一次回合
  时间再久也保留（`failedTtlMs` 与 `pruneFailed()` 已整个移除）。
- **新增 `display.taskbarOnly`（默认 `true`）**：红点/角标/提示点现在**只在任务栏可见时显示**。
  以前浮层是 `WS_EX_TOPMOST` 分层窗口，会浮在**所有**内容之上——包括全屏游戏、视频，
  所以显得突兀。现在任务栏一旦被遮挡（全屏应用、最大化窗口、视频），浮层立刻隐藏；
  任务栏回来后自动恢复。
  想要回旧行为（永远置顶、盖住全屏应用）：把 `display.taskbarOnly` 设为 `false`。

### Verified
- 用真实全屏置顶窗口（3840x2160，覆盖含任务栏在内的整屏）实测：
  - 任务栏可见时：浮层可见，红点 144 px
  - 全屏窗口覆盖时：浮层**不可见**
  - 关掉全屏窗口后：浮层恢复，红点 144 px
  日志同时记录 `taskbar covered - overlay hidden (display.taskbarOnly)`。
- 失败标记测试扩到 **25 项**：新增「不存在 `pruneFailed`」「源码里没有失败 TTL」
  「模拟时间前进一年后仍然上报」三项，锁住「不会自动过期」。

## [0.8.0]

### Added
- **失败的回合改用左上角红点提示，不再占用右上角数字角标**。
  之前「运行失败」（如 `codearts: 502 Bad Gateway`）和正常完成混在一起，都会让角标数字 +1，
  于是同一个数字同时表示「有未读结果」和「有东西坏了」——而失败的回合根本没有结果可读。

  现在失败是一种独立的标记：
  - **位置**：红色圆点在图标**左上角**，与右上角的数字角标对称；不挤占左边缘的提示点列
    （那一列的含义是「有东西等你处理」，而红点的含义是「上次运行失败了」）
  - **计数**：**完全不进角标数字**。失败时角标保持原样（无未读时就是 0）
  - **颜色**：默认 `#EF4444`，可在 config.json 用 `dots.error` 改
  - **尺寸**：默认与提示点同径，随 `anchor.referencePx` 等比缩放；`error.size` 可单独指定
  - **微调**：`error.insetX` / `error.insetY` 可挪动红点中心（相对图标左上角）

  Host 侧新增对 `agent/error`（步骤/回合出错）与 `api-session/error`（回合之外的失败）的订阅，
  状态写入 `state.json` 的 `failed` 段（与 `completed` 分开）。

  清除规则与未读角标一致：
  - **打开该会话**即清除（错误已经显示在对话里了）
  - **该会话后续成功完成**也会清除
  - 正在查看的会话出错**不标记**（你已经看见了）
  - 子会话/后台运行的失败**不标记**（界面上没有它，点了也清不掉）
  - 30 分钟未处理自动过期

### Added
- `test/failure-mark.test.mjs`：21 项断言，直接载入真实的 `lib/index.js`（临时数据目录，
  不碰 `%LOCALAPPDATA%`）。覆盖「失败不计入角标」「子会话不标记」「正在查看时不标记」
  「打开即清除」「成功完成即清除」「同一会话多次失败只留一个且取最新文本」以及
  错误文本提取的 6 种形态（Error / 字符串 / 对象 message / 嵌套 error / null / 超长截断）。
- `preview.json` 支持 `"error": true`，可单独固定红点做几何微调。

### Verified
- 浮层实测：固定「只有红点、无角标、无提示点」后，屏幕上测得**红色像素 213 个**
  （16x16 圆点），中心落在画布左上象限；日志同时确认 `count=0 dots=0`，即角标没有被触发。

## [0.7.2]

### Fixed
- **DSH 不在前台时完成会话，角标不出现**。
  原来的「已读」判定完全照搬 DSH 的绿点规则：**只要会话在主视图里打开就算已读**。
  但「打开着」不等于「用户在看」——你正停在一个即将完成的会话上，然后点击别的窗口把
  DSH 盖住，会话仍然是「打开着」的状态，于是这次完成**既不显示绿点、也不显示角标**。

  实测根因：日志里这条完成事件的判定结果是「正在看 → 不计数」，而当时用户已经被别的
  窗口挡住了。

  修复：**把「页面是否在前台」纳入判定**，并在每次焦点变化时重新上报一次「已读集合」：
  - 前台（且可见）时：已读集合 = 主视图里打开的会话（原行为不变）
  - **不在前台时：已读集合为空** —— 任何完成都会计数，角标就会出现
  - 回到前台时重新上报打开的会话，那次完成随即被清除（沿用 DSH「打开即已读」的语义）

  顺带补上：`known`（列表能显示什么）与 `phase`（列表是否加载完）**不受前台状态影响**，
  子会话过滤等既有逻辑保持原样。

### Added
- `test/foreground-read.test.mjs`：13 项断言，直接载入真实的 `lib/client.js`
  （先桩掉 `window.__ModuleLoader__`，再把导出追加到临时副本）。覆盖前台/后台两种
  情况的已读集合判定、`known`/`phase` 不受影响、以及 `isForeground()` 的五种边界
  （隐藏、可见但失焦、可见且获焦、无 document、检查抛异常）。
  对 0.7.1 的客户端运行同一套测试会明确失败在「被盖住时不应有任何会话被当作已读」。

## [0.7.1]

### Fixed
- 清掉 0.7.0 里遗留的**失效样式类名**。面板从 tab 改成设置页时，状态点从
  `dbn-dot-on/off/busy` 三个类改成了 `data-state` 属性，`dbn-dir` 也不再需要，
  但 JSX 仍在输出这些类名——样式表里已经没有对应规则（纯冗余，无视觉/功能影响）。
- 新增**类名一致性检查**：`test/client-static.test.mjs` 现在会校验 JSX 里用到的每个
  `dbn-*` 类都存在于样式表。对上一个提交运行会准确报出 4 个残留类名，对本次提交为 0。

> 0.7.0 已发布且功能正常（即上面的冗余类名），npm 不允许撤销或覆盖已发布的版本号，
> 因此以 0.7.1 发布修正版。

## [0.7.0]

### Changed
- **设置界面从「内置插件」页里的一条 tab，提升为设置里独立的一页**，与该页平级。
  原来注册在 `settings.plugins.tab`（设置 → 内置插件 → 任务徽标），现在注册在
  **`settings.section`**（设置里的一级页面），`order: 16` 紧跟在内置插件（15）之后、
  智能体预设（20）之前。设置左侧导航里直接就能看到「任务徽标」，不用再点进插件页。
- 页面按设置页的样式重做，并**改用宿主主题 token**（`--dsw-alias-*`）而不是写死的颜色，
  因此跟随浅色/深色主题：卡片用 `--dsw-alias-bg-layer-2` + `--dsw-alias-border-l1`，
  正文/次要文字用 `--dsw-alias-label-primary` / `--dsw-alias-label-secondary`，
  状态点用 `--dsw-alias-state-success-primary` / `--dsw-alias-state-warn-primary` /
  `--dsw-alias-state-idle-primary`，开关与按钮用 `--dsw-alias-brand-primary` /
  `--dsw-alias-border-l2`。字面颜色只保留在滑块与主按钮文字上。
- 页面顶部增加一行说明文字；「数据目录」这一行的标签原来是复用了页面标题（`title`），
  现在改为独立的 `dataDir` 文案，中英文都补齐。

## [0.6.2]

### Fixed
- **明明没有未读，角标却一直显示一个数字，点不掉也清不掉**。
  角标计的是「未读的完成会话」，而这次被计数的会话 ID 是**裸 UUID**
  （`26f47c1e-a0b5-4169-96a7-f3fafbbd5e3f`），不是侧边栏里的 `session-<uuid>`。
  裸 UUID 来自**子会话 / 后台运行**（subagent 之类），侧边栏根本没有它的条目，
  所以既没有绿点可点，也没有任何操作能把它标记为已读——数字就永久留在那里。

  之前用 `known`（客户端列表里出现过的 ID）来挡这类计数，但实测挡不住：
  客户端的会话快照里**也包含**这些裸 UUID，于是它们被当成「可列出」而通过检查。
  在一个真实 profile 上统计 88 次完成事件得到：
  - 裸 UUID 完成：**3 次，全被计数**（0 次被当作已查看）
  - 主会话完成：22 次计数、63 次因「正在看」被正确跳过

  修复：
  - `markCompleted()` 先判断 ID 形态，**只排除「裸 UUID」这一种已知不可列出的形态**
    （而不是硬要求 `session-` 前缀，这样将来 DSH 换 ID 规则也不会静默失效）
  - `setClientState()` 里增加一次**自愈清理**：旧版本已经错误计数的裸 UUID 会在下一次
    客户端上报时被移除，不用手动清空
  - `unreadOnly: false`（「所有完成都计数」模式）下同样不计数这类 ID

### Added
- `test/child-session.test.mjs`：16 项断言的回归测试。做法是把真实模块载入并追加导出，
  再在**临时数据目录**里跑（不碰 `%LOCALAPPDATA%\DshBadgeNotify`），覆盖
  ID 形态判断、子会话不计数、主会话计数、查看后清零、旧数据自愈、以及 `unreadOnly=false` 分支。
  用 `BADGE_MODULE=<旧版本文件> node test/child-session.test.mjs` 可以让同一套测试跑旧代码：
  实测旧版 **11 项失败**、修复后 **16 项全过**，证明这个测试真的能抓住该 bug。

## [0.6.1]

### Fixed
- **有标记（黄点/黑点/角标）却看不见：窗口丢了 `WS_EX_TOPMOST`**。
  这是上一条「点会短暂消失」修复没盖住的根因。标记**照画不误**、`state.json` 也没变化，
  所以不会触发任何重画——屏幕上就是什么都没有，直到下一个真实事件碰巧重画。
  实测到的关键证据：
  - 浮层窗口的 exstyle 是 `0x080900A0`，**恰好等于 `CreateParams` 里那组样式去掉
    `WS_EX_TOPMOST`**——即句柄是按 `CreateParams` 重建出来的，而原来的 `CreateParams`
    只补了 LAYERED / NOACTIVATE / TOOLWINDOW / TRANSPARENT，**从没声明过 TOPMOST**，
    于是重建后的句柄天生不是 topmost
  - 位丢了之后，**在进程内**实测 `SetWindowPos(HWND_TOPMOST)` 返回 `True`、`GetLastError=0`，
    但 exstyle 依旧是 `0x080900A0`（TOP 位没置上）——所以「看返回值」永远发现不了这个 bug
  修复：
  - `CreateParams` 里**声明 `WS_EX_TOPMOST`**，任何（重）建的句柄一出生就是 topmost
  - 每轮守卫（120ms）**直接读 `WS_EX_TOPMOST` 位本身**，不再相信 `SetWindowPos` 的静默成功
  - 位丢了走 `ForceTopMost()` 逐级恢复并**逐步回读验证**：
    `SetWindowPos(HWND_TOPMOST)` → 直接写扩展样式位 + `SWP_FRAMECHANGED`
    → 销毁并重建句柄（`RecreateHandle`，让 `CreateParams` 重新生效）
  - 重建会丢掉像素，所以恢复后立刻重新呈现缓存帧（无标记时把窗口挪回屏外）
  - 遮挡扫描上限 16 → **1024**：实测浮层在 z 序第 ~828 位、`Shell_TrayWnd` 在第 ~38 位
    （中间约 790 个窗口），原来的 16 步**恰好在这个最该报警的场景里**得出「没东西盖着我们」
  - 新增日志：`z-order: lost WS_EX_TOPMOST - restored`，失败时带完整 Win32 诊断
    （hwnd / visible / exstyle / 每次调用的返回值与 GetLastError）
  - 实测（同一位置、固定一个黄点）：修复**前**可见黄点像素 = **0**；
    修复**后** = **152**（14x14 圆点），并连续 150s / 74 次采样保持 `TOPMOST=True`、
    黄点始终可见（`min yellow pixels = 152`）

## [0.6.0]

### Fixed
- **角标卡在 1 清不掉**：宿主原先统计**每个**会话的 running→idle，但只有**界面上列得出来的**会话才可能被「读」。
  用 `subagent` 工具产生的会话是**子会话**（id 是裸 UUID，如 `aa572174-…`；普通会话是 `session-<uuid>`），
  它不出现在侧边栏，也就没有绿点可点——于是它的完成数永远退不掉，角标一直显示 1。
  现在客户端半端每次上报都带上 `known`（它列表里的全部会话 id）和 `phase`（列表是否加载完）：
  - `phase=ready` 时，**不在 known 里的会话完成一律不计数**（界面上没有它，读不了）
  - 已计数但不在 known 里的，在下一次上报时**自动退掉**（自愈，卡住的 1 会自己消失）
  - `phase=pending`（列表加载中）时不判断，按老规则计数，避免误杀
  诊断信息：`/status` 现在还返回 `completedSessions` / `viewedCount` / `knownCount` / `clientPhase`。
- **有点时点任务栏图标，点会短暂消失**：点击 DSH 任务栏按钮会把前台交给任务栏，而任务栏同样是 topmost
  ——在 topmost 里「最后激活的在上」，于是浮层被盖住；此时**状态没有任何变化**，不会触发重画，
  标记就一直被遮着，直到下一次置顶（原来 1.5s 才一次）。现在：
  - 每轮轮询都重新置顶；一旦发现被遮挡立刻重新呈现（缓存已渲染的帧，避免重画时再量一次字形墨迹）
  - 判定遮挡只看**真正压在我们上面且与我们的矩形相交**的窗口，并据此记日志
    （单看 z 序会被桌面上常驻的不可见 topmost 窗口如 `IME` 误报——实测每 5s 刷一条，毫无信息量）
  - 每次隐藏都记原因：`overlay hidden (button not found / nothing to draw / re-measuring …)`，
    以及 `re-measuring icon box (ttl expired / button rect changed)`
- **权限申请的小黄点不出现**：批准/拒绝可能在几毫秒内就被答复（自动批准器，或 fail-closed 的策略），
  而浮层按 500ms 轮询 `state.json`——只存在几毫秒的标记根本来不及被画出一帧。
  实测宿主日志里确实有 `approval/request: … pending=1`，屏幕上却什么都没有。
  现在每个提示标记**至少显示 `attention.minVisibleMs`（默认 1500ms）**：请求提前结束不会立刻抹掉标记，
  而是保留到最短可见时间结束；释放复用已有的 1.5s 看门狗节拍，不新增定时器。
  同时把「标记存在了多久」写进 host.log，便于以后核对。
- 重命名：包名 `dsh-task-badge` → `dsh-badge-notify`（数据目录 `DshBadgeNotify`、
  载荷 `BadgeNotify.ps1`、路由 `/api/dsh-badge-notify/*`、互斥体与日志文件一并改名）。

### Changed
- **徽标改为统计「未读」的完成数，与 DSH 侧边栏的小绿点同义**（用户实际想要的行为）：
  - 会话跑完时你**正在看它** → 不算数（DSH 此时也不点绿点）
  - 会话跑完时你没在看 → 计数 +1
  - 之后**打开该会话**（进入主视图）→ 视为已读，计数自动 −1
  - `badge.unreadOnly: false` 可退回「所有完成都计数」的旧行为
- 新增 loopback 路由 `POST /api/dsh-badge-notify/read`，请求体 `{"sessionIds":[...]}` =
  **当前主视图里打开的会话集合**（整集上报，漏一次也会在下一次自愈）。
- 客户端半端新增读取状态镜像：只以**会话列表快照**为准（`byId[id].retainedBy.mainView > 0`
  即「该会话正开在主视图」），集合变化时整集上报。`mainView` 正是 DSH 自己判定绿点是否消除的
  依据，因此两边不会打架；不猜点击、不用计时器。
  - 最初还额外订阅了每个会话的 `retainInfo`，结果集合会**抖动**：某一行在快照里短暂缺失时它的
    订阅被释放、该会话被移出「已读」集合（日志里 `viewed=2` → `viewed=1` 每 2ms 来回跳）。
    改成只读列表、且仅在集合真正变化时上报后，无关的列表变动不再触发上报（单测覆盖）。

### Notes
- 「已读」是**纯客户端状态**（`retainedBy` 只存在于浏览器侧，宿主并不知情），
  所以必须由客户端半端上报；这是本次同时改动两半端的原因。
- 宿主半端代码更新需要重启 DSH（模块按进程缓存，重装插件不会重新 import）；
  客户端半端是独立产物，**改完刷新页面即可生效**（bundle URL 带文件 mtime 派生的 revision）。

## [0.5.2]

### Fixed
- **浮层会卡死并把一个核跑满（关键）**：UIA 搜索从「桌面根节点的全部后代」改为
  **只在任务栏窗口（`Shell_TrayWnd`）内搜索**。实测这次 explorer 的 UIA 树劣化后，
  桌面级 `FindAll` 返回 **190 个重复的**任务栏按钮（正常是 3 个），其中某个元素的属性读取会
  **永久阻塞**——于是轮询线程再也没回来：日志停在启动那一行、画面不再更新、CPU 稳定 33%（一个核）。
  改为限定任务栏后，同样的树 9ms 返回（原来 ~3000ms），且不再碰到坏元素。
- 命中候选后先**廉价校验**（矩形可读且尺寸合理）再返回，重复项按 `AutomationId|Name` 去重，
  坏元素直接跳过换下一个候选。
- 新增**卡顿看门狗**：相邻两次轮询间隔超过 15s 就记一条 `slow tick: ... (UIA may be blocking)`，
  把「静默卡死」变成日志里看得见的一行。

## [0.5.1]

### Changed
- **提示点改为“每种一个”**：`dots.group: "kind"`（默认）——只要有提问待回答就一个黑点、只要有权限申请就一个黄点，
  同类待处理再多也只画一个；`dots.max` 默认 2，`dots.order: "kind"`（黑上黄下，顺序稳定）。
  想要“每个待处理项一个点”的老行为，把 `dots.group` 改成 `"item"`。
- 实测：磁盘上放 3 个提问 + 2 个申请，浮层仍然只画 `dots=2`。

## [0.5.0]

### Added
- **全尺寸比例化**：新增 `anchor.referencePx`（默认 27＝本机量到的图标基准边）。所有绝对像素量
  （`dots.gap`、各处 `insetX/insetY`、`textOffsetX/Y`、`fontSize`、描边宽度，以及写成绝对值的点径/徽标边长）
  都按 `基准边 / referencePx` 缩放；尺寸本身来自 `sizeRatio`；校准上下限也改成按钮短边的比例
  （`calibrateMinRatio`/`calibrateMaxRatio`）。换台电脑/换 DPI 只等比缩放，不会错位。
- `dots.mode`：`fit`（默认，压缩点径让点列塞进图标高度）/ `fixed`（保持点径+缝，允许向图标下方溢出）。
- `preview.json`：手动调参模式。写一份 `{"enabled":true,"count":8,"dots":["question","approval"]}`
  到数据目录，浮层就固定画这些标记（忽略真实事件）；删掉即回到实时状态。模板见 `assets/preview.example.json`。
- `badge.textOffsetX/Y`：数字的光学微调（默认 0）。

### Fixed
- **数字不居中**：`DrawString` 居中的是“排版盒”，GDI+ 在 `PixelOffsetMode.Half` 下还会把墨迹再偏
  0.5px 左、1px 上（离线复现：20px 徽标/16px 字号 → 偏移 (-0.5,-1.0)）。现在先量出字形真实墨迹范围再按墨迹居中，
  实测屏幕偏移 (0.00, +0.50)px，`1`/`12`/`99+` 都居中。
- **活动窗口高亮被当成图标墨迹**：Win11 给当前窗口的任务栏按钮画一层浅色高亮，它和平坦任务栏的色差
  大于阈值，于是量到的“图标”在字形（27×20）和高亮框（32×32）之间来回跳。现在只有比背景**更暗**的像素
  才算墨迹，锚点稳定。
- **标记会莫名消失**：任务栏同样是 topmost，而 topmost 之间“后激活的在上”，浮层可能被压到任务栏下面，
  直到下次重画才恢复。现在每 1.5s 重新置顶一次（`SWP_NOACTIVATE`，不抢焦点）。

## [0.4.3]

### Changed
- **徽标整体抬高**：新增 `badge.lift`（默认 `0.5`），徽标中心相对图标右上角向上抬
  `lift × 徽标边长`，于是徽标底边正好落在图标顶边上，不再压住图标笔画。
- **提示点位置**：新增 `dots.start`（默认 `badge`），第一个点与徽标同一水平线（左上角位置），
  后续点按 `点径 + gap` 依次向下；`corner` 可退回“第一个点落在图标左上角”。
- **提示点变大**：`dots.sizeRatio` 0.34→0.56（27px 图标上 9px→15px），点心间距 18px，
  正好让第二个点落在图标左边中点，两点之间留 3px 缝。
- 画布 `pad` 改为按“抬升量 + 半标记 + 描边”计算（27×20 图标上 12→20，画布 67×60）。

## [0.4.2]

### Added
- `config.json` 热重载：浮层每 2 秒看一次配置文件的修改时间，变了就重读、丢掉图标框/按钮缓存、
  重新校准并重画（改位置不用再重启浮层）。

## [0.4.1]

### Fixed
- **一次 UIA 抖动会让徽标消失 30 秒**：按钮查找失败后要等一整个 `buttonSearchMs` 才重试。
  现在失败只退避 `buttonRetryMs`（默认 4s，下一轮立刻重试），并且矩形读失败时**保留上一次的矩形
  继续画**，不再当场隐藏。
- **按钮查找失败的诊断**：查不到时把任务栏上真实存在的按钮（AutomationId|Name，最多 8 个）
  记进日志，AppUserModelId 改名这类问题一眼可查。
- 新按钮匹配：DSH 的 AutomationId 已变成 `Appid: electron.app.DeepSeek Harness`
  （旧值 `com.deepseek.dsh` 仍保留）。
- **空闲 CPU 从 ~6% 单核降到 0.2%**：UIA 跨进程读按钮矩形改为 `buttonRefreshMs`(4s) 一次，
  桌面级 `FindAll` 改为 `buttonSearchMs`(120s) 一次。

## [0.4.0]

### Changed
- **徽标改为“中心落在图标右上角”**，提示点改为“中心落在图标左边缘”，即两个标记都骑在图标轮廓上
  （之前是全部画在图标框内部）。因此浮层画布比图标框外扩 `pad`=最大标记一半+描边+2。
- 锚点从“字形外接框扩成的方形”改为**字形外接框本身**（`iconPad` 默认 1.12→1.0）；
  方形框只用来做尺寸比例基准。
- 提示点变大：`dots.sizeRatio` 0.2→0.34（27px 图标上 6px→9px）；
  `dots.insetX/insetY` 语义改成“点心相对左边缘 / 首个点心相对上边缘”。
- 点太多时自动压缩间距、必要时缩小点径，保证最后一个点不越过左下角。
- `badge.insetX/insetY` 语义改成“徽标中心相对右上角的内移量”。

### Fixed
- **量像素时不再把自己画进“图标墨迹”**：之前每 30 秒重测一次，徽标被算成墨迹，量到的图标框
  30→32→35→38px 逐轮膨胀，徽标和提示点慢慢爬离图标。现在测量前先隐藏浮层并等 120ms 再截图，
  图标框缓存延长到 10 分钟（仍按按钮矩形变化失效）。
- **状态读取更可靠**：(mtime, 长度) 双重判断 + 每 2.5s 无条件重解析，避免同刻改写被漏掉
  （实测出现过“写了 count=5 但浮层仍按 count=0 绘制”）。
- 每帧变化写一行 `frame ...` 日志（canvas/pad/badge/dot 尺寸），画面问题可回溯。

## [0.3.1]

### Fixed
- **计数永远不落盘（关键）**：第一版用 `setTimeout` 做写入去抖，effect 清理时只 `clearTimeout`
  而没有把 `flushTimer` 置空。只要有一次卸载发生在待写窗口内，这个模块级句柄就永远是 truthy，
  之后每次 `scheduleFlush()` 都在 `if (flushTimer) return` 处直接返回——计数在内存里照常增长，
  而 `state.json` 永远停在旧值，徽标静默冻结（实测：`/status` 的 completedCount 0→1，
  文件 mtime 却纹丝不动）。现在状态写入改为**变更点同步落盘**（写临时文件 + rename），
  彻底去掉定时器这一环。
- `host.log` 改为**同步**写：失败路径不能依赖事件循环来报告自己的失败。
- 写入失败不再静默：`flush FAILED (context): <err>` 进 host.log；另有 20s 看门狗，只在
  状态仍为 dirty 时重试，兜住 AV 锁/瞬时共享冲突导致的写失败。

## [0.3.0]

### Added
- 浮层锚点从“任务栏按钮”改为 **图标本体**：截取按钮一帧 → 众数色当背景 → 连通分量挑出最靠近
  中心的字形 → 外接框按 `iconPad` 扩成方形。自动排除相邻按钮边缘带与“运行中应用”下划线。
  量不出来时回退几何估算（实测两者相差 1px 内）。
- `-Calibrate` 自检模式：打印按钮矩形、量到的图标框、回退框，然后退出（不进消息循环）。
- `logs\host.log`：宿主半端全阶段日志（apply 各步 ok/FAILED、boot 结果、事件命中、waterfall 注册）。
  `apply()` 各阶段互相隔离，任一阶段抛错都不会拖垮浮层。
- 载荷升级：`start` 时比对已部署脚本的内容哈希，变了就重启浮层（不再需要手工 kill）。
- `configVersion` 配置迁移：架构版本变化时刷新 `config.json`（旧文件存为 `config.json.bak`），
  否则保留用户改动。

### Fixed
- **`-Calibrate` 不再掉进消息循环**（原来会一直挂着不返回）。
- **颜色打包**：`-shl` 按左操作数类型截断，`[byte]235 -shl 16` 回绕成 0，导致背景色识别成
  `0,0,249`、整屏都算“墨迹”。改用乘法打包。
- **连通分量洪水填充**：改用显式 `List[int]` 栈 + 全量 `[int]` 转换，修掉
  `[System.Object[]] does not contain a method named 'op_Subtraction'`，并去掉跨行回绕判断。
- UIA 查询失败不再每轮刷日志（30s 节流）并清掉缓存的按钮元素。

## [0.2.0]

### Added
- 徽标/提示点尺寸支持比例（`badge.sizeRatio`、`dots.sizeRatio`），跟随图标大小自适应。

## [0.1.0]

- 首个可用版本：`agent/status`（running→idle＝一个会话完成）、`user-questions/request`（黑点）、
  `approval/request`（黄点）三条信号 → `state.json` → UI Automation 定位任务栏按钮 →
  `UpdateLayeredWindow` 分层窗口绘制；鼠标穿透；`status|start|stop|clear` loopback 路由；
  设置 → 插件 → 任务徽标 面板。
