<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8" />
<title>เธอรักเค้ามั้ย 💖</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0" />

<style>
* {
  box-sizing: border-box;
  font-family: "Segoe UI", Tahoma, sans-serif;
}

body {
  margin: 0;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background:
    radial-gradient(circle at 20% 20%, rgba(255,255,255,0.4) 0%, transparent 40%),
    radial-gradient(circle at 80% 30%, rgba(255,255,255,0.35) 0%, transparent 45%),
    radial-gradient(circle at 50% 80%, rgba(255,255,255,0.3) 0%, transparent 50%),
    linear-gradient(135deg, #ffb6c1, #ffd1dc);
  overflow: hidden;
}

/* emoji ลอย */
.bg-emoji {
  position: absolute;
  font-size: 1.5rem;
  opacity: 0.25;
  animation: drift 18s linear infinite;
  pointer-events: none;
}
@keyframes drift {
  from { transform: translateY(110vh) rotate(0deg); }
  to { transform: translateY(-10vh) rotate(360deg); }
}

/* หัวใจพื้นหลัง */
.heart {
  position: absolute;
  width: 20px;
  height: 20px;
  background: pink;
  transform: rotate(45deg);
  animation: float 10s linear infinite;
  opacity: 0.6;
}
.heart::before,
.heart::after {
  content: "";
  position: absolute;
  width: 20px;
  height: 20px;
  background: pink;
  border-radius: 50%;
}
.heart::before { top: -10px; left: 0; }
.heart::after { top: 0; left: -10px; }

@keyframes float {
  from { transform: translateY(100vh) rotate(45deg); }
  to { transform: translateY(-10vh) rotate(45deg); }
}

.card {
  position: relative;
  background: rgba(255,255,255,0.9);
  padding: 40px 50px;
  border-radius: 24px;
  text-align: center;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  z-index: 2;
}

.cute {
  position: absolute;
  font-size: 3rem;
  animation: bounce 3s ease-in-out infinite;
}
.cute.left { left: -20px; bottom: -20px; }
.cute.right { right: -20px; top: -20px; animation-delay: 1.5s; }

@keyframes bounce {
  0%,100% { transform: translateY(0); }
  50% { transform: translateY(-12px); }
}

h1 {
  font-size: 2.2rem;
  margin-bottom: 30px;
  color: #ff4d88;
}

.buttons {
  display: flex;
  gap: 20px;
  justify-content: center;
}

button {
  padding: 15px 40px;
  font-size: 1.2rem;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  transition: transform 0.3s ease;
}

#yesBtn { background: #ff69b4; color: white; }
#noBtn { background: #ddd; color: #555; }

.message {
  display: none;
  font-size: 3rem;
  color: #ff2f92;
  font-weight: bold;
  margin-top: 20px;
  animation: pop 0.6s ease;
}

@keyframes pop {
  from { transform: scale(0.5); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

/* แตกกระจาย */
.burst-heart {
  position: absolute;
  font-size: 2.4rem;
  animation: burst 1.6s ease-out forwards, fall 2.4s ease-in forwards;
  pointer-events: none;
}
@keyframes burst {
  0% { transform: translate(0,0) scale(0.2); }
  100% { transform: translate(var(--x), var(--y)) scale(1.4); }
}
@keyframes fall {
  to { transform: translate(var(--x), calc(var(--y) + 220px)); opacity: 0; }
}

/* แฟลชชมพู */
.pink-flash {
  position: fixed;
  inset: 0;
  background: radial-gradient(circle, rgba(255,105,180,0.6), transparent 70%);
  animation: flash 0.6s ease-out forwards;
}
@keyframes flash {
  0% { opacity: 0; }
  40% { opacity: 1; }
  100% { opacity: 0; }
}
</style>
</head>

<body>

<script>
for (let i = 0; i < 80; i++) {
  const h = document.createElement('div');
  h.className = 'heart';
  h.style.left = Math.random() * 100 + 'vw';
  h.style.animationDuration = 6 + Math.random() * 6 + 's';
  document.body.appendChild(h);
}

const emojis = ['💖','💞','✨','🌸','💗'];
for (let i = 0; i < 40; i++) {
  const e = document.createElement('div');
  e.className = 'bg-emoji';
  e.textContent = emojis[Math.floor(Math.random() * emojis.length)];
  e.style.left = Math.random() * 100 + 'vw';
  e.style.animationDuration = 12 + Math.random() * 10 + 's';
  document.body.appendChild(e);
}
</script>

<div class="card">
  <div class="cute left">🐰💗</div>
  <div class="cute right">🦊💕</div>

  <h1>เธอรักเค้ามั้ย 💕</h1>

  <div class="buttons" id="btnGroup">
    <button id="yesBtn">Yes</button>
    <button id="noBtn">No</button>
  </div>

  <div class="message" id="loveMsg">เค้าก็รักน้องมายด์ที่สุดเลย 💖</div>
</div>

<script>
const yesBtn = document.getElementById('yesBtn');
const noBtn = document.getElementById('noBtn');
const msg = document.getElementById('loveMsg');
const btnGroup = document.getElementById('btnGroup');

let noScale = 1;
let yesScale = 1;

noBtn.onclick = () => {
  noScale -= 0.15;
  yesScale += 0.15;

  if (noScale <= 0) noBtn.style.display = 'none';
  else noBtn.style.transform = `scale(${noScale})`;

  yesBtn.style.transform = `scale(${yesScale})`;
};

yesBtn.onclick = () => {
  btnGroup.style.display = 'none';
  msg.style.display = 'block';

  const flash = document.createElement('div');
  flash.className = 'pink-flash';
  document.body.appendChild(flash);
  setTimeout(() => flash.remove(), 600);

  const icons = ['💖','💞','💗','💕','✨'];
  for (let i = 0; i < 60; i++) {
    const h = document.createElement('div');
    h.className = 'burst-heart';
    h.textContent = icons[Math.floor(Math.random() * icons.length)];

    const a = Math.random() * Math.PI * 2;
    const d = 80 + Math.random() * 180;
    h.style.setProperty('--x', Math.cos(a) * d + 'px');
    h.style.setProperty('--y', Math.sin(a) * d + 'px');
    h.style.left = '50%';
    h.style.top = '50%';

    document.body.appendChild(h);
    setTimeout(() => h.remove(), 4000);
  }
};
</script>

</body>
</html>
