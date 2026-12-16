# stroke-write-replay

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Protocol](https://img.shields.io/badge/protocol-v6-2563eb.svg)](docs/data-protocol.md)
[![Release](https://img.shields.io/badge/release-v1.2-success.svg)](#%E7%89%88%E6%9C%AC%E5%8E%86%E5%8F%B2)

汉字笔迹轨迹采集与时序回放。适合头部追踪写字、手绘板、平板练字，以及端上采集点位、H5 回放的场景。

在线 Demo：https://abcde158308.github.io/stroke-write-replay/

![预览](preview.svg)

- 原生 HTML + Canvas，零依赖、零构建，静态托管即可运行
- 归一化坐标（0~1），采集画布与回显画布尺寸不一致也自动对齐
- 时序回放保留原始时间戳，可调倍速
- 米字格单字字帖，可自定义汉字与字体
- 鼠标与触屏都能采集，兼容 Pointer / Touch 事件
- 可选笔压 `p`（v6 协议），无压感设备固定 0.5
- JSON 导入导出，可直接对接 Android / iOS / MediaPipe 上报数据
- 像素坐标直传也能用：填好 `source` 即自动归一化
- 平滑为渲染层开关，不修改原始 JSON
- 高分屏 dpr 适配，JSON / PNG 导出

## 快速开始

```bash
git clone https://github.com/abcde158308/stroke-write-replay.git
cd stroke-write-replay
```

直接双击 `index.html`，或用任意静态服务器：

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 面板说明

| 面板 | 作用 |
| --- | --- |
| 左侧采集 | 米字格手写，实时生成归一化 JSON |
| 右侧回放 | 粘贴 / 加载 JSON，按 `t` 时序还原写字过程 |

导出：`导出 JSON` 保存 `stroke.json`；`加载 JSON` 读取文本框内容。

## 数据协议

```json
{
  "version": 6,
  "copy": { "char": "永", "font": "KaiTi, STKaiti, serif" },
  "source": { "width": 1200, "height": 1600 },
  "strokes": [
    { "points": [ { "x": 0.36, "y": 0.31, "t": 0, "p": 0.5 } ] }
  ]
}
```

完整字段说明见 `docs/data-protocol.md`，端上桥接见 `docs/bridge-example.md`。

## 端上像素坐标也能直接用

如果端上上报的是像素坐标，只要 `source.width / source.height` 填采集画布真实尺寸，回放端会自动归一化：

```js
window.receiveStrokeData(JSON.stringify(payload));
```

## 发布到 GitHub Pages

仓库内置 `.github/workflows/pages.yml` 与 `.nojekyll`，推送到 `main` 后到 Settings → Pages → Source 选 GitHub Actions 即可出站。详细步骤见 `DEPLOY.md`。

## 版本历史

### v1.2

- 新增协议 `v6`：`points[].p` 笔压字段（0~1，缺省 0.5）
- 新增 `source{width,height}`：像素坐标直传自动归一化，端上不用再做除法
- 新增回放控制：`倍速`（0.2~3）、`平滑`开关（仅渲染层，不改原始 JSON）
- 新增 `window.receiveStrokeData(json)`：App / WebView 一行注入即可回放
- 修复：同 stroke 内 `t` 相等导致丢点、像素与 0~1 混传导致笔迹错位
- dpr 适配，高分屏不再发虚

### v1.0

- 归一化坐标采集与回显、米字格单字字帖、时序回放基础能力

## Roadmap

- [x] 归一化坐标跨尺寸适配
- [x] 时序回放与倍速
- [x] 笔迹平滑开关
- [x] 笔压字段 `p`
- [x] 像素坐标自动归一化
- [ ] 贝塞尔曲线平滑
- [ ] 导出 SVG / GIF / WebM
- [ ] 笔顺校验
- [ ] 多字字帖与分页

## License

MIT
