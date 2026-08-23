<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Beherawi Bingo</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      background: #18030b;
      color: white;
      font-family: Arial, sans-serif;
    }

    .app {
      max-width: 500px;
      margin: auto;
      padding: 12px;
    }

    .top {
      display: grid;
      grid-template-columns: 1.3fr 1fr 1fr;
      gap: 7px;
      margin-bottom: 12px;
    }

    .box {
      background: #250711;
      border: 1px solid #6d2639;
      border-radius: 12px;
      padding: 10px;
      text-align: center;
    }

    .title {
      font-size: 13px;
      color: #f1c56b;
      font-weight: bold;
    }

    .value {
      margin-top: 5px;
      font-size: 20px;
      font-weight: bold;
    }

    .draw {
      background: #250711;
      border: 1px solid #6d2639;
      border-radius: 16px;
      padding: 14px;
      text-align: center;
      margin-bottom: 12px;
    }

    .draw-number {
      font-size: 48px;
      color: #ffd76b;
      font-weight: bold;
    }

    .draw-label {
      color: #f0aebd;
      margin-top: 4px;
    }

    .called {
      display: flex;
      justify-content: center;
      gap: 8px;
      margin-top: 12px;
      flex-wrap: wrap;
    }

    .called span {
      background: #451323;
      border: 1px solid #7e3048;
      padding: 7px 10px;
      border-radius: 8px;
      font-weight: bold;
    }

    .board {
      background: #250711;
      border: 1px solid #6d2639;
      border-radius: 15px;
      padding: 10px;
    }

    .headers,
    .grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 5px;
    }

    .headers div {
      text-align: center;
      padding: 8px 2px;
      font-weight: bold;
      border-radius: 7px;
      background: #8c4312;
    }

    .headers div:nth-child(2) {
      background: #9c1830;
    }

    .headers div:nth-child(3) {
      background: #a52230;
    }

    .headers div:nth-child(4) {
      background: #14775e;
    }

    .headers div:nth-child(5) {
      background: #ad5a10;
    }

    .number {
      height: 48px;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #35111b;
      border: 1px solid #54202e;
      border-radius: 7px;
      font-weight: bold;
      font-size: 15px;
    }

    .number.called {
      background: #c82043;
      border-color: #ff496c;
      box-shadow: 0 0 8px #c82043;
    }

    .controls {
      display: flex;
      gap: 8px;
      margin-top: 12px;
    }

    button {
      flex: 1;
      padding: 13px;
      border: 0;
      border-radius: 10px;
      background: #b51d3d;
      color: white;
      font-weight: bold;
      font-size: 15px;
    }

    button:active {
      transform: scale(.97);
    }

    .card {
      margin-top: 12px;
      background: #250711;
      border: 1px solid #6d2639;
      border-radius: 15px;
      padding: 12px;
    }

    .card h3 {
      margin: 0 0 10px;
      color: #f1c56b;
    }

    .message {
      text-align: center;
      color: #f0aebd;
      padding: 10px;
    }
  </style>
</head>

<body>

<div class="app">

  <div class="top">
    <div class="box">
      <div class="title">BEHERAWI BINGO</div>
      <div class="value">#17446</div>
    </div>

    <div class="box">
      <div class="title">CALLED</div>
      <div class="value" id="calledCount">0/75</div>
    </div>

    <div class="box">
      <div class="title">PRIZE POOL</div>
      <div class="value">2,312</div>
    </div>
  </div>

  <div class="draw">
    <div class="draw-number" id="currentNumber">—</div>
    <div class="draw-label">DRAWN BALL</div>

    <div class="called" id="calledBalls"></div>
  </div>

  <div class="board">

    <div class="headers">
      <div>B</div>
      <div>I</div>
      <div>N</div>
      <div>G</div>
      <div>O</div>
    </div>

    <div class="grid" id="grid"></div>

    <div class="controls">
      <button onclick="drawNumber()">DRAW NUMBER</button>
      <button onclick="resetGame()">RESET</button>
    </div>

  </div>

  <div class="card">
    <h3>YOUR CARTELAS (0)</h3>
    <div class="message">
      Your Bingo cards will appear here.
    </div>
  </div>

</div>

<script>

  const grid = document.getElementById("grid");
  const currentNumber = document.getElementById("currentNumber");
  const calledCount = document.getElementById("calledCount");
  const calledBalls = document.getElementById("calledBalls");

  let called = [];

  // Create 75-ball Bingo board
  for (let row = 1; row <= 15; row++) {

    const columns = [
      row,
      row + 15,
      row + 30,
      row + 45,
      row + 60
    ];

    columns.forEach(number => {

      const cell = document.createElement("div");

      cell.className = "number";
      cell.textContent = number;
      cell.id = "n" + number;

      grid.appendChild(cell);
    });
  }

  function drawNumber() {

    if (called.length >= 75) {
      alert("All 75 numbers have been called.");
      return;
    }

    let number;

    do {
      number = Math.floor(Math.random() * 75) + 1;
    } while (called.includes(number));

    called.push(number);

    currentNumber.textContent = number;

    document.getElementById("n" + number)
      .classList.add("called");

    calledCount.textContent = called.length + "/75";

    const ball = document.createElement("span");
    ball.textContent = number;

    calledBalls.prepend(ball);
  }

  function resetGame() {

    called = [];

    currentNumber.textContent = "—";
    calledCount.textContent = "0/75";
    calledBalls.innerHTML = "";

    document.querySelectorAll(".number")
      .forEach(cell => cell.classList.remove("called"));
  }

</script>

</body>
</html>README.md
