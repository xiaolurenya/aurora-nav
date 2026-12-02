# ✦ 星澜书签

> 一个漂亮的、带完整后台的个人导航页。**前台必须输入密码才能看到内容**，后台添加网址会**自动识别类型并自动建立分类**，支持**浏览器书签 / 历史记录导入并自动归类**，内置**账号密码保险箱**，还能**自动识别内外网并切换链接**。

一套代码，两种部署：

| 部署方式 | 运行位置 | 数据存储 | 适合 |
| --- | --- | --- | --- |
| **Cloudflare Workers + KV** | 全球边缘节点 | Cloudflare KV | 随时随地外网访问、免费额度 |
| **Docker Compose** | 飞牛 FnOS / 群晖 / 绿联 / 极空间 / 威联通 / 任意 NAS | 本地 data/data.json | 家庭内网、数据完全自己掌控 |

零第三方运行时依赖，Node 20+ / Workers 均可直接运行。

---

## 📦 直接拉镜像 / 📚 教程索引

    docker pull xiaoluya/aurora-nav:latest

[docker-compose.yml](<docker-compose.yml>) 已默认使用 Docker Hub 镜像，NAS 上无需本地构建即可启动。

**完整教程**：[docs/README.md](<docs/README.md>) —— 快速开始、NAS 部署、Cloudflare 部署、后台功能、导入与扩展、常见问题，以及 [aurora-nav-history-extension.zip](<aurora-nav-history-extension.zip>) 扩展打包文件。

---

## ✨ 功能一览

### 前台（登录后可见）
- **密码门禁**：服务端 302 拦截 + API 401 双重保护，未登录连站点数据都拿不到
- **玻璃拟态 UI**：极光流动背景、4 套主题、强调色、圆角/模糊度/列数均可后台调
- **内外网自动切换**：自动探测当前处于家庭内网还是外网，顶栏可一键手动切「自动 / 内网 / 外网」
- **智能搜索**：斜杠键快捷聚焦，站内实时过滤；输入网址直接打开，输入关键词走 Google / Bing / 百度 / DuckDuckGo
- **分类导航**：横向胶囊导航 + 分区卡片，置顶、图标、内外网角标、点击统计
- **密码保险箱抽屉**：在前台**只输入管理员密码**即可临时解锁查看（10 分钟有效、可一键锁定），无需登录后台账号、也不会取得后台权限
- **主题快速切换**：顶栏一键切「明亮 / 夜间 / 赛博朋克」，访客偏好存本地，不影响后台设置
- **分类栏左右滑动键**：分类多时自动出现箭头与渐隐提示，窄屏也能顺畅浏览
- **加载与动画**：首屏骨架屏、内外网探测异步不阻塞、图标懒加载 + 服务端缓存、卡片交错入场、主题平滑过渡，并尊重系统「减少动画」偏好

### 后台控制台
| 模块 | 能力 |
| --- | --- |
| 仪表盘 | 站点/分类/内外网/双栈/自动识别数、累计点击、分类分布条、热门排行、快速上手 |
| 网站管理 | 添加/编辑/删除、批量删除与重新识别、分页筛选、**粘贴网址即时预览智能识别结果**、内外网双地址、置顶、隐藏、自定义图标 |
| 分类管理 | 自动创建的分类可改名/换色/换图标，删除时站点自动迁移到「其他收藏」 |
| 批量导入 | 书签 HTML / 历史 JSON / 文本列表，**先预览每一条的自动识别分类与内外网、可逐条改分类、可跳过已存在项**，确认后一键入库 |
| 密码保险箱 | 名称/账号/密码/网址/分组/备注、显示隐藏、一键复制、搜索 |
| 外观设置 | 站点信息、5 套主题（含赛博朋克）、强调色、布局、背景、圆角/列数/模糊、**前台每个显示元素独立开关**（含主题快速切换）、自定义 CSS |
| 内外网设置 | 自动识别开关、默认模式、内网特征串、内网探测 URL、双栈站点一览 |
| 安全与账号 | 修改前台访问密码 / 管理员密码、会话有效期、访问密码总开关 |
| 备份与数据 | 导出 JSON、还原、批量重新识别、重置 |


### 自动分类引擎（内置 15 类）
AI 智能 / 开发工具 / 设计创意 / 影音娱乐 / 阅读资讯 / 效率办公 / 网络工具 / 购物生活 / 学习教育 / 金融理财 / 游戏世界 / 社交媒体 / 云与服务 / NAS 与家庭网络 / 其他收藏

