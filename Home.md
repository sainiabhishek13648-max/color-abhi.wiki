Welcome to the color-abhi 
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Color Trading Game — ऑनलाइन डेमो</title>
  <meta name="description" content="Red/Green Color Trading Game — 10s rounds, bet & win demo" />
  <style>
    :root{
      --bg1:#0f1724; --bg2:#162839;
      --card:#0f1724aa;
      --glass: rgba(255,255,255,0.04);
      --accent: #f1c40f;
      --success: #2ecc71;
      --danger: #e74c3c;
      --muted: #b9c6d4;
      font-family: "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      min-height:100vh;
      background: linear-gradient(135deg,var(--bg1),var(--bg2));
      color:#e6eef6;
      display:flex;
      align-items:center;
      justify-content:center;
      padding:24px;
    }

    .app {
      width:100%;
      max-width:980px;
      background: linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));
      border-radius:12px;
      padding:20px;
      box-shadow: 0 8px 30px rgba(0,0,0,0.6);
      border: 1px solid rgba(255,255,255,0.03);
    }

    header{
      display:flex;
      gap:16px;
      align-items:center;
      justify-content:space-between;
      margin-bottom:8px;
    }
    header h1{
      margin:0;
      font-size:20px;
      letter-spacing:0.2px;
    }
    header p{ margin:0; color:var(--muted); font-size:13px; }

    .top-row{
      display:flex;
      gap:16px;
      align-items:center;
      margin-bottom:18px;
      flex-wrap:wrap;
    }

    .wallet {
      background:var(--glass);
      padding:12px 16px;
      border-radius:10px;
      min-width:160px;
      text-align:left;
    }
    .wallet .label{ font-size:12px; color:var(--muted); }
    .wallet .amount{ font-weight:700; font-size:20px; margin-top:6px; }

    .controls {
      flex:1;
      display:flex;
      gap:12px;
      align-items:center;
      justify-content:flex-end;
      flex-wrap:wrap;
    }

    .controls input[type="number"]{
      padding:10px;
      border-radius:8px;
      border: none;
      min-width:120px;
      text-align:center;
      font-weight:600;
    }

    .buttons {
      display:flex;
      gap:10px;
      align-items:center;
    }
    .btn{
      padding:10px 16px;
      border-radius:10px;
      border:none;
      cursor:pointer;
      font-weight:700;
    }
    .btn:active{ transform:translateY(1px) }

    .red { background: linear-gradient(180deg,#ff6150,#e74c3c); color:white; }
    .green { background: linear-gradient(180deg,#43d27b,#27ae60); color:white; }
    .outline {
      background:transparent;
      border:1px solid rgba(255,255,255,0.08);
      color:var(--muted);
    }

    .center {
      text-align:center;
      margin:8px 0 16px;
    }

    .selected{
      margin-top:8px;
      display:inline-block;
      padding:8px 12px;
      border-radius:999px;
      background:rgba(255,255,255,0.03);
      color:var(--muted);
      font-weight:700;
    }

    .timer {
      margin:8px 0;
      font-size:18px;
      color:var(--accent);
      font-weight:800;
    }

    .result {
      margin-top:12px;
      min-height:38px;
      font-size:15px;
      font-weight:700;
    }

    .result.win{ color:var(--success); }
    .result.lose{ color:var(--danger); }
    .result.info{ color:var(--muted); font-weight:600; }

    .layout {
      display:grid;
      grid-template-columns: 1fr 340px;
      gap:16px;
      align-items:start;
    }

    .card {
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:12px;
      padding:14px;
      border:1px solid rgba(255,255,255,0.03);
    }

    .history-list{
      list-style:none;
      padding:0;
      margin:0;
      max-height:360px;
      overflow:auto;
    }
    .history-list li{
      display:flex;
      justify-content:space-between;
      gap:8px;
      padding:8px;
      border-bottom:1px dashed rgba(255,255,255,0.02);
      align-items:center;
      font-size:13px;
    }
    .chip { padding:6px 10px; border-radius:999px; font-weight:800; color:white; font-size:12px; }
    .chip.red{ background:#e74c3c }
    .chip.green{ background:#27ae60 }

    footer {
      margin-top:14px;
      display:flex;
      justify-content:space-between;
      gap:10px;
      align-items:center;
      flex-wrap:wrap;
      color:var(--muted);
      font-size:13px;
    }

    /* responsive */
    @media (max-width:880px){
      .layout{ grid-template-columns: 1fr; }
      .controls{ justify-content:flex-start; }
    }
  </style>
</head>
<body>
  <div class="app" role="application" aria-label="Color Trading Game">
    <header>
      <div>
        <h1>🎯 Color Trading — Red vs Green</h1>
        <p>ऑटो राउंड: हर 10 सेकंड — सही चुना रंग जीतता है</p>
      </div>
      <p>Demo — कोई असली पैसा नहीं</p>
    </header>

    <div class="top-row">
      <div class="wallet card" aria-live="polite">
        <div class="label">💰 Wallet Balance</div>
        <div class="amount" id="balance">1000 ₹</div>
        <div style="font-size:12px;color:var(--muted);margin-top:6px">शेयर करने के लिए फाइल को GitHub/Netlify पर अपलोड करें</div>
      </div>

      <div class="controls">
        <input id="betAmount" type="number" min="1" step="1" value="100" aria-label="Bet Amount" />
        <div class="buttons">
          <button class="btn red" id="betRedBtn" title="Bet on Red">🔴 Red पर Bet</button>
          <button class="btn green" id="betGreenBtn" title="Bet on Green">🟢 Green पर Bet</button>
          <button class="btn outline" id="clearBtn" title="Clear selection">Clear</button>
        </div>
      </div>
    </div>

    <div class="center">
      <div>आपका चुना रंग: <span class="selected" id="selectedColor">कोई नहीं</span></div>
      <div class="timer">⏱ अगला रिज़ल्ट: <span id="timeLeft">10</span> सेकंड</div>
      <div class="result info" id="resultText">खेल चालू — अपनी बेट लगाएँ और राउंड पूरा होने का इंतजार करें।</div>
    </div>

    <div class="layout">
      <div class="card" aria-labelledby="historyHeading">
        <h3 id="historyHeading" style="margin-top:0">📜 हाल के राउंड्स</h3>
        <ul class="history-list" id="history">
          <!-- history items inserted here -->
        </ul>
      </div>

      <div class="card">
        <h3 style="margin-top:0">राउंड और सेटिंग्स</h3>
        <p style="margin:6px 0;color:var(--muted)">राउंड टाइम: <strong id="roundDurationDisplay">10</strong>s — ब्रेक: <strong id="breakDurationDisplay">3</strong>s</p>

        <div style="margin-top:10px">
          <label style="font-size:13px;color:var(--muted)">राउंड टाइम (सेकंड)</label>
          <input id="roundDuration" type="number" min="3" step="1" value="10" style="width:100%; padding:8px; margin-top:6px; border-radius:8px; border:none" />
        </div>

        <div style="margin-top:10px">
          <label style="font-size:13px;color:var(--muted)">ब्रेक (सेकंड)</label>
          <input id="breakDuration" type="number" min="0" step="1" value="3" style="width:100%; padding:8px; margin-top:6px; border-radius:8px; border:none" />
        </div>

        <div style="margin-top:12px; display:flex; gap:8px; align-items:center">
          <button class="btn outline" id="pauseBtn">Pause</button>
          <button class="btn outline" id="resumeBtn">Resume</button>
          <button class="btn outline" id="resetBtn">Reset Game</button>
        </div>

        <hr style="margin:12px 0; border:none; border-top:1px solid rgba(255,255,255,0.03)">

        <p style="margin:0;color:var(--muted);font-size:13px">Tip: जब आप यह फ़ाइल index.html नाम से GitHub repo की root में डालकर GitHub Pages ऑन करेंगे, तो आपका गेम ऑनलाइन दिखेगा।</p>
      </div>
    </div>

    <footer>
      <div>Made with ❤️ — Demo</div>
      <div style="color:var(--muted)">Balance और History ब्राउज़र में रखी जाती हैं (session only)</div>
    </footer>
  </div>

  <script>
    // ===================
    // Game State
    // ===================
    let balance = 1000;
    let selected = null; // "red" / "green"
    let timeLeft = 10;
    let roundDuration = 10;
    let breakDuration = 3;
    let running = true;
    let timerId = null;
    const historyMax = 30;

    // DOM
    const balanceEl = document.getElementById('balance');
    const betAmountEl = document.getElementById('betAmount');
    const selectedColorEl = document.getElementById('selectedColor');
    const timeLeftEl = document.getElementById('timeLeft');
    const resultTextEl = document.getElementById('resultText');
    const historyEl = document.getElementById('history');

    const roundDurationInput = document.getElementById('roundDuration');
    const breakDurationInput = document.getElementById('breakDuration');
    const roundDurationDisplay = document.getElementById('roundDurationDisplay');
    const breakDurationDisplay = document.getElementById('breakDurationDisplay');

    // Buttons
    const betRedBtn = document.getElementById('betRedBtn');
    const betGreenBtn = document.getElementById('betGreenBtn');
    const clearBtn = document.getElementById('clearBtn');
    const pauseBtn = document.getElementById('pauseBtn');
    const resumeBtn = document.getElementById('resumeBtn');
    const resetBtn = document.getElementById('resetBtn');

    // initialize UI
    updateBalanceUI();
    updateSelectedUI();
    updateTimerUI();

    // Event handlers
    betRedBtn.addEventListener('click', () => setSelection('red'));
    betGreenBtn.addEventListener('click', () => setSelection('green'));
    clearBtn.addEventListener('click', clearSelection);

    pauseBtn.addEventListener('click', pauseGame);
    resumeBtn.addEventListener('click', resumeGame);
    resetBtn.addEventListener('click', resetGame);

    roundDurationInput.addEventListener('change', () => {
      const v = parseInt(roundDurationInput.value) || 10;
      roundDuration = Math.max(3, v);
      roundDurationDisplay.textContent = roundDuration;
      // if currently in waiting phase, update timeLeft accordingly
    });
    breakDurationInput.addEventListener('change', () => {
      const v = parseInt(breakDurationInput.value) || 3;
      breakDuration = Math.max(0, v);
      breakDurationDisplay.textContent = breakDuration;
    });

    function setSelection(color){
      selected = color;
      updateSelectedUI();
    }
    function clearSelection(){
      selected = null;
      updateSelectedUI();
    }
    function updateSelectedUI(){
      selectedColorEl.textContent = selected ? selected.toUpperCase() : 'कोई नहीं';
    }
    function updateBalanceUI(){
      balanceEl.textContent = balance + ' ₹';
    }
    function updateTimerUI(){
      timeLeftEl.textContent = timeLeft;
    }

    // history helper
    function addHistoryItem(obj){
      // obj = {round: n, winner: 'red'|'green', bet: amount, chosen: 'red'|'green'|'none', result: 'win'|'lose'}
      const li = document.createElement('li');
      const left = document.createElement('div');
      left.style.display = 'flex';
      left.style.gap = '8px';
      left.style.alignItems = 'center';

      const chip = document.createElement('div');
      chip.className = 'chip ' + (obj.winner === 'red' ? 'red' : 'green');
      chip.textContent = obj.winner.toUpperCase();

      const txt = document.createElement('div');
      txt.innerHTML = <strong>Bet:</strong> ${obj.bet} ₹ &nbsp; <small style="color:var(--muted)">(You: ${obj.chosen ? obj.chosen.toUpperCase() : 'NONE'})</small>;

      left.appendChild(chip);
      left.appendChild(txt);

      const right = document.createElement('div');
      right.style.textAlign = 'right';
      right.innerHTML = <div style="font-weight:800">${obj.result === 'win' ? '+'+obj.bet+' ₹' : '-'+obj.bet+' ₹'}</div><div style="font-size:12px;color:var(--muted)">Round ${obj.round}</div>;

      li.appendChild(left);
      li.appendChild(right);

      historyEl.insertBefore(li, historyEl.firstChild);
      // limit length
      while(historyEl.children.length > historyMax) historyEl.removeChild(historyEl.lastChild);
    }

    // Round counter
    let roundCounter = 0;

    // core game loop: countdown every second
    function startLoop(){
      if(timerId) clearInterval(timerId);
      timerId = setInterval(() => {
        if(!running) return;
        timeLeft--;
        updateTimerUI();

        if(timeLeft <= 0){
          // finish round
          finishRound();
        }
      }, 1000);
    }

    function finishRound(){
      roundCounter++;
      const betAmount = Math.max(0, parseInt(betAmountEl.value) || 0);

      // validate
      if(!selected || betAmount <= 0){
        // no bet or invalid bet -> show info and just pick winner (no change)
        const winner = Math.random() < 0.5 ? 'red' : 'green';
        resultTextEl.textContent = ⚠️ आपने या तो कोई रंग नहीं चुना या बेट अमाउंट गलत था। विजेता: ${winner.toUpperCase()};
        resultTextEl.className = 'result info';
        addHistoryItem({ round: roundCounter, winner: winner, bet: 0, chosen: selected, result: 'none' });
        // break then restart
        timeLeft = breakDuration;
        updateTimerUI();
        return scheduleNextRound();
      }

      // choose winner randomly
      const winner = Math.random() < 0.5 ? 'red' : 'green';
      let result = 'lose';
      if(selected === winner){
        // win: gain equal to bet
        balance += betAmount;
        result = 'win';
        resultTextEl.textContent = 🎉 आपने जीत लिया! विजेता: ${winner.toUpperCase()} — आप ₹${betAmount} जीते।;
        resultTextEl.className = 'result win';
      } else {
        // lose: lose bet
        balance -= betAmount;
        result = 'lose';
        resultTextEl.textContent = 😢 आप हारे। विजेता: ${winner.toUpperCase()} — आपने ₹${betAmount} खो दिए।;
        resultTextEl.className = 'result lose';
      }

      updateBalanceUI();
      addHistoryItem({ round: roundCounter, winner, bet: betAmount, chosen: selected, result });

      // reset selection automatically after round (optional)
      selected = null;
      updateSelectedUI();

      // if balance <= 0 reset after showing alert
      if(balance <= 0){
        // small delay so user sees the lose message
        setTimeout(()=> {
          alert('आपका बैलेंस खत्म हो गया — बैलेंस रीसेट हो रहा है।');
          balance = 1000;
          updateBalanceUI();
        }, 300);
      }

      // set break
      timeLeft = breakDuration;
      updateTimerUI();
      scheduleNextRound();
    }

    // schedule next round after breakDuration seconds
    let nextRoundTimeout = null;
    function scheduleNextRound(){
      if(nextRoundTimeout) clearTimeout(nextRoundTimeout);
      nextRoundTimeout = setTimeout(() => {
        // Before starting new round, read updated durations (user might have changed)
        roundDuration = Math.max(3, parseInt(roundDurationInput.value) || 10);
        breakDuration = Math.max(0, parseInt(breakDurationInput.value) || 3);
        roundDurationDisplay.textContent = roundDuration;
        breakDurationDisplay.textContent = breakDuration;
        timeLeft = roundDuration;
        updateTimerUI();
      }, Math.max(0, breakDuration) * 1000);
    }

    function pauseGame(){
      running = false;
      resultTextEl.textContent = '⏸ गेम पॉज़ पर है';
      resultTextEl.className = 'result info';
    }
    function resumeGame(){
      if(!running){
        running = true;
        resultTextEl.textContent = '▶️ गेम चालू है';
        resultTextEl.className = 'result info';
      }
    }
    function resetGame(){
      if(confirm('क्या आप गेम रीसेट करना चाहते हैं? (Balance, History रीसेट होगा)')){
        balance = 1000;
        roundCounter = 0;
        historyEl.innerHTML = '';
        updateBalanceUI();
        resultTextEl.textContent = 'गेम रीसेट हो गया।';
        resultTextEl.className = 'result info';
      }
    }

    // start
    timeLeft = roundDuration;
    updateTimerUI();
    startLoop();

    // cleanup on unload (optional)
    window.addEventListener('beforeunload', () => {
      if(timerId) clearInterval(timerId);
      if(nextRoundTimeout) clearTimeout(nextRoundTimeout);
    });
  </script>
</body>
</html>