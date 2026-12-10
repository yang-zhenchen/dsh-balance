# dsh-balance 项目上下文

给接手的 Agent（或未来的自己）看的速查。最后更新 2026-11-27，版本 **0.4.9**（npm 包名 `@yangzhenchen/dsh-balance`）。

## 是什么

DeepSeek Harness（DSH）插件：把 **DeepSeek 账户余额**固定在侧边栏底部、账号头像的**正上方一行**；再往上一行是 **Token 用量**，点开是 GitHub 贡献图样式的 53 周热力图（每格就是当天用量），可在 **本机 / 账号** 两个数据源之间切换。浏览器端只拿余额数字和聚合后的用量，账户 token 与原始会话日志都留在 Host。

- 仓库：https://github.com/yang-zhenchen/dsh-balance
- npm：`@yangzhenchen/dsh-balance`（`publishConfig.access = public`；`dsh-plugin-balance` 已被别的作者占用，别用）
- 本地：`D:\dshwork\dsh-balance`（工作区「DSH 余额」）
- 许可：MIT

## 当前本机状态（重要）

DSH 的 `desktop` profile 用 **link 方式**挂这个插件，不是从 npm 装的：

- `~/.dsh/profiles/desktop/package.json`：
  `"@yangzhenchen/dsh-balance": "link:D:/dshwork/dsh-balance"`
- `~/.dsh/profiles/desktop/node_modules/@yangzhenchen/dsh-balance` → 指向 `D:\dshwork\dsh-balance` 的 Junction
- 移动前备份：`~/.dsh/profiles/desktop/package.json.bak-before-move`

改完代码后不需要重新安装；`lib/client.js` 可由 Client HMR 热更新，**改 `lib/index.js` / `lib/usage.js` / `lib/account.js` 必须重启 DSH**。

## 功能

- 余额行：显示充值余额；有赠金时追加 `+¥x.xx`；页面可见时每 15 秒刷新；窗口聚焦、从后台返回、登录状态变化、点击该行都会立即刷新
- 余额行金额前有 **峰时 / 谷时** 徽标；悬停看倒计时、切换时刻（北京时间）与规则摘要；用量面板页脚同一状态；本机小时图用淡色标出峰时区间
- 峰谷规则（2026-09-10 起）：北京时间周一至周五 09:00–12:00、14:00–18:00 为峰时（法定节假日除外），其余时间谷时、价格为峰时 50%；节假日表内置 2026–2027，未覆盖年份按工作日估算
- 未登录显示「未登录」，失败显示「点击重试」；悬停看充值/赠金/更新时间
- 用量行：今日 token 总数（输入+输出+缓存读写），点击展开「Token 活动」面板
  - 53×7 日历热力图（quartile 分 4 档着色），月份刻度 + 图例
  - 热力图只有一种着色口径：每格 = 当天用量（0.4.9 去掉了「每周 / 累计总量」，因为它们按非当天值着色）
  - 数据源：**本机**（会话日志，精确到请求、含小时）/ **账号**（平台账号级用量，跨机器、只有按天 UTC、带 ¥ 费用）
  - 本机：今日 24 小时条带、今日输入/输出/缓存/请求/会话、近 7 / 30 天与总计
  - 账号：今日（UTC）/ 本月用量、今日与本月费用、输入/输出/缓存/请求、近 7 / 30 天与近 12 个月
  - 悬停格子看单日/单小时；`Esc`、点击外部、再次点击该行关闭
- 侧边栏收起时两行都按 DSH 布局规则隐藏
- 数据来源：本机用 `ctx.sessionQuery`；账号用 `ctx.credentials` 里的账户 grant

## 两个数据源（实现要点）

- 本机：每个会话在 Host 进程内只读一次，之后由 `session/event` 增量维护；按浏览器 offset 分本地日/小时。
- 账号：`readRecord("deepseek-account-platform/default")` → `payload.token` + `payload.issuer`（要求 https origin），
  带 `x-dsh-auth-token: <token>` 请求 `https://platform.deepseek.com/api/v0/usage/amount?month=&year=` 与 `/cost`。
  **注意：`Authorization: Bearer` 会被平台拒（40003），只有 `x-dsh-auth-token` 认 DSH 的 grant。**
  按自然月取数（371 天 → 13 个月），当月缓存 5 分钟、历史月 6 小时；`days[]` 是 UTC 日，`PROMPT_TOKEN` 恒为 0，
  输入 = `PROMPT_CACHE_MISS_TOKEN`、缓存读 = `PROMPT_CACHE_HIT_TOKEN`、输出 = `RESPONSE_TOKEN`、请求 = `REQUEST`。
  这组接口未公开，平台改版会失效；失败时路由返回 502 `{error:'account-unavailable', reason}`（`missing|auth|network`）。

## 结构