基于**域名片段 + 路径 + 标题/描述关键词**加权打分，返回置信度与命中规则；未匹配自动归入「其他收藏」。新增站点、导入书签、导入历史都会**自动建立对应分类**，无需手工整理。

### 内外网判定规则
- 内网：127.* / 10.* / 192.168.* / 172.16-31.* / *.local / *.lan / *.home.arpa / localhost，以及含 nas、router、synology、portainer、jellyfin 等提示词的服务
- 外网：公网域名
- **双栈**：同时具备内网 IP 与外网域名，前台按当前环境自动选链接
- 前端还会读当前访问 hostname，并可配置「仅内网可达的探测 URL」用 no-cors fetch 精准判断

---

## 🚀 一、NAS / Docker Compose 部署（最简单）

### 1. 把项目放到 NAS
    git clone https://github.com/yourname/aurora-nav.git
    cd aurora-nav

### 2.（重要）改默认密码
编辑 docker-compose.yml：
    environment:
      NAV_ADMIN_USER: admin
      NAV_ADMIN_PASSWORD: 你的强密码      # 后台
      NAV_VIEW_PASSWORD: "你的访问密码"    # 前台

> 这些变量**仅首次初始化生效**，之后请到后台「安全与账号」修改。

### 3. 启动
    docker compose -p aurora-nav up -d --build

> 若项目目录名含中文（如「导航」），必须加 `-p aurora-nav` 显式指定项目名，否则 Compose 会报 project name must not be empty。

打开 http://NAS的IP:4000

- 前台：http://NAS的IP:4000 输入访问密码
- 后台：http://NAS的IP:4000/admin 输入管理员密码
- 宿主机 4000 映射到容器 8787，要改端口只改 compose 里左边那个数
- 数据持久化在项目目录下 data/data.json，**升级/重建容器不会丢数据**
- 启动脚本会自动修正挂载目录属主并降权到非 root 用户运行，无需手工 chown

### 群晖 Container Manager 图形界面
1. 项目 新增 从 docker-compose.yml 创建（项目名填 aurora-nav）
2. 卷映射确保 ./data 映射到 /app/data
3. 端口 4000:8787（冲突就改左侧）

### 本地直接跑（不装 Docker）
    node src/server/node-server.js
    # 或 npm start

### 飞牛 NAS（FnOS）专用部署

飞牛 OS 自带 Docker（应用中心 → Docker）与 Compose 支持，下面这份配置可直接在飞牛里用。

**方式 A：飞牛桌面图形界面**

1. 文件管理里新建目录，例如 /vol1/1000/docker/aurora-nav，把本项目文件放进去（或 git clone https://github.com/xiaolurenya/aurora-nav.git）
2. 打开「Docker → Compose → 新增项目」，项目名填 aurora-nav，选择该目录，粘贴下方配置
3. 点「构建并启动」，等状态变成 healthy
4. 浏览器打开 http://飞牛IP:4000

**方式 B：SSH 命令行（推荐）**

    # 飞牛开启 SSH 后登录，切到 docker 数据卷（按你的实际存储池调整）
    cd /vol1/1000/docker
    git clone https://github.com/xiaolurenya/aurora-nav.git
    cd aurora-nav
    # 编辑 docker-compose.yml 改掉默认密码（见下方配置）
    docker compose -p aurora-nav up -d --build

**飞牛可用的完整 Compose（复制即可）**

