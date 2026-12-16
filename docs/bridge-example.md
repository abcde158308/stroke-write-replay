# 端上桥接示例

## 1. App / WebView 注入数据

页面暴露了全局方法，端上拿到 JSON 字符串后直接调用：

```js
// Android WebView
webView.evaluateJavascript(
  "window.receiveStrokeData(" + JSON.stringify(jsonString) + ");",
  null
);
```

```js
// H5 内部实现（已内置）
window.receiveStrokeData = function (jsonStr) {
  document.getElementById('strokeJsonIn').value = jsonStr;
  document.getElementById('importJson').click();
};
```

## 2. Android（Kotlin）采集示例

```kotlin
val payload = JSONObject().apply {
  put("version", 6)
  put("copy", JSONObject().put("char", "永"))
  put("source", JSONObject().put("width", viewWidth).put("height", viewHeight))
  put("strokes", strokesJsonArray)
}
webView.evaluateJavascript("window.receiveStrokeData(${JSONObject.quote(payload.toString())})", null)
```

单个点：

```kotlin
fun toPoint(event: MotionEvent, startMs: Long): JSONObject = JSONObject().apply {
  put("x", (event.x / viewWidth).toDouble())
  put("y", (event.y / viewHeight).toDouble())
  put("t", System.currentTimeMillis() - startMs)
  put("p", event.pressure.coerceIn(0f, 1f).toDouble())
}
```

## 3. iOS（Swift）采集示例

```swift
let point: [String: Any] = [
  "x": touch.location(in: canvas).x / canvas.bounds.width,
  "y": touch.location(in: canvas).y / canvas.bounds.height,
  "t": Int(Date().timeIntervalSince1970 * 1000) - startMs,
  "p": Double(touch.force / touch.maximumPossibleForce)
]
```

## 4. MediaPipe 头部写字

1. FaceMesh / FaceLandmarker 取鼻尖或头部姿态投影点，得到屏幕像素坐标。
2. 除以相机画面宽高，得到 `x / y`。
3. 张嘴、眨眼等动作作为抬笔 / 落笔信号，落在两条 stroke 的切换上。
4. 抖动在端上先做一次低通滤波，回放端 `平滑` 开关可再叠一层。

```js
const nx = noseTip.x / videoWidth;
const ny = noseTip.y / videoHeight;
```

## 5. 像素坐标直传（推荐）

若不想在端上做除法，可直接传像素坐标，只要 `source` 填真实画布尺寸，页面会自动归一化：

```json
{
  "version": 6,
  "source": { "width": 1200, "height": 1600 },
  "strokes": [{ "points": [{ "x": 436, "y": 497, "t": 0 }] }]
}
```

注意：所有点必须统一为像素值，不能一部分像素、一部分 0~1。
