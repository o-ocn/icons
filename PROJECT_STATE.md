# Icons 图标库项目状态档案 (PROJECT_STATE.md)

> 📌 **单一事实源声明**：本项目采用本文件作为项目当前状态的**唯一事实源（Single Source of Truth）**。  
> ⚠️ **强制规范**：**必须完整包含以下六大核心支柱（缺少任何一项视为不合格交接）**。任何新 AI 接手前必须首先阅读本文件，完成实质工作后必须更新本文件。

---

## 一、项目目标（为什么做 / 终态目标）
- **核心定位与痛点**：
  - 集中管理并维护个人高品质图标资产，解决此前 Loon、网络代理策略组、常用应用及 Web 导航/仪表盘（如 `nav.o-ous.com`、TablissNG、Bonjourr、订阅管家等）图标画风杂乱、活动促销角标污染、上游分散/失效、英文拼音命名不便中文检索以及专属自建站/VPS 图标缺失的问题。
- **长期终态目标**：
  - 构建 100% 本地自托管、风格统一、支持中英双语检索的 **Loon 策略组/节点图标聚合库**（2,784 枚，同时兼供 Clash/Mihomo 策略组原生 `icon:` 直链）；
  - 维护高颜值 512×512 Apple 圆角 **Web 高清图标库**、**Bonjourr 悬浮透标集**、**浮屿自建站圆角标**与**萌趣原创百搭图标包**，并通过自有域名 `https://icons.o-ous.com/`（Cloudflare Anycast 边缘加速，保留 GitHub Pages / jsDelivr 备用）提供无跨域限制的高速直链；
  - 兼顾浮屿全子站共享装饰资源（`fuyu/20261218/*`）的统一自托管与长期稳定扩充管道。

---

## 二、当前状态（做到哪里 / 运行事实）

2027-01-02 · 所有者选定飞白。九站透明导航图放在 icons/feibai-v1，保留原主页金山，另提供六个新透标并更新节点和音乐两枚旧透标。图库标签和触屏图同步。原第三方图标未改。另更新 7 个站点原有的应用图标直链及 WebP 缩略图，不改文件名。恢复可回退此笔提交再经 Actions 发布。

2026-12-30 · 所有者要求撤回四景展示（e0d23fe5）。图库仅还原原入口与配图，不更改图标数据。 新的整页设计只在本地预览，待所有者确认后方可发布。

- **当前阶段**：生产稳定 / 自有域名与全自动部署闭环（Web 主库 **165 枚** + Bonjourr 悬浮透标 **16 枚** = **181 枚**网页库 + **2,784 枚** Loon 聚合库在线可搜可预览 + **27 份**浮屿共享山水资源自托管）
- **当前版本与分支**：分支 `main`，本阶段功能上线提交 `e8b476d`（2026-12-27 回退基线 `4e51763`；前序 12-25 晚功能上线 `0738df3` 回退基线 `c381412`），工作树 clean，与 `origin/main` 同步一致。

### 近期阶段里程碑

#### 2026-12-27 · 新增 2 枚 Clash/Loon 通用专属定制图标（`292e3db` / `e8b476d`，Loon 库扩至 2,784 枚）
- **新增 2 枚 `loon/icons/custom/` 定制图标并登记入 `loon/loon.json`（`2,782 -> 2,784` 枚，`custom/` `5 -> 7` 枚）**：
  1. `loon/icons/custom/homepod-mini.png`（`HomePod-mini-苹果智能音箱`）：首版（`292e3db`）基于苹果官方 HomePod mini 官图去背制作 512×512 透明标；随后按所有者审美要求升级为**亮眼苹果活力橘编织机身版**（`e8b476d`，保留顶部蓝白 Siri 发光玻璃环，`324,965 B`，MD5 `3f61834b84f02c3ef51b1627e2ac5a0e`），供 Clash `🔊 HomePod 音乐` 与 Loon 共享使用；
  2. `loon/icons/custom/cpa-proxy.png`（`ChatGPT-Proxy-ChatGPT反代专线`）：512×512 苹果方圆角，采用 ChatGPT 标志绿底 `#10A37F` + 精准白色 OpenAI 绳结 + 醒目琥珀橙 `⇄` 双向反代角标（24px 小尺寸清晰可辨），供 Clash `🧪 CPA日抛专线` 与 Loon 共享使用。
