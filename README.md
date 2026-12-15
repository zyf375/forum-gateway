# 青云论坛 · 入口

**今晚（2026-12-15 21:00–23:00）在线地址：**

👉 https://baa4c2f33960c7.app.lhr.life

备用（同一站点）：https://bwisy-115-190-67-243.free.pinggy.net

> 每天开门后地址都会变，以本页最新一条为准。23:00 自动打烊后链接失效。

---

## 这是什么

私人论坛（Flask + SQLite）跑在云主机上，没有公网 IP，靠隧道出网。
这个仓库只做两件事：

1. 存一个固定的入口页（`index.html`），读取 `latest.json` 自动跳到当天地址；
2. 用 `README` 兜底——即使入口页没部署成功，点上面这条链接也能直接进站。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 入口页，读 `latest.json` 跳转 |
| `latest.json` | 当天状态：`open` / `url` / `backup` / `updated` |
| `README.md` | 本页，最稳的兜底入口 |
| `.github/workflows/pages.yml` | 自动部署到 GitHub Pages（需仓库管理员开启 Pages） |

## 固定入口（Pages 生效后）

https://zyf375.github.io/forum-gateway/

目前 Pages 尚未启用（Actions 报 `Get Pages site failed: Not Found`），在
**Settings → Pages → Build and deployment → Source = Deploy from a branch → main / (root) → Save**
开启后即生效，无需改代码。
