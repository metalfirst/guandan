# 掼蛋 · 网页版

单文件网页游戏：两副牌 108 张、四人两两对家、从 2 打到 A。整个游戏（含牌背图、MQTT 客户端）都内联在 `guandan.html` 里，**一个文件就能跑**，也可以直接双击本地打开。

## 目录

```
guandan.html      构建产物（要发布的单文件，约 780 KB）
index.html        极简跳转页，让 https://<用户名>.github.io/<仓库>/ 直接进游戏
dev/              源码（改这里，再构建）
  template.html   页面骨架 + CSS
  engine.js       规则引擎（牌型、比大小、进贡、AI）
  ui.js           界面交互、聊天、语音
  net.js          房间联机（公共 MQTT over WebSocket）
  vendor/         第三方库（mqtt.min.js）
  skins/          牌背图
  build.js        构建：把上面这些拼成一个 guandan.html
  test.js         规则/整盘模拟测试（node dev/test.js）
```

## 本地开发

```bash
node dev/test.js      # 规则与 AI 测试
node dev/build.js     # 生成 guandan.html 和 dev/test.html
```

改动只在 `dev/` 里做，构建后再发布 `guandan.html`。

## 发布到 GitHub Pages（推荐）

GitHub Pages 是纯静态托管、自带 HTTPS、**不会注入 `Permissions-Policy` 之类的响应头**，所以浏览器允许网页申请麦克风——这正是语音聊天需要的前提（自建静态服务器如果带了 `microphone=()` 的安全头，录音会被直接拒绝，且连授权弹窗都不会出现）。

### 方式 A：网页上传（不用装 git）

1. 在 GitHub 新建仓库（免费账号需要是 Public 才能开 Pages；Private 仓库开 Pages 需要 Pro 及以上）。
2. 把 `index.html`、`guandan.html`、`.nojekyll` 上传到仓库根目录（`.nojekyll` 是空文件，作用是跳过 Jekyll 处理）。
3. 仓库 **Settings → Pages → Build and deployment**：
   - Source 选 `Deploy from a branch`
   - Branch 选 `main`，目录选 `/ (root)`，保存。
4. 等 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`。

### 方式 B：命令行

```bash
git init -b main
git add .
git commit -m "掼蛋网页版"
git remote add origin https://github.com/<用户名>/<仓库名>.git
git push -u origin main
```

然后在仓库 Settings → Pages 里按上面的方式开启即可。

### 自定义域名（可选）

仓库 Settings → Pages → Custom domain 填域名，再按提示在 DNS 里加一条 `CNAME` 指向 `<用户名>.github.io`，勾选 Enforce HTTPS。

## 第一次用语音

1. 用 **Chrome / Edge / Safari** 打开（不要用微信、QQ、抖音等 App 内置浏览器，很多内置 WebView 直接禁止录音）。
2. 进房间 → 点聊天里的 🎤 → 浏览器会弹麦克风授权，选「允许」。
3. 权限是按「域名」记的：`xxx.github.io` 和自定义域名算两个站点，换地址要重新授权。

如果弹「麦克风用不了」，弹窗会写明具体原因（浏览器权限 / 服务器策略 / 设备问题），按里面的清单处理即可。

## 更新流程

```bash
# 1. 改 dev/ 下的源码
node dev/build.js          # 2. 重新生成 guandan.html
git add -A && git commit -m "更新"
git push                   # 3. GitHub Pages 会自动重新发布（约 1 分钟）
```

手机/浏览器可能缓存旧文件，刷新时用强制刷新（Ctrl+F5 或关掉标签重开）。

## 说明

- **联机**：房间走公共 MQTT 代理（`broker.hivemq.com`、`test.mosquitto.org`）的 WebSocket，房主是权威端，其他人发操作。房号是 5 位随机码，知道房号就能进，公共代理上传输内容不加密，别放敏感信息。
- **国内访问**：`*.github.io` 在国内可能时快时慢甚至打不开。如果主要用户在国内，可以同时部署到 Netlify / Vercel / Cloudflare Pages（同样不注入麦克风限制），或对象存储 + CDN（确认没有加 `Permissions-Policy`）。
- **体积**：780 KB 主要是 4 张 base64 牌背；如果只保留一套皮肤可以再减 ~300 KB。
