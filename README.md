# 隐私政策 · 发布指引

## 这个链接到底是干嘛的

TapTap 上架后台要填一个「隐私政策链接」。审核点开链接时，要能看到一份**讲清楚 App 收集了什么数据、怎么用、怎么删**的页面。

好消息是：《狂人改造》的 APK 里**一条权限都没声明**（已用 aapt2 核对 0.16.5 的 AndroidManifest：无 uses-permission），所以这份政策可以写得很干净——"不联网、不申请权限、不收集任何信息"——而且句句属实。

## 怎么拿到一个链接（三选一）

### 方案 A：GitHub Pages（推荐，免费、不用备案、5 分钟）

1. 注册 / 登录 GitHub。
2. 新建仓库，名字随便，例如 `kuangren-privacy`，选 **Public**，勾选 "Add a README file"。
3. 进入仓库 → **Add file → Upload files**，把本目录的 `index.html` 拖进去 → Commit。
4. 仓库 **Settings → Pages** → Source 选 **Deploy from a branch** → Branch 选 `main` / `/(root)` → Save。
5. 等 1 分钟左右，页面顶部会出现网址：
   ```
   https://<你的用户名>.github.io/kuangren-privacy/
   ```
   在手机上打开确认能看到内容，直接把这个地址填进 TapTap。

> 注意：GitHub Pages 是境外托管，**不需要 ICP 备案**；但如果审核反馈"打不开"，换方案 B 或 C。

### 方案 B：Cloudflare Pages / Netlify（免费，拖拽上传）

- Netlify：登录 → "Add new site → Deploy manually"，把整个 `privacy` 文件夹拖进去 → 得到一个 `https://xxx.netlify.app` 地址。
- Cloudflare Pages：Workers & Pages → Create → Pages → Upload assets，同样拖文件夹。
- 两者都自带 HTTPS，国内访问一般正常。

### 方案 C：自己的域名 / 服务器

- 有已备案的域名 + 服务器：把 `index.html` 放到网站根目录的 `/privacy/` 下即可。
- 没有备案的话，国内云厂商的静态托管会拦，还是用 A 或 B。

## 发布前必须改两处

打开 `index.html`，把第九节里的两个占位符替换掉：

- `【请填写：开发者 / 团队名称】`
- `【请填写：你的邮箱】`

邮箱建议用长期有效的（QQ 邮箱、163 都行），审核偶尔会真的发信确认。

## 填到 TapTap 哪里

- 开发者后台 → 游戏详情 → **资质与合规 / 隐私政策** → 粘贴上面的 URL。
- 同一份链接也用于：应用商店备案、渠道包审核、以及将来可能的版号材料。

## 如果审核要求"游戏内也要能看到"

有些审核会要求隐私政策在 App 内可访问。两个做法：

1. **标题页加一行小字**：`隐私政策`，点击用系统浏览器打开上面的 URL（Godot 里一行 `OS.shell_open(url)`，不需要网络权限）。我可以直接加，位置放在左下角版本号旁边。
2. **首次启动弹窗**：进入游戏前弹一次"已阅读并同意《隐私政策》"，不同意则退出。TapTap 目前一般只要链接，但如果后续上 Google Play 就必须做这个。

需要哪种告诉我，我这边改代码 + 打包。

## 检查清单

- [ ] 链接用手机流量能打开（不是只有家里 WiFi 能开）
- [ ] 页面里没有 `【` 占位符
- [ ] 日期是最新的
- [ ] 政策描述与 APK 实际行为一致（当前：零权限、零联网、零收集）
- [ ] 以后如果加了广告 / 统计 / 云存档，必须回来更新这一页，否则就是虚假声明
