# 星空亚马逊 Bot Team

亚马逊美国站 **11 角色 AI 运营团队**：选品 → 风控 → 货源利润 → 文案 / 视觉设计 / 出图 → 质检 → 上架 → 新品广告 → 复盘 → 转 FBA / 补货 / 清仓。

**AI 干活，AI 互相检查，钱和风险由你拍板。**

> 📖 **完整使用手册、搭建细节与排障指南**统一托管在官方 **腾讯 `ima` 共享知识库**（目录：**`00B_11岗BotTeam使用说明`**）。下载解压后用浏览器打开随包 **`00-先读我_起步指引卡.html`** 扫码申请入库即可查阅，并支持指定该目录向 AI 直接提问。

支持宿主：OpenBot（`nightly-labs/openbot`）、Grok 云端工作区；StarSky 后续支持。两个版本均可选：

| | 基础运营版 | 旗舰版（推荐） |
|---|---|---|
| 最新版本 | **1.0.0-rc.14**（正式版） | **1.0.8**（正式版） |
| 定位 | 11 角色团队出方案：选品、文案、图片、广告方案、上架资料包 | 基础运营版全部内容 + **本机 `Starsky Max` 旗舰运营终端**：接入你自己的店铺数据，S6 运营中台、S7 备货物流、每日简报、审核后推送 |
| 店铺数据 | 不接，没装运营终端也能跑选品与内容策划 | 读你自己的 Ads API / SP-API，或领星 / 优麦云 / 赛狐；数据只在你自己电脑上 |
| 授权 | 基础版授权码（`SKYBT1.`） | 旗舰版授权码（**一张码同时解锁团队和运营终端**；两档授权码不混用） |
| 发行页 | [v1.0.0-rc14](https://github.com/wenjiany312-hub/starsky-amazon-botteam/releases/tag/v1.0.0-rc14) | [v1.0.8-flagship](https://github.com/wenjiany312-hub/starsky-amazon-botteam/releases/tag/v1.0.8-flagship) |

买旗舰版即包含基础运营版的全部内容，按需要启用本机终端即可。

---

## 下载与安装包内容

### 旗舰版 1.0.8（推荐）

一个安装包同时包含 OpenBot 与 Grok 云端工作区双适配团队 + 最新本机旗舰运营终端（引擎 `0.2.0-alpha.58`），按电脑系统选一个：

| macOS | Windows |
|---|---|
| [Starsky-BotTeam-Flagship-1.0.8-macos.zip](https://github.com/wenjiany312-hub/starsky-amazon-botteam/releases/download/v1.0.8-flagship/Starsky-BotTeam-Flagship-1.0.8-macos.zip) | [Starsky-BotTeam-Flagship-1.0.8-windows.zip](https://github.com/wenjiany312-hub/starsky-amazon-botteam/releases/download/v1.0.8-flagship/Starsky-BotTeam-Flagship-1.0.8-windows.zip) |

装完团队后，安装器会**自动把「星空 AI 智能运营调控终端」装到你本机**，桌面统一为 **`Starsky Max`** 入口（已装星空亚马逊 Agent 旗舰版的电脑共用同一个图标和 `~/星空运营中台` 数据目录；旧版三个终端图标自动清理）。双击 `Starsky Max` 按接入向导连接 ERP / 店铺 API / 维护成本表，即可使用 S6 产品运营中台（`9788`）与 S7 备货物流，查看店铺数据与每日经营简报。本版同步 Agent 3.2.4 旗舰终端及共享 S1–S5 技能层更新（每日选品雷达、电商视觉策划、S7 备货物流等），已售 1.0.4 / 1.0.5 / 1.0.6 / 1.0.7 授权码可继续升级使用；本机数据目录统一为 `~/星空运营中台`，旧版 `~/星空广告数据` 会自动迁移；1.0.8 支持安装时指定项目工作区 `work` 目录、运营总监按项目指定产物目录，并修复 Windows 迁移被日志占用的问题。 1.0.6 起支持在 OpenBot 里让运营总监一句话打开 Starsky Max（系统默认浏览器），并随包附带 `starsky-max-bridge` 只读桥 MCP 供 Antigravity / Codex / Claude Desktop 等本机宿主读取状态、只读导出与打开页面（不含任何写入或确认推送）。

### 基础运营版 1.0.0-rc.14

一个安装器同时适配 OpenBot 与 Grok 云端工作区，按电脑系统选择：

| macOS | Windows |
|---|---|
| [Starsky-BotTeam-1.0.0-rc.14-macos.zip](https://github.com/wenjiany312-hub/starsky-amazon-botteam/releases/download/v1.0.0-rc14/Starsky-BotTeam-1.0.0-rc.14-macos.zip) | [Starsky-BotTeam-1.0.0-rc.14-windows.zip](https://github.com/wenjiany312-hub/starsky-amazon-botteam/releases/download/v1.0.0-rc14/Starsky-BotTeam-1.0.0-rc.14-windows.zip) |

**包内随附精简文件**：`00-先读我_起步指引卡.html`（内置 `ima` 扫码入口）、`先读我.md`、`正式版_使用条款.md` 及对应平台安装启动脚本（不再附带大篇幅离线 HTML 手册）。校验值见各发行页的 `SHA256SUMS.txt`；请勿下载 GitHub 自动生成的 `Source code (zip)` / `tar.gz`。

---

## 完整使用说明：腾讯 ima 共享知识库

为确保你随时看到最新实操细节并防止文档外流，完整 11 岗说明、OpenBot 目录权限截图与常见排障全部托管在官方 **腾讯 `ima` 共享知识库**（目录：**`00B_11岗BotTeam使用说明`**）：

- **扫码审核入库**：使用微信扫描包内 `00-先读我_起步指引卡.html` 或下方二维码，**备注微信号或购买单号**申请加入（库内文档仅在线阅读、不可导出下载）。
- **AI 定向秒答技巧**：入库后进入 **`00B_11岗BotTeam使用说明`** 目录，可直接在搜索框**指定该文件夹向 AI 提问**（如“OpenBot 报目录不能授权怎么修？”“Grok 云端团队怎么升级？”），几秒直达对应解答。

<p align="center"><img src="docs/assets/ima知识库二维码.png" alt="腾讯 ima 共享知识库二维码：已购用户扫码申请加入，备注微信号或订单信息" width="320"></p>

---

## 宿主平台与 OpenBot 避坑红线

本产品装入你自己的宿主环境运行，平台账号注册与套餐额度自行管理：

| 宿主 | 下载 | 说明 |
|---|---|---|
| **OpenBot** | [github.com/nightly-labs/openbot/releases](https://github.com/nightly-labs/openbot/releases) 或官网 [openbot.run](https://openbot.run) | 团队直接运行在你自己的电脑上，可就近读取本机运营终端数据 |
| **Grok 云端工作区** | [x.ai/bot](https://x.ai/bot)（云端 AI 员工工作区） | 与普通网页聊天区分为两个独立产品；同一登记账号在 Mac / Windows / 手机共享同一份云端团队，不必多端重复升级 |

> ⚠️ **OpenBot 认准源与目录授权红线（必读）**：
> 1. **只认 `nightly-labs/openbot`（`openbot.run`）**，切勿错下其他同名开源项目（会导致目录授权与 MCP 卡死）。
> 2. **绝不可安装到 `%USERPROFILE%\OpenBot`（或应用自身受保护数据目录）内**，否则会被系统拒绝文件夹授权！请解压/安装到独立普通文件夹（如 `D:\StarskyBotTeam` 或 `~/Documents/StarskyBotTeam`），并在 OpenBot「设置 → Computer」中选中整个团队根目录授权（会话级授权，重启 OpenBot 需重选一次）。

---

## 这套团队能做什么 & 店铺安全规则

- **全链路 11 岗协同**：运营总监、选品侦察员、风控官、仓管物流、财务管家、文案算法师、创意美工、出图工、质检官、广告优化师、复盘分析师，覆盖选品 → 风控 → 货源与利润 → 词库/文案/视觉与质检 → 上架资料包 → 广告架构与复盘 → FBA 补货与清仓。
- **旗舰版专属 S6 运营终端**：随包自动部署到本机，支持亚马逊官方 API（Ads API 只读报表 + SP-API 订单/库存/单 SKU 文案审核推送）与领星 / 优麦云 / 赛狐接入，每天生成经营简报与待审核建议。
- **本人确认才执行**：团队不登录你的卖家或广告后台；所有上架、调价、开广告动作均须生成审核报告，并由你本人在报告中输入「确认推送」才执行。
- **密钥不进对话**：店铺 API / ERP 密钥只填在本机终端向导里，绝不发进聊天框、工作目录或发给作者。

---

## 快速安装与升级

1. **申请授权**：下载平台安装包并完整解压到独立目录，先打开 **`00-先读我_起步指引卡.html`**；运行 `申请授权.bat`（Win）或 `申请授权.command`（Mac），把「Bot Team + 版本（基础运营版 / 旗舰版）+ 平台 + 32 位本机申请码」发给星空主理人（微信 **`free312aj`** ｜ 客服 QQ **`229003618`**）。
2. **安装激活**：收到 `SKYBT1.` 正式授权码后运行 `安装与更新` 粘贴完成激活（OpenBot 写入独立 `kit/`，`work/` 数据永久保留；Grok 云端生成带水印上传包发给云端运营总监依 `SETUP.md` 建队；旗舰版自动部署本机运营终端）。
3. **会员更新**：有效会员期内直接运行安装包内 **`检查新版`** 在线升级，或下载最新安装包重跑 **`安装与更新`**；详细升级口令与步骤见 `ima` 知识库 **`00B_11岗BotTeam使用说明`**。

---

## 授权、边界与联系作者

**安装即表示同意[《使用条款》](docs/使用条款.md)**。授权绑定申请设备与登记账号，一机一码、签出后不支持退款（属产品本身质量问题由作者协助解决），严禁转发、转售或剔除授权水印；外部宿主与第三方数据账号费用由使用者自理，利润与运营建议为估算，不作收益保证。

- **作者**：星空主理人 ｜ **微信**：`free312aj`（备注「购买插件」/「咨询星空」）｜ **客服 QQ**：`229003618`
- **微信公众号**：**跨境者说干货**（留言「Bot Team 授权」）｜ **官网**：https://starskyai.cc ｜ **知识星球**：[星空的跨境圈子](https://wx.zsxq.com/group/28882244282441)

<p align="center"><a href="docs/assets/个人微信.png"><img src="docs/assets/个人微信联系卡.png" alt="个人微信 free312aj：扫码添加，备注「购买插件」（只咨询备注「咨询星空」），并注明 Bot Team 基础运营版或旗舰版。" width="640"></a></p>

<p align="center"><img src="docs/assets/公众号_跨境者说干货.png" alt="微信搜索：跨境者说干货，联系星空主理人申请正式版授权" width="640"></p>

© 星空 · 保留所有权利。本仓仅发布安装器与发行信息，不包含业务源码。
