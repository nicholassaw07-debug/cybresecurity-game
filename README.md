# cybresecurity-game
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Digital Smart – Cybersecurity Awareness Game</title>
  <style>
    :root{
      --bg:#0b1b2b;
      --accent:#ff9800;
      --primary:#2196f3;
      --text:#ffffff;
      --warn:#ffeb3b;
      --good:#4caf50;
      --bad:#f44336;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;
      background:var(--bg);
      color:var(--text);
      display:flex;
      min-height:100vh;
      align-items:center;
      justify-content:center;
      padding:16px;
    }
    .card{
      width:min(880px,100%);
      background:rgba(255,255,255,0.06);
      backdrop-filter: blur(6px);
      border:1px solid rgba(255,255,255,0.1);
      border-radius:20px;
      overflow:hidden;
      box-shadow:0 10px 30px rgba(0,0,0,0.35);
    }
    header{
      background:linear-gradient(90deg,var(--accent),#ffa733);
      color:#1a1a1a;
      padding:18px 22px;
      text-align:center;
      font-weight:700;
      letter-spacing:.3px;
    }
    header small{display:block;font-weight:600;opacity:.85}
    main{padding:24px}
    .row{display:flex; gap:14px; flex-wrap:wrap; align-items:center; justify-content:center}
    .stat{
      padding:10px 14px;
      border-radius:12px;
      background:rgba(255,255,255,0.08);
      border:1px solid rgba(255,255,255,0.12);
      min-width:120px;
      text-align:center;
      font-weight:600;
    }
    .progress{
      height:10px;border-radius:999px; background:rgba(255,255,255,0.12); overflow:hidden; margin:8px 0 16px;
    }
    .bar{height:100%; width:0%; background:var(--primary); transition:width .25s ease}
    .question{
      font-size:1.15rem; line-height:1.4; margin:8px 0 14px; text-align:center;
    }
    .answers{display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:10px; margin-top:8px}
    button.answer{
      padding:12px 14px;
      border-radius:12px;
      border:1px solid rgba(255,255,255,0.2);
      background:rgba(255,255,255,0.06);
      color:var(--text);
      font-size:1rem; cursor:pointer;
      transition:transform .05s ease, background .2s ease, border-color .2s ease;
    }
    button.answer:hover{ transform:translateY(-1px); background:rgba(255,255,255,0.12) }
    button.answer.correct{ border-color: var(--good); background: rgba(76,175,80,0.18) }
    button.answer.wrong{ border-color: var(--bad); background: rgba(244,67,54,0.18) }
    #tip{ margin-top:10px; color:var(--warn); text-align:center; min-height:24px }
    .footer{ margin-top:18px; text-align:center; opacity:.9; font-size:.95rem }
    .actions{ display:flex; gap:10px; justify-content:center; margin-top:10px }
    .pill{
      display:inline-block; padding:8px 12px; border-radius:999px; background:rgba(255,255,255,0.08);
      border:1px solid rgba(255,255,255,0.15);
      font-weight:600;
    }
    .primary{
      background:var(--primary); color:white; border-color: transparent;
    }
    .hide{ display:none !important; }
  </style>
</head>
<body>
  <div class="card" role="application" aria-label="Digital Smart Cybersecurity Awareness Game">
    <header>
      <div style="font-size:1.35rem">Digital Smart – Cybersecurity Awareness Game</div>
      <small>Answer 6 questions. 10 seconds each. Be cyber smart!</small>
    </header>
    <main>
      <div class="row">
        <div class="stat" id="qno">Question 1/6</div>
        <div class="stat" id="timer">Time left: 10s</div>
        <div class="stat" id="score">Score: 0</div>
      </div>

      <div class="progress" aria-hidden="true"><div class="bar" id="timebar"></div></div>

      <div class="question" id="questionText"></div>
      <div class="answers" id="answers" role="group" aria-label="Answer choices"></div>
      <div id="tip" aria-live="polite"></div>

      <div class="actions">
        <button id="startBtn" class="pill primary">Start Game</button>
        <button id="playAgainBtn" class="pill hide">Play Again</button>
      </div>

      <div class="footer" id="footerMsg">Tip: Hover over links to preview the URL before you click.</div>
    </main>
  </div>

<script>
(() => {
  const allQuestions = [
    {q:"Which is the strongest password?", a:["123456","MyDog2023","P@ssw0rd!","qwerty"], c:2, tip:"Use 12+ characters with numbers, symbols, and mixed case."},
    {q:"You get an email saying you won a prize. What should you do?", a:["Click the link","Ignore/report it","Send your info","Reply politely"], c:1, tip:"Likely phishing. Don’t click unknown links."},
    {q:"What should you avoid posting publicly on social media?", a:["Pet name","Home address","Vacation pics later","A funny meme"], c:1, tip:"Keep addresses, phone numbers, and IDs private."},
    {q:"What does 2FA mean?", a:["Two-Factor Authentication","Two-Faced Account","Twice File Access","Tech For All"], c:0, tip:"2FA adds a second verification step."},
    {q:"Which is a sign of a phishing website?", a:["HTTPS lock icon","Strange/spoofed URL","Correct grammar","Official-looking logo"], c:1, tip:"Always check the domain name carefully."},
    {q:"Why update your software regularly?", a:["Adds viruses","Fixes security holes","Slows your device","Deletes files"], c:1, tip:"Updates patch vulnerabilities."},
    {q:"What is ransomware?", a:["Malware that locks files for money","A backup tool","A social app","A game"], c:0, tip:"Backups help you recover without paying."},
    {q:"Which Wi‑Fi is safest?", a:["Public café Wi‑Fi","Open school network","Password‑protected network","Any fast network"], c:2, tip:"Use WPA2/WPA3 networks with strong passwords."},
    {q:"Safest way to store many passwords?", a:["Notebook","Plain text file","Password manager","Sticky notes"], c:2, tip:"Managers encrypt and organize passwords."},
    {q:"If your account is hacked, what first?", a:["Delete account","Tell a friend","Change password","Ignore it"], c:2, tip:"Then enable 2FA and review recent activity."},
    {q:"What does a firewall do?", a:["Blocks unauthorized access","Cleans computer","Improves speed","Deletes viruses"], c:0, tip:"Firewalls filter network traffic."},
    {q:"Which is a strong security practice?", a:["Same password everywhere","Share your password","Regular backups","Ignore updates"], c:2, tip:"Backups protect against loss and ransomware."},
    {q:"Why is “password” a bad password?", a:["Too short","Too common","Too expensive","Too heavy"], c:1, tip:"Attackers try common passwords first."},
    {q:"What is phishing?", a:["Tricking people to share data","Fishing in the sea","Blocking hackers","Speeding internet"], c:0, tip:"Be wary of urgent messages and strange links."},
    {q:"Which attachment is most suspicious?", a:[".pdf from boss",".jpg from friend",".exe from stranger",".docx from teacher"], c:2, tip:"Executables can contain malware."},
    {q:"Why cover your webcam?", a:["For fun","Save battery","Block spying","Make it faster"], c:2, tip:"Malware can activate webcams remotely."},
    {q:"What is malware?", a:["Harmful software","Music software","Game","Update"], c:0, tip:"Malware can steal or destroy data."},
    {q:"Safest for online shopping?", a:["HTTPS sites","HTTP sites","Pop‑up stores","Unknown links"], c:0, tip:"HTTPS encrypts your data."},
    {q:"Before clicking a link, you should…", a:["Check the URL","Click fast","Ignore it","Ask a friend"], c:0, tip:"Hover to preview where it goes."},
    {q:"NOT a good security habit:", a:["Strong passwords","2FA","Sharing logins","Software updates"], c:2, tip:"Never share your credentials."},
    {q:"A strong passphrase looks like…", a:["BlueCat!","iloveyou","Correct-Horse-Battery-Staple","12345"], c:2, tip:"Use several unrelated words."},
    {q:"Public USB charging stations may…", a:["Speed up charging","Be safer than wall plugs","Expose you to juice jacking","Clean your phone"], c:2, tip:"Prefer your own charger or a USB data blocker."},
    {q:"Best action for suspicious SMS link?", a:["Tap to check","Forward to friends","Ignore/delete or report","Reply STOP"], c:2, tip:"Don’t interact with suspicious texts."},
    {q:"Which privacy setting is safer by default?", a:["Public","Friends only","Everyone","Location on"], c:1, tip:"Limit your audience to people you trust."}
  ];

  const TOTAL_PER_GAME = 6;
  const QUESTION_TIME = 10; // seconds

  let questions = [];
  let score = 0;
  let current = 0;
  let timeLeft = QUESTION_TIME;
  let timerId = null;
  let locked = false;

  const qno = document.getElementById('qno');
  const timer = document.getElementById('timer');
  const scoreEl = document.getElementById('score');
  const tip = document.getElementById('tip');
  const qText = document.getElementById('questionText');
  const answers = document.getElementById('answers');
  const bar = document.getElementById('timebar');
  const startBtn = document.getElementById('startBtn');
  const playAgainBtn = document.getElementById('playAgainBtn');
  const footerMsg = document.getElementById('footerMsg');

  function shuffle(arr){ return arr.sort(() => Math.random() - 0.5); }
  function pickRandom(arr, n){ return shuffle(arr.slice()).slice(0, n); }

  function startGame(){
    score = 0; current = 0;
    questions = pickRandom(allQuestions, TOTAL_PER_GAME);
    startBtn.classList.add('hide');
    playAgainBtn.classList.add('hide');
    footerMsg.textContent = "Stay alert: if it looks too good to be true, it probably is.";
    scoreEl.textContent = `Score: ${score}`;
    loadQuestion();
  }

  function loadQuestion(){
    clearTimer();
    locked = false;
    timeLeft = QUESTION_TIME;
    qno.textContent = `Question ${current+1}/${TOTAL_PER_GAME}`;
    timer.textContent = `Time left: ${timeLeft}s`;
    bar.style.width = "100%";
    tip.textContent = "";
    const q = questions[current];
    qText.textContent = q.q;
    answers.innerHTML = "";
    q.a.forEach((text, idx) => {
      const btn = document.createElement('button');
      btn.className = "answer";
      btn.textContent = text;
      btn.setAttribute('data-index', idx);
      btn.addEventListener('click', () => onAnswer(idx, btn));
      answers.appendChild(btn);
    });
    timerId = setInterval(tick, 1000);
    // animate progress bar from 100% to 0%
    const start = Date.now();
    function animate(){
      if(locked) return;
      const elapsed = (Date.now() - start)/1000;
      const pct = Math.max(0, 100 * (1 - elapsed/QUESTION_TIME));
      bar.style.width = pct + "%";
      if(elapsed < QUESTION_TIME && !locked) requestAnimationFrame(animate);
    }
    requestAnimationFrame(animate);
  }

  function tick(){
    timeLeft--;
    timer.textContent = `Time left: ${timeLeft}s`;
    if(timeLeft <= 0){
      clearTimer();
      showTimeout();
    }
  }

  function clearTimer(){
    if(timerId){ clearInterval(timerId); timerId = null; }
  }

  function disableChoices(){
    [...answers.querySelectorAll('button.answer')].forEach(b => b.disabled = true);
  }

  function onAnswer(idx, btn){
    if(locked) return;
    locked = true;
    clearTimer();
    const q = questions[current];
    disableChoices();
    const buttons = answers.querySelectorAll('button.answer');
    buttons[q.c].classList.add('correct');
    if(idx === q.c){
      btn.classList.add('correct');
      score++;
      scoreEl.textContent = `Score: ${score}`;
      tip.textContent = "✅ Correct!";
    }else{
      btn.classList.add('wrong');
      tip.textContent = "❌ Wrong! Tip: " + q.tip;
    }
    nextStep();
  }

  function showTimeout(){
    if(locked) return;
    locked = true;
    disableChoices();
    const q = questions[current];
    answers.querySelectorAll('button.answer')[q.c].classList.add('correct');
    tip.textContent = "⏳ Time's up! Tip: " + q.tip;
    nextStep();
  }

  function nextStep(){
    setTimeout(() => {
      current++;
      if(current < TOTAL_PER_GAME){
        loadQuestion();
      }else{
        endGame();
      }
    }, 1300);
  }

  function endGame(){
    qText.textContent = `Game Over! Your score: ${score}/${TOTAL_PER_GAME}`;
    answers.innerHTML = "";
    tip.textContent = score === TOTAL_PER_GAME
      ? "🌟 Perfect! You’re a true Cyber Defender."
      : "Thanks for playing! Want to try again with new questions?";
    playAgainBtn.classList.remove('hide');
    footerMsg.textContent = "Share this file online (GitHub Pages/Netlify) and convert the link to a QR code.";
  }

  startBtn.addEventListener('click', startGame);
  playAgainBtn.addEventListener('click', startGame);
})();
</script>
</body>
</html>


ps this ia HTML