- **云端与线上实测**：GitHub Actions [`Deploy Icons to Cloudflare Pages` Run `52089121834`](https://github.com/o-ocn/icons/actions/runs/52089121834) 与 [`pages build and deployment` Run `52089120619`](https://github.com/o-ocn/icons/actions/runs/52089120619) 双绿 `completed/success`（0 Tags / 0 Releases）；线上实测 `https://icons.o-ous.com/loon/icons/custom/homepod-mini.png?v=2` MD5 与本地 `3f61834b84f02c3ef51b1627e2ac5a0e` 100% 一致，`cpa-proxy.png` 同步 `HTTP 200` 生效。
- **边界说明**：本次仅增量更新 `loon/icons/custom/` 与 `loon/loon.json`，未改 `index.html` 与 Web 图标库（`index.html` 静态文案仍写 `2,782`，运行时实际从 `loon/loon.json` 动态加载全部 `2,784` 枚，待下次编辑前端时顺手对齐文案）。

#### 2026-12-25（晚）· Web 图标库焕新去活动角标、扩容 61 枚与「双图库大切换」上线（`0738df3`）
- **14 枚现有图标焕新与圆角统一（不断链）**：清除淘宝（去双11）、京东（去11.11）、杉果（去秋季特惠）、巨量引擎（去全新升级横幅）、网易邮箱（去 `AI+`）、支付宝（去 `AI`）、腾讯视频（去此刻好生活）、闪萌（去 `GIF` 角标）全部活动/宣传角标；纠错 `apple.png` 为官方苹果标、`loon.png` 升级 512×512 高清；`vmiss.png`、`taipei101.png`、`cloudflare-sentinel.png` 与 `default-fallback.png` 统一为 512×512 Apple 圆角；按所有者验收要求**保留 `clash.png`、`apple-music.png`、`kimi.png` 原版不动**；列表移除重复的 `googledrive.svg`，磁盘 20 份历史旧文件全部保留不断链；合并规整杂乱分类并刷新/补全 73 份 `data/fuyu-thumbs/*.webp` 缩略图。
- **扩容 61 枚全新图标（网页库扩至 175 枚）**：
  - AI / 开发与云服务（12）：`cloudflare`、`gitlab`、`vercel`、`perplexity`、`cursor`、`huggingface`、`google-cloud`、`vscode`、`chrome`、`edge`、`docker`、`obsidian`；
  - 日常购物 / 生活 / 影音（12）：`pinduoduo`、`xianyu`、`1688`、`meituan`、`amap`、`12306`、`sgcc`、`qq`、`youku`、`mgtv`、`kugou`、`sf-express`；
  - 社区与自托管（8）：`linuxdo`、`nodeseek`、`v2ex`、`navidrome`、`emby`、`jellyfin`、`feishu`、`dingtalk`；
  - 浮屿自建站圆角标（7）：`fuyu-home`、`fuyu-nav`、`fuyu-cook`、`fuyu-sub`、`fuyu-monitor`、`fuyu-rules`、`fuyu-music`；
  - Bonjourr 悬浮透标新增（6）：`bonjourr/gemini`、`bonjourr/claude`、`bonjourr/github`、`bonjourr/youtube`、`bonjourr/bilibili`、`bonjourr/music`；
  - 萌趣原创图标包（16）：12 枚治愈系百搭圆角标 + 4 枚浮屿/常用萌版变体（首页新增「萌趣」「浮屿」快捷页签）。
- **「双图库大切换」与 Loon 2,782 在线可搜可预览（`index.html`）**：首页顶部上线醒目的「网页高清图标库（175 枚）」⇄「Loon 策略与节点库（2,782 枚）」鎏金切换卡片（支持 `#loon` 锚点直达）；切入 Loon 库后顶部展示热气球订阅卡（一键唤醒 Loon 导入 + 复制订阅直链）并按需加载 `loon/loon.json`，提供 8 大子分类（专属定制/国旗/机场/代理工具/国内应用/常用软件/动漫表情/其他）、中英双语实时搜索、120 枚/页分页预览及弹窗 3 源直链复制。
- **云端与线上实测**：GitHub Actions [`Deploy Icons to Cloudflare Pages` Run `51802138727`](https://github.com/o-ocn/icons/actions/runs/51802138727) 与 [`pages build and deployment` Run `51802137167`](https://github.com/o-ocn/icons/actions/runs/51802137167) 双绿 `completed successfully`（0 Tags / 公开 Releases 为空）；线上实测 `https://icons.o-ous.com/` 与 `https://o-ocn.github.io/icons/` 均返回 `HTTP 200` 且新功能与新图标直链已生效。

#### 2026-12-25（日间）· 2,782 枚 Loon 图标切至自有域名、浮屿装饰解耦与安全加固（`e1e80d8` / `aceb3f7` / `1653c55`）
- 将 `loon/loon.json` 全部 **2,782 条**图标直链从 GitHub Raw 全量切至自有域名 `https://icons.o-ous.com/loon/icons/...`，并收纳 27 份 `fuyu/20261218/*` 浮屿共享山水装饰资源入本仓自托管，彻底解除各子站对 `monitor.o-ous.com` 的跨站图片依赖；
- `_headers` 升级分层缓存策略与安全响应头（`/icons/*` 与 `/loon/icons/*` 7 天、`/loon/loon.json` 1 小时、`/fuyu/*` 30 天，避免宽细规则叠加产生重复 `Cache-Control`）；`openloon.html` 改用严格 `new URL()` 校验白名单防开放跳转；接入 `.o-ous.com` `fuyu_theme` 跨子域主题 Cookie 同步；`icons/google-translate.png` 文件名小写归一；新增 `404.html` 与 `robots.txt`；经 DSH 双模型独立复审，云端 Run [`51776007168`](https://github.com/o-ocn/icons/actions/runs/51776007168) 与 [`51776005771`](https://github.com/o-ocn/icons/actions/runs/51776005771) 双绿通过（回退基线 `b770e11`）。

#### 前序里程碑摘要（2026-12-18 ~ 2026-12-24）
- **2026-12-24**：新增 4 枚本地/局域网服务 512×512 苹果圆角图标（`sillytavern.png`、`comfyui.png`、`router.png`、`cardstudio.png`，回退基线 `fa58a26`）。
- **2026-12-23**：新增首批 4 枚 Bonjourr 透明悬浮图标（`icons/bonjourr/{fuyu-home,chatgpt,vps,apps}.png`，回退基线 `b617fe6`）。
- **2026-12-18**：门户 `index.html` 升级为浮屿宣纸/墨玉昼夜主题与分类星环，启用 `data/fuyu-thumbs/*.webp` 网格首览（缺图回退原图，详情直读原图；当时外部引用 `monitor.o-ous.com/fuyu/20261218/` 已于 2026-12-25 迁回本仓自托管替代）。

### 核心组件运行事实
- **自有域名生产网关**：`https://icons.o-ous.com/` 由 Cloudflare Pages + Custom Domain 承载，全局 CORS (`Access-Control-Allow-Origin: *`) 与分层缓存/安全响应头生效；保留 GitHub Pages（`https://o-ocn.github.io/icons/`）作为备用入口。
- **双图库前端 (`index.html`)**：顶部「网页高清图标库（175 枚）」⇄「Loon 策略与节点库（2,782 枚）」醒目切换（支持 `#loon` 直达），支持中英双语实时搜索、分类筛选（含 `萌趣` / `浮屿` / `悬浮透标` 与 Loon 8 大子分类）、4 种预览底色切换、`fuyu_theme` 跨子域日夜同步与 **3 源直链复制**（`自有域名` 推荐首选 / `GitHub` 备用 / `jsDelivr` 备用）。
- **CI/CD 自动部署**：`.github/workflows/deploy-pages.yml` 在 push `main` 命中资源/前端路径时先跑 Python 全量 JSON 与磁盘路径校验，再以 Wrangler Direct Upload 部署 Cloudflare Pages（配置 Fail-Stop 门禁，缺少 Secrets 立即报错中断）。
- **Loon 全量聚合库**：唯一订阅主库 [`loon/loon.json`](loon/loon.json)（2,784 枚，100% 本地自托管且支持中英双语检索），含 7 枚 `loon/icons/custom/` 定制专属图标（`vmiss.png`、`glados.png`、`glados_classic.png`、`suxin.png`、`suxin_dark.png`、`homepod-mini.png`、`cpa-proxy.png`），支持纯净 `.json` 直链导入及 `openloon.html`（原生 `loon://import?iconset=...`）一键唤醒。

---

## 三、已完成事项（哪些已验证 / 成果证据）
- [x] **Loon 上游图标本地化、画风治理与双语化**：聚合 The Magic、ligeicon、彩色静态旗帜、fmz200 四大上游至 `loon/icons/`，国旗统一画风 C、机场统一画风 A，物理精简冗余 210 枚至 2,782 枚，补齐 1,470 项【英文/拼音-中文】双语标签（`VMISS` 保持纯英文），并制作入库 GLaDOS / 素心 / VMISS 5 枚高清定制图标。
- [x] **自有域名加速与 CI/CD 自动部署闭环（2026-10-19）**：上线 `https://icons.o-ous.com/` 与 `.github/workflows/deploy-pages.yml`（Run [`39220136085`](https://github.com/o-ocn/icons/actions/runs/39220136085) 绿灯），废弃已下线的旧 `nsloon.app` 网页跳转协议。
- [x] **`loon/loon.json` 编码坏链修复与多批次 Web 图标扩充（2026-11 ~ 2026-12）**：
  - 2026-11-16：入库 `taipei101.png`；
  - 2026-11-21：修复 `applefitness%252B.png` / `oneplus1%252B.png` 及 6 条中文路径编码，工作流补全 `loon/**` 与 `openloon.html`；
  - 2026-11-30：重绘 9 款垂直论坛/表情站点 512×512 Apple 圆角图（`qianmo`、`soushuba`、`laowang`、`keylol`、`tarkov`、`fabiaoqing`、`dbbqb`、`pkdoutu`、`mengma`）；
  - 2026-12-09：批量入库 33 枚订阅管家及常用服务 512×512 Apple 圆角图（Web 库扩至 107 枚）；
  - 2026-12-23~24：新增首批 4 枚 Bonjourr 透标与 4 枚本地服务圆角标（Web 库扩至 111 + 4）。
- [x] **全子域名协同加固与自托管解耦（2026-12-25 日间，`e1e80d8` / `aceb3f7` / `1653c55`）**：2,782 条 Loon 直链切自有域名、27 份 `fuyu/20261218/*` 入库自托管、分层缓存与 `openloon.html` URL 白名单上线，双流水线 Run `51776007168` / `51776005771` 绿灯。
- [x] **Web 图标库去活动角标焕新、扩容 61 枚与「双图库大切换」（2026-12-25 晚，`0738df3`）**：14 枚焕新/统一方圆角、3 枚按要求保持原版、新增 55 主标 + 6 透标（含 16 萌趣 + 7 浮屿）、刷新 73 张 WebP 缩略图、上线双图库切换与 Loon 2,782 在线浏览检索。
- [x] **新增 2 枚 Clash/Loon 共享专属定制图标（2026-12-27，`292e3db` / `e8b476d`）**：入库 `loon/icons/custom/homepod-mini.png`（亮眼苹果活力橘版 HomePod mini 去背标）与 `loon/icons/custom/cpa-proxy.png`（ChatGPT 绿底 + 琥珀橙 `⇄` 双向反代标），同步登记至 `loon/loon.json`（`2,782 -> 2,784` 枚）；双流水线 Run `52089121834` / `52089120619` 绿灯，线上 MD5 一致并已接入 `o-ocn/clash-verge-private` `v1.0.71–v1.0.72`。

### 实测验证记录与证据位置
- **CI 同款完整性校验（2026-12-25 晚）**：165 枚 Web 主标 + 10 枚 Bonjourr 透标 + 2,782 枚 Loon 图标 + 全部 `data/fuyu-thumbs/*.webp`，`0` 死链、`0` 缺图。
- **本机 Edge 浏览器 E2E 实测（2026-12-25 晚）**：本地多线程 HTTP 服务实测 `index.html` 桌面白昼、桌面夜色、手机端（390×844）排版与交互（网页库 175 枚、萌趣 16 枚、切 Loon 库加载 2,782 枚、搜 `素心` 命中 2 枚、弹窗复制直链 `https://icons.o-ous.com/loon/icons/custom/suxin.png`），结果 `0 console error / 0 pageerror / 0 failed requests`。
- **云端流水线与线上双域名探测（2026-12-25 晚）**：
  - Cloudflare Pages：[`Run 51802138727`](https://github.com/o-ocn/icons/actions/runs/51802138727) → `completed successfully`；
  - GitHub Pages：[`Run 51802137167`](https://github.com/o-ocn/icons/actions/runs/51802137167) → `completed successfully`；
  - 实测 `https://icons.o-ous.com/`（`libswitch=True`, `loon-banner=True`）、`https://o-ocn.github.io/icons/`（`libswitch=True`）、`https://icons.o-ous.com/data/icons.json`（`165` 条）及 `cute-capybara.png` / `fuyu-cook.png` / `bonjourr/gemini.png` / `taobao.png` / `linuxdo.png` 全部 `HTTP 200`。

---

## 四、历史决策（为什么这么做 / 放弃过什么）
### 1. 关键技术与产品决定及原因
- **国旗统一画风 C（扁平正方形贴片）、机场统一画风 A（The Magic 方圆角）** → 视觉统一、质感贴合 iOS 原生。
- **Loon 检索命名采用【原英文/原拼音-中文】共存，`VMISS` 保持纯英文** → 兼顾中英/拼音双语搜索命中率，且遵循所有者对商家名的明确偏好。
- **所有图标与浮屿装饰资源 100% 本地自托管，首选 `icons.o-ous.com` 自有域名直链** → 摆脱第三方图床删库/阻断/跨站耦合，由 Cloudflare Anycast 提供稳定高速分发，同时保留 GitHub Pages / jsDelivr 备用。
- **Direct Upload 模式由 GitHub Actions 驱动 Cloudflare Pages 部署** → 能在部署前执行 CI JSON/路径校验与 Fail-Stop 门禁，轻量可控。
- **2026-12-25 晚焕新坚持“不断链 + 按验收定版”**：
  - `clash.png`、`apple-music.png`、`kimi.png` 经所有者预览对比后明确保持原版不动；
  - 列表中去重移除 `googledrive.svg`，但物理保留磁盘上 20 个未登记旧文件（`.svg`/`.ico`/`googleTranslate.png` 等），避免外部旧书签或脚本出现 404。
- **2026-12-25 晚采用「双图库大切换 + Loon 按需加载分页」**：旧版单行 `.loonbar` 过于隐蔽且网页无法看图；改为顶部双卡片切换后一眼可见，平时停在网页库不拉取 `loon.json`（零首屏额外流量），切入 Loon 后按需加载并以 120 枚/页流畅展示。

### 2. 已尝试但已放弃的方案（★ 严禁后续 AI 重复踩坑）
- **放弃方案 1：使用 `https://www.nsloon.app/openloon/import?iconset=...` 网页唤醒协议**
  - *原因*：该官方跳转页面已全面下线，点击或误粘贴进 Loon 订阅框必报 404；后续一律使用 `openloon.html`（原生 `loon://import?iconset=...`）或纯净 `.json` 直链。
- **放弃方案 2：用纯中文单方面替换 Loon 图标的英文/拼音名**
  - *原因*：会导致按拼音/英文（如 `youku`、`usa`）搜不到，必须坚持【原英文/原拼音-中文】双语共存。

---

## 五、未完成事项（Bug / 风险 / 待确认）
### 1. 已知缺陷与技术债 (Known Issues)
- 暂无阻塞性 Bug；全量 Web 图标、透标与 Loon 图标均已通过校验与双端线上探测。
- 磁盘 `icons/` 下存在 20 个未在 `data/icons.json` 登记的历史旧文件（为防外部旧书签断链刻意保留，非异常）。
- `index.html` 静态展示文案（如顶部角标与搜索占位符）仍写 `2,782`（2026-12-27 仅增量更新 `loon/loon.json` 至 `2,784` 枚，运行时搜索/渲染已自动读取全部 `2,784` 枚，下次修改前端时顺手同步文案即可）；另 `homepod-mini.png` 为 3D 官图精细去背（`324 KB`），大于常规矢量标 `<30 KB` 建议，在 7 天 CDN 缓存下用于 Clash/Loon 图标无异常。

### 2. 待确认与留待下一阶段事项 (Open Questions)
- [ ] **[待核实]** 在真实 iPhone Loon 中刷新/导入自有域名 `https://icons.o-ous.com/loon/loon.json`（2,782 条直链）与 `openloon.html` 一键唤醒体验；
- [ ] **[待核实]** 所有者在真实桌面与手机端亲自浏览新版 `https://icons.o-ous.com/`：核验双图库切换（含 `#loon` 直达）、萌趣/浮屿/悬浮透标筛选、Loon 2,782 搜索浏览手感及跨子站 `fuyu_theme` 昼夜同步；
- [ ] **[待核实]** GitHub Releases 私有草稿检查：本次以公开页核实无公开 Releases（0 Tags），本机当时无已登录 `gh` CLI，未对私有草稿态做鉴权查询；
- [ ] **[下一阶段按需]** Loon 2,782 聚合库本次明确未排查替换，后续若在手机 Loon 或网页 Loon 视图中发现带活动角标/过期图标，或想继续扩充萌趣/常用站点图标，再按需增补微调。

### 3. 边界约束与潜在风险
- `_headers` 修改时严禁让宽规则与细规则叠加产出重复 `Cache-Control`（参考 `aceb3f7` 修复教训）；
- `fuyu/20261218/*` 已被多个浮屿子域名引用，禁止擅自删改路径；
- 磁盘上 20 个未登记旧文件在所有者明确同意“彻底清理”前禁止物理删除，防止既有书签 404。

---

## 六、下一步计划（从哪里继续 / 具体恢复办法）
1. **恢复起点与具体恢复办法**：
   - **撤回本次（2026-12-27）2 枚定制图标（`homepod-mini.png` / `cpa-proxy.png`）**：回退基线提交为 `4e51763`。完整撤回请执行 `git revert e8b476d 292e3db` 并推送 `origin/main`（如 `o-ocn/clash-verge-private` 仍在引用，需同步回退或替换对应策略组 `icon:`）；若仅需将 HomePod mini 还原回初版灰白色官图，执行 `git checkout 292e3db -- loon/icons/custom/homepod-mini.png` 后提交推送。
   - **撤回前序（2026-12-25 晚）图标焕新、61 枚扩容与双图库切换**：回退基线提交为 `c381412`。完整回退请执行 `git revert 0738df3`（如已含后续收尾文档提交，按逆序一并 `git revert`）并推送 `origin/main`，GitHub Actions 将自动重新发布 Cloudflare Pages；若仅需还原某几枚被替换的旧图标，执行 `git checkout c381412 -- icons/<文件名> data/fuyu-thumbs/<文件名>.webp` 后提交推送即可。
   - **撤回前序（2026-12-25 日间）自托管与安全加固改造**：回退基线提交为 `b770e11`；需按逆序执行 `git revert 1653c55 aceb3f7 e1e80d8` 并同步回退引用 `icons.o-ous.com/fuyu/20261218/` 的其他子站门户。
2. **标准 Web 新图标增补流程**：
   - 将 512×512 透明圆角 PNG 放入 `icons/`（透标放 `icons/bonjourr/`）；
   - 生成 144×144 缩略图至 `data/fuyu-thumbs/<filename>.webp`；
   - 在 `data/icons.json` 追加条目（透标同步更新 `index.html` 内 `bonjourr` 数组），并同步刷新 `index.html` 的 `fallback`；
   - 本地跑完 CI 同款 JSON/路径校验后 `git commit && git push origin main`，核验 GitHub Actions `Deploy Icons to Cloudflare Pages` 绿灯与线上 `HTTP 200`。
3. **Loon 专属图标维护流程**：将 512×512 透明 PNG（建议 <30KB）放入 `loon/icons/custom/`，在 `loon/loon.json` 中登记【原名-中文】（VPS 商家名保留纯英文）并使用 `https://icons.o-ous.com/loon/icons/...` 直链，推送后核验云端流水线与线上访问。

---

## 附录：工程资产与安全规范
### 1. 关键文件与配置清单
| 路径 | 宿主 / 仓库 | 用途说明 |
| :--- | :---: | :--- |
| `icons/` | 独立仓 `icons` | Web 主图标目录（165 枚已登记 + 20 份防断链保留旧文件） |
| `icons/bonjourr/` | 独立仓 `icons` | Bonjourr 透明悬浮透标集（10 枚） |
| `data/icons.json` | 独立仓 `icons` | Web 主图标元数据索引（165 条） |
| `data/fuyu-thumbs/` | 独立仓 `icons` | 144×144 WebP 网格首览缩略图（缺图自动回退原图） |
| `fuyu/20261218/` | 独立仓 `icons` | 浮屿全子站共享山水装饰资源（27 份，禁止擅改路径） |
| `index.html` | 独立仓 `icons` | 生产双图库前端（网页高清库 175 枚 ⇄ Loon 2,782 聚合库） |
| `openloon.html` | 独立仓 `icons` | iOS Loon 一键唤醒中转页（严格 `URL` 白名单校验） |
| `_headers` / `404.html` / `robots.txt` | 独立仓 `icons` | Cloudflare Pages 分层缓存、安全响应头、自定义 404 与抓取规则 |
| `.github/workflows/deploy-pages.yml` | 独立仓 `icons` | CI 路径校验 + Wrangler Direct Upload 自动部署（Fail-Stop） |
| `loon/loon.json` & `loon/icons/` | 独立仓 `icons` | Loon 全量聚合主库（2,784 枚，含 `custom/` 7 枚专属定制标） |
| `README.md` / `PROJECT_STATE.md` / `AI_HUB_SYNC.md` | 独立仓 `icons` | 仓库说明、唯一事实源状态档案与 Hub 同步单 |

### 2. 安全与凭据管理
- 本项目为公开纯静态资源仓库，**代码与文档中绝无任何 Secret、Token 或认证密钥**；
- 部署所需的 `CLOUDFLARE_API_TOKEN` 与 `CLOUDFLARE_ACCOUNT_ID` 仅加密保存在 GitHub Actions Secrets 中，权限仅限 `Pages: Edit`，禁止在任何公开文件、提交或日志中回显。
