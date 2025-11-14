# SEO Redirect Service

中转跳转页服务 - 流量分发、SEO引导、访问过滤。

## 功能
- 🔗 Link跳转路由
- 🔒 隐藏真实服务器
- 🤖 搜索引擎识别
- 🚫 IP白名单过滤

## 部署

### 方案A: Nginx
```bash
cp nginx.redirect.conf /etc/nginx/sites-available/
nginx -t && nginx -s reload
```

### 方案B: Node.js
```bash
npm install
npm start
```

## 配置
编辑 `redirect-app.js` 配置服务器IP和跳转规则。
