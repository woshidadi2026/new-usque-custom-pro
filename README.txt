Usque MASQUE · Xray / v2rayNG 订阅（masque:// 分享链）

【本次改动】
- /{SUB_UUID}/xray 改为输出 masque:// 分享链接（不再是完整 JSON）
- 默认：Base64 编码的多行链接（标准订阅）
- ?raw=1 或 format=plain：明文，每行一条 masque://
- 导入 v2rayNG 2.4.5+ 后类型为 MASQUE，可用官方界面编辑

【链接形态示例】
masque://<私钥>@162.159.198.1:443?type=masque&security=tls&alpn=h3&sni=speed.cloudflare.com&publickey=...&address=...&dns=1.1.1.1,8.8.8.8#CDN%20%7C%20162.159.198.1%20%7C%20443

【部署】
1. 用本目录 _worker.js / index.html / app.js 覆盖 Pages 项目对应文件
2. 重新部署
3. 登录 → 一键注册 → 复制「Xray / v2rayNG 订阅链接」

【v2rayNG 用法】
- 订阅分组添加：https://你的域名/{SUB_UUID}/xray
- 或浏览器打开 .../xray?raw=1 复制明文后「从剪贴板导入」

【说明】
- 无需「推送 Clash」；Xray 每次实时生成
- 不含免费落地 / VPNGate
- BBR 等 Clash 专用项不会出现在 masque:// 里
