# 🎮 网页小游戏的开发规范

> 制作面向儿童（幼儿/启蒙）的网页小游戏时，遵循以下规范可避免常见踩坑，保证稳定的交互体验。

---

## 目录

- [0. 页面背景色规范](#0-页面背景色规范)
- [0.1 动态内容区域高度固化](#01-动态内容区域高度固化)
- [1. 物品网格布局](#1-物品网格布局)
- [2. 交互与事件处理](#2-交互与事件处理)
- [3. 视觉与状态管理](#3-视觉与状态管理)
- [4. 状态与流程管理](#4-状态与流程管理)
- [5. 通关效果统一模板](#5-通关效果统一模板)
- [6. 页眉（Header）布局规范](#6-页眉header布局规范)
- [7. Toggle 控件规范](#7-toggle-控件规范)
- [8. 游戏封面（Start Screen）统一规范](#8-游戏封面start-screen统一规范)
- [9. 游戏内提示文字规范](#9-游戏内提示文字规范)

---

### 0. 页面背景色规范

1. **默认使用浅色冷色调**，参考配色：

   ```css
   body {
     background: linear-gradient(135deg, #fce4ec 0%, #e8eaf6 50%, #e0f7fa 100%);
   }
   ```

2. **原因**：暖色/深色背景会掩盖撒花（confetti）、星星特效（spawnStars）的可视性

3. **通关页面背景**：也使用浅色调，与整体风格一致

   ```css
   .game-complete {
     background: linear-gradient(135deg, #fff9c4, #fff3e0, #e8f5e9);
   }
   ```

---

### 0.1 动态内容区域高度固化

1. **所有因切换/筛选导致内容数量变化的区域，使用固定 `height` 而非 `min-height`**
   - 原因：`min-height` 随内容撑开，导致页面上下跳动，体验差
   - 示例：物品选择区域（source-area）在切换数字范围时，物品数量变化导致高度变化

2. **固定高度后加 `overflow: hidden` 隐藏溢出内容**
   - 如需滚动可在容器内嵌套可滚动子区域
   - 固定高度 + hidden 确保容器高度不随内容增减而变化

---

### 1. 物品网格布局

1. **严格列数用 CSS Grid，不用 Flexbox**
   ❌ 禁止：`flex-wrap` + `width: calc(20%)` + `max-width` 的组合（不同屏幕尺寸下列数不可控，且 gap 会导致重叠）
   ✅ 使用：`display: grid; grid-template-columns: repeat(N, 1fr)` 严格限定每行 N 个

2. **数量不足时填充隐藏占位列**
   当物品数量 < 列数 × 行数 时，补足隐藏的空白网格元素（`visibility: hidden; font-size: 0`），防止间隙不均匀或布局错乱

3. **儿童 UI 的图标尺寸应足够大**
   ✅ 使用 `clamp(min, vw, max)` 响应式字号，min 建议 ≥ 48px（emoji）或 ≥ 40px（形状）
   ❌ 禁止使用 28px 以下小图标（儿童触屏操作需要大目标区域）

---

### 2. 交互与事件处理

4. **触摸目标区域**
   每个可点击区域（卡片/按钮）应使用 `touch-action: manipulation` 消除移动端 300ms 延迟
   可点击容器内子元素应设置 `pointer-events: none`，确保事件正确冒泡到容器

5. **拖拽 + 点击混用时使用独立事件监听**
   当页面同时存在拖拽（`pointer` 事件）和点击/轻触交互时：
   ✅ 每个交互元素各自绑定 `addEventListener('pointerdown', handler)`，配合 `e.stopPropagation()` 避免事件冲突
   ❌ 禁止通过共同父容器做 `pointerdown` 事件委派给子元素（易与全局 `preventDefault` 或拖拽事件流冲突，导致点击失效）

---

### 3. 视觉与状态管理

6. **禁用态不改变透明度**
   ✅ `disabled` / `locked` 类仅使用 `pointer-events: none` 阻止交互，保持 `opacity: 1`
   ❌ 禁止在 `disabled` / `locked` 类中使用 `opacity` 属性（儿童需要看清物品才能数数/观察）

7. **拖动物品前后的外观必须完全一致**
   当儿童将物品从源区域拖入目标区时，拖入后的物品必须与拖入前保持完全一致的外观，包括但不限于：
   - 背景色（不能源物品白底、目标区黄底）
   - 尺寸（宽度、高度）
   - 圆角与阴影
   - 字体/图标大小
   - ❌ 禁止为目标区物品单独定义一套缩小/变色/改圆角的样式
   - ✅ 推荐直接复用源物品的 CSS 类或统一变量

---

### 4. 状态与流程管理

8. **所有功能模式开关变化时重置当前关卡全部操作**
   当页面存在任何功能模式开关（如"我们来数数"开关、显示模式切换、难度切换等），开关状态变化时（开→关 或 关→开），必须清空当前关卡的全部操作状态：
   - 清空比较/选择结果（移除正确/错误的视觉标记）
   - 清空已填数据（清空输入框、恢复可操作元素）
   - 解除锁定状态（允许用户重新操作）
   - ❌ 禁止"部分保留"状态（如只清数字保留比较结果），会导致状态不一致无法通关

9. **错误确认后须清空全部操作状态**
   当玩家提交答案且判定为错误时，必须清空当前关卡全部操作痕迹，将所有交互元素恢复到初始可操作状态：
   - 清空目标框/收集区内的所有物品（移除拖入的副本元素）
   - 将源物品栏中被移至目标区的物品全部恢复到可拖拽状态（移除禁用/置灰标记）
   - 重置计数器和状态变量归零（`draggedCount = 0`、`isCorrect = false` 等）
   - 恢复占位提示文字（如"👇 把物品拖到这里"）
   - ❌ 禁止"部分重置"（如只清除数字但保留已拖拽的物品），否则后续玩家无法从干净状态重新开始

---

### 5. 通关效果统一模板

所有幼儿教育网页游戏（数数、比多少等）统一使用以下通关效果模板，确保体验一致。

#### 5.1 HTML结构

```html
<div class="game-complete" id="gameComplete">
  <div class="victory-thumbsup">👍</div>
  <div class="victory-text">🎉 你真棒！🎉</div>
  <div class="victory-sub">🌟 全部通关啦 🌟</div>
  <button class="replay-btn" id="replayBtn">再玩一次 🔄</button>
</div>
<canvas id="confetti-canvas"></canvas>
```

> 💡 统一使用 class `game-complete`，ID `gameComplete`。使用 `.show` 类控制显隐。

#### 5.2 CSS样式

```css
.game-complete {
  display: none;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16px;
  position: fixed;
  inset: 0;
  z-index: 2000;
  background: linear-gradient(135deg, #fff9c4, #fff3e0, #e8f5e9);
  animation: fadeIn 0.6s ease;
}
.game-complete.show { display: flex; }

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to   { opacity: 1; transform: translateY(0); }
}

.game-complete .victory-thumbsup {
  font-size: clamp(60px, 16vw, 100px);
  animation: thumbsBounce 1s infinite;
}
@keyframes thumbsBounce {
  0%,100% { transform: translateY(0); }
  50%     { transform: translateY(-12px); }
}

.game-complete .victory-text {
  font-size: clamp(34px, 8vw, 54px);
  font-weight: 900;
  color: #ff6b6b;
  text-shadow: 2px 2px 0 #ffd93d;
  letter-spacing: 6px;
}

.game-complete .victory-sub {
  font-size: clamp(16px, 3vw, 24px);
  color: #888;
  font-weight: 500;
}

.game-complete .replay-btn {
  margin-top: 12px;
  padding: 14px 44px;
  border: none;
  border-radius: 50px;
  background: linear-gradient(135deg, #6bcb77, #2d9e3f);
  color: #fff;
  font-size: clamp(18px, 3vw, 24px);
  font-weight: 800;
  cursor: pointer;
  box-shadow: 0 8px 25px rgba(43,158,63,.4);
  transition: transform 0.15s;
  touch-action: manipulation;
  font-family: inherit;
}
.game-complete .replay-btn:active { transform: scale(0.95); }

/* 撒花画布 - 必须置于通关页之上 */
#confetti-canvas {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 2001;
  pointer-events: none;
}
.star-particle {
  position: fixed;
  font-size: 26px;
  pointer-events: none;
  z-index: 2002;
  animation: floatUp 1s ease forwards;
}
```

> **与旧版差异**：
> - 背景从暖色(`#ffecd2→#fcb69f`)改为冷/暖混色(`#fff9c4→#e8f5e9`)
> - 点赞动画从 `thumbsUp`(缩放旋转)改为 `thumbsBounce`(上下弹跳)
> - 按钮从橙色渐变改为绿色渐变 `#6bcb77→#2d9e3f`
> - 添加 `gap: 16px` 统一间距，移除各元素的独立 `margin-top`
> - 添加 `fadeIn` 入场动画
> - 胜利文字添加 `letter-spacing: 6px`，移除 `pulse` 脉冲动画

#### 5.3 JS调用模式

```js
function showGameComplete() {
  document.getElementById('gameComplete').classList.add('show');
  playFanfare();
  startConfetti();
  spawnStars();   // ⭐🌟✨💫🎉 向上飘散
  setTimeout(() => speak('你真棒！'), 500);
}

// 每答对一关也调用星花（非最后一关也要调用）
function showLevelComplete() {
  spawnStars();
  // ... 后续关数推进逻辑
}
```

#### 5.4 Canvas五彩纸屑（confetti）

```js
let confettiAnimId = null;
let confettiPieces = [];

function startConfetti() {
  const canvas = document.getElementById('confetti-canvas');
  const ctx = canvas.getContext('2d');
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
  
  confettiPieces = [];
  const colors = ['#ff6b6b','#ffd43b','#51cf66','#339af0','#cc5de8','#ff922b','#f783ac'];
  for (let i = 0; i < 120; i++) {
    confettiPieces.push({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height - canvas.height,
      w: rand(6,12), h: rand(4,8),
      color: colors[rand(0, colors.length-1)],
      vx: (Math.random()-0.5)*4, vy: rand(2,6),
      rot: Math.random()*360, rotSpeed: (Math.random()-0.5)*8,
    });
  }
  function animate() {
    ctx.clearRect(0,0,canvas.width,canvas.height);
    let allDone = true;
    for (const p of confettiPieces) {
      p.x += p.vx; p.y += p.vy; p.vy += 0.08; p.rot += p.rotSpeed;
      if (p.y < canvas.height+20) allDone = false;
      ctx.save(); ctx.translate(p.x,p.y); ctx.rotate(p.rot*Math.PI/180);
      ctx.fillStyle = p.color; ctx.fillRect(-p.w/2,-p.h/2,p.w,p.h);
      ctx.restore();
    }
    if (!allDone) confettiAnimId = requestAnimationFrame(animate);
    else confettiAnimId = null;
  }
  animate();
}

function stopConfetti() {
  if (confettiAnimId) { cancelAnimationFrame(confettiAnimId); confettiAnimId = null; }
}
```

#### 5.5 Fanfare音效（纯Web Audio，无需外部音频文件）

```js
function playFanfare() {
  try {
    var c = new (window.AudioContext||window.webkitAudioContext)(), n = c.currentTime;
    [523,587,659,784,880,1047].forEach(function(f,i){
      var o = c.createOscillator(), g = c.createGain();
      o.connect(g); g.connect(c.destination);
      o.type = 'triangle';
      var t = n + i*0.12;
      o.frequency.setValueAtTime(f,t);
      g.gain.setValueAtTime(0.12,t);
      g.gain.exponentialRampToValueAtTime(0.001,t+0.3);
      o.start(t); o.stop(t+0.3);
    });
  } catch(_){}
}
```

#### 5.6 错误提示音（playError）— 双正弦波下降

```js
function playErrorSound() {
  try {
    const c = new (window.AudioContext||window.webkitAudioContext)(), n = c.currentTime;
    const o1 = c.createOscillator(), g1 = c.createGain();
    o1.connect(g1); g1.connect(c.destination);
    o1.type = 'sine';
    o1.frequency.setValueAtTime(494, n);
    o1.frequency.exponentialRampToValueAtTime(370, n+0.12);
    g1.gain.setValueAtTime(0.18, n);
    g1.gain.exponentialRampToValueAtTime(0.001, n+0.2);
    o1.start(n); o1.stop(n+0.2);
    const o2 = c.createOscillator(), g2 = c.createGain();
    o2.connect(g2); g2.connect(c.destination);
    o2.type = 'sine';
    o2.frequency.setValueAtTime(330, n+0.15);
    o2.frequency.exponentialRampToValueAtTime(262, n+0.4);
    g2.gain.setValueAtTime(0.18, n+0.15);
    g2.gain.exponentialRampToValueAtTime(0.001, n+0.55);
    o2.start(n+0.15); o2.stop(n+0.55);
  } catch(_){}
}
```

#### 5.7 正确提示音（playCorrect）— 三升正弦波

```js
function playCorrectSound() {
  try {
    const c = new (window.AudioContext||window.webkitAudioContext)(), n = c.currentTime;
    [523, 659, 784].forEach(function(f, i) {
      const o = c.createOscillator(), g = c.createGain();
      o.connect(g); g.connect(c.destination);
      o.type = 'sine';
      const t = n + i * 0.1;
      o.frequency.setValueAtTime(f, t);
      g.gain.setValueAtTime(0.15, t);
      g.gain.exponentialRampToValueAtTime(0.001, t+0.25);
      o.start(t); o.stop(t+0.25);
    });
  } catch(_){}
}
```

#### 5.8 胜利星花特效（spawnStars）

CSS：

```css
.star-particle {
  position: fixed;
  font-size: 26px;
  pointer-events: none;
  z-index: 2001;
  animation: floatUp 1s ease forwards;
}
@keyframes floatUp {
  from { transform: translateY(0) scale(1); opacity: 1; }
  to   { transform: translateY(-180px) scale(.3); opacity: 0; }
}
```

JS：

```js
function spawnStars() {
  ['⭐', '🌟', '✨', '💫', '🎉'].forEach(function(e) {
    for (let i = 0; i < 2; i++) {
      const el = document.createElement('div');
      el.className = 'star-particle';
      el.textContent = e;
      el.style.left = (20 + Math.random() * 60) + '%';
      el.style.top = (20 + Math.random() * 60) + '%';
      el.style.fontSize = (18 + Math.random() * 24) + 'px';
      document.body.appendChild(el);
      setTimeout(() => el.remove(), 1500);
    }
  });
}
```

使用方式：每关答对时调用 `spawnStars()`（含最后一关通关前），配合 `playCorrectSound()`。

> **踩坑经验**：`forEach`+`for`循环内创建DOM元素时，必须使用 `let`/`const` 而非 `var`，否则 `setTimeout` 闭包会捕获错误的引用，导致元素无法正确移除。

#### 5.9 拖拽交互音效 — 拖入叮(playDrop) & 删除墩(playDelete)

**适用场景**：幼儿教育游戏中的拖拽交互（数数游戏拖入目标框、点击目标框物品放回源区）

**设计原则**：
- 每步操作对应一个简短、轻柔的音效，即时反馈
- 音效不可刺耳：音量 0.08~0.12，频率 440~880Hz，时长 ≤0.2s
- 拖入和删除的音色/音高应有明显区分，让儿童通过声音感知操作类型

**拖入音效(playDropSound)** — 轻柔"叮"：
- 正弦波(sine)，880Hz(A5)，0.12s，音量 0.12 指数衰减

```js
function playDropSound() {
  try {
    const c = getAudioCtx(), n = c.currentTime;
    const o = c.createOscillator(), g = c.createGain();
    o.connect(g); g.connect(c.destination);
    o.type = 'sine';
    o.frequency.setValueAtTime(880, n);
    g.gain.setValueAtTime(0.12, n);
    g.gain.exponentialRampToValueAtTime(0.001, n + 0.12);
    o.start(n); o.stop(n + 0.12);
  } catch(e) {}
}
```

**删除音效(playDeleteSound)** — 轻柔"墩"：
- 三角波(triangle)，262Hz(C4)下滑至175Hz(E3)，0.18s，音量 0.10 指数衰减

```js
function playDeleteSound() {
  try {
    const c = getAudioCtx(), n = c.currentTime;
    const o = c.createOscillator(), g = c.createGain();
    o.connect(g); g.connect(c.destination);
    o.type = 'triangle';
    o.frequency.setValueAtTime(262, n);
    o.frequency.exponentialRampToValueAtTime(175, n + 0.15);
    g.gain.setValueAtTime(0.10, n);
    g.gain.exponentialRampToValueAtTime(0.001, n + 0.18);
    o.start(n); o.stop(n + 0.18);
  } catch(e) {}
}
```

**调用时机**：
- `playDropSound()`：物品成功放置到目标框后立即调用
- `playDeleteSound()`：点击目标框中物品放回源区后立即调用

> 注意：交互音效不要与通关音效(playFanfare)重叠播放，通过 `isAnimating` 标志控制。

#### 5.10 z-index 层级踩坑（必须遵守）

通关效果涉及多个固定定位层叠元素，**z-index 必须严格遵循以下顺序**，否则撒花会被遮挡：

| 层级 | 元素 | z-index | 说明 |
|:----:|:----|:------:|:----|
| 1 | `.game-complete` 通关页面 | 2000 | 背景层 |
| 2 | `#confetti-canvas` 撒花画布 | **2001** | 必须高于通关页面 |
| 3 | `.star-particle` 星星粒子 | 2002 | 最顶层 |

> **常见踩坑**：如果 `#confetti-canvas` 的 z-index 低于 `.game-complete`，撒花会被遮挡，用户只能看到星星粒子（因为星星粒子在最顶层 z-index:2002）。

**复位音效(playResetSound)** — 轻柔上升"嘟"：

```js
function playResetSound() {
  try {
    const c = getAudioCtx(), n = c.currentTime;
    const o = c.createOscillator(), g = c.createGain();
    o.connect(g); g.connect(c.destination);
    o.type = 'sine';
    o.frequency.setValueAtTime(660, n);
    o.frequency.exponentialRampToValueAtTime(880, n + 0.08);
    g.gain.setValueAtTime(0.08, n);
    g.gain.exponentialRampToValueAtTime(0.001, n + 0.12);
    o.start(n); o.stop(n + 0.12);
  } catch(e) {}
}
```

**音效设计总结**：

| 音效 | 波形 | 频率 | 时长 | 音量 | 心理感受 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 拖入(ding) | sine | 880Hz 持续 | 0.12s | 0.12 | 清脆、确认、添加成功 |
| 删除(dun) | triangle | 262→175Hz 下降 | 0.18s | 0.10 | 柔和低沉、移除放回 |
| 复位(swish) | sine | 660→880Hz 上升 | 0.12s | 0.08 | 轻快、归零重新开始 |

---

### 6. 页眉（Header）布局规范

所有幼儿教育网页游戏的页眉统一使用以下布局。

#### 6.1 总则

- **容器宽度**：`#app` / `.container` 使用 `max-width: 1100px`，`padding: 8px 14px`
- 页眉使用 flex row，justify-content: space-between，align-items: center
- 左侧：关卡信息文字（⭐ 第 N 关，不显示总关数）
- 右侧：.header-right（flex row, align-items: center, gap: 12px）包含进度指示 + 功能切换控件

#### 6.2 HTML 结构

```html
<div class="header">
  <div class="level-text">⭐ <span id="levelInfo">第 1 关</span></div>
  <div class="header-right">
    <div class="progress-dots" id="progressDots"></div>
    <div class="toggle-wrap">
      <span class="toggle-label">功能说明小字</span>
      <label class="toggle-switch">
        <input type="checkbox" id="featureToggle">
        <span class="toggle-slider"></span>
      </label>
    </div>
  </div>
</div>
```

#### 6.3 关卡信息

- 格式：`第 N 关`（禁止显示总关数，如"第 1 / 10 关"）
- 字体：clamp(16px, 4vw, 20px)，font-weight: 700，颜色 #5a3e1b
- 左侧配 ⭐ 星标

#### 6.4 进度圆点（Progress Dots）

- 容器：`.progress-dots`，display: flex, flex-direction: row, gap: 5px
- 圆点：`.progress-dot`，12×12px，border-radius: 50%，transition: background 0.2s ease
- 已完成关（active）：background: #ffd93d（🟡）
- 未完成关：background: #ddd（⬜）
- 默认生成 N 个圆点，第一个 active
- JS 中用 `updateProgressDots(levelIndex)` 更新

#### 6.5 Toggle 控件总则

**控件类型**：checkbox 样式化的 toggle-switch

**尺寸规格**：
- toggle-switch：44×24px
- toggle-slider：border-radius: 24px
- 圆形把手：18×18px，border-radius: 50%，默认 left: 3px bottom: 3px，checked 时 transform: translateX(20px)

**行为规则**：
- 模式切换时：checked = 模式1, unchecked = 模式0；必须重置当前关卡全部操作状态

#### 6.6 CSS 参考代码

```css
.header {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  flex-shrink: 0;
  padding: 6px 0;
}
.header-right {
  display: flex;
  align-items: center;
  gap: 12px;
}
.header .level-text {
  font-size: clamp(16px, 4vw, 20px);
  font-weight: 700;
  color: #5a3e1b;
}
.progress-dots {
  display: flex;
  gap: 5px;
}
.progress-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #ddd;
  transition: background 0.2s ease;
}
.progress-dot.active { background: #ffd93d; }
.toggle-wrap {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-shrink: 0;
}
.toggle-wrap .toggle-label {
  font-size: clamp(12px, 2vw, 15px);
  color: #999;
  white-space: nowrap;
  font-weight: 500;
  transition: color 0.3s;
}
.toggle-switch {
  position: relative;
  display: inline-block;
  width: 44px;
  height: 24px;
  flex-shrink: 0;
  cursor: pointer;
}
.toggle-switch input { opacity: 0; width: 0; height: 0; }
.toggle-slider {
  position: absolute;
  cursor: pointer;
  top: 0; left: 0; right: 0; bottom: 0;
  background: #ccc;
  border-radius: 24px;
  transition: 0.3s;
}
.toggle-slider:before {
  content: "";
  position: absolute;
  height: 18px;
  width: 18px;
  left: 3px;
  bottom: 3px;
  background: #fff;
  border-radius: 50%;
  transition: 0.3s;
}
.toggle-switch input:checked + .toggle-slider:before {
  transform: translateX(20px);
}
```

#### 6.7 JS 参考代码

```js
function initProgressDots() {
  const container = document.getElementById('progressDots');
  container.innerHTML = '';
  for (let i = 0; i < totalLevels; i++) {
    const dot = document.createElement('div');
    dot.className = 'progress-dot' + (i === 0 ? ' active' : '');
    container.appendChild(dot);
  }
}
function updateProgressDots(levelIndex) {
  const dots = document.getElementById('progressDots').children;
  for (let i = 0; i < dots.length; i++) {
    dots[i].classList.toggle('active', i <= levelIndex);
  }
}

const toggle = document.getElementById('featureToggle');
toggle.addEventListener('change', () => {
  const mode = toggle.checked ? 1 : 0;
  resetGame();
});
```

---

### 7. Toggle 控件规范

所有幼儿教育网页游戏的 toggle 控件统一遵循以下两种模板。

#### 7.1 功能开关控件（Feature Toggle）

**适用场景**：一个开/关选项，仅需一个标签说明。

**结构**：`[功能说明] [○ toggle ○]`

**颜色方案**：

| 状态 | slider 背景 | 圆形把手 | 标签文字 |
|:----|:-----------:|:--------:|:--------:|
| 关闭（左） | #ccc（灰色） | #fff（白色） | #999（灰色） |
| 开启（右） | #3498db（蓝色） | #fff（白色） | #999（灰色，不变色） |

**CSS**：

```css
.feature-toggle .toggle-slider { background: #ccc; }
.feature-toggle .toggle-switch input:checked + .toggle-slider {
  background: #3498db;
}
```

**JS**：

```js
const toggle = document.getElementById('featureToggle');
toggle.addEventListener('change', () => {
  const isOn = toggle.checked;
  // 执行开启/关闭逻辑
});
```

#### 7.2 功能切换控件（Mode Switch）

**适用场景**：两个互斥选项之间切换。

**结构**：`[选项A] [○ toggle ○] [选项B]`

**颜色方案**：

| 状态 | slider 背景 | 圆形把手 | 选项A文字 | 选项B文字 |
|:----|:-----------:|:--------:|:---------:|:---------:|
| A选中（左） | #3498db（蓝色） | #fff（白色） | #3498db（蓝色高亮） | #999（灰色） |
| B选中（右） | #ff6b6b（红色） | #fff（白色） | #999（灰色） | #ff6b6b（红色高亮） |

**CSS**：

```css
.mode-switch .toggle-slider { background: #3498db; }
.mode-switch .toggle-switch input:checked + .toggle-slider {
  background: #ff6b6b;
}
.mode-switch .toggle-label:first-child.active { color: #3498db; }
.mode-switch .toggle-label:last-child.active { color: #ff6b6b; }
```

**JS**：

```js
const toggle = document.getElementById('modeToggle');
const labelA = document.getElementById('labelA');
const labelB = document.getElementById('labelB');

function updateModeLabels() {
  labelA.classList.toggle('active', !toggle.checked);
  labelB.classList.toggle('active', toggle.checked);
}

toggle.addEventListener('change', () => {
  updateModeLabels();
  resetGame();
});

updateModeLabels();
```

> 使用 `.mode-switch` 类名区分功能切换控件与功能开关控件。


---

### 8. 游戏封面（Start Screen）统一规范

所有幼儿教育网页游戏必须有统一的游戏封面（start screen），格式与"多和少"、"我们来数数"模板完全一致。

#### 8.1 HTML 结构

```html
<div class="start-screen" id="startScreen">
  <span class="back-btn" id="backBtn">❮</span>
  <div class="start-emoji">🤔</div>  <!-- 游戏专属图标 -->
  <div class="start-title">游 戏 名 称</div>  <!-- 名称间加空格，如"多 和 少" -->
  <div class="start-subtitle">游戏说明文字（与游戏大厅描述一致）</div>
  <button class="play-btn" id="playBtn">开始游戏 🎮</button>
</div>
```

> 统一使用 class `start-screen`，ID `startScreen`。

#### 8.2 CSS 样式

```css
/* 封面全屏固定定位，不受父容器布局影响 */
.start-screen {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  z-index: 100;
  gap: 20px;
  animation: fadeIn .8s;
  background: linear-gradient(135deg, #fce4ec 0%, #e8eaf6 50%, #e0f7fa 100%);
}

.start-title {
  font-size: clamp(44px, 10vw, 72px);
  font-weight: bold;
  background: linear-gradient(135deg, #ff6b6b, #ffd93d, #6bcb77, #4d96ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: 8px;
}

.start-subtitle {
  font-size: clamp(12px, 2vw, 17px);
  color: #aaa;
  letter-spacing: 2px;
  text-align: center;
  padding: 0 20px;
  margin-top: -8px;
}

.start-emoji {
  font-size: clamp(50px, 12vw, 80px);
  animation: bounce 1.5s infinite;
}

.play-btn {
  background: linear-gradient(135deg, #ff6b6b, #ee5a24);
  color: #fff;
  border: none;
  border-radius: 50px;
  padding: 16px 54px;
  font-size: clamp(18px, 3.5vw, 28px);
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 8px 25px rgba(238, 90, 36, .4);
  transition: transform .15s;
  font-family: inherit;
  touch-action: manipulation;
  margin-top: 4px;
}
.play-btn:active { transform: scale(.95); }

/* 后退按钮 - 仅出现在封面左上角 */
.back-btn {
  position: absolute;
  top: 10px;
  left: 12px;
  font-size: clamp(36px, 7vw, 52px);
  cursor: pointer;
  z-index: 20;
  touch-action: manipulation;
  line-height: 1;
  color: #555;
  text-decoration: none;
  -webkit-tap-highlight-color: transparent;
}
.back-btn:active { opacity: .5; }

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-12px); }
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
```

#### 8.3 JS 逻辑

```js
// 点击音效
function playClickSound() {
  try {
    var c = getAudioCtx(), n = c.currentTime;
    var o = c.createOscillator(), g = c.createGain();
    o.connect(g); g.connect(c.destination);
    o.type = 'sine';
    o.frequency.setValueAtTime(660, n);
    o.frequency.exponentialRampToValueAtTime(880, n+.06);
    g.gain.setValueAtTime(.1, n);
    g.gain.exponentialRampToValueAtTime(.001, n+.1);
    o.start(n); o.stop(n+.1);
  } catch(e) {}
}

// 开始游戏按钮：隐藏封面，显示游戏界面，初始化
document.getElementById('playBtn').addEventListener('pointerdown', function() {
  playClickSound();
  document.getElementById('startScreen').style.display = 'none';
  var gs = document.getElementById('gameScreen');
  gs.style.display = 'flex';
  init();
});

// 后退按钮：回到游戏大厅
document.getElementById('backBtn').addEventListener('pointerdown', function() {
  window.location.href = '../../';
});
```

#### 8.4 关键设计规则

| # | 规则 | 说明 |
|:-:|:----|:----|
| ① | **封面全屏 fixed 定位** | 使用 `position: fixed` + `top/left/right/bottom: 0`，完全独立于父容器的 flex 布局，避免布局干扰 |
| ② | **后退按钮只在封面** | 后退按钮（`❮`）仅放置在封面左上角，进入游戏后 **不显示** 后退按钮 |
| ③ | **后退按钮纯箭头样式** | 使用 `❮` 字符，无背景框/边框，大字号 `clamp(36,7vw,52)`，颜色 `#555` |
| ④ | **游戏说明与大厅一致** | 封面的说明文字（`.start-subtitle`）必须与游戏大厅中该游戏的描述完全相同 |
| ⑤ | **说明文字小且清淡** | 字号 `clamp(12,2vw,17)`，颜色 `#aaa`，与标题形成明显层次 |
| ⑥ | **标题渐变色** | 使用 `background-clip: text` 实现渐变文字效果，字符间加空格（如"多 和 少"） |
| ⑦ | **开始按钮有点击音效** | `playClickSound()` 在点击按钮前调用，660→880Hz 上升正弦波 |
| ⑧ | **emoji 弹跳动画** | 封面图标使用 `bounce` 动画，上下弹跳 |
| ⑨ | **游戏界面默认隐藏** | 游戏界面（`.game-screen`）初始 `display: none`，点击开始后 `display: flex` |

#### 8.5 游戏专属元素对照表

每个游戏的封面仅以下三项不同：

| 属性 | 多和少 | 我们来数数 |
|:----|:------|:----------|
| `start-emoji` | 🤔 | 🔢 |
| `start-title` | 多 和 少 | 我 们 来 数 数 |
| `start-subtitle` | 比一比哪边更多？还是更少？点喇叭听题，比比看！ | 数一数，把对应数量的物品放到框里 |

其余所有 CSS、JS、`back-btn` 结构完全复用模板。


---

### 9. 游戏内提示文字规范

所有幼儿教育网页游戏的游戏界面中，操作提示文字统一使用以下格式。

#### 9.1 提示文字样式

| 属性 | 值 |
|:----|:----|
| font-size | `clamp(11px, 1.8vw, 15px)` |
| color | `#999` |
| white-space | `nowrap` |
| text-align | `center` |
| 图标前缀 | 统一使用指向性 emoji（如 👆 👈 👇） |

CSS 参考：

```css
.game-hint {
  font-size: clamp(11px, 1.8vw, 15px);
  color: #999;
  white-space: nowrap;
  text-align: center;
  padding: 2px 0;
}
```

#### 9.2 常见提示文字用法

| 场景 | 文字 | 示例 |
|:----|:----|:----|
| 点击听题 | `👈 点击听题` | 问句旁侧 |
| 拖拽物品 | `👆 将正确的数字拖到下方虚线框内` | 数字图标下方 |
| 拖拽到目标区 | `👇 把物品拖到这里` | 目标框内占位 |

> 统一风格：emoji + 空格 + 简短说明文字。emoji 指向操作方向。

#### 9.3 关键规则

| # | 规则 | 说明 |
|:-:|:----|:----|
| ① | **字号随屏自适应** | 统一使用 `clamp(11px, 1.8vw, 15px)` |
| ② | **颜色清淡** | `#999` 灰色，不喧宾夺主 |
| ③ | **指向性 emoji 前缀** | 根据提示位置使用 👆 👈 👇 等 |
| ④ | **隐藏规则** | 仅在功能激活时显示（如数字图标仅在进阶模式显示时同步显示提示） |
