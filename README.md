# ua-proxy · 部署到 Altare

[![Deploy on Altare](https://deploy.altare.gg/mo123456yan-debug/ua-proxy.svg)](https://deploy.altare.gg/mo123456yan-debug/ua-proxy)

> **一键部署入口**：https://deploy.altare.gg/mo123456yan-debug/ua-proxy
> 在已登录 Altare 的浏览器打开它，会自动预填本仓库，确认后即开始部署。

独立可部署的 **Node.js 零依赖反向代理**，用于解决「微信 WebView 里 iframe 内嵌的页面仍能检测到微信」。

源码来自 `redirect-site/proxy/server.js`，逻辑一致，额外做了三处适配：

- 监听 `0.0.0.0` 与 `process.env.PORT`（兼容 Altare 分配的端口）
- 根路径 `/` 返回一个说明页，方便一眼确认服务已启动
- 独立 `package.json`，`npm start` 即可运行

## 在 Altare 部署

1. 登录 https://console.altare.gg/ → **App Hosting（应用托管）** → 新建应用。
2. 选 **从 GitHub 部署 / Deploy from GitHub** → 授权 GitHub → 选仓库 `mo123456yan-debug/ua-proxy` → 分支 `main`。
3. Runtime 选 **Node.js**；Startup command 填 `npm start`（或 `node server.js`）。
4. 平台会分配端口并注入 `PORT` 环境变量。若控制台用的是别的变量名，在 Startup command 里显式写 `PORT=分配的端口 npm start`。
5. 环境变量（可选）：`ALLOW_HOSTS=ad.muawink.cc`（默认已是这个值，可不填）。换目标站时改成对应域名，逗号分隔，**不要设成 `*`**。
6. 点部署，等状态变 Running。

> 不想连 GitHub 也可以：在应用的文件管理器里上传本目录的 `server.js` + `package.json` 两个文件即可（零依赖，不需要装任何包）。

## 拿到地址后

Altare 会给一个形如 `https://xxx.go.altare.global` 的地址。先验证：

| 地址 | 预期 |
| --- | --- |
| `https://xxx.go.altare.global/health` | 返回 `ok` |
| `https://xxx.go.altare.global/` | 显示「UA Proxy 运行中」 |

⚠️ **必须是 https**。GitHub Pages 是 https 页面，http 的 iframe 会被浏览器按混合内容拦截。

然后把地址填进 `redirect-site` 仓库 `config.json` 的 `proxyBase`：

```json
"proxyBase": "https://xxx.go.altare.global/"
```

前台会自动把 iframe 指向 `https://xxx.go.altare.global/?url=<编码后的目标网址>`，徽章变成「已锁定内嵌 · 代理」。

## 验证代理确实生效

```bash
curl -s "https://xxx.go.altare.global/?url=https%3A%2F%2Fad.muawink.cc%2Findex.php%2Fmall%2F205" | head -c 600
```

应看到 `<head>` 之后紧跟注入的清洗脚本，且响应头没有 `X-Frame-Options` / `Content-Security-Policy`。

微信里打开前台，目标页应不再出现微信环境提示；在目标页上下文读 `navigator.userAgent` 应为 Chrome 131、不含 `MicroMessenger`。

## 安全与合规

- 域名白名单默认只允许 `ad.muawink.cc`，避免变成开放代理。
- 代理会透传 Cookie、改写 3xx `Location`、剥离嵌入限制响应头、改写 HTML 里的资源 URL。
- 请确认你有权展示被内嵌页面，且用途符合微信平台与目标站的服务条款；本代理用于解决展示兼容，不用于绕过平台风控、诱导分享或规避支付限制。
