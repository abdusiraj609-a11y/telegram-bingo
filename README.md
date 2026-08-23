telegram-bingo
index.html
<!doctype html>
<html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Beherawi Bingo</title>
<style>
body{margin:0;background:#21030d;color:#fff;font-family:Arial,sans-serif;padding:14px}
h1{text-align:center;color:#ffd45c}.top,.controls{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.card{background:#330713;border:1px solid #71152d;border-radius:14px;padding:14px;margin:10px 0;text-align:center}
.value{font-size:22px;font-weight:bold;margin-top:5px}.label{color:#f5c65c;font-weight:bold;font-size:12px}
.ball{font-size:50px;font-weight:bold;color:#ffd45c}.matrix{display:grid;grid-template-columns:repeat(5,1fr);gap:6px}
.cell,.head{padding:12px 2px;border-radius:8px;background:#40101d;text-align:center;font-weight:bold}.head{background:#bd183c}.called{background:#d21f45!important;box-shadow:0 0 0 2px #ffd45c inset}
.controls{grid-template-columns:1fr 1fr}.controls button{padding:16px;border:0;border-radius:12px;background:#c51d42;color:white;font-weight:bold;font-size:16px}
.notice{color:#eeb8c5;font-size:14px}
</style></head><body>
<h1>BEHERAWI BINGO</h1>
<div class="top">
<div class="card"><div class="label">GAME</div><div class="value">#17446</div></div>
<div class="card"><div class="label">CALLED</div><div class="value" id="count">0/75</div></div>
<div class="card"><div class="label">PRIZE POOL</div><div class="value">2,312</div></div>
</div>
<div class="card"><div>DRAWN BALL</div><div class="ball" id="last">—</div></div>
<div class="card"><div class="matrix" id="matrix"></div>
<div class="controls"><button id="draw">DRAW NUMBER</button><button id="reset">RESET</button></div></div>
<div class="card notice">Demo mode — virtual balance only.<br>Real-money deposits and withdrawals are not enabled.</div>
<script>
const m=document.getElementById('matrix'),count=document.getElementById('count'),last=document.getElementById('last');let used=new Set();
function letter(n){return n<=15?'B':n<=30?'I':n<=45?'N':n<=60?'G':'O'}
function render(){m.innerHTML='';['B','I','N','G','O'].forEach(x=>{let e=document.createElement('div');e.className='head';e.textContent=x;m.appendChild(e)});for(let r=1;r<=15;r++)for(let c=0;c<5;c++){let n=r+c*15,e=document.createElement('div');e.className='cell'+(used.has(n)?' called':'');e.textContent=n;m.appendChild(e)}count.textContent=used.size+'/75'}
draw.onclick=()=>{if(used.size==75)return;let a=[];for(let i=1;i<=75;i++)if(!used.has(i))a.push(i);let n=a[Math.floor(Math.random()*a.length)];used.add(n);last.textContent=letter(n)+' '+n;render()};
reset.onclick=()=>{used.clear();last.textContent='—';render()};render();
</script></body></html>
README.md
