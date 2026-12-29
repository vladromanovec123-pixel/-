<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Для тебя ❤️</title>
<style>
  html, body {
    margin: 0;
    padding: 0;
    height: 100%;
    background: #0a0a0f;
    overflow: hidden;
    font-family: 'Segoe UI', sans-serif;
  }
  canvas {
    display: block;
    width: 100%;
    height: 100%;
  }
  #hint {
    position: fixed;
    bottom: 20px;
    width: 100%;
    text-align: center;
    color: rgba(255,255,255,0.35);
    font-size: 14px;
    letter-spacing: 2px;
    user-select: none;
    pointer-events: none;
    transition: opacity 1s;
  }
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="hint">нажми в любом месте 💗</div>

<script>
const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d');
let W, H;
function resize() {
  W = canvas.width = window.innerWidth * devicePixelRatio;
  H = canvas.height = window.innerHeight * devicePixelRatio;
  canvas.style.width = window.innerWidth + 'px';
  canvas.style.height = window.innerHeight + 'px';
}
resize();
window.addEventListener('resize', resize);

const TEXT = 'Я ТЕБЯ ЛЮБЛЮ';

function heartPoint(t) {
  const x = 16 * Math.pow(Math.sin(t), 3);
  const y = 13 * Math.cos(t) - 5 * Math.cos(2*t) - 2 * Math.cos(3*t) - Math.cos(4*t);
  return { x, y };
}

function buildParticles() {
  const particles = [];
  const count = 220;
  const scale = Math.min(W, H) / 45;

  for (let i = 0; i < count; i++) {
    const t = (i / count) * Math.PI * 2;
    const p = heartPoint(t);
    const jitter = (Math.random() - 0.5) * 18 * devicePixelRatio;
    const tx = W / 2 + p.x * scale + jitter;
    const ty = H / 2 - p.y * scale + jitter;

    particles.push({
      x: Math.random() * W,
      y: Math.random() * H,
      tx, ty,
      char: TEXT[i % TEXT.length],
      size: (10 + Math.random() * 8) * devicePixelRatio,
      speed: 0.015 + Math.random() * 0.02,
      hue: 340 + Math.random() * 20,
      delay: i * 8
    });
  }
  return particles;
}

let particles = buildParticles();
let startTime = performance.now();

function draw(now) {
  ctx.fillStyle = 'rgba(10,10,15,0.25)';
  ctx.fillRect(0, 0, W, H);

  const elapsed = now - startTime;
  const beat = 1 + 0.04 * Math.sin(elapsed / 180);

  for (const p of particles) {
    if (elapsed < p.delay) continue;

    const cx = W / 2, cy = H / 2;
    const tx = cx + (p.tx - cx) * beat;
    const ty = cy + (p.ty - cy) * beat;

    p.x += (tx - p.x) * p.speed;
    p.y += (ty - p.y) * p.speed;

    ctx.fillStyle = `hsl(${p.hue}, 90%, 65%)`;
    ctx.font = `${p.size}px 'Segoe UI', sans-serif`;
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.shadowColor = `hsl(${p.hue}, 100%, 60%)`;
    ctx.shadowBlur = 12 * devicePixelRatio;
    ctx.fillText(p.char, p.x, p.y);
  }

  requestAnimationFrame(draw);
}
requestAnimationFrame(draw);

canvas.addEventListener('click', () => {
  for (const p of particles) {
    p.x = Math.random() * W;
    p.y = Math.random() * H;
  }
  startTime = performance.now();
  document.getElementById('hint').style.opacity = 0;
});

setTimeout(() => {
  document.getElementById('hint').style.opacity = 0;
}, 6000);
</script>
</body>
</html>