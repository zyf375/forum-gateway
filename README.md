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
| `tickets/index.html` | 工单中心（纯前端单页，数据存在浏览器 localStorage） |
| `README.md` | 本页，最稳的兜底入口 |
| `.github/workflows/pages.yml` | 自动部署到 GitHub Pages |

## 固定入口（GitHub Pages）

- 入口页：https://zyf375.github.io/forum-gateway/
- 工单中心：https://zyf375.github.io/forum-gateway/tickets/

Pages 已启用，来源为 **GitHub Actions**：向 `main` 推送后由 `.github/workflows/pages.yml` 自动
`upload-pages-artifact` + `deploy-pages`，无需手动操作。

## 工单中心

入口页下方「工单中心 →」进入，或直接访问 `/tickets/`。

- 概览：待处理/处理中/逾期/平均解决时长，优先级与分类分布，近 7 天新增，最近动态。
- 工单：按状态、优先级、分类筛选，按关键词搜索，按更新时间/创建时间/优先级/截止时间排序。
- 详情：状态流转（待处理 → 处理中 → 已解决 → 已关闭，可重开）、调整优先级（自动重算 SLA
  截止时间）、指定负责人、追加处理记录，全部变更写入时间线。
- 新建：自动生成 `TK-0001` 形式的编号，并按优先级套用 SLA（P0 2h / P1 8h / P2 24h / P3 72h）。

数据默认只存在**当前浏览器**（localStorage，键名 `ailab.tickets.v1`），换设备或清缓存不会同步。
设置页可以导出/导入 JSON 备份、载入示例数据、清空数据。

需要多人共享时，在设置页填入 `owner / repo / Personal Access Token`（需 Issues 写权限），
点「推送全部工单」即可把每张工单创建/更新为 Issue：标题形如 `[TK-0001] 标题`，正文包含分类、
优先级、SLA 与完整处理记录，已关闭的工单会同步关闭对应 Issue。Token 只保存在本机浏览器。
