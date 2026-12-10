# dsh-balance

把 **DeepSeek 账户余额** 和 **Token 使用量**（GitHub 贡献图样式的年度热力图，支持 **本机 / 账号** 双数据源）固定在 DeepSeek Harness（DSH）侧边栏底部——账号头像的**正上方两行**。

> Balance row plus a token-activity heatmap for the DeepSeek Harness sidebar.

![侧边栏预览](preview.png)

## 功能

### 余额行（下方一行）

- 显示账户充值余额；有赠金时在金额后追加 `+¥x.xx`。
- 页面可见时每 15 秒刷新；窗口重新获得焦点、从后台返回、账号登录状态变化、点击该行时都会立即刷新。
- 未登录显示「未登录」，读取失败显示「点击重试」；悬停可查看充值余额 / 赠金 / 更新时间。
- 余额通过本机 DSH Host 的 `account` Remote 读取（Platform `get_user_summary`），**账户 token 不会进入页面**。

### 峰谷时段提示

- 余额行金额前有一个「峰时 / 谷时」小徽标：谷时绿色，峰时暖色。
- 悬停该行可看到当前时段、距下次切换的倒计时、切换时刻（北京时间）和规则摘要；用量面板页脚也有一行同样的状态，悬停可看完整规则与官方价格页地址。
- 本机用量的 24 小时条带会把峰时区间（09:00–12:00、14:00–18:00）淡淡标出，并注明「浅色区间为峰时」；周末与法定节假日整天不标（仅当浏览器时区是 UTC+8 时标注，避免与按本机时区分桶的小时图错位）。
- 规则：北京时间周一至周五 09:00–12:00、14:00–18:00 为峰时（中国法定节假日除外），其余时间（含周末与节假日全天）为谷时，谷时价格为峰时的 50%。
- 节假日日历内置 **2026–2027** 年（来源：国务院办公厅放假通知）；未覆盖的年份按「工作日」估算，并在悬停提示里注明。
- 时段按半开区间计算：12:00 整、18:00 整已经是谷时，09:00 整、14:00 整进入峰时。徽标描述的是「现在」的时段。

### Token 用量行（上方一行）

- 显示**今日**已消耗的 token 总数（输入 + 输出 + 缓存读取 + 缓存写入），悬停可看今日拆分和近 7 / 30 天合计。
- 点击展开 **Token 活动** 面板：
  - 53 周 × 7 天的日历热力图，按用量深浅着色（含月份刻度与图例）；
  - 一种着色口径：每格就是**当天**的用量，越深用得越多；悬停看当天用量与请求数，不悬停时显示整段范围的合计；
  - 数据源切换：**本机**（这台电脑的会话日志）/ **账号**（DeepSeek 平台账号级用量，换机器也能看）；
  - 本机视图：今日 24 小时时段分布条形图 + 今日输入 / 输出 / 缓存 / 请求 / 会话，以及近 7 天 / 近 30 天 / 总计；
  - 账号视图：今日（UTC）/ 本月用量、今日与本月费用（¥）、输入 / 输出 / 缓存 / 请求，以及近 7 天 / 近 30 天 / 近 12 个月；
  - 底部「按模型」列出所选范围内用量最高的 3 个模型（悬停看请求数与完整数值），本机按请求上下文里的模型名、账号按平台返回的模型维度；
  - 悬停任意格子可查看该日（或该小时）的用量与请求数，格子的 tooltip 还会列出当天**所有模型**的拆分；格子颜色按当天用量最多的模型着色（不同模型不同色，深浅表示总量）。`Esc`、点击面板外或再次点击该行可关闭。
- 页面可见时每 60 秒刷新一次；展开面板时若数据超过 30 秒会立即刷新。

## 相关插件

社区里做过同类事情的插件，可以对照着选：