```yaml
services:
  aurora-nav:
    build: .
    image: aurora-nav:local
    container_name: aurora-nav
    restart: unless-stopped
    ports:
      - "4000:8787"          # 飞牛宿主机端口 : 容器端口；4000 被占用就改左边
    volumes:
      - ./data:/app/data     # 站点/分类/保险箱/设置全部持久化在这里
    environment:
      TZ: Asia/Shanghai
      PORT: 8787
      DATA_DIR: /app/data
      NAV_ADMIN_USER: admin
      NAV_ADMIN_PASSWORD: "改成你的管理员密码"
      NAV_VIEW_PASSWORD: "改成你的前台访问密码"
      NAV_SECRET: ""         # 留空自动生成；多实例/迁移时固定一个长随机串
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:8787/api/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

> **飞牛注意事项**
> - 飞牛的 Docker 数据卷通常在 /vol1/1000/docker/（存储池编号可能不同），用 df -h 或文件管理确认路径
> - 如果项目目录名含中文（例如「导航」），命令行必须加 -p aurora-nav，否则 Compose 报 project name must not be empty
> - 容器内以非 root 用户运行，docker-entrypoint.sh 会自动修正 ./data 属主，飞牛上无需手工 chown
> - 4000 端口若与飞牛自带服务冲突，改 Compose 里左边那个数即可（容器内固定 8787 不要动）
> - 反向代理 / 外网访问：飞牛自带「反向代理」或用 Lucky / Nginx Proxy Manager 转发到 http://127.0.0.1:4000，再在网站管理里给 NAS 服务填「外网地址」即可自动切换
> - 升级：git pull && docker compose -p aurora-nav up -d --build，./data/data.json 不会丢


---

## ☁️ 二、Cloudflare Workers 部署

### 1. 创建 KV 命名空间
    npm install
    npx wrangler login
    npx wrangler kv namespace create NAV_KV

把返回的 id 填进 wrangler.toml：
    [[kv_namespaces]]
    binding = "NAV_KV"
    id = "这里填返回的 id"

### 2. 设置会话密钥（强烈建议）
    node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
    npx wrangler secret put NAV_SECRET

### 3. 改默认密码并部署
编辑 wrangler.toml 的 [vars]，然后：
    npm run cf:deploy

部署完成会给出 https://aurora-nav.<你的子域>.workers.dev

> 静态页面由 scripts/build-assets.mjs 内联进 Worker，**不需要额外配置 Workers Static Assets**，也避免了页面与 API 版本不一致。每次改了 public/ 下的文件，记得先 npm run build（cf:deploy 已自动包含）。

### 本地调试 Worker
    npx wrangler kv namespace create NAV_KV --preview
    npm run cf:dev

---

## 🔐 默认账号

| 用途 | 账号 | 密码 |
| --- | --- | --- |
| 前台访问 | — | 123456 |
| 后台管理 | admin | admin123 |

**部署后第一件事：后台 安全与账号 修改两个密码。**

安全实现：PBKDF2-SHA256 / 120,000 次迭代 / 随机盐；会话为 HMAC-SHA256 签名的 HttpOnly + SameSite=Lax Cookie；前台 API 与页面双重鉴权；保险箱数据**不会**下发到未登录前台。

> 说明：保险箱为方便记忆的轻量功能，内容以明文存在你自己的 KV / JSON 里，定位不是专业密码管理器，请勿存放极高敏感凭据。

---

## 📥 导入书签 / 历史记录

### 浏览器书签（Chrome / Edge / Firefox / Safari）
1. 浏览器 书签管理器 导出书签，得到 .html
2. 后台 批量导入 选「浏览器书签」上传/粘贴
3. 点「解析并预览识别结果」，每条会显示自动识别的分类、内外网、置信度
4. 可取消勾选跳过、可逐条改分类、可勾选「优先用书签文件夹作为分类」
5. 点「确认导入并自动分类」，系统自动去重并按需新建分类

### 历史记录
支持 Chrome 导出 / Google Takeout 的 JSON（Browser_History 数组），也支持每行一个网址的 .txt；会按 URL 合并访问次数并优先导入高频站点。

### 纯文本
    少数派 https://sspai.com
    https://www.producthunt.com Product Hunt
    http://192.168.1.30:8080 家庭相册


---

## 🔧 配置项

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| PORT | 8787 | 容器内监听端口（compose 已映射宿主机 4000） |
| DATA_DIR | ./data | JSON 数据目录 |
| NAV_SECRET | 自动生成 | HMAC 会话签名密钥，多实例/迁移时请固定 |
| NAV_ADMIN_USER | admin | 初始管理员账号名 |
| NAV_ADMIN_PASSWORD | admin123 | 初始管理员密码 |
| NAV_VIEW_PASSWORD | 123456 | 初始前台访问密码 |
| TZ | Asia/Shanghai | 时区 |

---

## 🧪 自检

    npm run check

覆盖：自动分类 8 例、内外网判定、书签/历史/文本解析、密码哈希与签名、以及 12 项 API 冒烟测试（内存存储，不碰真实数据）。

---

## 📁 目录结构

    docker-compose.yml          # NAS 部署
    Dockerfile                 # 零依赖镜像
    wrangler.toml              # Cloudflare Workers 配置
    scripts/
      build-assets.mjs         # 静态资源内联（供 Worker/镜像共用）
      check.mjs                # 自检
    public/
      index.html               # 前台导航页
      login.html               # 登录页
      admin.html               # 后台控制台
      common.js                # 图标/API/主题/内外网探测
      styles.css               # 设计系统
    src/
      shared/
        core.js                # 分类引擎、内外网、导入解析、默认数据
        auth.js                # PBKDF2 / HMAC 会话
        store.js               # 文件 / KV 存储适配
        api.js                 # 全部 API 路由
      server/
        node-server.js         # Node/NAS 入口
        worker.js              # Workers 入口
      generated/assets.js      # 自动生成，勿手改

---

## ❓ 常见问题

**Q：改了 public/ 里的内容没生效？**
Node 本地开发会优先读 public/ 实时文件；但 Docker 镜像和 Worker 用的是 src/generated/assets.js，所以 public/ 有改动后要 npm run build 再重新 build 镜像 / 部署。

**Q：外网访问 NAS 服务怎么配？**
在网站管理里给站点同时填「内网地址」如 http://192.168.1.10:5000 和「外网地址」如 https://nas.example.com，前台就会自动切换。

**Q：忘记管理员密码？**
删除 data/data.json（或清空 KV 的 aurora:data:v1）会用环境变量里的默认密码重新初始化，**但会丢失所有自定义数据**，请先备份。

**Q：CF 免费额度够吗？**
个人使用完全够：Workers 每天 10 万请求、KV 每天 10 万读 / 1000 写。

**Q：部署到 CF 后登录报 Pbkdf2 failed: iteration counts above 100000 are not supported？**
Cloudflare Workers 的 WebCrypto 硬性限制 PBKDF2 迭代数不超过 100000，而本地 Node 不限制，所以「本地能跑、线上炸」。本项目已固定为 100000，并在 npm run check 里用 scripts/workers-compat.mjs 注入同样的限制做防回归；旧版 120000 迭代的哈希会在首次请求时自动重建。若你改过 auth.js，请务必跑 npm run check。

**Q：仓库地址？**
https://github.com/xiaolurenya/aurora-nav

**Q：改了前台访问密码，旧页面为什么会自动退出？**
这是刻意设计。密码变更后服务端会递增会话 epoch，所有已签发的旧 Cookie 立即失效（签名仍有效也不认），前台刷新会 302 跳登录页并提示「会话已失效」。后台改密码后会直接跳转重新登录。

**Q：登录慢 / 每次请求都卡？**
早期版本每个 API 请求都会写一次 KV，是主要瓶颈。现已改为「仅在数据变化时写入」，登录也去掉了人为延迟，实测登录到卡片可见约 250-300 ms。

**Q：开浏览器调试模式能看到未授权的站点或密码吗？**
不能。站点数据、分类、保险箱全部由服务端在鉴权通过后通过 /api/public 下发，前端源码里不含任何数据；未登录时服务端对页面做 302、对 API 返回 401。另外加了 CSP / X-Frame-Options / no-store / 登录限速 / DevTools 打开时遮蔽敏感视图等防护。需要注意：任何纯前端防护都只能增加干扰，真正的安全边界始终在服务端鉴权。

---

## 📄 License

MIT · 随心改造，数据归你所有。

## 一键导入本地浏览器历史

浏览器不允许网页直接读取历史记录，所以本项目提供两条本机方案，详见 [extension/README.md](<extension/README.md>)：

- **方案 A（推荐）**：`extension/` 是一个 Chrome/Edge MV3 扩展。`chrome://extensions` → 开发者模式 → 加载已解压的扩展程序 → 选 `extension/` 目录，点工具栏图标填导航页地址与访问密码，一键读取历史并导入。数据只发到你自己的导航页。
- **方案 B**：零依赖本地脚本，直接读 Chrome/Edge/Brave 的 History SQLite（Node 22+ 内置 `node:sqlite`）：

    node scripts/import-browser-history.mjs --url https://你的workers地址 --password 前台访问密码 --days 30 --limit 500

