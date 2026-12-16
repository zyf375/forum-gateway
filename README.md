# 青云论坛 · 入口

**最近一次在线地址（2026-12-15 21:00–23:00）：**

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
| `index.html` | 入口页，读 `latest.json` 跳转；底部有「工单中心」入口 |
| `latest.json` | 当天状态：`open` / `url` / `backup` / `updated` |
| `tickets/index.html` | 工单中心入口页：读 `latest.json` 后跳到论坛的 `/tickets/`（工单后端在论坛里，不在 Pages） |
| `README.md` | 本页，最稳的兜底入口 |
| `.github/workflows/pages.yml` | 自动部署到 GitHub Pages |

## 固定入口（GitHub Pages）

- 入口页：https://zyf375.github.io/forum-gateway/
- 工单中心：https://zyf375.github.io/forum-gateway/tickets/

Pages 已启用，来源为 **GitHub Actions**：向 `main` 推送后由 `.github/workflows/pages.yml` 自动
`upload-pages-artifact` + `deploy-pages`，无需手动操作。

## 工单中心

入口页下方「工单中心 →」进入，或直接访问 `/tickets/`。

工单系统**不是一个静态页面**，它需要写数据库、需要知道"谁提的、谁能处理"，所以做成了论坛的一个
Flask 蓝图：路由挂在论坛的 `/tickets/` 下，和论坛共用登录态与同一个 SQLite 文件。

- 源码：https://github.com/zyf375/forum-tickets
- 访问链：Pages 的 `tickets/` 只是中转页 —— 读 `latest.json` 拿到今天论坛地址，再跳到 `{地址}/tickets/`
- 论坛关门（不在 21:00–23:00）时，工单中心同样打不开，这是预期行为

功能：列表与 KPI、状态/优先级/分类筛选与搜索、SLA 自动计时与逾期标红、时间线、派单、
导出 JSON、`/tickets/healthz` 健康检查。数据落在论坛库里（`ticket` / `ticket_log` 两张表），
换设备、换浏览器都同步。
