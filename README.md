# 比亚迪超级 e 平台 · 1000V 高压三电系统 3D 交互演示

> **BYD Super e Platform · 1000V High-Voltage 3-Electric-System Three.js 3D Interactive Demo**

**单文件 HTML · 零依赖 · 双击即跑**

基于比亚迪 2025-03-17 发布的「超级 e 平台」官方资料，用 Three.js + 自定义粒子着色器 + Web Audio 实时合成，把 BMS / VCU / MCU 三电系统的电控逻辑和能量流做进了一个可交互的 3D 场景。包含兆瓦闪充、1500V SiC 逆变器、3 万转永磁同步电机、刀片电池内部剖切、高压预充回路、热失控告警等专业工程细节。

---

## 🚀 快速开始

```
双击 index.html 即可在浏览器中打开
```

| 要求 | 说明 |
|---|---|
| 文件 | 只需一个 `index.html`（约 88 KB） |
| 网络 | 首次加载需从 CDN 拉 Three.js 0.160（自动探测 npmmirror → unpkg → jsdelivr） |
| 浏览器 | Chrome / Edge 最新版（需支持 WebGL2、Web Audio API、Web Speech API） |
| 代理 | `file://` 直接打开；若 CDN 被墙请开代理或切 `?q=fixed` 关闭自适应降级 |
| 音频 | 浏览器首次交互解锁（点一下 / 按一下键即可） |

---

## ✨ 功能特性

### 3D 可视化
- **车头 3D 车身**：参数化 loft 曲面 + MeshPhysicalMaterial 金属烤漆（clearcoat + 金属闪粉噪点）
- **刀片电池包**：20 节 InstancedMesh 半透明发光，支持剖切视图显示电芯
- **VCU 散热片** / **MCU 永磁同步电机**：带旋变反馈、8 极转子
- **实时阴影 + GTAO + HDR 钳制 + UnrealBloom + ACES OutputPass** 的后期管线

### 自定义粒子着色器
- 8 路高压母线粒子路径（青色，速度随工况变化）
- 2 路 CAN 总线粒子（紫色）
- 2 路**兆瓦闪充金色粒子流**（独立 DataTexture `chgU`）
- 顶点着色器实现三维条带拖尾 + 头部点精灵 + camera-facing cross tangent

### 5 个交互状态

| 状态 | 按钮 | 母线电压 | 电流 | 功率 | 电机转速 |
|---|---|---|---|---|---|
| 高压上电 | HV | 1000V | 预充 950V | — | — |
| 驱动 | DRIVE | 965V | 600A | **+580 kW** | 21000 rpm |
| 动能回收 | REGEN | 1010V | 220A | **−220 kW** | 制动中 |
| **兆瓦闪充** | CHARGE | 1000V | **1000A** | **+1000 kW (1 MW)** | — |
| 热失控 | THERMAL | 告警 | — | — | >120℃ 触发 |

### 9 章专业讲解 + Web Speech 中文语音
1. 超级 e 平台总览
2. BMS 闪充电池（内阻降 50% / 10C 倍率）
3. VCU 千伏握手分配功率
4. MCU 1500V SiC 逆变器 / 3 万转 / 580kW
5. 千伏高压上电（主负 → 预充 → 主正）
6. 驱动工况（965V / 600A / +580kW / 21000rpm）
7. 动能回收（1010V / 220A / −220kW）
8. **兆瓦闪充**（1000V×1000A / 1MW / 10C / 1 秒 2 公里 / 5 分钟 400 公里）
9. 热失控告警（>120℃ 触发 fault）

每章含相机机位聚焦动画、场景动作、4 个技术知识点标签。

### Web Audio 实时合成音效（零资源）
- 持续 50Hz 母线嗡鸣（闪充时加强）
- 1500V SiC 逆变器啸叫（音高跟随电机转速）
- 事件音效：`click / step / relay / up / down / drive / regen / charge / alarm / crackle / fault / reset / warn`
- 语音讲解时主音量 ducking（0.85 → 0.3）

### 实时数据面板
- 母线电压 / 电流 / 功率 / 电机转速 / 电池温度 / SOC
- 预充回路状态 / 绝缘电阻 **5.20 MΩ** / HVIL / 充电倍率 **10C**
- FPS / DPR 自适应画质（FPS < 24 自动降 DPR → 关 AO）

### 交互
- 鼠标拖拽 OrbitControls 自由视角
- ← / → 键切换讲解章节
- 自动演示序列：`hv(3.5s) → drive(6s) → regen(6s) → charge(7s) → idle(3s) → thermal(8s) → reset(3.5s)`
- 暴露到 `window.__app`：camera / controls / S / V / scene / bloom / gtao / CH / NARR / AU / sfx / setBodyMode / startTour / stopTour / chgGrp / chgU 等

---

## 🎛️ 兆瓦闪充 3D 场景

