# TERRA MAX — 单文件交互式三维地球 / Single-file Interactive 3D Earth

[中文](#中文) | [English](#english)

> 拖动手中的行星，观察昼夜、太阳直射点、节气与城市灯光如何随时刻更替。
> Turn a planet in your hands and watch day/night, the subsolar point, solar terms and city lights change with time.

| 中文界面 | English UI |
| :---: | :---: |
| ![中文界面](globe-preview.png) | ![English UI](globe-preview-en.png) |

![球面测距](globe-measure-preview.png)

---

## 中文

### 项目简介

**TERRA MAX** 是一个完全运行在浏览器里的三维地球演示项目，所有内容都封装在**一个 HTML 文件**中：

- 无需服务器、无构建步骤、无外部 JS/CSS/字体/图片请求
- 无 Three.js、无地图库、无框架，纯原生 WebGL + Canvas 2D + JavaScript
- 双击 `globe.html` 即可离线运行，也可以直接部署到 GitHub Pages
- 内置 **中文 / English 实时切换**，不刷新页面、不丢失当前状态

它的目标不是做一个“能转的地球”，而是把**真实时间、太阳位置、昼夜变化、季节、测量和观感**放进同一个自洽的模型里。

### 核心亮点

- **8K 地表 + 8K 夜景 + 4K 云层 / 法线 / 海面掩膜**，触屏或低显存设备自动使用 2K 轻量贴图
- **WebGL 光线—球体求交渲染**，不是传统球体网格模型
- **与帧率无关的时间引擎**：×3600 就是现实 1 秒推进 1 小时
- **时间跳转并暂停**、`−1天 / +1天`、四季节气直达
- **太阳直射点**、昼夜状态、太阳高度/方位、昼长、地方太阳时
- **36 座城市**，显示当地民用时间与日照信息
- **球面测距**：大圆距离、初始方位角、地球表面大圆弧
- **约 850 万像素 PNG 导出**，不包含界面面板
- **中英文即时切换**，语言选择本地持久化
- **渐进式加载**：先显示 2K 预览，再在后台升级到 8K/4K 纹理
- **自适应渲染分辨率**与低性能回退模式

### 快速开始

1. 下载或克隆仓库
2. 用现代浏览器直接打开 `globe.html`
3. 必要时允许 WebGL（默认开启硬件加速即可）

不需要 npm、构建工具或联网。

### 部署到 GitHub Pages

1. 把 `globe.html`、`globe-preview.png`、`globe-preview-en.png`、`globe-measure-preview.png` 推到 `main` 分支
2. 打开仓库 **Settings → Pages**
3. **Build and deployment** 选择 `Deploy from a branch`
4. 分支选 `main`，目录选 `/ (root)`，保存
5. 稍等片刻后访问：

`https://<你的用户名>.github.io/<仓库名>/globe.html`

如果希望根路径直接打开，把 `globe.html` 重命名为 `index.html` 即可。

英文启动参数：

`https://<你的用户名>.github.io/<仓库名>/globe.html?lang=en`

### 功能

#### 渲染

- 全屏片元着色器中的射线—球体求交
- 地表、夜景、云层、法线、海面掩膜独立贴图
- 昼夜混合与晨昏线
- 夜间城市灯光
- 法线贴图驱动的山脉与海底地形起伏，可独立开关
- 独立海面高光
- 云层漂移与白天云影
- 大气散射/边缘辉光
- 程序生成的深空星场
- 晨昏线、经纬网与回归线

#### 时间与天文

- 由儒略日计算太阳视黄经、黄赤交角、赤纬、赤经与格林尼治恒星时
- 由此得到太阳直射点与昼夜分界
- 默认 `1 秒 = 1 小时 (×3600)`，可切换实时、分/秒、时/秒、天/秒
- 模拟时间按真实流逝时间推进，不受帧率影响
- 加速时主时钟自动切换为小时/天精度，悬停可看精确 UTC / 北京时间
- 时间跳转按北京时间（UTC+8）解释，跳转后自动暂停
- 节气按钮二分求解太阳视黄经达到 0°/90°/180°/270° 的时刻
- 月相近似计算与图标
- 地方太阳时、太阳高度、太阳方位、昼长

#### 观测与工具

- 36 座城市与任意坐标点选取
- 点击地球读取经纬度、太阳高度与昼夜状态
- 双击聚焦
- 两点球面测距
- 太阳直射点一键定位（暂停并居中）
- 一键复制坐标
- 昼夜图层、夜景灯光、大气、经纬网、城市标注、地形起伏 6 个图层
- 纯净模式、全屏、移动端抽屉布局、响应式适配，以及横屏/窄屏适配
- 时段跳转：`−1天` / `+1天`
- 时间线、观测数据和帮助说明

#### 双语与界面

- 左上角「时间引擎 / Time Engine」标题旁的 `中文 | EN` 切换
- 键盘快捷键 `L`
- 语言选择写入 `localStorage`
- 也支持 `?lang=en` / `?lang=zh`
- 中英文各有一份完整使用说明
- 日期格式、节气名、月相名、方位角、提示消息、城市名、Canvas 标签都随语言切换
- 切换语言不会重置模拟时间、视角、暂停状态、图层或测距点
- 中文/英文切换可在帮助弹窗打开时直接按 `L` 完成

#### 导出与稳健性

- 按 `P` 渲染约 850 万像素 PNG
- 导出包含星空、地球、观测标注与水印，不含 HTML 面板
- 如果后台纹理升级尚未完成，导出会等待高清纹理就绪
- 纹理加载失败、着色器编译失败、WebGL 上下文丢失均有独立错误提示
- 错误界面提供“重新加载”按钮
- 支持 `prefers-reduced-motion`
- WebGL 分辨率按设备性能自动降档，并有关闭毛玻璃/星空漂移的轻量回退

### 操作

| 操作 | 说明 |
| :--- | :--- |
| 拖动地球 | 旋转视角 |
| 滚轮 / 双指 | 缩放视图 |
| 单击 | 选取观测点 |
| 双击 | 聚焦该位置 |
| 空格 | 暂停 / 继续仿真 |
| 方向键 | 轻微旋转视角 |
| `+` / `-` | 缩放视图 |
| `R` | 重置视角 |
| `M` | 开启 / 关闭球面测距 |
| `H` | 进入 / 退出纯净模式 |
| `F` | 切换全屏 |
| `P` | 导出当前视图为高清 PNG |
| `?` | 打开 / 关闭使用说明 |
| `L` | 切换中文 / English |
| 点击城市 | 快速查看当地数据 |
| 节气按钮 | 跳到当年春分 / 夏至 / 秋分 / 冬至并暂停 |
| 太阳按钮 | 暂停并定位到太阳直射点 |

### 技术实现

- **打包**：构建脚本把样式、JavaScript、中英文词典、SVG 图标和 base64 WebP 贴图合并到一个 HTML 文件里
- **渲染**：全屏三角形 + 片元着色器射线求交；WebGL 负责球体与光照，Canvas 2D 负责城市标签、测距弧线、太阳标记等标注
- **贴图**：8K 地表/夜景，4K 云层/法线/海面掩膜；额外一套 2K 轻量贴图；全部以 WebP 内嵌
- **时间**：独立于渲染帧率，使用真实经过时间推进模拟时刻
- **天文**：低阶太阳年历近似、二分法节气求解、会合月近似月相
- **界面**：原生 DOM/CSS、Canvas 2D 标注、SVG 图标雪碧图、无 UI 框架
- **双语**：静态界面通过原始中文键词典切换；动态内容按当前语言生成；语言状态保存在本机
- **自适应**：渐进式纹理升级、按 DPR/像素预算控制分辨率、慢帧降档与毛玻璃关闭
- **移动端**：抽屉式控制面板、适配安全区、支持横屏与窄屏

### 性能与取舍

- 单文件约 **7.5 MiB**，主要来自内嵌的高分辨率 WebP 纹理
- 首次打开先加载 2K 预览，随后在后台升级到 8K/4K；加载页会显示进度
- 真实设备上 8K 纹理解码与上传需要数秒，具体取决于 GPU 和浏览器
- 太阳位置为低阶年历近似，精度适合可视化演示，不用于专业星历计算
- 月相为会合月周期近似
- 星空为装饰性程序生成，不是真实星表
- 云层漂移和云影为简化模型
- 需要启用 JavaScript 与 WebGL 的现代浏览器

### 项目结构

```text
globe.html                 # 完整单文件应用
globe-preview.png          # 中文界面预览
globe-preview-en.png       # English UI preview
globe-measure-preview.png  # 测距模式预览
README.md
```

### 素材与授权

- **地球纹理**：[Solar System Scope](https://www.solarsystemscope.com/textures/)，采用 **CC BY 4.0** 授权；本项目使用并内嵌了地表、夜景、云层、法线和海面掩膜贴图，已按授权进行署名
- **实现思路参考**：[three.js Earth example](https://threejs.org/examples/webgpu_tsl_earth.html)
- **代码**：请根据你的开源计划为代码添加许可证（推荐 MIT License，并补充一份 `LICENSE` 文件）。内嵌纹理仍须保留 Solar System Scope 的 CC BY 4.0 署名

---

## English

### Overview

**TERRA MAX** is a browser-based 3D Earth demo packed into a **single HTML file**:

- No server, no build step, no external JS/CSS/font/image requests
- No Three.js, no map libraries, no framework — vanilla WebGL + Canvas 2D + JavaScript
- Open `globe.html` directly and it works offline; deploy the same file to GitHub Pages
- Built-in **Chinese / English switching** with no reload and no loss of current state

The goal is more than a spinning globe: it tries to keep **time, solar geometry, day/night, seasons, measurement and visual quality** in one coherent model.

### Highlights

- **8K surface + 8K night + 4K clouds / normal / specular** textures; a 2K light pack is used automatically on touch or low-memory devices
- **WebGL ray–sphere rendering** instead of a conventional sphere mesh
- **Frame-rate-independent time engine**: ×3600 really advances one simulated hour per real second
- **Jump & pause**, `−1d / +1d`, and direct jumps to the four season points
- **Subsolar point**, day/night state, solar altitude/azimuth, daylight duration and local solar time
- **36 cities** with local civil time and solar data
- **Great-circle measurement**: distance, initial bearing and an arc drawn on the globe
- **~8.5-megapixel PNG export** excluding interface panels
- **Instant Chinese/English switching**, with the choice persisted locally
- **Progressive loading**: 2K preview first, then an in-background upgrade to 8K/4K textures
- **Adaptive WebGL resolution** and a low-performance fallback mode

### Quick Start

1. Download or clone the repository
2. Open `globe.html` in a modern browser
3. Make sure WebGL/hardware acceleration is enabled if necessary

No npm, bundler or network connection is required.

### Deploy to GitHub Pages

1. Push `globe.html`, `globe-preview.png`, `globe-preview-en.png` and `globe-measure-preview.png` to `main`
2. Open **Settings → Pages**
3. Choose `Deploy from a branch` under **Build and deployment**
4. Select `main` and `/ (root)`, then save
5. After a moment, open:

`https://<your-username>.github.io/<repo>/globe.html`

To serve it from the root path, rename `globe.html` to `index.html`.

Direct English entry:

`https://<your-username>.github.io/<repo>/globe.html?lang=en`

### Features

#### Rendering

- Full-screen fragment shader ray–sphere intersection
- Separate day, night, cloud, normal and specular textures
- Day/night lighting and terminator
- Night-time city lights
- Normal-mapped mountain and sea-floor relief, independently toggleable
- Separate ocean specular highlights
- Cloud drift and daylight cloud shadows
- Atmosphere scattering / limb glow
- Procedurally generated deep-space star field
- Terminator, graticule and tropics

#### Time & Astronomy

- Solar apparent ecliptic longitude, obliquity, declination, right ascension and GMST derived from the Julian date
- Subsolar point and terminator derived from that
- Default `1 second = 1 hour (×3600)`; Live, minute/second, hour/second and day/second rates
- Simulated time follows real elapsed time, not frame count
- The main clock automatically switches to hour/day precision at high rates; hover for exact UTC / Beijing time
- Jump target is interpreted in Beijing time (UTC+8); jumping always pauses
- Season buttons binary-search for apparent solar longitude 0°/90°/180°/270°
- Approximate moon phase with an icon
- Local solar time, solar altitude, solar azimuth and daylight duration

#### Observation & Tools

- 36 cities plus arbitrary coordinate picks
- Click the globe to read latitude, longitude, solar altitude and day/night state
- Double-click to focus
- Two-point great-circle measurement
- One-click "locate the subsolar point" (pause and center)
- One-click coordinate copy
- Six layers: clouds, night lights, atmosphere, graticule, city labels and relief
- Clean mode, fullscreen, mobile sheets, responsive layout and landscape/narrow-screen support
- `−1d` / `+1d` time steps
- Timeline, observation data and built-in guide

#### Bilingual & UI

- Toggle labelled `中文 | EN` next to the **Time Engine** heading
- Keyboard shortcut `L`
- Language preference stored in `localStorage`
- `?lang=en` / `?lang=zh` URL parameters are also supported
- Separate full guides for Chinese and English
- Date formats, season names, moon-phase names, bearings, toasts, city names and Canvas labels all follow the current language
- Switching language does not reset the simulated time, view, pause state, layers or measurement points
- `L` also works while the guide dialog is open

#### Export & Robustness

- Press `P` to render an ~8.5-megapixel PNG
- Exports include the star field, globe, observation labels and watermark, but exclude the HTML panels
- Export waits for the background texture upgrade if high-res textures are still loading
- Dedicated errors for texture load failures, shader compilation failures and WebGL context loss
- Error screen includes a Reload button
- Supports `prefers-reduced-motion`
- WebGL resolution adapts to device performance, with a lightweight fallback that disables blur and star drift

### Controls

| Action | Description |
| :--- | :--- |
| Drag globe | Rotate view |
| Scroll / pinch | Zoom |
| Click | Pick an observation point |
| Double-click | Focus that location |
| Space | Pause / resume simulation |
| Arrow keys | Rotate slightly |
| `+` / `-` | Zoom |
| `R` | Reset view |
| `M` | Toggle great-circle measurement |
| `H` | Enter / leave clean mode |
| `F` | Toggle fullscreen |
| `P` | Export current view as HD PNG |
| `?` | Open / close guide |
| `L` | Switch Chinese / English |
| Click a city | Quickly view local data |
| Season buttons | Jump to the current year's season point and pause |
| Sun button | Pause and center on the subsolar point |

### How It Works

- **Packaging**: a build script inlines styles, JavaScript, the bilingual dictionary, SVG sprites and base64 WebP textures into one HTML document
- **Rendering**: WebGL draws the ray-traced globe and lighting; Canvas 2D draws city labels, measurement arcs, sun markers and similar annotations
- **Textures**: 8K surface/night, 4K clouds/normal/specular, plus a 2K light pack; all embedded as WebP
- **Time**: simulated time advances by real elapsed time, independent of render frame rate
- **Astronomy**: low-order solar ephemeris, binary-search solar-term solver and approximate synodic-month moon phase
- **UI**: vanilla DOM/CSS, Canvas annotations, SVG icon sprite, no UI framework
- **Bilingual**: static UI swaps through a Chinese-key dictionary; dynamic content is generated in the active language; the preference is stored locally
- **Adaptive behavior**: progressive texture upgrades, DPR/pixel-budget rendering, slow-frame resolution scaling and blur fallback
- **Mobile**: bottom-sheet panels, safe-area support, landscape and narrow-screen layouts

### Performance & Trade-offs

- The single file is about **7.5 MiB**, mostly embedded high-resolution WebP textures
- First load shows a 2K preview, then upgrades to 8K/4K in the background with progress feedback
- Decoding and uploading 8K textures can take several seconds depending on GPU/browser
- Solar position is a low-order ephemeris approximation suitable for visual demos, not professional ephemeris work
- Moon phase uses an approximate synodic-month model
- The star field is decorative and procedurally generated, not a real star catalogue
- Cloud drift and cloud shadows are simplified models
- Requires JavaScript and WebGL in a modern browser

### Repository Layout

```text
globe.html                 # complete single-file application
globe-preview.png          # Chinese UI preview
globe-preview-en.png       # English UI preview
globe-measure-preview.png  # measurement preview
README.md
```

### Credits & Licensing

- **Earth textures**: [Solar System Scope](https://www.solarsystemscope.com/textures/), licensed under **CC BY 4.0**. Surface, night, cloud, normal and specular maps are resized, compressed and embedded with attribution.
- **Implementation inspiration**: [three.js Earth example](https://threejs.org/examples/webgpu_tsl_earth.html)
- **Code**: add a license appropriate for your release plans (MIT is recommended, together with a `LICENSE` file). The embedded textures must retain the Solar System Scope CC BY 4.0 attribution.

---

**Status:** final demo · single file · no external dependencies · works offline