| 文件 | 作用 |
| --- | --- |
| `package.json` | 插件清单：`dsh.bundle.patch`、`dsh.client.platform=web`、peer `@deepseek-ai/cordis` |
| `cordis.patch.yml` | 插入 `ui-balance` 这一行 Loader |
| `lib/index.js` | Host 侧：`/dsh-balance/usage` 路由、会话索引、账号月份缓存（`ctx.inject(['webServer','connection','sessionQuery'])` + 嵌套 `credentials`） |
| `lib/usage.js` | 纯函数：本机样本折叠、按日/小时聚合、`summarizeUsage`（Host 与测试共用，不依赖 DOM/Node） |
| `lib/account.js` | 纯函数：平台 `usage/amount`+`cost` 解析、UTC 日聚合、自然月窗口、`AccountError` |
| `lib/client.js` | 浏览器侧：`sidebar.footer.action` 的一个槽位项里竖向排列 usage + balance 两行，用量面板用 fixed + portal；带 本机/账号 切换；峰谷规则 / 节假日表 / 倒计时也在这一文件（无构建步骤，别拆成 import） |
| `scripts/enable-bundle.mjs` | 开发用：把依赖和 `dsh.profile.bundles` 写进 profile（2 空格、无 BOM、自动备份） |
| `scripts/repair-profile.mjs` | 修复 profile package.json 的 UTF-8 BOM |
| `test/smoke.mjs` | 浏览器 bundle 冒烟：槽位注册、两行渲染、纯函数 |
| `test/usage.mjs` | 本机折叠与聚合：替换/重试/压缩/inherited、日/小时分桶、时区偏移、窗口合计 |
| `test/account.mjs` | 账号解析：类型映射、坏行容错、自然月窗口、UTC 分桶、费用 |
| `test/host.mjs` | Host：路由注册、401/405、参数钳制、索引与 `session/event` 增量、坏会话不致命、账号源（缺凭据/成功/失效 + 月份缓存） |

## 开发 / 测试

```powershell
# Node 和 pnpm 不在 PATH，用 DSH 自带的：
$node = "D:\Programs\DeepSeek Harness\resources\runtime\primary-runtime\dependencies\node\bin\node.exe"
& $node test/smoke.mjs
& $node test/usage.mjs
& $node test/account.mjs
& $node test/host.mjs

# 从 GitHub 安装（用户在插件页填仓库地址）：
#   https://github.com/yang-zhenchen/dsh-balance

# 手动 link（改代码用）：
node scripts/enable-bundle.mjs
cd $env:USERPROFILE\.dsh\profiles\desktop
pnpm install
```

## 实现要点 / 坑

- **主机侧 API 形状**（都已对照 `app.asar` 里的源码确认）：
  - `ctx.inject([...], (cap) => { ... })` 注册可选能力；`cap.webServer.register({kind:'exact', path, handler})`
  - `cap.connection.requestRejection(req)` 返回 `undefined` 或 401/403
  - `cap.sessionQuery.listSessions()` / `readSession(id)` → `{ events, inheritedEventCount }`
  - `cap.on("session/event", (session, event) => ...)`
  - 嵌套 `cap.inject(["credentials"], ...)` 拿 `cap.credentials.readRecord(...)`；账号记录键是 `deepseek-account-platform/default`
