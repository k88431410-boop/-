# AKAK
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>恭喜发财 · 幸运转盘</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  
  body {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #c0392b, #e74c3c, #c0392b);
    font-family: 'Microsoft YaHei', sans-serif;
    overflow: hidden;
  }

  h1 {
    color: #f1c40f;
    font-size: 36px;
    text-shadow: 2px 2px 8px rgba(0,0,0,0.3);
    margin-bottom: 10px;
  }

  .wheel-container {
    position: relative;
    width: 320px;
    height: 320px;
  }

  .wheel {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    border: 8px solid #f1c40f;
    box-shadow: 0 0 30px rgba(241,196,15,0.5);
    transition: transform 4s cubic-bezier(0.17, 0.67, 0.12, 0.99);
    position: relative;
    overflow: hidden;
  }

  .sector {
    position: absolute;
    width: 50%;
    height: 50%;
    transform-origin: bottom right;
    display: flex;
    align-items: center;
    justify-content: center;
    padding-left: 30px;
    padding-bottom: 15px;
  }

  .sector span {
    color: #fff;
    font-weight: bold;
    font-size: 13px;
    text-shadow: 1px 1px 3px rgba(0,0,0,0.5);
    transform: rotate(-45deg);
    white-space: nowrap;
  }

  .pointer {
    position: absolute;
    top: -15px;
    left: 50%;
    transform: translateX(-50%);
    width: 0;
    height: 0;
    border-left: 15px solid transparent;
    border-right: 15px solid transparent;
    border-bottom: 35px solid #f1c40f;
    z-index: 10;
  }

  .center-btn {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 70px;
    height: 70px;
    border-radius: 50%;
    background: radial-gradient(circle, #f1c40f, #d35400);
    border: 4px solid #fff;
    color: #fff;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    z-index: 10;
  }

  .modal-overlay {
    display: none;
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background: rgba(0,0,0,0.7);
    z-index: 100;
    align-items: center;
    justify-content: center;
  }

  .modal-overlay.show { display: flex; }

  .modal {
    background: linear-gradient(135deg, #c0392b, #d35400);
    border: 3px solid #f1c40f;
    border-radius: 20px;
    padding: 40px;
    text-align: center;
  }

  .modal h2 { color: #f1c40f; font-size: 24px; }
  .modal .prize-name { color: #fff; font-size: 22px; margin: 15px 0; font-weight: bold; }
  .modal button {
    background: #f1c40f; color: #c0392b;
    border: none; padding: 12px 30px; border-radius: 25px;
    font-size: 16px; font-weight: bold; cursor: pointer;
  }
</style>
</head>
<body>

<h1>🧧 恭喜发财 🧧</h1>

<div class="wheel-container">
  <div class="pointer"></div>
  <div class="wheel" id="wheel"></div>
  <button class="center-btn" id="spinBtn" onclick="spin()">抽奖</button>
</div>

<div class="modal-overlay" id="modal">
  <div class="modal">
    <h2>🎊 恭喜发财 🎊</h2>
    <div class="prize-name" id="prizeName"></div>
    <p style="color:#fff">新年快乐，万事如意！</p>
    <button onclick="closeModal()">再来一次</button>
  </div>
</div>

<script>
const prizes = [
  { name: '🧧 大红包', color: '#e74c3c' },
  { name: '💰 888元', color: '#d35400' },
  { name: '🏆 一等奖', color: '#c0392b' },
  { name: '🎁 小礼物', color: '#e67e22' },
  { name: '🍊 金桔果', color: '#d35400' },
  { name: '✨ 谢谢参与', color: '#c0392b' },
  { name: '🧨 鞭炮一串', color: '#e74c3c' }
];

// 画转盘
const wheel = document.getElementById('wheel');
const sliceAngle = 360 / prizes.length;

prizes.forEach((prize, i) => {
  const sector = document.createElement('div');
  sector.className = 'sector';
  sector.style.transform = `rotate(${i * sliceAngle}deg)`;
  sector.style.background = `conic-gradient(${prize.color} 0deg ${sliceAngle}deg, transparent ${sliceAngle}deg)`;
  
  const span = document.createElement('span');
  span.textContent = prize.name;
  sector.appendChild(span);
  wheel.appendChild(sector);
});

let spinning = false;
let currentRotate = 0;

function spin() {
  if (spinning) return;
  spinning = true;
  
  const prizeIndex = Math.floor(Math.random() * prizes.length);
  const extraRounds = 5 * 360;
  const targetAngle = 360 - (prizeIndex * sliceAngle + sliceAngle / 2);
  currentRotate += extraRounds + targetAngle;
  
  wheel.style.transform = `rotate(${currentRotate}deg)`;
  
  setTimeout(() => {
    spinning = false;
    document.getElementById('prizeName').textContent = prizes[prizeIndex].name;
    document.getElementById('modal').classList.add('show');
  }, 4200);
}

function closeModal() {
  document.getElementById('modal').classList.remove('show');
}
</script>
</body>
</html>
