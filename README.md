# 🏀 60 秒投篮机 · Hoop Rush

[中文](#中文) · [English](#english)

<p align="center"><img src="screenshot.jpg" width="300" alt="60 秒投篮机"></p>

---

## 中文

“游戏拆解”短视频里拆过的一个游戏，做成了能玩的网页小游戏。整个游戏就是一个 `index.html`，用 [Three.js](https://threejs.org/) r160 渲染；物理、碰撞、手感反馈和音效都是手写的，没有物理引擎，也没有构建步骤。

**玩法**：向上滑动投篮，手指滑进绿色“松手区”就松手。进球 2 分，空心 +1，连进 3 球变火球、得分翻倍。每 10 秒左右变难：篮筐移动、起风、篮筐变小。没进会提示是力度还是方向的问题。

**操作**：手机竖屏触摸；电脑按住鼠标拖动。最高分保存在浏览器本地（localStorage）。

**里面拆到的零件**：抛物线、篮筐 = 一圈碰撞点、篮板、只认“从上往下”的得分感应区、网摆动、慢动作。

### 本地运行

用到了 ES Module 和 import map，要通过 HTTP 打开，直接双击 HTML 不行：

```bash
python3 -m http.server 8000
```

然后打开 <http://localhost:8000/>。Three.js 从 jsDelivr CDN 加载，第一次打开需要联网。URL 加 `?q=1` 强制满分辨率渲染（默认按屏幕大小自动降分辨率）。

### 代码结构

`index.html` 从上到下：样式 → 菜单 → 外壳（画质、最高分、暂停 / 静音）→ 常量 → 物理（不依赖渲染，可以无头模拟）→ WebAudio 合成音效 → 程序化贴图 → 粒子 → 场景 → 游戏规则和难度表 → 输入 → 主循环。

手感辅助按关卡写在 `LEVELS` 里：绿色松手区里的力度误差会被压到 7%（`sweet` / `SQUASH`）；方向差得不多时会往正确方向吸一点（`assist`）；预测线前期长、后期短（`predict`）。

### 部署

纯静态文件，放到 GitHub Pages、Netlify、Vercel 或任何静态托管都可以。

### 许可证

[MIT](LICENSE)

---

## English

A game from a Chinese short-video series that breaks down how games are made, rebuilt as a playable browser game. The whole game is one `index.html` rendered with [Three.js](https://threejs.org/) r160. Physics, collision, game feel and sound are hand-written: no physics engine, no build step.

**How to play**: Swipe up and let go when your finger is inside the green release zone. 2 points, +1 for a swish, 3 in a row turns on fireball (double points). Every 10 s it gets harder: moving hoop, wind, smaller rim. Misses tell you whether power or direction was off.

**Controls**: Touch in portrait on a phone; click and drag on desktop. Best scores are stored in your browser (localStorage).

**What's inside**: projectile motion, the rim as a ring of colliders, backboard, a score sensor that only counts top-down entries, net sway, slow-mo.

### Run locally

It uses ES modules and an import map, so serve it over HTTP (opening the file directly won't work):

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. Three.js loads from the jsDelivr CDN, so the first load needs a network connection. Add `?q=1` to force full-resolution rendering (by default it scales with the screen).

### Code layout

`index.html` reads top to bottom: styles → menus → shell (render quality, best score, pause / mute) → constants → physics (render-independent, can run headless) → WebAudio synthesized sounds → procedural textures → particles → scene → game rules and difficulty table → input → main loop.

The assists are tuned per level in `LEVELS`: inside the green zone the power error is squashed to 7% (`sweet` / `SQUASH`), near-miss directions are pulled toward the right one (`assist`), and the prediction line is long early and short later (`predict`).

### Deploy

Static files only: GitHub Pages, Netlify, Vercel or any static host.

### License

[MIT](LICENSE)