- **方案 C（兜底）**：后台「批量导入 → 历史记录」仍支持粘贴 Chrome Takeout JSON 或每行一个网址。

导入时服务端会自动去重、按访问次数排序、**自动识别并建立分类**（书签文件夹名也会作为分类提示），并自动分配网站 Logo。

## 自动获取网站 Logo

后台「备份与数据 → 一键获取全部网站 Logo」会为所有站点解析 `rel=icon` / `apple-touch-icon` / `og:image`，优先取高清图标，失败回退 `/favicon.ico`，再失败生成首字母占位图。图标走本地 `/api/icon` 代理（避免跨域和混合内容），带内存缓存，保留用户自定义图标与 emoji。新增网站、导入书签/历史时也会自动分配。

## 分类识别准确率（v2）

重写了匹配算法：短词改为词边界匹配（修复 `ip` 命中 `description`、`nas` 命中 `business`、`pt` 命中 `apt` 等误判），域名精确优先于关键词，书签文件夹名作为强提示并支持中英文别名（影视/PT/工具/AI/开发…），补充了 PT 站、影视站、订阅与域名、支付等真实站点规则。回归测试见 `scripts/classify-accuracy.mjs`（27 项）。

## 导入后 / 已添加站点的修改

- **导入预览**：每条右侧有 ✎ 按钮，可在导入前改**名称 / 网址 / 分类**，改网址会重新识别分类并更新 Logo；支持「还原」和「已改」标记。
- **网站管理**：直接**双击**站点名称或网址即可行内修改，回车保存、Esc 取消；也有完整编辑弹窗。改网址会自动重算内外网判定。
- 服务端 `/api/import` 支持 `overrides`（按预览索引覆盖名称/网址），`/api/sites/:id` 的 PUT 会重算 network 与图标。

