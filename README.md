# stroke-write-replay

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Protocol](https://img.shields.io/badge/protocol-v6-2563eb.svg)](docs/data-protocol.md)
[![Release](https://img.shields.io/badge/release-v1.2-success.svg)](#%E7%89%88%E6%9C%AC%E5%8E%86%E5%8F%B2)

汉字笔迹轨迹采集与时序回放。适合头部追踪写字、手绘板、平板练字，以及端上采集点位、H5 回放的场景。

在线 Demo：https://abcde158308.github.io/stroke-write-replay/

![预览](preview.svg)

## 功能

采集侧

- 4 种笔触：细钢笔 / 硬笔楷书 / 毛笔 / 铅笔（笔宽随笔压变化）
- 4 种背景：米字格 / 田字格 / 横线 / 空白
- 单字字帖：上一字 / 下一字 切换（内置常用字序列）
- 鼠标与触屏都能采集，兼容 Touch / Pressure 事件
- 坐标实时归一化为 0~1，带时间戳 `t` 与可选笔压 `p`
- 一键下载 JSON / PNG

回放侧

- 按时序逐点回放，倍速 0.2~3
- 平滑开关（仅渲染层，不改原始 JSON）
- 两种映射：等比居中（contain）/ 拉伸铺满（stretch）
- 回显板可自定义宽高，采集板与回显板尺寸不同也对得齐
- 直接粘贴端上（Android / iOS / MediaPipe）上报的 JSON
- `window.receiveStrokeData(json)`：App / WebView 一行注入即可回放
- 像素坐标直传也能用：填好 `source` 自动归一化
- 硬件像素比适配，高分屏不发虚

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
| 左侧采集 | 选笔触 / 背景 / 字帖字，手写后实时生成归一化 JSON |
| 右侧回放 | 选映射 / 板宽高 / 倍速，按 `t` 时序还原写字过程 |

## 数据协议

```json
{
  "version": 6,
  "copy": { "char": "永", "font": "KaiTi, STKaiti, serif" },
  "brush": "kai",
  "source": { "width": 1200, "height": 1600 },
  "strokes": [
    { "points": [ { "x": 0.36, "y": 0.31, "t": 0, "p": 0.5 } ] }
  ]
}
```

完整字段说明见 `docs/data-protocol.md`，端上桥接见 `docs/bridge-example.md`，踩过的坑见 `docs/faq.md`。

## 发布到 GitHub Pages

仓库内置 `.github/workflows/pages.yml` 与 `.nojekyll`，推送到 `main` 后到 Settings → Pages → Source 选 GitHub Actions 即可出站。详细步骤见 `DEPLOY.md`。

## 版本历史

### v1.3

- 修复回放计时错误：`Date.now()` 与轨迹时间戳混用，导致点播放瞬间画完
- 修复短笔迹平滑坪陷：3 个点的笔迹做滑动平均会被平成一个点（端上压缩数据常见）
- 回放前先整条平滑再按时间裁剪，消除笔画末端抖动
- 导出 PNG 改用同步 `toDataURL`，在点击手势内触发下载（Safari 兼容）

### v1.2

- 新增协议 `v6`：`points[].p` 笔压字段（0~1，缺省 0.5）
- 新增 `source{width,height}`：像素坐标直传自动归一化
- 新增百速、平滑开关、`window.receiveStrokeData()`
- dpr 适配

### v1.0

- 归一化坐标采集与回显、米字格单字字帖、时序回放基础能力

## Roadmap

- [x] 归一化坐标跨尺寸适配
- [x] 时序回放与倍速
- [x] 笔迹平滑开关
- [x] 笔压字段 `p`
- [x] 像素坐标自动归一化
- [x] 4 种笔触 / 4 种背景 / 字帖切字
- [x] 等比居中与拉伸两种映射
- [ ] 贝塞尔曲线平滑
- [ ] 导出 SVG / GIF / WebM
- [ ] 笔顺校验
- [ ] 多字字帖与分页

## License

MIT
