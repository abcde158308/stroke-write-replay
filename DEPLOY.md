# 发布到 GitHub Pages

仓库已内置 `.github/workflows/pages.yml` 与 `.nojekyll`，推上去就能自动出站。

## 步骤

1. 打开仓库 Settings → Pages → Build and deployment → Source 选 **GitHub Actions**。
2. 等 Actions 里 `Deploy static demo to Pages` 变绿。
3. 访问：

```
https://abcde158308.github.io/stroke-write-replay/
```

## 不想用 Actions 也可以

Settings → Pages → Source 选 **Deploy from a branch**，分支 `main`、目录 `/ (root)`。

## 注意事项

- 仓库根目录必须是 `index.html`，否则 Pages 打开是文件列表。
- 协议文档在 `docs/` 下，可直接在 GitHub 里浏览，不会被 Pages 当成首页。
- 换自定义域名时，在 Pages 配 CNAME 即可，`index.html` 无需改动。
