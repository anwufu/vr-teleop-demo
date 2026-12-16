# VR Teleop · Visual Tracking Sim

**在线 demo：** https://anwufu.github.io/vr-teleop-demo/

一个基于 **Three.js / WebXR** 的机械臂遥操作小仿真：机械臂末端跟随移动目标，HUD 实时显示末端跟踪误差和渲染帧率；支持自动跟随和鼠标/键盘手动控制。

> 个人 demo，不是实验室项目，也不是真实机器人/VR 头显实测。用于展示遥操作交互、2 连杆 IK、目标跟随误差可视化。WebXR 入口需要支持 WebXR 的浏览器或头显。

![screenshot](screenshot.png)

## 功能

- 机械臂 2 连杆 IK：底座 yaw + 肩/肘关节，跟随空间中的移动目标；
- 自动跟随 / 手动控制：
  - `A` / `D`：底座旋转
  - `W` / `S`：肩部
  - `Q` / `E`：肘部
  - `Space`：自动 / 手动切换
  - 鼠标拖动：旋转视角
- HUD 实时显示：末端跟踪误差（m）、渲染帧率（FPS）、当前模式；
- WebXR 入口：在支持 `immersive-vr` 的设备/浏览器上显示 VR 按钮；
- 单文件 `index.html`，无需构建，Three.js 通过 CDN 加载。

## 运行

```bash
cd vr-teleop-demo
python -m http.server 8765
# 浏览器打开 http://127.0.0.1:8765/
```

## 说明

- 桌面仿真中 HUD 末端误差约 0.04–0.06 m（取决于目标运动相位和帧率）；
- 没有接真实机器人、相机、VR 手柄或 ROS；仅做交互/可视化演示；
- 如果后续接真实设备，需要补充：相机标定、手眼标定、通信延迟、控制频率、安全限位。
