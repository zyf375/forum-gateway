# 固定入口（GitHub Pages）

一个纯静态页面：读取同目录的 `latest.json`，自动跳转到当前有效的隧道地址。
这样你有一个**永远不变**的地址：

```
https://zyf375.github.io/forum-gateway/
```

而真实服务器地址每天变也没关系——`latest.json` 会被定时任务自动改写。

## 上线

1. Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`，保存
2. 等 1 分钟，访问 `https://zyf375.github.io/forum-gateway/`

## 让入口自动更新

定时任务在开门/打烊时会调用 `gateway/publish.sh`：

- `open` 模式写入当前 `ENTRY.txt` 的地址，`open: true`
- `closed` 模式清空地址，`open: false`

需要配置两个环境变量（或用 GitHub 插件直接改文件）：

```bash
GH_REPO="zyf375/forum-gateway"
GH_TOKEN="只对该仓库有 Contents 读写权限的 fine-grained token"
```

> GitHub Pages 有 1–3 分钟 CDN 缓存，刚更新时可能还跳到旧地址。

## 注意

- 这只解决“入口地址固定”，论坛本身仍然是 Flask，跑在云主机上，Pages 不承担任何后端功能
- token 只给这一个仓库、只给 Contents 权限
