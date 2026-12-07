# 大庚剑阵 · 炫彩仙侠版

> 540 把飞剑、四种阵法、鼠标御剑。单文件 WebGL 演示，打开就能玩。

一个纯前端的仙侠风飞剑阵法演示：用 `three.js` + `@react-three/fiber` 在浏览器里实时驱动 **540 把独立飞剑**（InstancedMesh，一次 draw call），
配 `Bloom` 泛光后处理、粒子星空背景，并支持 **MediaPipe 手势识别** —— 对着摄像头比手势就能切换阵法。

![游龙阵型](screenshots/shot-live-dragon.jpg)

## 四种阵型

| 莲花阵型 · LOTUS | 游龙阵型 · DRAGON |
|---|---|
| ![莲花](screenshots/shot-lotus.jpg) | ![游龙](screenshots/shot-dragon.jpg) |
| 飞剑绕轴层层绽放，收束成莲台剑轮 | 飞剑沿着鼠标轨迹游动，拖出一条剑龙 |
| **护盾阵型 · SHIELD** | **大庚剑阵 · DA_GENG** |
| ![护盾](screenshots/shot-shield.jpg) | ![大庚](screenshots/shot-dageng.jpg) |
| 飞剑按球面均匀分布，结成一个 360° 剑罡护罩 | 环形排布成阵，中心悬浮一柄巨剑 |

## 快速开始

不需要构建、不需要 `npm install`：**双击 `index.html` 直接用浏览器打开即可**（Chrome / Edge / Firefox 均可）。

也可以起个本地服务（推荐，避免个别浏览器对 `file://` 的限制）：

```bash
# Python
python -m http.server 8123
# 然后访问 http://127.0.0.1:8123/index.html
```

> 首次打开会有 6–10 秒白屏，那是在从 CDN（esm.sh）拉 three / R3F / MediaPipe，属于正常现象。

## 玩法

| 操作 | 效果 |
|---|---|
| 移动鼠标 | 御剑飞行，飞剑跟随光标 |
| 点击底部按钮 | 切换 莲花 / 游龙 / 护盾 / 大庚剑阵 |
| 点击右上「剑身灵韵」 | 切换剑光配色：青竹 / 赤霄 / 寒霜 / 紫霄 / 庚金 / 幻彩 |
| 对摄像头比手势 | 握拳 / 剑指 / 展开手掌 · 单手比剑指划轨迹 |
| 5 秒不动鼠标 | 自动巡航模式 |

摄像头权限被拒绝也完全不影响使用，会自动回退到鼠标模式。

## 技术要点

- **单文件交付**：HTML + JSX 内联，浏览器端 Babel 现编，改完刷新即生效。
- **540 把飞剑 = 1 次 draw call**：`InstancedMesh` + `setMatrixAt` 逐帧写入，外圈再用一层锥形 aura 做剑芒。
- **自定义飞行物理**：每把剑有独立速度向量，`desired - velocity` 得到转向力并按 `steerForce` 限幅，于是有惯性、有迟滞、不抖。
- **剑体几何体合并**：剑身 + 剑格 + 剑柄 + 剑首四段 `LatheGeometry/Cone/Cylinder/Octahedron` 合并成一个 geo；
  注意三者索引状态不同，必须先 `toNonIndexed()` 再 `mergeGeometries()`，否则会抛
  `All geometries must have compatible attributes; make sure index attribute exists among all geometries, or in none of them`。
- **Bloom 泛光**：`@react-three/postprocessing` 的 `Bloom` + `luminanceThreshold`，让剑光有真正的过曝感。
- **手势识别**：MediaPipe `HandLandmarker` 走 GPU delegate，取食指/中指关键点判断「剑指」，掌心位移映射为轨迹点。

## 目录结构

```
.
├── index.html              # 全部代码（HTML + CSS + JSX）
└── screenshots/            # README 用的截图
```

## 许可

MIT
