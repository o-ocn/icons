# Icons 图标库项目状态档案 (PROJECT_STATE.md)

> 📌 **单一事实源声明**：本项目采用本文件作为项目当前状态的**唯一事实源（Single Source of Truth）**。  
> ⚠️ **强制规范**：**必须完整包含以下六大核心支柱（缺少任何一项视为不合格交接）**。任何新 AI 接手前必须首先阅读本文件，完成实质工作后必须更新本文件。

---

## 一、项目目标（为什么做 / 终态目标）
- **核心定位与痛点**：
  - 集中管理并维护个人高品质图标资产，解决此前 Loon、网络代理策略组、常用应用及 Web 仪表盘（如 TablissNG）图标画风杂乱、上游分散、部分上游原图失效、英文/拼音命名导致中文检索困难以及专属 VPS/服务图标缺失的问题。
- **长期终态目标**：
  - 构建 100% 本地自托管、风格统一、支持中英双语检索的 Loon 策略组/节点图标聚合库与分类分库；
  - 同时为各类个人 Web 仪表盘与应用提供高速可靠的 GitHub / jsDelivr CDN 高清图标直链；
  - 维护长期稳定的定制图标扩充管道（如 `loon/icons/custom/`）。

---

## 二、当前状态（做到哪里 / 运行事实）

### 2026-12-25（晚）· Web 图标库焕新去活动角标、扩容 61 枚与「双图库大切换」上线

- **14 枚现有图标焕新与圆角统一（不断链）**：清除淘宝（去双11）、京东（去11.11）、杉果（去秋季特惠）、巨量引擎（去全新升级横幅）、网易邮箱（去 `AI+`）、支付宝（去 `AI`）、腾讯视频（去此刻好生活）、闪萌（去 `GIF` 角标）全部活动/宣传角标；纠错 `apple.png` 为官方苹果标、`loon.png` 升级 512×512 高清；`vmiss.png`、`taipei101.png`、`cloudflare-sentinel.png` 与 `default-fallback.png` 统一为 512×512 Apple 圆角（`clash.png`、`apple-music.png`、`kimi.png` 按所有者决定保留原版）；移除列表中重复的 `googledrive.svg` 并保留磁盘 20 份历史旧文件不断链；规整分类并刷新/补全 73 份 `data/fuyu-thumbs/*.webp` 缩略图。
- **扩容 61 枚全新图标（Web 主库 165 枚 + Bonjourr 透标 10 枚 = 175 枚）**：
  - AI / 开发与云服务（12）：`cloudflare`、`gitlab`、`vercel`、`perplexity`、`cursor`、`huggingface`、`google-cloud`、`vscode`、`chrome`、`edge`、`docker`、`obsidian`；
  - 日常购物 / 生活 / 影音（12）：`pinduoduo`、`xianyu`、`1688`、`meituan`、`amap`、`12306`、`sgcc`、`qq`、`youku`、`mgtv`、`kugou`、`sf-express`；
  - 社区与自托管（8）：`linuxdo`、`nodeseek`、`v2ex`、`navidrome`、`emby`、`jellyfin`、`feishu`、`dingtalk`；
  - 浮屿自建站圆角标（7）：`fuyu-home`、`fuyu-nav`、`fuyu-cook`、`fuyu-sub`、`fuyu-monitor`、`fuyu-rules`、`fuyu-music`；
  - Bonjourr 悬浮透标新增（6）：`bonjourr/gemini`、`bonjourr/claude`、`bonjourr/github`、`bonjourr/youtube`、`bonjourr/bilibili`、`bonjourr/music`；
  - 萌趣原创图标包（16）：12 枚治愈系百搭圆角标 + 4 枚浮屿/常用萌版变体（单设「萌趣」快捷页签）。
- **「双图库大切换」与 Loon 2,782 在线可搜可预览 (`index.html`)**：首页顶部新增醒目的「网页高清图标库（175 枚）」⇄「Loon 策略与节点库（2,782 枚）」鎏金双切换卡片（支持 `#loon` 锚点直达）；切入 Loon 库后展示醒目订阅横幅卡（一键唤醒导入 + 复制直链）并按需加载 `loon/loon.json`，提供 8 大子分类（专属定制/国旗/机场/代理工具/国内应用/常用软件/动漫表情/其他）、中英双语实时搜索、120 枚/页流畅分页及详情弹窗 3 源直链复制；回退基线提交 `c381412`。

