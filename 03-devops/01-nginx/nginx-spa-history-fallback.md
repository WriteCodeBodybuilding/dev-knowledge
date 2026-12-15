---
title: Nginx 部署前端 SPA 刷新 404 配置
domain: devops
subdomain: nginx
tags: [nginx, frontend, deploy, spa, history]
type: config
level: basic
status: stable
version: nginx-1.x
created: 2026-12-15
updated: 2026-12-15
ai_ready: true
---

# 一句话结论

前端 SPA 使用 history 路由时，Nginx 需要把所有未匹配的路径回退到 `index.html`，否则刷新子路由会报 404。

## 适用场景

- Vue / React SPA 部署 Nginx
- 使用 `createWebHistory` 或 `BrowserRouter`
- 刷新 `/user/profile` 这类子路由报 404

## 配置示例

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/frontend/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## 步骤

1. 前端打包生成 `dist`
2. 把 `dist` 放到服务器目录
3. 确认 `root` 指向 `dist`
4. 配置 `try_files $uri $uri/ /index.html;`
5. 执行 `nginx -t` 检查配置
6. 执行 `nginx -s reload` 重载

## 常见坑

- `root` 指错目录，导致页面空白
- API 代理规则和 `location /` 回退冲突
- 修改配置后忘记 `nginx -t` 和 `reload`
- 静态资源缓存导致旧文件不更新

## 参考

- Nginx 官方文档：`try_files`