- 用量样本的语义照抄 `@deepseek-ai/dsh-token-meter` 的 `tokenUsage` 投影：同一 turn/step 的最终样本替换流式样本，`llm/retry-started` 重开槽位；`compaction/summary` 额外计入。差异：我们保留了每条样本的时间戳用于按日/小时分桶，所以**没有**复用投影（投影只给全量累计）。
- Fork/子代理会话要跳过 `inheritedEventCount`，否则父会话的用量会被重复计算。
- 峰谷规则：`PEAK_WINDOWS` 是北京时间的半开区间 `[start, end)`（12:00、18:00 整已算谷时）；`HOLIDAYS` 只列**落在工作日**的节假日，周末本来全天谷时，所以调休上班的周末仍按官方「周末全天」口径算谷时。
- 节假日表来自国务院办公厅 2026 / 2027 放假通知；2028 年通知通常 2027-11 才发布，覆盖不到时 `tariffStatus().covered === false`，UI 标注「按工作日估算」，届时补 `HOLIDAYS` 与 `HOLIDAY_YEARS` 即可。
- 小时图的峰时底色只在浏览器时区为 UTC+8 时渲染（本机用量按浏览器 offset 分桶，其他时区会和北京时间窗口错位）；徽标与倒计时任何时候都按北京时间算。
- 账号源：平台用量接口只认 `x-dsh-auth-token`（Bearer 会 40003）；口径是 UTC 日 vs 本地日，所以面板明确标「今日（UTC）」且账号视图不显示小时图。
- 浏览器端 `fetch("dsh-balance/usage?days=371&offset=...&source=local|account")` 用相对路径（和 `host-open-in-app` 同款），相对页面根解析；cookie 由 `credentials: "same-origin"` 带上。
- 面板底部「按模型」：本机从 `request/context` / `request/header` / `model/selection` 跟踪当前模型（assistant 消息本身不带 model），账号从 `days[].data[].model` 取；`summarizeUsage` / `summarizeAccount` 都在返回里加 `models[]`（范围合计，前端取前 3），且 `days[].models` 带当天每个模型的量。热力图每格按当天第一大模型取色（`MODEL_HUES`），深浅仍按当天总量分档；tooltip 列出当天全部模型。
- Client HMR 只在 `pnpm run dev:web` 运行时才会自动重建；普通桌面安装重启 DSH 最稳。
- **千万不要**用 `ConvertTo-Json | Set-Content` 改 profile 的 `package.json`：Windows PowerShell 会写 BOM，DSH 启动时 `JSON.parse` 直接失败、界面打不开。用 `.NET` 的 `UTF8Encoding($false)` 或 `scripts/repair-profile.mjs`。
- **DSH 升级后插件整条消失**：先看 peer 范围。DSH 0.2.2-rc.3 内置 Cordis 升到 **4.1.0**，旧的 `~4.0.5`（>=4.0.5 <4.1.0）不满足，启动兼容性检查直接拒绝整个 bundle，侧栏两行都不挂载；0.4.5 起改用 `^4.0.5`。排查命令：读 `node_modules/@deepseek-ai/cordis/package.json` 的版本，对照本包 `peerDependencies`。
- **升级后余额显示「未登录」但实际已登录**：DSH 0.2.2-rc.3 把 `remote.account.watch` 的帧改成 `{ type, state }`（旧版直接是状态对象），旧代码读 `frame.value.status` 会得到 undefined。0.4.6 起用 `accountStatus()` 同时兼容两种形状。
- **Token 用量行读取失败、余额正常**：DSH 0.2.2-rc.2 起移除了 `connection.requestRejection`，WebServer 路由默认 `auth:'required'`，handler 签名变成 `(req, res, peer)`；旧代码调用 `requestRejection` 会抛错、每个请求 500。0.4.7 起用 `rejectionFor(req, peer)` 兼容新旧两套。注意 peer 的 principal 是**标签对象** `{ kind: 'owner' }`（不是字符串 `'owner'`），0.4.8 修正；写成字符串比较会把每个请求判成 403。
- **热力图语义**：0.4.9 之前有「每周 / 累计总量」两个视图，它们按整周合计或累计值着色，导致热力图从左到右越来越深、悬停显示的是累计数而不是当天数（用户看到「今天 15.6 亿」其实是累计到当天的总数）。0.4.9 起只保留按天着色，悬停恒为当天用量与请求数，不悬停时显示范围内按天求和。
- 改 profile 后要 `pnpm install`（或手工维护 junction），否则依赖解析不到。
- 重启 DSH 后如果行消失，先看 `~/.dsh/profiles/desktop/package.json` 是否可解析、`node_modules/@yangzhenchen/dsh-balance` 是否指向正确目录。
- 发版：改 `package.json` 版本 → `git tag -a vX.Y.Z -m "X.Y.Z" && git push origin main --tags` → GitHub Actions（`.github/workflows/release.yml`，Trusted Publishing/OIDC，无需 token）发布。客户端插件页刷新后出现「可更新到 x.y.z」，一键更新（失败自动回滚）。git/link 安装没有这个版本区块。
- Trusted Publisher 一次性配置在 npmjs.com 的包设置里：workflow 必须写 `release.yml`，Allowed actions 要勾 **npm publish**；只勾 stage publish 的话发布只会进 staging，得人工批准。

## 网络

本机代理 `127.0.0.1:7890`；gh / git 需要时带上 `HTTPS_PROXY`。

## 待办

- 没有明确的待办；启动相关的问题汇总在 [issue #1](https://github.com/yang-zhenchen/dsh-balance/issues/1)。
- 2027-11 国务院发布 2028 年放假安排后，补 `HOLIDAYS` 与 `HOLIDAY_YEARS`（只列落在工作日的节假日）。
- 如果 DeepSeek 再改峰谷规则或价格，只需改 `PEAK_WINDOWS` / `HOLIDAYS` 和文案，不用动聚合逻辑。
- 用量索引目前每次 DSH 启动后重建（读一遍全部会话，然后实时增量）；数据量大时可以缓存到 `ctx.storage`，按会话 revision 失效。
- 账号源可继续增强：用 `/api/v0/usage/export` 的窗口导出把 UTC 日换算成本地「今日」；按模型拆分（amount 的 `total[]` 已经有模型维度）；近 30 天费用（目前只取当月 cost）。
