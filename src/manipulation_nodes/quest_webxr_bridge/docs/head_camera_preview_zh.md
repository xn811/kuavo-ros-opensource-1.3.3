# Quest 3 WebXR 头部相机预览

启动桥接时设置 `enable_head_camera:=true`，即可在沉浸模式
显示头部彩色相机。默认关闭；不传参数或指定 `false` 时，不订阅视频、不分配图像缓存。
视频开关独立于 `enable_head` 和 `publish_startup_head`，可以只预览图像。

## 真机双手遥操与相机预览

按[真机安装说明](../INSTALL_zh.md#6-加载桥接环境并启动)进入桥接环境并配置 ROS 网络。
首次只检查连接、头显追踪和相机时，按安装说明保持两项真机运动许可为 `false`。

以下示例用于已完成现场姿态和自动准备路径检查后的运行。将证书和私钥改为当前环境内可见的绝对路径。

```bash
roslaunch quest_webxr_bridge quest_webxr_real.launch \
  teleop_side:=both \
  enable_thumb_swing:=false \
  cert_file:=/absolute/path/to/cert.pem \
  key_file:=/absolute/path/to/key.pem \
  start_ik:=true \
  enable_output:=false \
  enable_head:=false \
  publish_startup_head:=false \
  allow_real_motion:=true \
  real_pose_reviewed:=true \
  enable_head_camera:=true \
  head_camera_topic:=/cam_h/color/image_raw/compressed \
  head_camera_view_ratio:=0.5 \
  head_camera_fps:=20
```

在 Quest 3 浏览器打开以下地址，将两处 `<EDGE_BROWSER_IP>` 替换为证书对应的桥接计算机地址。

```text
https://<EDGE_BROWSER_IP>:8012/?ws=wss://<EDGE_BROWSER_IP>:8012&client=201
```

`<EDGE_ROS_IP>` 是机器人端访问桥接计算机所用的 ROS 地址，`<ROBOT_MASTER_IP>` 是 ROS Master 地址。
浏览器使用 Quest 能访问的 `<EDGE_BROWSER_IP>` 和端口 `8012`。

打开页面后允许手部追踪并进入沉浸模式。相机节点应已向同一个 ROS Master 发布图像。
需要检查时，在同样 source 环境的另一个容器终端执行：

```bash
rostopic hz /cam_h/color/image_raw/compressed
```

## 显示与参数

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `enable_head_camera` | `false` | 启动时开启/关闭相机预览 |
| `head_camera_topic` | `/cam_h/color/image_raw/compressed` | JPEG/PNG `sensor_msgs/CompressedImage` 话题 |
| `head_camera_view_ratio` | `0.67` | 画面投影宽度占双眼共同可见区域的比例，范围 `(0, 1]` |
| `head_camera_fps` | `20` | 预览接收及推送帧率上限，范围 `[1, 60]` |

画面位于正前方略偏下，随头显旋转和移动，双眼显示同一幅单目图像。保持原始宽高比，
高度也受可见区域限制；竖幅图像会因高度限制而减小宽度。因此 `0.67` 表示约三分之二
可见宽度，不表示视野面积或相机自身 FOV 的三分之二。
进入 WebXR 后按实际双眼投影校准尺寸；进入前使用保守的默认投影。
其余区域保留现有 WebXR 场景，不会自动变成 Quest 的现实透视画面。
手势状态和倒计时显示在视频上方。

首次无图时显示 `WAITING FOR HEAD CAMERA`；超过 1 秒没有新图像时移除旧画面并显示
`HEAD CAMERA DISCONNECTED`，恢复来帧后自动继续。预览故障不改变遥操状态机，原有的
手部追踪和运动安全限制继续独立生效。

图像经过同一个 8012 HTTPS/WSS 服务，复用现有证书，无需额外开放视频端口。
缓存最多一张、每帧最多 4 MiB，直接传递编码图像，不对源话题修改或重编码。
实际预览帧率还取决于相机帧率、无线网络和头显解码速度；若卡顿，先把
`head_camera_fps` 调到 `10` 或 `15`。关闭预览需重新启动桥接并指定
`enable_head_camera:=false`。
