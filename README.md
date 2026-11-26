# Natsumebook

夏目友人帐妖怪图鉴页面与管理后台。

## 当前线上状态

```text
临时前台 / Koyeb 根路径       https://natsume.koyeb.app/
后台管理页                   https://natsume.koyeb.app/admin
公开图鉴 API                 https://natsume.koyeb.app/api/catalog
GitHub 仓库                  https://github.com/shaqsiazzou/Natsumebook
Koyeb 服务端口               7000 / HTTP / public HTTPS / path /
Supabase Storage bucket      monster-images
```

当前架构：

```text
Cloudflare Pages / 静态前台
  -> 读取 https://natsume.koyeb.app/api/catalog
Koyeb / Node Express 后端
  -> 读写 Supabase episodes 表
  -> 上传图片到 Supabase Storage
Supabase
  -> 保存标题、名字、图片 URL、缩略图 URL、图片文件
```

Koyeb 根路径现在也能显示前台页面，但正式用途主要是 `/admin` 和 `/api/catalog`。以后如果 Cloudflare Pages 绑定了正式域名，用户入口应以 Cloudflare Pages 为准。

## 目录

```text
index.html                        前台页面入口
transparent-video-demo.html       旧链接跳转兼容页
admin.html                        管理后台页面
server.mjs                        Node/Express 后端与上传接口
data/catalog.json                 图鉴数据
assets/videos/                    前台 reveal 动画视频
assets/images/ui/                 UI、框架、角色与 logo 素材
assets/images/monsters/           每集妖怪大图
assets/images/monsters/thumbs/    每集妖怪缩略图
assets/source/                    原始素材
```

## 本地运行

```bash
npm install
cp .env.example .env
npm start
```

访问：

```text
http://127.0.0.1:7000/
http://127.0.0.1:7000/admin
```

## 环境变量

```text
ADMIN_PASSWORD=后台登录密码
HOST=0.0.0.0
PORT=7000
SUPABASE_URL=Supabase Project URL
SUPABASE_SERVICE_ROLE_KEY=Supabase service_role key
SUPABASE_STORAGE_BUCKET=monster-images
```

配置 Supabase 变量后，后端会读写 Supabase `episodes` 表，并把后台上传的图片保存到 Supabase Storage。未配置时会继续使用本地 `data/catalog.json` 和 `assets/images/monsters/`。

Koyeb 环境变量同样需要配置以上内容，尤其不要遗漏：

```text
ADMIN_PASSWORD=...
HOST=0.0.0.0
PORT=7000
SUPABASE_URL=...
SUPABASE_SERVICE_ROLE_KEY=...
SUPABASE_STORAGE_BUCKET=monster-images
```

`SUPABASE_SERVICE_ROLE_KEY` 只能放在本地 `.env` 和 Koyeb 环境变量里，不要放到 Cloudflare Pages 或前端代码。

`ADMIN_PASSWORD` 没有默认值：未设置或仍是示例值 `change-me` 时，后台登录直接禁用（`/api/catalog` 照常工作）。建议用 12 位以上的随机密码，少于 12 位启动时会打印警告。

可选变量：

```text
CATALOG_CACHE_TTL_MS=3600000
TRUST_PROXY=1
```

- `CATALOG_CACHE_TTL_MS`：调整 `/api/catalog` 后端内存缓存时间，单位毫秒；未设置时默认 1 小时。
- `TRUST_PROXY`：服务跑在反向代理后面（如 Koyeb）时填代理层数，登录限速才能按真实客户端 IP 计数。不设置时所有请求共用代理的 IP，等于全站共用一个计数。直接对外暴露、前面没有代理时不要设置，否则客户端可以伪造 `X-Forwarded-For`。

## 后台安全

- 登录失败限速：同一客户端 15 分钟内最多失败 5 次；全站 15 分钟内累计失败 50 次后，所有人都要等这一窗口结束才能再试。触发时接口返回 `429` 和 `Retry-After`。
- 会话：登录后发随机令牌，只保存在 Node 进程内存里，7 天过期；退出时服务端立即作废。服务重启、重新部署或 Koyeb 实例休眠后需要重新登录。
- Cookie：`HttpOnly`、`SameSite=Strict`，HTTPS 访问（含代理转发的 `X-Forwarded-Proto: https`）时带 `Secure`。
- 静态文件白名单：后端只对外提供 `/`、`/admin`、`/assets/images/`、`/assets/videos/`、`/data/`。`.git`、`logs`、`node_modules`、`assets/source`、源码和 README 都不会再被访问到。

## 后台功能

- 按季、按集编辑显示文字
- 单集上传图片
- 上传图片自动使用 Sharp 压缩为 WebP
- 自动生成列表缩略图
- 每集标注“已录 / 缺图 / 缺名 / 未录”（有真实图片且有名字才算已录），每季和全站显示进度
- 列表支持搜索标题或名字、只看未录完；“上一集 / 下一集”跟随当前筛选，可以连续补录
- 选图后先本地预览；类型或体积不符（仅 png/jpg/webp/gif，≤30MB）在选择时就提示；上传显示进度，进行中禁止重复提交和切换剧集
- 有未保存的修改时，切换剧集、退出、关闭页面都会确认；登录过期后重新登录会回到原来那一集并保留没保存的文字
- 手机上编辑区在前、剧集列表在后，选完剧集自动回到编辑区；“在前台查看本集”直接打开 `/#s<季>e<集>`

## 前台 UI 记录

