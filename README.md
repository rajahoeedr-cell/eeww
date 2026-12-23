#
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Neon Dodger</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%; height: 100%;
      background: #070913;
      color: #eef2ff;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      overflow: hidden;
      touch-action: none;
    }
    canvas {
      display: block;
      width: 100vw;
      height: 100vh;
    }
    .hud {
      position: fixed;
      top: 16px; left: 16px; right: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      pointer-events: none;
      font-weight: 700;
      letter-spacing: 0.04em;
      text-shadow: 0 0 12px rgba(56, 189, 248, 0.5);
    }
    .hud-group { display: flex; gap: 18px; font-size: clamp(14px, 2vw, 18px); }
    .dash-bar {
      width: 110px; height: 10px;
      border: 1px solid rgba(148, 163, 184, 0.5);
      border-radius: 999px;
      overflow: hidden;
      background: rgba(15, 23, 42, 0.7);
      align-self: center;
    }
    .dash-fill {
      height: 100%;
      width: 100%;
      background: linear-gradient(90deg, #22d3ee, #a855f7);
      transition: width 0.05s linear;
    }
    .overlay {
      position: fixed;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: rgba(7, 9, 19, 0.76);
      backdrop-filter: blur(6px);
      text-align: center;
      padding: 24px;
      gap: 14px;
    }
    .overlay.hidden { display: none; }
    h1 {
      font-size: clamp(36px, 7vw, 64px);
      background: linear-gradient(90deg, #22d3ee, #e879f9);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    p { max-width: 460px; color: #cbd5e1; line-height: 1.5; }
    button {
      margin-top: 8px;
      padding: 12px 28px;
      font-size: 16px;
      font-weight: 700;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      color: #070913;
      background: linear-gradient(90deg, #22d3ee, #38bdf8);
      box-shadow: 0 0 24px rgba(34, 211, 238, 0.45);
    }
    button:hover { filter: brightness(1.1); }
    .stats { font-size: 15px; color: #f472b6; }
  </style>
</head>
<body>
  <div class="hud">
    <div class="hud-group">
      <div>SCORE <span id="score">0</span></div>
      <div>BEST <span id="best">0</span></div>
      <div>COMBO <span id="combo">x1</span></div>
    </div>
    <div class="dash-bar"><div class="dash-fill" id="dashFill"></div></div>
  </div>

  <div class="overlay" id="overlay">
    <h1 id="title">NEON DODGER</h1>
    <p id="subtitle">
      Survive the swarm. Collect <strong>cyan cores</strong> for points &amp; combos,
      <strong>gold shields</strong> for a one-hit barrier, and use <strong>Space / Shift</strong> to dash.
    </p>
    <div class="stats" id="stats"></div>
    <button id="startBtn">PLAY</button>
  </div>

  <canvas id="game"></canvas>

  <script>
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");
    const scoreEl = document.getElementById("score");
    const bestEl = document.getElementById("best");
    const comboEl = document.getElementById("combo");
    const dashFill = document.getElementById("dashFill");
    const overlay = document.getElementById("overlay");
    const titleEl = document.getElementById("title");
    const subtitleEl = document.getElementById("subtitle");
    const statsEl = document.getElementById("stats");
    const startBtn = document.getElementById("startBtn");

    let W = 0, H = 0, dpr = 1;
    function resize() {
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      W = window.innerWidth;
      H = window.innerHeight;
      canvas.width = W * dpr;
      canvas.height = H * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }
    window.addEventListener("resize", resize);
    resize();

    // Lightweight Web Audio synth SFX
    let audioCtx = null;
    function beep(freq, duration = 0.08, type = "sine", vol = 0.08) {
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type;
        osc.frequency.value = freq;
        gain.gain.setValueAtTime(vol, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + duration);
      } catch (_) {}
    }

    const BEST_KEY = "neon_dodger_best_v1";
    let bestScore = Number(localStorage.getItem(BEST_KEY) || 0);
    bestEl.textContent = bestScore;

    const keys = new Set();
    let pointerActive = false;
    let pointerTarget = { x: 0, y: 0 };

    window.addEventListener("keydown", (e) => {
      if (["ArrowUp","ArrowDown","ArrowLeft","ArrowRight","Space"].includes(e.code)) e.preventDefault();
      keys.add(e.code);
      if ((e.code === "Space" || e.code === "ShiftLeft" || e.code === "ShiftRight") && state === "playing") {
        tryDash();
      }
      if (e.code === "KeyP" && (state === "playing" || state === "paused")) {
        state = state === "playing" ? "paused" : "playing";
        overlay.classList.toggle("hidden", state === "playing");
        if (state === "paused") {
          titleEl.textContent = "PAUSED";
          subtitleEl.textContent = "Press P or click Resume to keep going.";
          statsEl.textContent = "";
          startBtn.textContent = "RESUME";
        }
      }
    });
    window.addEventListener("keyup", (e) => keys.delete(e.code));

    canvas.addEventListener("pointerdown", (e) => {
      pointerActive = true;
      pointerTarget = { x: e.clientX, y: e.clientY };
    });
    canvas.addEventListener("pointermove", (e) => {
      if (pointerActive) pointerTarget = { x: e.clientX, y: e.clientY };
    });
    window.addEventListener("pointerup", () => { pointerActive = false; });

    let state = "menu";
    let player, enemies, pickups, particles, score, combo, comboTimer, shake, spawnTimer, pickupTimer, elapsed;

    function resetGame() {
      player = {
        x: W / 2, y: H / 2,
        vx: 0, vy: 0,
        r: 13,
        speed: 340,
        dashCooldown: 0,
        dashMaxCooldown: 1.35,
        dashTime: 0,
        invuln: 0,
        shield: false,
        trail: []
      };
      enemies = [];
      pickups = [];
      particles = [];
      score = 0;
      combo = 1;
      comboTimer = 0;
      shake = 0;
      spawnTimer = 0.6;
      pickupTimer = 2.0;
      elapsed = 0;
      updateHud();
    }

    function updateHud() {
      scoreEl.textContent = Math.floor(score);
      bestEl.textContent = bestScore;
      comboEl.textContent = `x${combo}`;
      const readyRatio = 1 - Math.min(player.dashCooldown / player.dashMaxCooldown, 1);
      dashFill.style.width = `${readyRatio * 100}%`;
    }

    function tryDash() {
      if (player.dashCooldown > 0 || player.dashTime > 0) return;
      let dx = 0, dy = 0;
      if (keys.has("KeyW") || keys.has("ArrowUp")) dy -= 1;
      if (keys.has("KeyS") || keys.has("ArrowDown")) dy += 1;
      if (keys.has("KeyA") || keys.has("ArrowLeft")) dx -= 1;
      if (keys.has("KeyD") || keys.has("ArrowRight")) dx += 1;
      if (dx === 0 && dy === 0 && pointerActive) {
        dx = pointerTarget.x - player.x;
        dy = pointerTarget.y - player.y;
      }
      const len = Math.hypot(dx, dy) || 1;
      player.vx = (dx / len) * 920;
      player.vy = (dy / len) * 920;
      player.dashTime = 0.16;
      player.invuln = Math.max(player.invuln, 0.24);
      player.dashCooldown = player.dashMaxCooldown;
      beep(620, 0.09, "triangle", 0.09);
      spawnBurst(player.x, player.y, "#22d3ee", 14, 240);
    }

    function spawnBurst(x, y, color, count, speed) {
      for (let i = 0; i < count; i++) {
        const a = Math.random() * Math.PI * 2;
        const sp = (0.3 + Math.random() * 0.7) * speed;
        particles.push({
          x, y,
          vx: Math.cos(a) * sp,
          vy: Math.sin(a) * sp,
          life: 0.35 + Math.random() * 0.35,
          maxLife: 0.7,
          color,
          size: 2 + Math.random() * 3.5
        });
      }
    }

    function spawnEnemy() {
      const edge = Math.floor(Math.random() * 4);
      let x, y;
      if (edge === 0) { x = Math.random() * W; y = -24; }
      else if (edge === 1) { x = W + 24; y = Math.random() * H; }
      else if (edge === 2) { x = Math.random() * W; y = H + 24; }
      else { x = -24; y = Math.random() * H; }

      const isSeeker = Math.random() < Math.min(0.2 + elapsed * 0.012, 0.55);
      const angle = Math.atan2(player.y - y, player.x - x) + (Math.random() - 0.5) * 0.4;
      const baseSpeed = (130 + elapsed * 4.5) * (isSeeker ? 0.82 : 1.15);

      enemies.push({
        x, y,
        vx: Math.cos(angle) * baseSpeed,
        vy: Math.sin(angle) * baseSpeed,
        r: isSeeker ? 12 : 16,
        seeker: isSeeker,
        rot: Math.random() * Math.PI * 2,
        rotSpeed: (Math.random() - 0.5) * 5
      });
    }

    function spawnPickup() {
      const pad = 60;
      const isShield = Math.random() < 0.22 && !player.shield;
      pickups.push({
        x: pad + Math.random() * (W - pad * 2),
        y: pad + Math.random() * (H - pad * 2),
        r: 10,
        type: isShield ? "shield" : "core",
        pulse: Math.random() * Math.PI * 2
      });
    }

    function gameOver() {
      state = "gameover";
      shake = 18;
      beep(140, 0.35, "sawtooth", 0.12);
      spawnBurst(player.x, player.y, "#f43f5e", 36, 360);
      const finalScore = Math.floor(score);
      if (finalScore > bestScore) {
        bestScore = finalScore;
        localStorage.setItem(BEST_KEY, bestScore);
      }
      bestEl.textContent = bestScore;
      titleEl.textContent = "GAME OVER";
      subtitleEl.textContent = "Hit Space or click Play Again to jump right back in.";
      statsEl.textContent = `Score: ${finalScore}  •  Best: ${bestScore}  •  Survived: ${elapsed.toFixed(1)}s`;
      startBtn.textContent = "PLAY AGAIN";
      overlay.classList.remove("hidden");
    }

    startBtn.addEventListener("click", () => {
      if (state === "paused") {
        state = "playing";
        overlay.classList.add("hidden");
        return;
      }
      resetGame();
      state = "playing";
      overlay.classList.add("hidden");
      beep(440, 0.12, "sine", 0.08);
    });

    let lastTime = performance.now();
    function loop(now) {
      const dt = Math.min((now - lastTime) / 1000, 0.05);
      lastTime = now;

      if (state === "playing") update(dt);
      draw();
      requestAnimationFrame(loop);
    }

    function update(dt) {
      elapsed += dt;
      score += dt * 15 * combo;

      if (comboTimer > 0) {
        comboTimer -= dt;
        if (comboTimer <= 0) combo = 1;
      }

      player.dashCooldown = Math.max(0, player.dashCooldown - dt);
      player.invuln = Math.max(0, player.invuln - dt);
      shake = Math.max(0, shake - dt * 45);

      if (player.dashTime > 0) {
        player.dashTime -= dt;
        player.x += player.vx * dt;
        player.y += player.vy * dt;
      } else {
        let ix = 0, iy = 0;
        if (keys.has("KeyW") || keys.has("ArrowUp")) iy -= 1;
        if (keys.has("KeyS") || keys.has("ArrowDown")) iy += 1;
        if (keys.has("KeyA") || keys.has("ArrowLeft")) ix -= 1;
        if (keys.has("KeyD") || keys.has("ArrowRight")) ix += 1;

        if (ix !== 0 || iy !== 0) {
          const len = Math.hypot(ix, iy);
          player.vx = (ix / len) * player.speed;
          player.vy = (iy / len) * player.speed;
        } else if (pointerActive) {
          const dx = pointerTarget.x - player.x;
          const dy = pointerTarget.y - player.y;
          const dist = Math.hypot(dx, dy);
          if (dist > 6) {
            player.vx = (dx / dist) * Math.min(player.speed, dist * 7);
            player.vy = (dy / dist) * Math.min(player.speed, dist * 7);
          } else {
            player.vx *= 0.7; player.vy *= 0.7;
          }
        } else {
          player.vx *= 0.82; player.vy *= 0.82;
        }
        player.x += player.vx * dt;
        player.y += player.vy * dt;
      }

      player.x = Math.max(player.r, Math.min(W - player.r, player.x));
      player.y = Math.max(player.r, Math.min(H - player.r, player.y));

      player.trail.push({ x: player.x, y: player.y, alpha: 0.55 });
      if (player.trail.length > 14) player.trail.shift();
      for (const t of player.trail) t.alpha *= 0.88;

      spawnTimer -= dt;
      if (spawnTimer <= 0) {
        spawnEnemy();
        spawnTimer = Math.max(0.18, 0.82 - elapsed * 0.015);
      }

      pickupTimer -= dt;
      if (pickupTimer <= 0 && pickups.length < 5) {
        spawnPickup();
        pickupTimer = 2.6 + Math.random() * 1.8;
      }

      for (let i = enemies.length - 1; i >= 0; i--) {
        const e = enemies[i];
        e.rot += e.rotSpeed * dt;
        if (e.seeker) {
          const desired = Math.atan2(player.y - e.y, player.x - e.x);
          const cur = Math.atan2(e.vy, e.vx);
          const spd = Math.hypot(e.vx, e.vy);
          const diff = Math.atan2(Math.sin(desired - cur), Math.cos(desired - cur));
          const next = cur + diff * Math.min(1, dt * 2.2);
          e.vx = Math.cos(next) * spd;
          e.vy = Math.sin(next) * spd;
        }
        e.x += e.vx * dt;
        e.y += e.vy * dt;

        if (e.x < -120 || e.x > W + 120 || e.y < -120 || e.y > H + 120) {
          enemies.splice(i, 1);
          continue;
        }

        const dist = Math.hypot(e.x - player.x, e.y - player.y);
        if (dist < e.r + player.r - 2) {
          if (player.invuln > 0) {
            score += 50 * combo;
            spawnBurst(e.x, e.y, "#e879f9", 14, 220);
            enemies.splice(i, 1);
            beep(780, 0.06, "square", 0.05);
          } else if (player.shield) {
            player.shield = false;
            player.invuln = 1.0;
            shake = 10;
            spawnBurst(e.x, e.y, "#facc15", 20, 260);
            enemies.splice(i, 1);
            beep(260, 0.18, "triangle", 0.1);
          } else {
            gameOver();
            return;
          }
        }
      }

      for (let i = pickups.length - 1; i >= 0; i--) {
        const p = pickups[i];
        p.pulse += dt * 5;
        if (Math.hypot(p.x - player.x, p.y - player.y) < p.r + player.r + 6) {
          if (p.type === "shield") {
            player.shield = true;
            beep(660, 0.14, "sine", 0.09);
            spawnBurst(p.x, p.y, "#facc15", 16, 180);
          } else {
            combo = Math.min(8, combo + 1);
            comboTimer = 4.5;
            score += 120 * combo;
            beep(520 + combo * 70, 0.1, "sine", 0.08);
            spawnBurst(p.x, p.y, "#22d3ee", 14, 170);
          }
          pickups.splice(i, 1);
        }
      }

      for (let i = particles.length - 1; i >= 0; i--) {
        const pt = particles[i];
        pt.x += pt.vx * dt;
        pt.y += pt.vy * dt;
        pt.vx *= 0.95;
        pt.vy *= 0.95;
        pt.life -= dt;
        if (pt.life <= 0) particles.splice(i, 1);
      }

      updateHud();
    }

    function draw() {
      ctx.save();
      if (shake > 0) {
        ctx.translate((Math.random() - 0.5) * shake, (Math.random() - 0.5) * shake);
      }

      ctx.fillStyle = "#070913";
      ctx.fillRect(0, 0, W, H);

      // Subtle grid
      ctx.strokeStyle = "rgba(56, 189, 248, 0.07)";
      ctx.lineWidth = 1;
      const grid = 48;
      for (let x = 0; x < W; x += grid) {
        ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, H); ctx.stroke();
      }
      for (let y = 0; y < H; y += grid) {
        ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(W, y); ctx.stroke();
      }

      if (player) {
        for (const t of player.trail) {
          ctx.beginPath();
          ctx.arc(t.x, t.y, player.r * 0.85, 0, Math.PI * 2);
          ctx.fillStyle = `rgba(34, 211, 238, ${t.alpha * 0.35})`;
          ctx.fill();
        }
      }

      for (const p of pickups) {
        const r = p.r + Math.sin(p.pulse) * 2.5;
        ctx.beginPath();
        ctx.arc(p.x, p.y, r, 0, Math.PI * 2);
        ctx.fillStyle = p.type === "shield" ? "#facc15" : "#22d3ee";
        ctx.shadowColor = p.type === "shield" ? "#facc15" : "#22d3ee";
        ctx.shadowBlur = 16;
        ctx.fill();
        ctx.shadowBlur = 0;
      }

      for (const e of enemies) {
        ctx.save();
        ctx.translate(e.x, e.y);
        ctx.rotate(e.rot);
        ctx.beginPath();
        const sides = e.seeker ? 3 : 4;
        for (let i = 0; i < sides; i++) {
          const a = (i / sides) * Math.PI * 2;
          const px = Math.cos(a) * e.r;
          const py = Math.sin(a) * e.r;
          if (i === 0) ctx.moveTo(px, py); else ctx.lineTo(px, py);
        }
        ctx.closePath();
        ctx.fillStyle = e.seeker ? "#e879f9" : "#f43f5e";
        ctx.shadowColor = e.seeker ? "#e879f9" : "#f43f5e";
        ctx.shadowBlur = 14;
        ctx.fill();
        ctx.restore();
      }

      if (player && state !== "gameover") {
        ctx.beginPath();
        ctx.arc(player.x, player.y, player.r, 0, Math.PI * 2);
        ctx.fillStyle = player.invuln > 0 ? "#ffffff" : "#38bdf8";
        ctx.shadowColor = "#38bdf8";
        ctx.shadowBlur = 18;
        ctx.fill();
        ctx.shadowBlur = 0;

        if (player.shield) {
          ctx.beginPath();
          ctx.arc(player.x, player.y, player.r + 7, 0, Math.PI * 2);
          ctx.strokeStyle = "#facc15";
          ctx.lineWidth = 2.5;
          ctx.stroke();
        }
      }

      for (const pt of particles) {
        ctx.globalAlpha = Math.max(0, pt.life / pt.maxLife);
        ctx.fillStyle = pt.color;
        ctx.fillRect(pt.x - pt.size / 2, pt.y - pt.size / 2, pt.size, pt.size);
      }
      ctx.globalAlpha = 1;

      ctx.restore();
    }

    resetGame();
    requestAnimationFrame(loop);
  </script>
</body>
</html>