## 扩展安装（A 方案）

项目根目录提供 `aurora-nav-history-extension.zip`（解压后加载）和 `extension/` 源码目录。`chrome://extensions` → 开发者模式 → 加载已解压的扩展程序 → 选目录。

> ⚠️ 导入接口需要**管理员会话**，扩展和本地脚本都请填**管理员密码**（不是前台访问密码），或先在同一浏览器登录过 `/admin`。这是 v1.1 修复的关键点，早期版本用前台密码会 401。

## 自动识别规则可自定义

后台新增「**识别规则**」页：识别不准时自己加一条「域名片段 / 关键词 → 分类」即可，无需改代码。自定义规则优先于内置规则。

- 内置已覆盖 15 类基础分类 + 影视资源 / 字幕与追番 / PT 与下载 / 网盘与资源 / 订阅与域名等真实站点
- 页内提供 4 个「快速添加常见规则」预设（影视资源、字幕追番、PT 下载、网盘资源）
- 「重识别其他收藏」只重跑未分类站点；「重识别全部」按最新规则重跑所有站点，不改动名称/网址/图标/内外网地址
- 书签文件夹名（影视/PT/工具/AI/开发/字幕/网盘…）也会作为强分类提示

## 图标自动获取（多源兜底）

`/api/icon` 代理按以下顺序取图标，任一成功即返回并缓存：站点自身的 `apple-touch-icon` / `rel=icon` / `og:image` → `/favicon.ico` → Google S2 → DuckDuckGo → icon.horse → favicon.im。全部失败时生成**彩色渐变首字母**占位（按域名哈希上色，不再是灰方块）。

前台每张卡片都有即时渐变占位垫底，图片加载完成淡入；加载失败再尝试浏览器直连公共图标服务，仍失败则保留渐变字母，绝不空白。后台「一键获取全部网站 Logo」可批量补齐。

## 前台保险箱解锁策略

- **默认（不设置时长，`vaultPeekMinutes = 0`）**：每次点钥匙都要输入**管理员密码**；收起抽屉立即清除凭证，再次点开仍需重新输入。页面加载也会清掉旧版残留的令牌。
- **自定义临时解锁时长**：后台「安全与账号 → 保险箱临时解锁时长（分钟）」填数字（如 10）。解锁后该时长内收起再点开**免密**，抽屉里显示倒计时；**到期立即自动恢复**到需要输密码的状态，点「锁定」也可立即清除。
- 改回 0 时，已签发的临时令牌服务端立刻拒绝，马上恢复严格模式。
- 保险箱数据始终由服务端在密码校验通过后下发，前端不缓存密码；临时令牌不会取得后台管理权限。

## 保险箱：前台一律输管理员密码（含已登录后台）

即使同一浏览器已经登录了 `/admin`，前台点「钥匙」仍需输入管理员密码——后台会话不等于前台保险箱授权。之前版本有「管理员会话直接可读」的豁免，已移除。

- 默认：每次点开输密码、收起即清、再点仍要密码
- 设置 `vaultPeekMinutes` 后：该时长内免密，到期或点「锁定」立即恢复

## 分类识别 v4

新增标题品牌词优先判定（避免 `crabpt.vip` 上的 Navidrome 被域名里的 pt 误判成 PT 站）、短剧/直播/点播/资源采集站规则、CF 免费节点归入订阅与域名、Docker Hub 归入开发工具等。后台「识别规则」页仍可自定义「域名/关键词 → 分类」并一键重识别。线上数据已按新规则重跑，尊重手动分类（`autoClassified=false` 的站点不动）。

## v1.5.2

修复后台「外观设置」保存站点名称、副标题、问候语、页脚文字等设置后界面不立即更新的问题；保存链路已实测前后台同步生效。
