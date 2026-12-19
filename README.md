<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>吴大帅请选择</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    min-height: 100vh;
    background: #15152b;
    color: #fff;
    font-family: sans-serif;
    text-align: center;
    padding: 30px 10px;
  }
  h1 { margin: 0 0 20px; }
  .box {
    position: relative;
    width: 320px;
    height: 320px;
    margin: 0 auto;
  }
  #wheel {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    border: 8px solid #ffd700;
    transition: transform 4s cubic-bezier(0.17, 0.67, 0.12, 0.99);
  }
  .pointer {
    position: absolute;
    top: -8px;
    left: 50%;
    transform: translateX(-50%);
    width: 0;
    height: 0;
    border-left: 18px solid transparent;
    border-right: 18px solid transparent;
    border-top: 40px solid #ff3b30;
    z-index: 2;
  }
  button {
    margin-top: 28px;
    padding: 14px 40px;
    font-size: 20px;
    border: none;
    border-radius: 999px;
    background: #ff3b30;
    color: white;
    cursor: pointer;
  }
  button:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }
  #result {
    margin-top: 16px;
    font-size: 22px;
    color: #ffd700;
    min-height: 30px;
  }
</style>
</head>
<body>
  <h1>吴将军选择令</h1>
  <div class="box">
    <div class="pointer"></div>
    <canvas id="wheel" width="320" height="320"></canvas>
  </div>
  <br>
  <button id="btn">开始急急如令令</button>
  <div id="result"></div>
<script>
  // 修改这里可以改奖品
  const prizes = ["小喝", "大喝", "差不多就好", "爽起来", "喝大醉", "喝小醉", "再来一次", "甩子给它摇下去"];
  const colors = ["#ff6b6b", "#4ecdc4", "#ffe66d", "#1a535c", "#ff9f1c", "#2ec4b6", "#e71d36", "#3a0ca3"];
  const canvas = document.getElementById("wheel");
  const ctx = canvas.getContext("2d");
  const n = prizes.length;
  const arc = (2 * Math.PI) / n;
  function drawWheel() {
    for (let i = 0; i < n; i++) {
      const start = i * arc - Math.PI / 2;
      ctx.beginPath();
      ctx.moveTo(160, 160);
      ctx.arc(160, 160, 152, start, start + arc);
      ctx.closePath();
      ctx.fillStyle = colors[i];
      ctx.fill();
      ctx.save();
      ctx.translate(160, 160);
      ctx.rotate(start + arc / 2);
      ctx.textAlign = "right";
      ctx.fillStyle = "#fff";
      ctx.font = "bold 15px sans-serif";
      ctx.fillText(prizes[i], 135, 5);
      ctx.restore();
    }
    ctx.beginPath();
    ctx.arc(160, 160, 34, 0, Math.PI * 2);
    ctx.fillStyle = "#fff";
    ctx.fill();
  }
  drawWheel();
  let spinning = false;
  let currentDeg = 0;
  const btn = document.getElementById("btn");
  const resultEl = document.getElementById("result");
  btn.onclick = function () {
    if (spinning) return;
    spinning = true;
    btn.disabled = true;
    resultEl.textContent = "";
    const index = Math.floor(Math.random() * n);
    const extra = 360 * 6;
    const target = 360 - (index * 360 / n);
    currentDeg += extra + (target - (currentDeg % 360));
    canvas.style.transform = `rotate(${currentDeg}deg)`;
    setTimeout(() => {
      resultEl.textContent = "🎉 抽到：" + prizes[index];
      spinning = false;
      btn.disabled = false;
    }, 4000);
  };
</script>
</body>
</html>