- 2026-05-13：图鉴季节列表改为可折叠；第一季默认展开，第二季到第七季默认折叠。
- 2026-05-13：移动端 hero 底部到第一季列表之间增加渐变衔接，减少“不可结缘”下方的硬分界线。
- 2026-05-13：修正移动端图鉴区背景衔接为全宽显示，避免出现居中的矩形色块。
- 2026-05-13：移除移动端 hero 底部遮罩与图鉴区额外渐变，消除亮色模式下“不可结缘”和第一季之间的背景分层线。
- 2026-05-13：折叠季节项改为胶囊卡片式组件，包含季数徽章、标题说明和圆形箭头按钮。
- 2026-05-13：视频播放层顶部增加低对比小字提示“点击画面可跳过动画”。
- 2026-05-13：欢迎页主视觉由静态图片替换为透明 WebM 视频，保留原位置并使用 0.5 倍速循环播放。
- 2026-11-26：揭晓动画播放时，点屏幕任意位置都跳到名字页（原来只有点中视频画面才跳过，点其他地方会关闭弹窗）；只有右上角 × 和 Esc 关闭。提示文案改为“点击任意位置跳过动画”。
- 2026-11-26：苹果 WebKit（Mac Safari，以及 iPhone/iPad 上的所有浏览器，含微信、QQ 内置浏览器）不支持透明 VP9 WebM，且部分 App 内置浏览器会强制弹出全屏播放器，因此这些环境下不播放视频、也不下载视频：首页显示静态图 `hero-character-user-transparent.webp`，点卡片直接进名字页。其他浏览器的首页先显示静态图，视频真正开始播放后再淡入。
- 2026-11-26：每集有独立地址 `#s<季>e<集>`（如 `#s1e3`）：打开时写入浏览器历史，手机返回键关闭书页而不是离开网站；直接打开带该地址的链接会展开对应季并打开书页（不播动画）。
- 2026-11-26：名字页底部加“轻触翻页”提示，本次访问翻过一次后不再显示。
- 2026-11-26：图鉴列表先用上次缓存（`localStorage` 的 `nazumi-catalog-cache`）或占位数据立即渲染，再请求接口更新；接口 8 秒超时后回退 `data/catalog.json`。刷新列表时保留已展开的季。
- 2026-11-26：无障碍：弹窗为 `role="dialog"`，打开时焦点移入、背景 `inert`，关闭后焦点回到原卡片；回车/空格可跳过动画、翻页。系统开启“减少动画”时不播首页视频和揭晓动画，并关闭各类动效。
- 2026-11-26：揭晓动画兜底：`play()` 被拒、视频加载出错、3 秒内没开播、被强制全屏时，都直接进名字页（原来 `play()` 失败会关闭弹窗，用户点了没反应）。名字页弹出时加了 0.3 秒淡入。

## 性能记录

- 2026-05-13：后端 `/api/catalog` 增加 Node 进程内存缓存，默认 1 小时；后台编辑文字、上传图片或写入本地 catalog 后会清缓存。

## 部署与数据源

- Cloudflare Pages：前台静态页面
- Koyeb：Node 后端
- Supabase：图鉴数据与图片存储

前台页面优先从 Koyeb API 读取图鉴数据：

```text
https://natsume.koyeb.app/api/catalog
```

请求失败时会回退到本地 `data/catalog.json`。

前台静态页面改动推送到 GitHub `main` 后，会触发 Cloudflare Pages 自动更新。

Koyeb 使用 Buildpack 自动识别 Node 项目即可。通常不需要自定义构建命令或运行命令；如果需要手动填写，运行命令用：

```bash
npm start
```

Koyeb 端口配置：

```text
端口：7000
协议：HTTP
公共 HTTPS 访问：开启
小路：/
代理 TCP 访问：关闭
```

## Koyeb CLI 运维

本机已安装 `koyeb` CLI，登录配置在 `~/.koyeb.yaml`（用户级 token，权限 600）。线上服务为 `selected-gerty/natsumebook`。

- 自动部署目前没有生效：2026-05-13 之后推送到 `main` 的提交都没有触发部署（2026-11-26 核实）。推送后需要手动部署：

  ```bash
  koyeb services redeploy selected-gerty/natsumebook --wait
  ```

- `ADMIN_PASSWORD` 引用 Koyeb secret `natsumebook-admin-password`。要改密码，在 Koyeb 控制台的 Secrets 页面修改这个 secret，然后重新部署。
- 查看运行日志：`koyeb services logs selected-gerty/natsumebook`；构建日志加 `-t build`。

## Supabase 初始化

在 Supabase Dashboard 打开 SQL Editor，新建查询，粘贴并运行：

```text
supabase/schema.sql
```

脚本会创建 `episodes` 表、`monster-images` Storage bucket，并初始化 7 季 86 集占位数据。

## 继续开发与推送

常用检查：

```bash
git status --short --branch
node --check server.mjs
```

本地启动：

```bash
./start-admin.sh
```

本地停止：

```bash
./stop-admin.sh
```

提交并推送普通改动：

```bash
git add <files>
git commit -m "描述这次改动"
git push -u "https://x-access-token:${GITHUB_TOKEN:-$GH_TOKEN}@github.com/shaqsiazzou/Natsumebook.git" main
git remote set-url origin https://github.com/shaqsiazzou/Natsumebook.git
git branch --unset-upstream || true
git fetch origin main
git branch --set-upstream-to=origin/main main
```

这里需要临时 token URL，是因为当前环境的 git credential helper 会尝试调用不存在的 `gh` 命令。推送后一定要把 remote URL 清回普通 GitHub 地址，避免 token 留在 git 配置里。

注意：本地可能存在未提交的 `data/catalog.json` 内容编辑。UI/逻辑改动通常不要顺手提交它；线上图鉴内容以后以 Supabase 为准。
