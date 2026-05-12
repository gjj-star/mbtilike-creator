# UI Patterns Reference

## 配色方案

### 群星风格（深空主题）

```css
:root {
  --bg: #060a14;        /* 深空背景 */
  --bg2: #0c1220;       /* 面板背景 */
  --bg3: #111d2e;       /* 次级面板 */
  --border: #1a2d4a;    /* 边框 */
  --text: #c8d6e5;      /* 正文 */
  --dim: #5a7a9a;       /* 次要文字 */
  --bright: #e8f0f8;    /* 高亮文字 */
  --accent: #4a9eff;    /* 主色调 */
  --accent2: #8b5cf6;   /* 次色调 */
  --gold: #f5c842;      /* 金色强调 */
  --green: #22c55e;     /* 成功/正面 */
  --red: #ef4444;       /* 错误/负面 */
  --cyan: #06d6d4;      /* 科技感 */
}
```

### 温暖主题（适合情感类测试）

```css
:root {
  --bg: #1a1a2e;
  --bg2: #16213e;
  --accent: #e94560;
  --accent2: #0f3460;
  --gold: #f5c842;
  --text: #eee;
  --dim: #aaa;
}
```

## 动画效果

### 星空背景（Canvas）

```javascript
function createStarfield(canvas) {
  const ctx = canvas.getContext('2d');
  const stars = Array.from({length: 200}, () => ({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    size: Math.random() * 2,
    speed: Math.random() * 0.5 + 0.1
  }));

  function animate() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    stars.forEach(star => {
      ctx.fillStyle = `rgba(255,255,255,${star.size / 2})`;
      ctx.fillRect(star.x, star.y, star.size, star.size);
      star.y += star.speed;
      if (star.y > canvas.height) star.y = 0;
    });
    requestAnimationFrame(animate);
  }
  animate();
}
```

### 跃迁动画（题目切换）

```css
@keyframes warpIn {
  from {
    opacity: 0;
    transform: scale(0.96) translateY(16px);
    filter: brightness(1.8);
  }
  to {
    opacity: 1;
    transform: scale(1) translateY(0);
    filter: brightness(1);
  }
}

.question-card {
  animation: warpIn 0.45s cubic-bezier(0.2, 0.8, 0.3, 1);
}
```

### 按钮光晕

```css
.btn-start::after {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: conic-gradient(
    from 0deg,
    transparent,
    rgba(245, 200, 66, 0.1),
    transparent,
    rgba(74, 158, 255, 0.08),
    transparent
  );
  animation: spinGlow 4s linear infinite;
  opacity: 0;
  transition: opacity 0.3s;
}

.btn-start:hover::after {
  opacity: 1;
}
```

## 角形边框（Clip-path）

```css
/* 八角形边框 */
clip-path: polygon(
  10px 0,
  calc(100% - 10px) 0,
  100% 10px,
  100% calc(100% - 10px),
  calc(100% - 10px) 100%,
  10px 100%,
  0 calc(100% - 10px),
  0 10px
);
```

## 进度条

```css
.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--accent), var(--gold));
  transition: width 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 0 8px var(--glow);
}

/* 发光指示器 */
.progress-fill::after {
  content: '';
  position: absolute;
  right: 0;
  top: -4px;
  width: 2px;
  height: 11px;
  background: var(--gold);
  box-shadow: 0 0 6px var(--gold);
}
```

## 结果页面组件

### 意识形态光谱

```html
<div class="spectrum-bar">
  <div class="spectrum-marker" style="left: 72%">🎯</div>
</div>
<div class="spectrum-ends">
  <span>威权</span>
  <span>平等</span>
</div>
```

### 政体标签

```css
.ethic-tag {
  padding: 4px 14px;
  border: 1px solid rgba(74, 158, 255, 0.18);
  clip-path: polygon(4px 0, calc(100% - 4px) 0, 100% 4px, ...);
}

.ethic-tag.fanatic {
  border-color: rgba(245, 200, 66, 0.3);
  color: var(--gold);
}
```

## 响应式设计

```css
@media (max-width: 480px) {
  .hero h1 { font-size: 36px; }
  .q-text { font-size: 16px; }
  .result-type { font-size: 28px; }
  .container { padding: 12px 12px 40px; }
  .likert-btn { width: 42px; height: 42px; }
  .result-actions { flex-direction: column; align-items: center; }
  .btn-action { width: 80%; text-align: center; }
}
```
