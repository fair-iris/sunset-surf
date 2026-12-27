# 落日冲浪 · Sunset Surf

原创 MotionOS 体感冲浪小游戏。45 秒内左右移动，穿过浮标门，连续过门可获得额外分数。

## 试玩

- `sunset-surf-camera.html`：在 Chrome 中直接打开，点击开启摄像头，将面部对准校准框，再点击校准并开始。游戏使用本地画面追踪左右移动，不录制或上传视频。
- `sunset-surf.html`：离线键盘、鼠标和触屏试玩版。左右方向键或 A/D 移动，Enter 开始，P/Esc 暂停。
- `sunset-surf.motiongame.json`：MotionGame 1.0 游戏包，供 MotionOS Web Manager 协议校验及登记。

## MotionOS 接口

游戏包版本 1.0.0，入口为 `game/index.html`，声明 `head.x`，权限为空。宿主通过 `postMessage` 提供动作数据，格式如下。

```json
{"type":"motionplay:input","version":"1.0","headX":0.5}
```

头部位置范围为 -1 至 1；null 表示信号丢失。摄像头试玩页为独立宿主，使用校准后的图像模板追踪，效果受光线、遮挡及姿态影响。

## 验证

原装 Creator Kit 打包和协议检查已通过，游戏入口与离线 HTML 一致。摄像头版已在 Chrome 中打开并启用摄像头，追踪准确度尚需真人试玩验证。