- [hojas/dsh-price-tip](https://github.com/hojas/dsh-price-tip)：侧栏常驻价格时段标记（时段、倒计时、价目表、账户余额），本插件的峰谷徽标思路与它一致，但只保留一行徽标 + 面板页脚，不额外占一行。
- [leecisen/dsh-token-bill](https://github.com/leecisen/dsh-token-bill)：按模型与高峰 / 空闲时段估算每个对话的费用。

## 两个数据源

| | 本机 | 账号 |
| --- | --- | --- |
| 数据来源 | 本机 `~/.dsh/sessions` 会话日志 | DeepSeek 平台账号用量接口 |
| 覆盖范围 | 只算这台电脑上的 DSH | 账号下所有机器 / API Key 的用量（与平台控制台一致） |
| 时间粒度 | 精确到每次请求，支持 24 小时分布 | **只有按天**，且平台按 **UTC 日**切分 |
| 时间口径 | 跟随浏览器时区 | UTC（面板会标注） |
| 需要联网 | 否 | 是（Host 侧请求平台） |
| 费用 | 无 | 平台返回的人民币 / 美元费用 |

账号源使用 DSH 已登录的账户凭据读取平台用量接口；**凭据只在 Host 进程内使用，不会进入页面，也不会写进日志**。平台这组接口目前没有公开文档，属于“尽力而为”的增强：读取失败时面板会提示原因，可随时切回本机数据。

## 数据口径

- 本机：每个已结算的模型请求计一条样本，取 Provider 上报的 `inputTokens` / `outputTokens` / `cacheReadTokens` / `cacheWriteTokens`；`total` 为四者之和。
- 本机：同一步骤内流式样本会被最终样本替换；`llm/retry-started` 之后的重新请求会单独计入（与 DSH 自身的 token 账本一致）。
- 本机：压缩请求（`compaction/summary`）产生的用量也计入。
- 本机：Fork / 子代理会话的**继承历史**不重复计入（只统计该会话自己的事件）。
- 本机：日期与小时按浏览器上报的 UTC 偏移换算成本地时间，所以「今天」跟随你的时区。
- 账号：平台按 **UTC 日**、按模型汇总；输入取 `PROMPT_CACHE_MISS_TOKEN`，缓存读取取 `PROMPT_CACHE_HIT_TOKEN`，输出取 `RESPONSE_TOKEN`，请求数取 `REQUEST`；费用取 `/usage/cost`。平台不提供小时粒度。

## 要求

- DeepSeek Harness **0.2.x**（Desktop 或 Web 界面均可）
- 已登录 DeepSeek 账户（设置 → 账户）——余额与账号用量源都需要；本机用量源不要求登录

## 安装

### 方式一：从 npm 安装（推荐，支持一键更新）

1. 打开侧边栏的 **插件** 页。
2. 在安装入口填入包名：`@yangzhenchen/dsh-balance`
3. 安装完成后确认已启用（安装默认启用）。
4. 侧边栏底部就会出现 Token 用量行与余额行。

> 包名是 `@yangzhenchen/dsh-balance`。早期用 `dsh-plugin-balance` 或 GitHub 地址装过的，先卸载旧条目再装这个；npm 上的 `dsh-plugin-balance` 是另一个作者的项目，别装错。

### 方式二：从 GitHub 安装（备用）

在插件页填入 `https://github.com/yang-zhenchen/dsh-balance`（也接受 `github:yang-zhenchen/dsh-balance`）。
这种方式能用，但**没有一键更新**——DSH 的「可更新到 …」只对 npm registry 安装的包生效，git 安装每次都要卸载后重装。

### 方式三：手动 link（适合改代码）

```powershell
git clone https://github.com/yang-zhenchen/dsh-balance.git
cd dsh-balance
node scripts/enable-bundle.mjs
cd $env:USERPROFILE\.dsh\profiles\desktop
pnpm install
```

`enable-bundle.mjs` 只会把依赖和 `dsh.profile.bundles` 写进 profile 的 `package.json`（2 空格、无 BOM，并自动备份）；它会把旧的 `dsh-plugin-balance` 依赖和 bundle 条目一并换成新包名。

> ⚠️ 不要用 `ConvertTo-Json | Set-Content` 之类的命令手动重写 profile 的 `package.json`：Windows PowerShell 会写入 UTF-8 BOM，导致 DSH 启动时 `JSON.parse` 失败、客户端直接打不开。已经遇到的话见下面的「启动失败」一节。

## 更新

装的是 npm 包（方式一）时，DSH 会自己检查新版本：

1. 侧边栏 → **插件**：列表顶部提示「N 个插件可更新」，卡片上带「可更新」标签。
2. 点开该插件 → **版本** 区块显示可安装的新版本 → **更新**。安装失败会自动回滚到原版本。
3. 没有开 HMR 的 profile 会提示重启，重启后生效。

GitHub / link 安装不会有一键更新（DSH 的版本区块只覆盖 registry 安装），只能卸载后重装。

## 发布

发布走 GitHub Actions + **Trusted Publishing（OIDC）**，不需要长期 npm token：

1. 改版本：手改 `package.json` 的 `version`（例如 0.4.3），提交并推送 `main`。
2. 打标签并推送：`git tag -a v0.4.3 -m "0.4.3"; git push origin main --tags`
3. GitHub Actions（[`.github/workflows/release.yml`](.github/workflows/release.yml)）会用 OIDC 临时凭证发布到 npm；它先校验 tag 与 `package.json` 版本一致、跑完四组测试，再 `npm publish --access public --provenance`。
4. 客户端在插件页点**刷新**，就能看到「可更新到 0.4.3」。

**一次性配置**（只需做一次）：npmjs.com → 包 `@yangzhenchen/dsh-balance` → Settings → **Trusted Publisher** → GitHub Actions：

| 字段 | 值 |
| --- | --- |
| Organization or user | `yang-zhenchen` |
| Repository | `dsh-balance` |
| Workflow filename | `release.yml` |
| Environment name | 留空 |
| Allowed actions | 勾上 **npm publish**（只留 stage publish 的话不会直接上线） |

配好后旧 token 可以全部删掉。包名固定为 `@yangzhenchen/dsh-balance`（`publishConfig.access` 已设为 `public`）；`dsh-plugin-balance` 是别人的包，不要用它发布。

## 启动失败：`Unexpected token '﻿' ... is not valid JSON`

**症状**：双击 DSH 客户端没有界面，日志里出现：

```text
SyntaxError: Unexpected token '﻿', "﻿{ ... " is not valid JSON
    at readProfileManifest (.../dsh-app-boot/lib/index.js)
```

**原因**：`~/.dsh/profiles/desktop/package.json` 被保存成了 **UTF-8 with BOM**。DSH 启动时会先读取这个 profile 清单，开头的 BOM 让 `JSON.parse` 直接失败，此时插件还完全没有加载——所以这不是插件运行时代码的问题。

常见来源：用 Windows PowerShell 的 `ConvertTo-Json | Set-Content -Encoding utf8` 手动改配置，或用带 BOM 的编辑器保存。DSH 插件页安装写入的是 2 空格、无 BOM 的 JSON，不会产生 BOM。

**修复（任选一种）**：

A. PowerShell（不需要 Node）：

```powershell
$p = Join-Path $env:USERPROFILE '.dsh\profiles\desktop\package.json'
$t = [System.IO.File]::ReadAllText($p)
if ($t.Length -gt 0 -and $t[0] -eq [char]0xFEFF) { $t = $t.Substring(1) }
[System.IO.File]::WriteAllText($p, $t, (New-Object System.Text.UTF8Encoding($false)))
```

B. 用本仓库的脚本（会先校验 JSON、再移除 BOM，并备份原文件）：

```powershell
node scripts/repair-profile.mjs
```

C. 用 VS Code 打开该文件，右下角编码选择 **Save with Encoding → UTF-8**（不要选 UTF-8 with BOM），保存后重启。

修复后重新启动 DSH 即可。其他 profile 把 `--profile desktop` 换成对应名字或目录。

遇到其他启动问题，可以在 [issue #1](https://github.com/yang-zhenchen/dsh-balance/issues/1) 里补充日志。

## 卸载

在插件页禁用或移除该 bundle；手动安装时执行：

```powershell
cd $env:USERPROFILE\.dsh\profiles\desktop
pnpm remove @yangzhenchen/dsh-balance
```

并从 `dsh.profile.bundles` 中删除 `@yangzhenchen/dsh-balance`。

## 实现

| 文件 | 作用 |
| --- | --- |
| [`cordis.patch.yml`](cordis.patch.yml) | 作为 bundle 向 profile 插入一个 `ui-balance` Loader 行 |
| [`lib/index.js`](lib/index.js) | 宿主侧：注册 `/dsh-balance/usage` 路由，索引会话日志 + 读取平台账号用量 |
| [`lib/usage.js`](lib/usage.js) | 纯函数：本机会话的样本折叠、按日 / 小时聚合（宿主与测试共用） |
| [`lib/account.js`](lib/account.js) | 纯函数：平台用量接口的解析、UTC 日聚合、按自然月窗口取数 |
| [`lib/client.js`](lib/client.js) | 浏览器插件：在 `sidebar.footer.action` 的一个槽位项里竖向排列用量行与余额行，并渲染用量面板 |

`sidebar.footer.action` 由 `@deepseek-ai/dsh-client-ui-sidebar` 渲染在 `sidebar.settings`（账号/头像行）的正上方，所以插件不需要改 DSH 源码，也不会和头像行抢位置。余额行同时订阅账户状态流，在登录 / 登出时立即同步。

本机用量由宿主侧通过 `ctx.sessionQuery` 读取会话日志：每个会话在本进程内只读一次，之后由 `session/event` 实时增量维护，浏览器只拿到聚合后的数字。账号用量由宿主侧从 `ctx.credentials` 取出 DSH 的账户 grant，带 `x-dsh-auth-token` 请求平台 `/api/v0/usage/amount` 与 `/usage/cost`，按自然月缓存（当月 5 分钟、历史月 6 小时），浏览器同样只拿到聚合结果。两种来源都走同一条路由，`source=local|account` 选择。

路由注册在 `ctx.webServer` 上，并先经过 `ctx.connection.requestRejection` 的 Host / Origin 与登录校验；没有 Web 服务或会话查询服务的环境（如 headless）只保留余额行。

## 开发

没有构建步骤：`lib/client.js` 本身就是 DSH Client Modules 可直接加载的 lazy-CJS 包。

```powershell
# 四组测试：浏览器渲染、本机聚合、账号解析、宿主路由
node test/smoke.mjs
node test/usage.mjs
node test/account.mjs
node test/host.mjs
```

修改 `lib/client.js` 后由 DSH 的 Client HMR 自动热更新（必要时刷新页面）；修改 `lib/index.js` / `lib/usage.js` / `lib/account.js` 需要重启 DSH。

## 已知限制

- 两行都跟随 DSH 侧边栏；侧边栏折叠时不显示。
- 轮询间隔固定（余额 15 秒、用量 60 秒），尚未做成可配置项。
- 本机源以 DSH 本地会话日志为准，不包含在 DSH 之外（如网页版 DeepSeek）产生的消耗；Provider 未上报用量的请求（如个别标题生成）无法统计。
- 账号源依赖平台未公开的用量接口，平台改版可能失效；只提供按天（UTC）数据，没有小时拆分；费用取平台 `cost` 接口的返回值。
- 首次打开（或重启 DSH 后）需要在后台索引历史会话，期间行内显示「正在统计…」，完成后自动补齐；账号源首次打开需要拉取约 13 个月的平台数据（之后走缓存）。
- 峰谷时段按北京时间判定；小时图的峰时底色只在浏览器时区为 UTC+8 时显示（其他时区的「今天」与北京时间窗口会对不上）。
- 法定节假日表内置到 2027 年，之后的新年份要等放假通知发布后更新插件；未覆盖年份按工作日估算，悬停提示会说明。

## License

[MIT](LICENSE)