闪充时车尾充电口（`PORT=[-2.36, 0.60, 0]`，旋转 −π/2）自动弹出，地面升起全液冷闪充终端（`PYL=[-3.4, 0, 0]`，1360kW 桩功率），液冷枪线从终端水平接入充电口，电池包左端注入 **金色 1MW 粒子流**（`COL.charge = 0xffd21a`，速度 9，强度 1）。

讲解相机机位 `CAM.charge = [-3.9, 1.85, 4.3]`，从左侧后方透视整个充电过程。

---

## 🧩 技术栈

```
Three.js 0.160 + ES Module + importmap
  ├── EffectComposer( HalfFloatRenderTarget + MSAA 4x )
  ├── GTAOPass( samples 16, pd 16, radius 0.32 )
  ├── 自写 HDR 钳制 ShaderPass( clamp 0-3, NaN→0 )
  ├── UnrealBloomPass( strength 0.5, radius 0.5, threshold 1.0 )
  └── OutputPass( toneMapping=ACES, exposure=1.12 )

自定义粒子着色器
  ├── buildFlow() 生成 DataTexture( 128×R, Float, RGBA )
  ├── FLOW_VS: fract(y + phase/L * z) 取头部，cross(tangent, toCam) 三维条带
  └── HEAD_VS: 同路径点 + gl_PointSize 限制防飞行放大

Web Audio API (AudioContext + OscillatorNode + GainNode + BiquadFilterNode)
Web Speech API (SpeechSynthesis，正则切句 /[^。！？；]+[。！？；]?/g)
```

---

## ⌨️ 快捷键

| 键 | 功能 |
|---|---|
| ← / → | 上一章 / 下一章讲解 |
| H / D / R / C / T | 高压上电 / 驱动 / 回收 / 闪充 / 热失控 |
| 空格 | 切换自动演示 |
| 鼠标拖拽 | 自由视角 |
| 滚轮 | 缩放 |

---

## 🧪 调试接口

浏览器控制台可直接操作：

```js
// 切换工况
__app.setBodyMode('charge')  // hv / drive / regen / charge / thermal / idle
__app.setBodyMode('thermal', true)  // thermal 第二个参数为 true 触发 fault

// 读取实时状态
__app.S   // { hv, mode, thermal, fault, thermalT, auto, ... }
__app.V   // { speed, col, pack, glow, inten, vib, rotor, volt, amp, kw, rpm, temp, soc, ... }

// 开启自动演示
__app.startTour()
__app.stopTour()

// 手动触发讲解
__app.showChapter(7)  // 0-8

// 调节闪充粒子
__app.chgU.uSpeed.value = 12
__app.chgU.uIntensity.value = 1.5

// 改画质
location.search = '?q=fixed'  // 关闭自适应降级
```

---

## ⚠️ 已知限制

- **Web Audio 解锁**：浏览器自动播放策略要求首次交互后才能出声，首次点开先点一下画面
- **file:// CDN CORS**：npmmirror 可用，jsdelivr 不通，unpkg 偶尔超时；推荐挂代理
- **Edge SwiftShader**：约 2-3 FPS 可跑通但不代表真实显卡性能
- **真实显卡**：建议 Chrome / Edge + 独显打开，首次加载 CDN 约 1-2 秒
- **GTAO 白斑**：已通过 HDR 钳制 + clearcoatRoughness 非零 + overrideVisibility 包装规避

---

## 📊 官方数据口径（已融入数值）

| 参数 | 数值 |
|---|---|
| 平台发布 | 2025-03-17 比亚迪超级 e 平台 |
| 母线 idle | 1000 V |
| 驱动工况 | 965 V / 600 A / **+580 kW** / 21000 rpm |
| 动能回收 | 1010 V / 220 A / **−220 kW** |
| 兆瓦闪充 | 1000 V × **1000 A** / **1 MW** / 10C |
| 热失控告警 | > 120 ℃ |
| 绝缘电阻 | 5.20 MΩ |
| 预充判定 | 950 V |
| 电机 | 1500V SiC · 3 万转 · 580 kW · 16.4 kW/kg |
| 闪充终端 | 全液冷 · 1360 kW 桩功率 |
| 首发车型 | 汉 L EV（82.4 kWh 刀片电池）· 唐 L |

---

## 📁 文件结构

```
index.html   ← 全部代码（HTML + CSS + JS + 自定义 GLSL）
README.md    ← 本文件
```

真的只有这两个。想改讲解文案找 `CH[i]`，想调闪充数值找 `S.mode==='charge'` 分支，想加状态就在 `CAM`、`CH`、按钮组里各加一处。

---

## 🔗 相关链接

- 比亚迪超级 e 平台发布会（2025-03-17）
- [repo](https://github.com/rallait/byd-super-e-platform-3d)

---

*Powered by Three.js · Web Audio API · Web Speech API · 比亚迪超级 e 平台官方资料*
