index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Beherawi Bingo</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#18030b;color:#fff;font-family:Arial,sans-serif}
.app{max-width:500px;margin:auto;padding:12px}.top{display:grid;grid-template-columns:1.3fr 1fr 1fr;gap:7px;margin-bottom:12px}
.box,.draw,.board,.card{background:#250711;border:1px solid #6d2639;border-radius:14px}
.box{padding:10px;text-align:center}.title{font-size:11px;color:#f1c56b;font-weight:bold}.value{margin-top:5px;font-size:18px;font-weight:bold}
.draw{text-align:center;padding:14px;margin-bottom:12px}.draw-number{font-size:48px;color:#ffd76b;font-weight:bold}.draw-label{color:#f0aebd}
.called{display:flex;justify-content:center;gap:6px;margin-top:12px;flex-wrap:wrap}.called span{background:#451323;border:1px solid #7e3048;padding:6px 9px;border-radius:8px;font-weight:bold}
.board{padding:10px}.headers,.grid{display:grid;grid-template-columns:repeat(5,1fr);gap:5px}.headers div{text-align:center;padding:8px 2px;font-weight:bold;border-radius:7px;background:#8c4312}
.headers div:nth-child(2){background:#9c1830}.headers div:nth-child(3){background:#a52230}.headers div:nth-child(4){background:#14775e}.headers div:nth-child(5){background:#ad5a10}
.number{height:48px;display:flex;justify-content:center;align-items:center;background:#35111b;border:1px solid #54202e;border-radius:7px;font-weight:bold}
.number.called{background:#c82043;border-color:#ff496c;box-shadow:0 0 8px #c82043}
.controls{display:flex;gap:8px;margin-top:12px}button{flex:1;padding:13px;border:0;border-radius:10px;background:#b51d3d;color:white;font-weight:bold;font-size:14px}
.card{margin-top:12px;padding:12px}.card h3{margin:0 0 10px;color:#f1c56b}.message{text-align:center;color:#f0aebd;padding:10px}
</style>
</head>
<body>
<div class="app">
<div class="top">
<div class="box"><div class="title">BEHERAWI BINGO</div><div class="value">#17446</div></div>
<div class="box"><div class="title">CALLED</div><div class="value" id="calledCount">0/75</div></div>
<div class="box"><div class="title">PRIZE POOL</div><div class="value">2,312</div></div>
</div>
<div class="draw"><div class="draw-number" id="currentNumber">—</div><div class="draw-label">DRAWN BALL</div><div class="called" id="calledBalls"></div></div>
<div class="board">
<div class="headers"><div>B</div><div>I</div><div>N</div><div>G</div><div>O</div></div>
<div class="grid" id="grid"></div>
<div class="controls"><button onclick="drawNumber()">DRAW NUMBER</button><button onclick="resetGame()">RESET</button></div>
</div>
<div class="card"><h3>YOUR BINGO CARD</h3><div class="message">Demo mode — virtual balance only.</div></div>
</div>
<script>
const grid=document.getElementById("grid"),currentNumber=document.getElementById("currentNumber"),calledCount=document.getElementById("calledCount"),calledBalls=document.getElementById("calledBalls");
let called=[];
for(let row=1;row<=15;row++){[row,row+15,row+30,row+45,row+60].forEach(number=>{const c=document.createElement("div");c.className="number";c.textContent=number;c.id="n"+number;grid.appendChild(c)})}
function drawNumber(){if(called.length>=75)return alert("All 75 numbers have been called.");let n;do{n=Math.floor(Math.random()*75)+1}while(called.includes(n));called.push(n);currentNumber.textContent=n;document.getElementById("n"+n).classList.add("called");calledCount.textContent=called.length+"/75";const s=document.createElement("span");s.textContent=n;calledBalls.prepend(s)}
function resetGame(){called=[];currentNumber.textContent="—";calledCount.textContent="0/75";calledBalls.innerHTML="";document.querySelectorAll(".number").forEach(c=>c.classList.remove("called"))}
</script>
</body>
</html># Telegram Bingo

Demo Telegram Mini App front-end.

This version uses virtual/demo values only. Real-money deposits, withdrawals, payment processing, player balances, and game results require a secure backend and applicable licensing/compliance before production use.
README.md
