# 🏀 街头投篮王 · Hoop Rush

[中文](#中文) · [English](#english)

<p align="center"><img src="screenshot.jpg" width="300" alt="街头投篮王"></p>

---

## 中文

“游戏拆解”短视频里拆过的一个投篮游戏，做成了完整的网页小游戏。用 [Three.js](https://threejs.org/) r160 渲染；物理、碰撞和手感反馈都是手写的，没有物理引擎，也没有构建步骤。

**玩法**：向上滑动投篮，手指滑进绿色“松手区”就松手，方向定左右，长度定力度。进球 2 分，三分线外 3 分，空心 +1，连进 3 球变火球、得分翻倍，金球再翻倍。没进会提示是力度还是方向的问题。

**内容**

- **闯关**：30 关分 3 章（黄昏街场 / 夜场霓虹 / 冠军之夜），每关 3 星目标，过关解锁下一关。关卡类型有限定球数、限时、多点轮转（三分大赛），难点逐步加入：移动篮筐、风、小篮筐、金球、只算空心。
- **60 秒挑战**：最早的玩法，60 秒内篮筐越动越快、起风、变小，挑战最高分。
- **金币和皮肤**：闯关和挑战都能赚金币，商店里 8 款球皮肤（只改外观）。每日登录奖励，连续登录奖励更多。
- **手感**：完美出手提示、空心慢动作、进球镜头推进、篮筐碰撞闪光、拖尾、火球、手机震动。
- **音效和音乐**：真实录音质感的音效（刷网、打铁、打板、落地、观众欢呼）和背景音乐，设置里可分别开关。

**操作**：手机竖屏触摸；电脑按住鼠标拖动。`Esc` 暂停。进度保存在浏览器本地（localStorage）。

**里面拆到的技巧**：抛物线、篮筐 = 一圈碰撞点、篮板、只认“从上往下”的得分感应区、网摆动、慢动作。

### 本地运行

用到了 ES Module 和 import map，要通过 HTTP 打开，直接双击 HTML 不行：

```bash
python3 -m http.server 8000
```

然后打开 <http://localhost:8000/>。Three.js 从 jsDelivr CDN 加载，第一次打开需要联网。URL 加 `?q=1` 强制满分辨率渲染（默认按屏幕大小自动降分辨率）。

### 代码结构

- `shell.js`：这个系列几个游戏共用的部分，包括存档、音频播放（音效 + 背景音乐 + 闪避）、震动、激励广告接口、页面切换。
- `i18n.js` + `lang/*.json`：多语言（21 种，与 makegame.store 一致）。中文原文就是键，`tr('第 {n} 关', { n })` 查表并替换占位符；静态标签写 `data-t`。语言按 `?lang=` → 浏览器语言 → 英文的顺序选择。加一句文案时，在各个 `lang/<代码>.json` 里补上同样的键即可，缺的键会直接显示中文。
- `shell.css`：共用的页面样式（首页、选关、结算、商店、设置）。
- `index.html`：游戏本身，脚本按编号分成 11 段，每段开头有 `═══ N. … ═══` 分隔注释：
  1. 外壳（画质、存档字段）
  2. 常量
  3. 物理（不依赖渲染，可以无头模拟）
  4. 音效（`assets/sfx/` 里的音频，按事件挑选、音量跟着撞击速度走）
  5. 贴图（每款球皮肤的画法、地板、篮板）
  6. 粒子
  7. 球场（投篮点和镜头、章节灯光、事件处理）
  8. 关卡表 `STAGES`、60 秒挑战难度表 `CHALLENGE`、星级 `autoStars()`、规则
  9. 画面叠加
  10. 页面（首页、选关、关卡说明、结算、商店、设置、每日奖励）
  11. 输入和主循环

调试时可以在控制台里用 `window.app`、`window.game`、`window.STAGES` 查看状态。

想加关卡，往 `STAGES` 里加一行；星级门槛不写的话由 `autoStars()` 按球数和难度估算。

### 接入广告（可选）

宿主页面（小程序壳、App WebView）提供 `window.GameAds = { rewarded: () => Promise<boolean> }`，结算页就会出现“看广告 · 奖励翻倍”按钮。没有这个对象时按钮不显示，游戏完全一样。

### 部署

纯静态文件，放到 GitHub Pages、Netlify、Vercel 或任何静态托管都可以。

### 素材

- 背景涂鸦墙：`assets/graffiti_wall.jpg`
- 音效和背景音乐：`assets/sfx/`，用 ElevenLabs 生成

### 许可证

代码：[MIT](LICENSE)

---

## English

A basketball game from a Chinese short-video series that breaks down how games are made, rebuilt as a complete browser game. Rendered with [Three.js](https://threejs.org/) r160. Physics, collision and game feel are hand-written: no physics engine, no build step.

**How to play**: Swipe up and let go when your finger is inside the green release zone. Direction sets left/right, length sets power. 2 points, 3 from beyond the arc, +1 for a swish, 3 in a row turns on fireball (double points), money balls double again. Misses tell you whether power or direction was off.

**What's in it**

- **Campaign**: 30 levels in 3 chapters, 3 stars each, unlocked in order. Limited-ball, timed and multi-spot rack levels (a three-point contest), adding a moving hoop, wind, a smaller rim, money balls and swish-only rounds as you go.
- **60-second challenge**: the original mode — the hoop speeds up, wind arrives, the rim shrinks. Chase a high score.
- **Coins and skins**: earn coins in both modes, spend them on 8 cosmetic ball skins. Daily login reward with a streak bonus.
- **Feel**: perfect-release cue, swish slow-mo, camera push on makes, rim flash, ball trail, fireball, haptics.
- **Sound**: recorded-style SFX (swish, clank, backboard, bounce, crowd) and a music loop, each with its own toggle.

**Controls**: Touch in portrait on a phone; click and drag on desktop. `Esc` pauses. Progress is stored in your browser (localStorage).

### Run locally

It uses ES modules and an import map, so serve it over HTTP:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. Add `?q=1` to force full-resolution rendering.

### Code layout

`shell.js` / `shell.css` are shared across the games in this series (save data, audio, haptics, rewarded-ad hook, screens). `index.html` is the game itself in 11 numbered sections; add a level by adding a row to `STAGES` (star targets default to `autoStars()`).

The game speaks 21 languages (the same set as makegame.store). The Chinese text is the key: `tr('第 {n} 关', { n })` looks it up in `lang/<code>.json` and fills the placeholders, and static markup uses `data-t`. The language comes from `?lang=`, then the browser, then English. To add a line of text, add the same key to each `lang/<code>.json`; a missing key shows the Chinese.

### Ads (optional)

If the host page provides `window.GameAds = { rewarded: () => Promise<boolean> }`, the result screen shows a "watch an ad to double the reward" button. Without it the button is hidden.

### Assets

Graffiti wall: `assets/graffiti_wall.jpg`. Sound effects and music in `assets/sfx/` were generated with ElevenLabs.

### License

Code: [MIT](LICENSE)
