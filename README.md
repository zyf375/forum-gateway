# 青云论坛 · 入口

**最近一次在线地址（2026-12-16 21:00–23:00）：**

👉 https://29b250a53580bb.app.lhr.life

> 每天开门后地址都会变，以本页最新一条为准。23:00 自动打烊后链接失效。

---

## 这是什么

私人论坛（Flask + SQLite）跑在云主机上，没有公网 IP，靠隧道出网。
这个仓库做两件事：

1. 存一个固定的入口页（`index.html`），读取 `latest.json` 自动跳到当天地址；
2. 用 `README` 兜底——即使入口页没部署成功，点上面这条链接也能直接进站。

另外还挂了一个静态介绍页，见下方「812 班」。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 入口页，读 `latest.json` 跳转；底部有「812 班」介绍页入口 |
| `latest.json` | 当天状态：`open` / `url` / `backup` / `updated` |
| `about/index.html` | 812 班（第一个人工智能班）介绍页 |
| `README.md` | 本页，最稳的兜底入口 |
| `.github/workflows/pages.yml` | 自动部署到 GitHub Pages |

## 固定入口（GitHub Pages）

- 入口页：https://zyf375.github.io/forum-gateway/
- 812 班介绍：https://zyf375.github.io/forum-gateway/about/

Pages 已启用，来源为 **GitHub Actions**：向 `main` 推送后由 `.github/workflows/pages.yml` 自动
`upload-pages-artifact` + `deploy-pages`，无需手动操作。整个仓库根目录都会发布，所以新增的
静态页面放到子目录里即可（`/about/` 对应 `about/index.html`）。

## 812 班

浙江省余姚市实验学校**第一个以人工智能为方向的班级**的班级介绍页，纯静态，不依赖论坛是否在线。

- 页面：`about/index.html`
- 访问：https://zyf375.github.io/forum-gateway/about/
- 内容：班级定位、课程主线（编程基础 / 算法与数据结构 / 机器学习入门 / 大模型与智能体）、学习方式与项目方向
- 不含同学的个人信息、成绩与联系方式，可放心公开
