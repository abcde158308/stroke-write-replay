# 轨迹数据协议 v6

## 顶层结构

```json
{
  "version": 6,
  "copy": { "char": "永", "font": "KaiTi, STKaiti, serif" },
  "source": { "width": 1200, "height": 1600 },
  "strokes": [
    { "points": [ { "x": 0.3633, "y": 0.3106, "t": 0, "p": 0.5 } ] }
  ]
}
```

## 字段

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `version` | number | 是 | 协议版本，当前 6 |
| `copy.char` | string | 否 | 字帖底字，缺省「永」 |
| `copy.font` | string | 否 | 字帖字体，CSS font-family |
| `source.width` | number | 建议 | 采集画布逻辑宽度，用于像素坐标归一化 |
| `source.height` | number | 建议 | 采集画布逻辑高度 |
| `strokes` | array | 是 | 笔画数组，一笔一个元素 |

## points

| 字段 | 范围 | 说明 |
| --- | --- | --- |
| `x` | 0 ~ 1 | 归一化横坐标，以采集画布左边界为 0 |
| `y` | 0 ~ 1 | 归一化纵坐标，以上边界为 0 |
| `t` | number | 相对时间戳（ms），决定回放节奏 |
| `p` | 0 ~ 1 | 可选笔压，缺省视为 0.5 |

## 约束

1. 同一条 stroke 内 `t` 建议严格递增（相等不报错，但会丢失时序细节）。
2. `x / y` 统一为归一化值，或统一为像素值 + 有效 `source`，不要混用。
3. `p` 可省略；省略与 0.5 等价。

## 兼容

| 输入 | 处理 |
| --- | --- |
| `x` 或 `y` 大于 1，且 `source` 有效 | 按 `source` 归一化 |
| 缺少 `p` | 按 0.5 渲染 |
| 缺少 `source` 且坐标为像素值 | 超出 0~1 的部分裁到边界，需补 `source` |
| `version` 低于 6 | 忽略 `p`，其余照常 |

## 端上转换

```js
const point = {
  x: rawX / canvasWidth,
  y: rawY / canvasHeight,
  t: Date.now() - recordStartTime,
  p: pressure || 0.5
};
```