### 2026-12-25 · 2,782 枚 Loon 图标全量切至自有域名、浮屿装饰解耦、分层缓存与安全加固（`e1e80d8` / `aceb3f7` / `1653c55`）

- 将 `loon/loon.json` 全部 **2,782 条**图标直链从 GitHub Raw 全量切至自有域名 `https://icons.o-ous.com/loon/icons/...`，并补充 27 份 `fuyu/20261218/*` 浮屿共享山水装饰资源入本仓自托管，使 `icons`、`loon.rules`、`clash.rules`、`rules`、`nav`、`monitor` 彻底解除对 `monitor.o-ous.com` 的跨站图片依赖；
- `_headers` 升级分层缓存策略与安全响应头：`/icons/*` 与 `/loon/icons/*` 强缓存 7 天、`/loon/loon.json` 缓存 1 小时（避免与 `/loon/*` 产生重复 `Cache-Control`）、`/fuyu/*` 缓存 30 天，全站补齐 `X-Content-Type-Options` / `Referrer-Policy` / `Permissions-Policy`；
- `openloon.html` 改用严格 `new URL()` 校验白名单（仅允许 `https://icons.o-ous.com` 等受信主机的合法 `.json` 路径，防开放跳转与注入）；`index.html` 新增 `bonjourr` 分类页签与 `.o-ous.com` `fuyu_theme` 跨子域主题 Cookie 同步；`icons/google-translate.png` 文件名小写归一；新增自定义 `404.html` 与 `robots.txt`；工作流触发器补齐 `fuyu/**` 与 `404.html`/`robots.txt`。
- 经 DSH 双模型（`6.3a` + `Kimi`）独立复审，云端 GitHub Actions [`Deploy Icons to Cloudflare Pages` Run `51776007168`](https://github.com/o-ocn/icons/actions/runs/51776007168) 与 [`pages build and deployment` Run `51776005771`](https://github.com/o-ocn/icons/actions/runs/51776005771) 均 `completed/success`（0 草稿 Releases）；回退基线提交 `b770e11`。

### 2026-12-24 · 新增 4 枚本地与局域网服务 512×512 苹果圆角图标 (`icons/`)

新增 4 枚 512×512 Apple 连续平滑圆角透明底 PNG 至 `icons/`（`sillytavern.png`、`comfyui.png`、`router.png`、`cardstudio.png`）并登记至 `data/icons.json`（Web 图标库扩充至 **111 枚**），供浮屿启动台 `apps.html` 本地服务分组稳定加载高清自托管图标（避免 HTTPS 页面访问内网 HTTP 图标被拦截）。回退基线提交 `fa58a26`。

### 2026-12-23 · 新增 Bonjourr 透明悬浮图标集 (`icons/bonjourr/`)

新增 4 枚 512×512 透明底悬浮 PNG 图标至 `icons/bonjourr/`（`fuyu-home.png` 浮屿 `v1/avatar` 精绘流金透标、`chatgpt.png` 翡翠绿透标、`vps.png` 亮青脉冲透标、`apps.png` 雾霾灰蓝+淡金星极简四格透标），专供 Edge 新标签页 Bonjourr 单排常用快捷方式直链调用（`https://icons.o-ous.com/icons/bonjourr/<name>.png`）。不改动既有 `icons/*.png`、`data/icons.json` 与 `loon/loon.json`（回退基线提交 `b617fe6`）。发布走既有 `main` 分支自动工作流，线上结果以工作流与自有域名实测 HTTP 200 为准。

### 2026-12-18 · 门户界面更新

更新 index.html 的浮屿主题、搜索预览与分类星环。以 data/icons.json 为在线目录，保留三种复制来源，原始图标和 Loon 图标数据未改。data/fuyu-thumbs 只供网格首览，缺图回退到原图，详情直接读原图。当时山水素材取自 monitor.o-ous.com/fuyu/20261218/（已于 2026-12-25 迁至本仓自托管 `https://icons.o-ous.com/fuyu/20261218/` 彻底解耦）。发布走既有 main 自动工作流，回退可恢复 d9622f1 的 index.html 并重新验证。
本地验证覆盖桌面和手机模拟、昼夜和主要交互，线上结果以对应工作流和正式域名为准。

- **当前阶段**：生产稳定 / 自有域名与全自动部署已全面闭环（2026-12-25 晚：Web 主库 165 枚 + Bonjourr 透标 10 枚 = 175 枚 + Loon 聚合库 2,782 枚在线可搜可预览 + 27 份浮屿共享山水资源自托管）
- **当前版本与分支**：分支 `main`，远端同步状态零差异（与 `origin/main` 一致，工作树 clean）
- **核心组件运行事实**：
  - **自有域名生产网关**：`https://icons.o-ous.com/` 已正式上线，由 Cloudflare Pages + Worker Custom Domain 承载，Google Trust Services 专属边缘 SSL 证书，全站启用全局 CORS (`Access-Control-Allow-Origin: *`) 与分层缓存（`/icons/*`、`/loon/icons/*` 7 天，`/loon/loon.json` 1 小时，`/fuyu/*` 30 天）及安全响应头；同时按 `README.md` 保留 GitHub Pages (`https://o-ocn.github.io/icons/`) 作为备用入口；
  - **Web 图库交互事实**：`index.html` 部署至生产环境，支持中英文即时搜索、分类过滤（含 `bonjourr` 透标分类）、PNG 实时预览、跨子域 `fuyu_theme` 昼夜同步与醒目的 **3 按钮直链体系**（首选 `⭐ 复制自有直链 (推荐)`、次选 `🐙 GitHub 备用`、辅助 `⚡ jsDelivr 备用`）；
  - **CI/CD 全自动化闭环事实**：`.github/workflows/deploy-pages.yml`，在 push main 时监测 `icons/**`、`data/**`、`loon/**`、`fuyu/**`、`index.html`、`openloon.html`、`404.html`、`robots.txt`、`_headers` 自动通过 Wrangler Direct Upload 部署生产 Pages；已配置 Fail-Stop 门禁与加密 GitHub Secrets（`CLOUDFLARE_API_TOKEN` 与 `CLOUDFLARE_ACCOUNT_ID`）；
  - **精选图标资产**：物理本地库收录 **2,782+ 个精选图标**，涵盖国家地区旗帜、主流代理软件、数百家机场/服务商、常用国内与国际应用、表情包/动漫、游戏及地标，并补充了 `loon.png`、`clash.png` 与 `icons.svg`；
  - **个人定制专属图标**：已入库高清 512×512 PNG，保存在 `loon/icons/custom/`：
    - [`vmiss.png`](loon/icons/custom/vmiss.png)（VMISS 官方透明 Logo）
    - [`glados.png`](loon/icons/custom/glados.png)（GLaDOS 官方后台 PWA 钛黑翠绿雷达图标）
    - [`glados_classic.png`](loon/icons/custom/glados_classic.png)（GLaDOS 经典蓝云声波白底方圆角图标）
    - [`suxin.png`](loon/icons/custom/suxin.png)（素心 Network 官方白底方圆角绅士西装图标）
    - [`suxin_dark.png`](loon/icons/custom/suxin_dark.png)（素心 Network 黑曜石深色绅士西装图标）
  - **Loon 订阅文件**：专注于维护个人唯一的全量精选聚合主库：
    - 全量聚合库：[`loon/loon.json`](loon/loon.json)（2,782 图标，100% 格式合法且支持中英双语检索）
  - **导入协议支持**：支持纯净直链手动导入及 iOS Safari 原生 `loon://import?iconset=...` URL Scheme 一键唤醒导入。

---

## 三、已完成事项（哪些已验证 / 成果证据）
- [x] **上游图标同步与本地化沉淀**：从 The Magic、离歌图标包（ligeicon）、彩色静态旗帜、fmz200 四大上游拉取完整物理图标资产，100% 保存在本地 `loon/icons/` 仓库中，摆脱对第三方图床可用性的依赖；
- [x] **个人定制服务图标入库**：处理官方高清 512×512 透明背景 PNG，以规范纯英文 `VMISS` 注册至全量主库；
- [x] **机场高清专属图标制作与入库 (GLaDOS & 素心)**：
  - **GLaDOS (`glados.cloud`)**：提取官方控制台 PWA 矢量资产与经典品牌形象，生成 512×512 高清 Squircle 图标（包含官方钛黑翠绿雷达版 `glados.png` 与经典蓝云声波版 `glados_classic.png`，替换并升级原低清 144×144 模糊版本）；
  - **素心 Network (`suxins.life`)**：提取官方矢量品牌 Logo（绅士西装双排扣线条），生成 512×512 高清 Squircle 图标（包含 The Magic 画风 A 白底方圆角 `suxin.png` 与黑曜石深色版 `suxin_dark.png`）；
  - 单个图标体积精细控制在 18~21KB，完全符合秒开与高分屏 Retina 渲染规范；
  - 在 `loon/loon.json` 中以【原英文-中文】双语规范完成注册（`GLaDOS-GLaDOS机场`、`GLaDOS-Classic-GLaDOS经典蓝云`、`SuXin-素心`、`SuXin-Dark-素心暗黑`）；
- [x] **风格画风治理与去重精简**：
  - 国旗统一采用**画风 C（扁平正方形彩色贴片）**，剔除 `ligeicon/01Country` 中画风杂乱的 75 个散装国旗；
  - 机场统一采用**画风 A（The Magic 原版方圆角 App Store 官方质感）**，剔除 `ligeicon/06jichang` 中 27 个手绘冲突版本，并剔除 `fmz200/Twoandz9` 中 91 个完全复制 The Magic 的冗余副本；
  - 清理主流应用冗余变体（16 个 Swiftgram 数字变体、旧版低清 VMISS、数字占位图）；
  - 累计物理删除冗余图标 **210 个**，全库精炼至 **2,782 个精选图标**；
- [x] **全量中英双语检索补齐**：
  - 针对国内应用拼音（如 `youkushipin-优酷视频`、`aiqiyi-爱奇艺`、`baidunetdisk-百度网盘`、`meituan-美团` 等）、策略组通用图标（如 `chaxun-查询`、`liuliang-流量`、`jichang-机场` 等）、各大机场服务（如 `Shutiao-薯条`、`Mojie-魔戒`、`Flowercloud-花云`、`Ytoo-歪兔`、`Naiyou-奶昔` 等）、代理核心及国际常用应用，全量补齐 **1,470 个**【原英文/原拼音-中文】双语标签；
  - 动漫/表情包全量统一增加中文前缀（如 `Doraemon-哆啦A梦`、`Shin-chan-蜡笔小新`、`Pokemon-宝可梦`、`Menhera-表情包`）；
  - 严格保持 `VMISS` 纯英文不加中文后缀；
- [x] **404 导入问题排查与修复**：彻底废弃已失效的 `https://www.nsloon.app/openloon/...` 协议，更新为原生 URL Scheme 与纯净 `.json` 直链；
- [x] **使用文档完善**：更新 [`README.md`](README.md)，提供一键导入唤醒链接、手动订阅地址及规范说明；
- [x] **`icons.o-ous.com` 自有域名直链优先化与 3 按钮直链体系落地 (2026-10-19)**：
  - 将 `icons.o-ous.com` 升级为图库首选直链，界面醒目提供高亮推荐复制按钮 `⭐ 复制自有直链 (推荐)`，并保留 `🐙 GitHub 备用` 与 `⚡ jsDelivr 备用` 辅助按钮；
  - 补充 `loon.png`、`clash.png` 与 `icons.svg` 资产并在 `data/icons.json` 与 `README.md` 中建档；
  - 经 Headless Chrome 无头浏览器实测渲染验证（`icons_gallery_new.png`），搜索、分类、预览与直链复制功能 100% 正常；
- [x] **GitHub Actions → Cloudflare Pages 自动部署与 Fail-Stop 闭环 (2026-10-19)**：
  - 编写 `.github/workflows/deploy-pages.yml`（提交 `1b43546`），在 push main（监测 `icons/**`、`data/**`、`index.html`、`_headers`）时自动部署；
  - 修复此前缺少凭据伪装成功的假绿缺陷，实施 fail-stop 门禁（缺少凭据立即 `exit 1` 中断）；
  - 成功注入 LibSodium 加密 GitHub Secrets（`CLOUDFLARE_API_TOKEN` 与 `CLOUDFLARE_ACCOUNT_ID`），真实 Actions 运行 [Run 39220136085](https://github.com/o-ocn/icons/actions/runs/39220136085) 绿色成功；
  - Cloudflare Pages 自动生成部署记录 `f867e3b5`（`2026-10-19T08:04:31Z`），端到端实测 HTTP/2 200 验证通过。
- [x] **Taipei101 品牌图标入库 (2026-11-16)**：新增并精修 `icons/taipei101.png` 双色圆形徽标，同步登记至 `data/icons.json`（提交 `0edb17a`、`eac6fe3`）。
- [x] **`loon/loon.json` 编码坏链修复与 Pages 触发覆盖补全 (2026-11-21)**：
  - 修复 `applefitness+-苹果健身` 与 `oneplus1+-一加手机` 两条因文件名含字面 `%2B` 导致的 404 坏链（URL 编码为 `%252B`），并对清单内 6 条含中文 `_副本` 的路径统一百分号编码；全量 2,782 条路径 100% 通过磁盘文件存在性与纯 ASCII URI 校验，实际 HTTP GET 实测两条目标链接均返回 `200 image/png` 且 PNG 魔数合法；
  - 为 `.github/workflows/deploy-pages.yml` 补全 `loon/**` 与 `openloon.html` 触发路径，按 `README.md` 保留 GitHub Pages 备用入口。
- [x] **TablissNG 9 款垂直/论坛/表情站点 512×512 Apple 圆角图标重绘与自托管补齐 (2026-11-30)**：
  - 将原先依赖外链、低清 `.ico`、横版带字图或通用兜底图的 9 款站点（`qianmo`、`soushuba`、`laowang`、`keylol`、`tarkov`、`fabiaoqing`、`dbbqb`、`pkdoutu`、`mengma`）全部重绘/重制为 512×512 Apple 连续平滑圆角透明底 PNG 入库 `icons/`，并同步更新/登记至 `data/icons.json`（74 项 Web 图标与 2,782 项 Loon 图标全量通过 CI 同款路径与 JSON 校验）。
- [x] **2026-12-25 全子域名协同第 2 批改造（提交 `e1e80d8` / `aceb3f7` / `1653c55`）**：
  - 2,782 条 `loon/loon.json` 图标直链全量切换为自有域名 `https://icons.o-ous.com/loon/icons/...`，27 份 `fuyu/20261218/*` 装饰资源收归本仓自托管，彻底消除各子站对 `monitor.o-ous.com` 的跨站资产耦合；
  - 完善 `_headers` 分层缓存与安全头（修正 `/loon/loon.json` 重复 `Cache-Control`），`openloon.html` 改用严格 `URL` 解析器白名单校验，`index.html` 新增 `bonjourr` 分类与 `.o-ous.com` `fuyu_theme` Cookie 同步，补齐 `404.html`、`robots.txt` 与 `google-translate.png` 小写规范；
  - 云端验证：GitHub Actions Run `51776007168`（Cloudflare Pages）与 Run `51776005771`（GitHub Pages）双绿通过，`icons.o-ous.com` 实测 `HTTP 200`、分层缓存头与 `404.html`/`robots.txt` 全部生效。
  - 结合云端订阅管家（`https://sub.o-ous.com`）与日常高频使用场景，通过苹果 App Store 官方接口提取并统一套用 512×512 Apple 连续平滑圆角透明蒙版，批量入库 **33 枚**高清 PNG 至 `icons/` 并登记至 `data/icons.json`（Web 图标由 74 枚扩充至 **107 枚**）：覆盖剩余全部订阅（`youtube-music`、`microsoft-365`、`1password`、`icloud`、`one-nz`、`china-telecom`、`china-unicom`、`china-mobile`、`ninebot`、`cmb-life`、`cmb`）以及常见影音/支付/工具/游戏/开发服务（`apple`、`apple-music`、`spotify`、`netflix`、`telegram`、`paypal`、`alipay`、`wechat`、`squarespace`、`steam`、`playstation`、`nintendo`、`dropbox`、`bitwarden`、`tailscale`、`duolingo`、`figma`、`canva`、`iqiyi`、`tencent-video`、`qq-music`、`netease-music`）；全量 107 项 Web 图标与 2,782 项 Loon 图标 100% 通过 CI 同款 JSON 与磁盘路径校验（`MISSING=0`）。

### 实测验证记录
- **Python JSON 语法与全量路径校验**：`loon/loon.json` 2,782 项 100% 语法合法、纯 ASCII URI 且与本地物理文件一一对应（0 死链）；
- **HTTP GET 实测（2026-11-21）**：`applefitness%252B.png`（16,825 B）与 `oneplus1%252B.png`（8,264 B）均返回 `HTTP 200 image/png` 且 PNG 魔数校验通过；
- **端到端 HTTP/2 探测**：`https://icons.o-ous.com/` 返回 200 OK，PNG/SVG 图标资源直链全部正常，CORS 正常；
- **Git 远端验证**：所有变更均已推送至 GitHub `origin/main`，Commit 记录完整，工作区保持 clean。

---

## 四、历史决策（为什么这么做 / 放弃过什么）
### 1. 关键技术决定与原因
- **国旗画风选定画风 C（扁平正方形贴片）** -> **原因**：色彩规范统一、视觉质感整齐，最适合代理工具中的节点标识；
- **机场画风选定画风 A（The Magic 方圆角）** -> **原因**：符合 iOS App Store 官方圆角质感，图标精致度最高，符合用户审美偏好；
- **检索命名采用【原英文/原拼音-中文】共存** -> **原因**：若直接用中文替换原英文，用户用拼音或习惯的英文关键字将无法搜出图标；双语共存（如 `youkushipin-优酷视频`、`US-美国`）确保中英文均能精准命中；
- **VMISS 保持纯英文** -> **原因**：系用户 VPS 商家名，用户明确要求不需要中文后缀；
- **本地化物理存储所有上游图标** -> **原因**：避免上游仓库删库、重命名或网络阻断导致用户本地 Loon 图标大面积失效或 404；
- **404 导入采用原生 Scheme 与纯净直链** -> **原因**：旧版 `nsloon.app` 网页跳转中间件已失效，Loon 原生已支持 `loon://import?iconset=<URL>` 以及直接在输入框粘贴 `.json` 直链；
- **自有域名 `icons.o-ous.com` 作为图标库首选 CDN 直链** -> **原因**：此前依赖 GitHub Raw 或 jsDelivr，国内访问经常受到阻断、污染或延迟较高；自有域名经 Cloudflare Anycast 全球边缘缓存加速，具有最稳定的访问性能与品牌一致性；
- **采用 Direct Upload 模式由 GitHub Actions 驱动 Pages 部署** -> **原因**：Pages 直连 Git 仓库在单仓库多目录或需要前置条件判断时灵活性不足；通过 GitHub Actions 在推送 main 时调用 `wrangler pages deploy` 最为轻量、可控，并能与 CI 门禁紧密结合。

### 2. 已尝试但已放弃的方案（★ 严禁后续 AI 重复踩坑）
- **放弃方案 1：使用 `https://www.nsloon.app/openloon/import?iconset=...` 网页唤醒协议**
  - *尝试背景*：早期 Loon 社区常用的网页一键导入跳转链接。
  - *失败/放弃原因*：该官方跳转页面已全面下线，点击必报网页 404；若将该完整 URL 误粘贴进 Loon 的图标订阅框，Loon 同样解析失败报 404。后续一律使用原生 Scheme 或纯净 `.json` 直链。
- **放弃方案 2：直接用中文单方面替换英文/拼音文件名作为 Name**
  - *尝试背景*：初版设想将所有英文国旗与拼音应用替换为纯中文。
  - *失败/放弃原因*：用户反馈使用拼音（如搜 `youku`）或英文（如搜 `usa`）时会完全搜索不到，必须严格采用【原英文/原拼音-中文】双语共存格式。

---

## 五、未完成事项（Bug / 风险 / 待确认）
### 1. 已知缺陷与技术债 (Known Issues)
- 暂无阻塞性 Bug。所有 5 套订阅文件格式均已实测通过。

### 2. 待确认与排查事项 (Open Questions)
- [ ] **[待核实]** 在真实 iPhone Loon 中刷新/导入自有域名 `https://icons.o-ous.com/loon/loon.json`（2,782 条直链）与 `openloon.html` 一键唤醒体验；
- [ ] **[待核实]** 桌面与手机真机浏览 `https://icons.o-ous.com/` 的 `bonjourr` 分类筛选及与主站/其他子站的 `fuyu_theme` 跨站主题同步手感；
- [ ] 后续若遇到生僻应用或私有机场需要定制调整中文译名，按需增补。

### 3. 边界约束与潜在风险
- 首选图标直链与 `loon/loon.json` 2,782 条图标已于 2026-12-25 切换至自有域名 `https://icons.o-ous.com/`（Cloudflare Anycast 边缘加速），GitHub Raw (`raw.githubusercontent.com`) 与 GitHub Pages (`o-ocn.github.io`) 仅作备用入口；`_headers` 路径规则修改时需注意避免宽规则与细规则叠加产出重复 `Cache-Control`；`fuyu/20261218/*` 已被多个子域名引用，禁止擅自删改路径。

---

## 六、下一步计划（从哪里继续 / 具体工作）
1. **恢复与回退基线（2026-12-25 改造）**：本次第 2 批改造前基线提交为 `b770e11`；如需回退，按逆序执行 `git revert 1653c55 aceb3f7 e1e80d8` 并推送 `main`（注意同步回退引用 `icons.o-ous.com/fuyu/20261218/` 的子域名门户），自动触发 Pages 部署；
2. **全自动新图标增补极简流程**：
   - 将 512×512 透明 PNG 放入 `icons/` 目录（如 `icons/example.png`）；
   - 在 `data/icons.json` 中追加对应图标元数据条目（name / tags / category）；
   - 执行 `git commit` 并 `git push origin main`；
   - **GitHub Actions 自动触发 `deploy-pages.yml`，15 秒内自动发布到 Cloudflare Pages，`https://icons.o-ous.com/` 立即获得最新图标与复制直链**；
2. **Loon 专属分类维护**：若涉及 Loon 专属定制图标，同步将处理好的 512×512 透明 PNG 放入 `loon/icons/custom/`，在 `loon/loon.json` 中登记【原名-中文】（VPS 商家名依指令保留纯英文），提交并推送；
3. **保持工作区 clean**：日常维护不增加冗余文档，以本文件与实际资产为唯一事实源。

---

## 附录：工程资产与安全规范
### 1. 关键文件与配置清单
| 路径 | 宿主 / 仓库 | 用途说明 |
| :--- | :---: | :--- |
| `icons/` | 独立仓 `icons` | 核心图标文件目录（全量小写化资产） |
| `data/icons.json` | 独立仓 `icons` | Web 图库图标元数据索引 |
| `index.html` | 独立仓 `icons` | 生产 Web 图库前端（3 按钮直链交互体系） |
| `.github/workflows/deploy-pages.yml` | 独立仓 `icons` | GitHub Actions → Cloudflare Pages 自动部署工作流（含 fail-stop 门禁） |
| `loon/loon.json` | 独立仓 `icons` | Loon 全量聚合主库（2,782 图标，双语检索） |
| `loon/icons/custom/` | 独立仓 `icons` | 个人定制服务与机场专属高清图标（512×512 透明 PNG） |
| `README.md` | 独立仓 `icons` | 仓库对外说明、使用指引与一键唤醒链接 |

### 2. 安全与凭据管理
- 本项目为公开纯静态资源仓库，**代码与文档中绝无任何 Secret、Token 或认证密钥**；
- 部署所需的 `CLOUDFLARE_API_TOKEN` 与 `CLOUDFLARE_ACCOUNT_ID` 仅加密保存在 GitHub Actions Secrets 中，权限仅限 `Pages: Edit`，禁止在任何公开文件、提交或日志中回显。

