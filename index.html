# Quviz-bot-
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
  New Content
</body>
</html> 
 <!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Quiz Battle + Bot</title>
<style>
body{font-family:Arial;gin:0;background:#f1f5fb;color:#172554}
header{background:linear-gradient(120deg,#123c91,#2563eb);color:#fff;padding:20px;text-align:center}
header h1{margin:0 0 5px}
nav{padding:10px;background:#fff;display:flex;gap:8px;flex-wrap:wrap;justify-content:center;box-shadow:0 2px 8px #0001}
button{padding:10px 15px;border:0;border-radius:8px;background:#2563eb;color:#fff;cursor:pointer;font-weight:bold;font-size:14px}
button:hover{background:#1d4ed8}
button:disabled{background:#9ca3af;cursor:not-allowed}
.page{display:none;max-width:900px;margin:20px auto;padding:0 15px}
.page.active{display:block}
.card{background:#fff;padding:20px;border-radius:12px;margin-bottom:15px;box-shadow:0 2px 10px #0001}
input,select{width:100%;padding:10px;margin:5px 0 12px;border:1px solid #ccc;border-radius:6px;font-size:15px;box-sizing:border-box}
label{font-weight:bold;font-size:14px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px}
.subj{background:linear-gradient(135deg,#2563eb,#1e40af);color:#fff;padding:22px;border-radius:12px;cursor:pointer;position:relative;transition:.2s}
.subj:hover{transform:translateY(-3px);box-shadow:0 6px 16px #1e40af55}
.subj h3{margin:0 0 6px;font-size:18px}
.subj p{margin:0;font-size:13px;color:#dbeafe}
.subj .badge{position:absolute;top:10px;right:10px;background:#fbbf24;color:#92400e;padding:3px 9px;border-radius:12px;font-size:11px;font-weight:bold}
.answer{display:block;width:100%;text-align:left;background:#eff6ff;color:#172554;margin:8px 0;padding:13px;border:2px solid #cbd5e1;border-radius:8px;cursor:pointer;font-size:15px}
.answer:hover{background:#dbeafe}
.answer.correct{background:#dcfce7;border-color:#16a34a;color:#166534}
.answer.wrong{background:#fee2e2;border-color:#dc2626;color:#991b1b}
.answer:disabled{cursor:not-allowed}
.hidden{display:none!important}
.live{background:#0f172a;color:#fff;padding:15px;border-radius:12px;margin:15px 0}
.live h3{color:#fbbf24;margin:0 0 10px;font-size:16px}
.row{display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid #334155;align-items:center;gap:10px}
.row:last-child{border:0}
.row .rank{background:#fbbf24;color:#0f172a;font-weight:bold;border-radius:50%;width:26px;height:26px;display:flex;align-items:center;justify-content:center;flex-shrink:0;font-size:13px}
.row .name{flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.row .name.bot{color:#22c55e}
.row .score{background:#16a34a;padding:3px 10px;border-radius:12px;font-weight:bold;font-size:13px;flex-shrink:0}
.row .score.zero{background:#475569}
.stat{background:#eff6ff;padding:15px;border-radius:10px;text-align:center}
.stat strong{display:block;font-size:24px;color:#1d4ed8}
.stat span{font-size:13px;color:#475569}
.timer{font-size:22px;font-weight:bold;color:#16a34a}
.timer.warn{color:#f59e0b}
.timer.danger{color:#dc2626;animation:pulse 0.8s infinite}
@keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.15)}}
.feed{padding:10px;border-radius:8px;background:#eff6ff;margin:10px 0;font-weight:bold}
.progress{height:8px;background:#dbeafe;border-radius:10px;overflow:hidden;margin:10px 0}
.progress-bar{height:100%;width:0;background:#2563eb;transition:width .3s}
</style>
</head>
<body>

<header>
<h1>⚔️ QUIZ BATTLE</h1>
<p>10 savol · 20 soniya · Bot bilan bellashing</p>
</header>

<nav>
<button onclick="go('home')">Bosh sahifa</button>
<button onclick="go('subjects')">Fanlar</button>
<button onclick="go('rating')">Reyting</button>
<button onclick="openZakovat()">🧠 Zakovat</button>
</nav>

<!-- BOSH SAHIFA -->
<div id="home" class="page active">
<div class="card">
<h2>Kirish</h2>
<label>Ismingiz</label>
<input id="uname" placeholder="Ism familiya">
<label>Bot soni</label>
<select id="botCount">
<option value="0">Botsiz</option>
<option value="1">1 ta bot</option>
<option value="2" selected>2 ta bot</option>
<option value="3">3 ta bot</option>
</select>
<button onclick="doLogin()">Kirish</button>
<p id="info">Kirish kutilmoqda...</p>
</div>
<div class="card">
<h2>📋 Qoidalar</h2>
<p>✅ Har bir fanda <b>10 ta savol</b></p>
<p>⏰ Har bir savolga <b>20 soniya</b></p>
<p>💯 Har to'g'ri javob = <b>10 ball</b></p>
<p>🤖 Botlar siz bilan bir vaqtda javob beradi</p>
<p>👉 <b>Fan ustiga bosing → test darhol boshlanadi</b></p>
</div>
</div>

<!-- FANLAR -->
<div id="subjects" class="page">
<div class="card">
<h2>📚 Fanlar</h2>
<p class="muted">Fan ustiga bosing — test darhol boshlanadi</p>
<div id="subjList" class="grid"></div>
</div>
<div class="live">
<h3>⚡ Eng yaxshi natijalar (barcha fanlar)</h3>
<div id="subjBoard"></div>
</div>
</div>

<!-- TEST -->
<div id="quiz" class="page">
<div class="card">
<button onclick="confirmExit()" style="background:#e8efff;color:#1e40af;margin-bottom:10px">← Chiqish</button>
<b id="qSubjName" style="color:#1e40af;font-size:14px"></b>
</div>
<div class="card" id="qBox">
<div style="display:flex;justify-content:space-between;align-items:center">
<b id="qNum">Savol 1/10</b>
<span class="timer" id="qTime">20s</span>
</div>
<div class="progress"><div class="progress-bar" id="qProg"></div></div>
<div id="qText" style="font-size:20px;font-weight:bold;margin:15px 0"></div>
<div id="qAns"></div>
<div id="qFeed" class="feed hidden"></div>
<button id="qNext" class="hidden" onclick="nextQ()">Keyingi →</button>
</div>

<div class="live" id="qLive">
<h3>⚡ Jonli reyting</h3>
<div id="qBoard"></div>
</div>

<div class="card hidden" id="qResult">
<h2>🏆 Test yakunlandi!</h2>
<div class="grid">
<div class="stat"><strong id="rScore">0</strong><span>Sizning ball</span></div>
<div class="stat"><strong id="rCorrect">0</strong><span>To'g'ri javob</span></div>
<div class="stat"><strong id="rBot">0</strong><span>Eng zo'r bot</span></div>
</div>
<h3 id="rMsg"></h3>
<div id="rBoard"></div>
<button onclick="go('subjects')">Fanlarga qaytish</button>
<button onclick="go('rating')">Reyting</button>
</div>
</div>

<!-- REYTING -->
<div id="rating" class="page">
<div class="card">
<h2>🏆 Umumiy reyting (eng yaxshi natijalar)</h2>
<div id="ratingList"></div>
</div>
</div>


<!-- ZAKOVAT -->
<div id="zakovat" class="page">
  <div class="card">
    <h2>🧠 Zakovat — bilimlar bellashuvi</h2>
    <p>Ismingizni kiriting va variantli savollarga javob bering.</p>
    <label>Ism yoki jamoa nomi</label>
    <input id="zName" placeholder="Ismingiz yoki jamoa nomi">
    <button onclick="startZakovat()">O'yinni boshlash</button>
  </div>

  <div id="zGame" class="card hidden">
    <div style="display:flex;justify-content:space-between;align-items:center;gap:10px">
      <b id="zNum">Savol 1/10</b>
      <span class="timer" id="zTime">60s</span>
    </div>
    <div class="progress"><div class="progress-bar" id="zProg"></div></div>
    <div id="zQuestion" style="font-size:20px;font-weight:bold;margin:18px 0"></div>
    <div id="zOptions"></div>
    <div id="zFeedback" class="feed hidden"></div>
    <button id="zNext" class="hidden" onclick="nextZakovat()">Keyingi savol →</button>
  </div>

  <div id="zResult" class="card hidden">
    <h2>🏆 Zakovat yakunlandi!</h2>
    <div class="grid">
      <div class="stat"><strong id="zFinalScore">0</strong><span>Jami ball</span></div>
      <div class="stat"><strong id="zFinalCorrect">0/10</strong><span>To'g'ri javob</span></div>
    </div>
    <h3 id="zFinalName"></h3>
    <p id="zFinalMessage"></p>
    <button onclick="startZakovatAgain()">Qayta o'ynash</button>
    <button onclick="go('subjects')">Fanlarga qaytish</button>
  </div>
</div>

<script>
// ===== 4 FAN × 10 SAVOL =====
var SUBJECTS = [
{id:"web", name:"Web tizimlar", qs:[
 {q:"HTML nima?", a:["Dasturlash tili","Belgilash tili","Operatsion tizim","Ma'lumotlar bazasi"], c:1},
 {q:"CSS ning asosiy vazifasi?", a:["Dizayn va bezak","Hisoblash","Server","Fayl saqlash"], c:0},
 {q:"JavaScript nima uchun?", a:["Rasm chizish","Interaktivlik qo'shish","Matn yozish","O'chirish"], c:1},
 {q:"<body> tegi qayerda?", a:["Ko'rinadigan qism","Head","Title","Meta"], c:0},
 {q:"Havola tegi qaysi?", a:["<p>","<div>","<a>","<h1>"], c:2},
 {q:"Rasm tegi qaysi?", a:["<image>","<img>","<pic>","<src>"], c:1},
 {q:"Matn rangini o'zgartirish?", a:["font-size","background","color","width"], c:2},
 {q:"Web protokoli?", a:["HTTP","FTP","SMTP","USB"], c:0},
 {q:"Tartiblanmagan ro'yxat tegi?", a:["<ul>","<ol>","<li>","<list>"], c:0},
 {q:"O'zgaruvchi e'lon qilish JS'da?", a:["style","html","let","body"], c:2}
]},
{id:"info", name:"Informatika", qs:[
 {q:"Xotira birligi?", a:["Bayt","Metr","Kilogramm","Litr"], c:0},
 {q:"CPU nima?", a:["Protsessor","Monitor","Klaviatura","Printer"], c:0},
 {q:"1 KB necha bayt?", a:["100","1000","1024","512"], c:2},
 {q:"RAM nima?", a:["Tezkor xotira","Doimiy xotira","Disk","Protsessor"], c:0},
 {q:"1 MB necha KB?", a:["100","512","1024","2048"], c:2},
 {q:"Kiritish qurilmasi?", a:["Monitor","Printer","Klaviatura","Kolonka"], c:2},
 {q:"Chiqarish qurilmasi?", a:["Sichqoncha","Klaviatura","Monitor","Skaner"], c:2},
 {q:"Operatsion tizim?", a:["Windows","Word","Excel","Chrome"], c:0},
 {q:".txt kengaytmasi?", a:["Matn","Rasm","Musiqa","Video"], c:0},
 {q:"Binary'da 2 = ?", a:["10","1","0","11"], c:0}
]},
{id:"prog", name:"Dasturlash", qs:[
 {q:"Python — qanday til?", a:["Dasturlash","Belgilash","So'rov","Stil"], c:0},
 {q:"Loop nima?", a:["Takrorlash","Shart","Funksiya","O'zgaruvchi"], c:0},
 {q:"Massiv indeksi qayerdan?", a:["0","1","-1","2"], c:0},
 {q:"if — nima uchun?", a:["Shart tekshirish","Takrorlash","Saqlash","Chiqarish"], c:0},
 {q:"Funksiya nima?", a:["Kod bloki","O'zgaruvchi","Massiv","Fayl"], c:0},
 {q:"String nima?", a:["Matn","Son","Massiv","Fayl"], c:0},
 {q:"Python'da chiqarish?", a:["print()","echo","console.log","cout"], c:0},
 {q:"O'zgaruvchi turi?", a:["int","loop","if","for"], c:0},
 {q:"== operatori nima?", a:["Tenglikni tekshirish","Qo'shish","Ayirish","Ko'paytirish"], c:0},
 {q:"Python'da kommentariya?", a:["#","//","/*","--"], c:0}
]},
{id:"it", name:"Axborot texnologiyalari", qs:[
 {q:"Internet nima?", a:["Global tarmoq","Bitta kompyuter","Dastur","Fayl"], c:0},
 {q:"IP manzil nima?", a:["Tarmoq identifikatori","Fayl nomi","Parol","Domen"], c:0},
 {q:"HTTP nima?", a:["Protokol","Dasturlash tili","Dastur","Server"], c:0},
 {q:"WWW nima?", a:["World Wide Web","World Web Work","Wide Web World","Web Wide World"], c:0},
 {q:"URL nima?", a:["Manzil","Parol","Fayl","Dastur"], c:0},
 {q:"Brauzer nima?", a:["Chrome","Windows","Word","Excel"], c:0},
 {q:"Email belgisi?", a:["@","#","$","%"], c:0},
 {q:"Server nima?", a:["Xizmat ko'rsatuvchi kompyuter","Printer","Monitor","Sichqoncha"], c:0},
 {q:"Wi-Fi nima?", a:["Simsiz tarmoq","Simli tarmoq","Dastur","Fayl"], c:0},
 {q:"DNS nima?", a:["Domen tizimi","Dastur","Fayl","Server"], c:0}
]}
];

// ===== BOT =====
var BOT_NAMES = ["🤖 AlphaBot","🤖 BetaBot","🤖 GammaBot"];
var BOT_SPEEDS = [3,5,7];
var BOT_ACCURACY = [0.85,0.75,0.9];

// ===== HOLAT =====
var currentUser = null;
var botCount = 2;
var activeSubj = null;
var quizQs = [];
var qIdx = 0, qScore = 0, qRight = 0;
var qTimer = null, qTime = 20, answered = false;
var bots = [];
var results = [];
try {
 var savedResults = localStorage.getItem("qb4_results");
 results = savedResults ? JSON.parse(savedResults) : [];
 if (!Array.isArray(results)) results = [];
} catch(storageError) {
 results = [];
}

// ===== SAHIFA =====
function go(id){
 document.querySelectorAll(".page").forEach(function(p){p.classList.remove("active");});
 document.getElementById(id).classList.add("active");
 if(id==="subjects"){ renderSubjects(); renderSubjBoard(); }
 if(id==="rating") renderRating();
}

// ===== LOGIN =====
function doLogin(){
 var n = document.getElementById("uname").value.trim();
 if(!n){alert("Ism kiriting!");return;}
 currentUser = n;
 botCount = parseInt(document.getElementById("botCount").value);
 document.getElementById("info").textContent = "✅ " + n + "! " + (botCount>0?botCount+" ta bot tayyor":"Botlarsiz o'yin");
 go("subjects");
}

// ===== FANLAR (bossangiz darhol test) =====
function renderSubjects(){
 var box = document.getElementById("subjList");
 box.innerHTML = "";
 SUBJECTS.forEach(function(s){
  var d = document.createElement("div");
  d.className = "subj";
  d.innerHTML = "<span class='badge'>" + s.qs.length + " savol</span><h3>" + s.name + "</h3><p>20 soniya/savol · Bosing va boshlang</p>";
  d.onclick = function(){ openAndStart(s.id); };
  box.appendChild(d);
 });
}

function openAndStart(id){
 if(!currentUser){
  alert("Iltimos, avval ismingizni kiritib tizimga kiring!");
  go("home");
  return;
 }
 activeSubj = SUBJECTS.find(function(s){return s.id===id;});
 if(!activeSubj || !activeSubj.qs.length){
  alert("Bu fanda savollar yo'q!");
  return;
 }
 startQuiz();
}

function renderSubjBoard(){
 var box = document.getElementById("subjBoard");
 box.innerHTML = "";
 if(!results.length){ box.innerHTML = "<p style='margin:0'>Hozircha natijalar yo'q.</p>"; return; }
 var best = {};
 results.forEach(function(r){
  if(!best[r.name] || r.score > best[r.name].score) best[r.name] = r;
 });
 var list = Object.values(best).sort(function(a,b){ return b.score - a.score; }).slice(0, 10);
 list.forEach(function(r,i){
  var d = document.createElement("div");
  d.className = "row";
  var isBot = r.name.indexOf("🤖")===0;
  d.innerHTML = "<span class='rank'>"+(i+1)+"</span><span class='name "+(isBot?'bot':'')+"'>"+r.name+"</span><span class='score "+(r.score===0?'zero':'')+"'>"+r.score+" ball</span>";
  box.appendChild(d);
 });
}

// ===== TEST BOSHLASH =====
function startQuiz(){
 quizQs = activeSubj.qs.slice();
 qIdx = 0; qScore = 0; qRight = 0; answered = false;
 bots = [];
 for(var i=0; i<botCount; i++){
  bots.push({name:BOT_NAMES[i], score:0, correct:0, status:"active", idx:0, accuracy:BOT_ACCURACY[i], speed:BOT_SPEEDS[i], timer:null});
 }
 document.getElementById("qSubjName").textContent = "📚 " + activeSubj.name;
 document.getElementById("qBox").classList.remove("hidden");
 document.getElementById("qLive").classList.remove("hidden");
 document.getElementById("qResult").classList.add("hidden");
 go("quiz");
 showQ();
 updateLiveBoard();
 startBotLoop();
}

// ===== BOT =====
function startBotLoop(){ bots.forEach(function(b){ scheduleBot(b); }); }
function scheduleBot(bot){
 if(bot.idx >= quizQs.length){bot.status="finished";return;}
 var delay = (bot.speed + Math.random()*2) * 1000;
 bot.timer = setTimeout(function(){
  if(bot.idx >= quizQs.length){bot.status="finished";return;}
  var isCorrect = Math.random() < bot.accuracy;
  if(isCorrect){ bot.score += 10; bot.correct++; }
  bot.idx++;
  updateLiveBoard();
  if(bot.idx >= quizQs.length){ bot.status = "finished"; updateLiveBoard(); }
  else { scheduleBot(bot); }
 }, delay);
}

// ===== SAVOL =====
function showQ(){
 clearInterval(qTimer);
 answered = false;
 qTime = 20;
 if(qIdx >= quizQs.length){ finishQ(); return; }
 var q = quizQs[qIdx];
 document.getElementById("qNum").textContent = "Savol " + (qIdx+1) + "/" + quizQs.length;
 document.getElementById("qText").textContent = q.q;
 document.getElementById("qProg").style.width = (qIdx/quizQs.length*100) + "%";
 document.getElementById("qFeed").classList.add("hidden");
 document.getElementById("qNext").classList.add("hidden");
 updateTimerDisplay();
 var box = document.getElementById("qAns");
 box.innerHTML = "";
 q.a.forEach(function(a,i){
  var b = document.createElement("button");
  b.className = "answer";
  b.textContent = String.fromCharCode(65+i) + ") " + a;
  b.onclick = function(){ pickAns(i); };
  box.appendChild(b);
 });
 qTimer = setInterval(function(){
  qTime--;
  updateTimerDisplay();
  if(qTime<=0){ clearInterval(qTimer); pickAns(-1); }
 }, 1000);
}
function updateTimerDisplay(){
 var t = document.getElementById("qTime");
 t.textContent = qTime + "s";
 t.className = "timer";
 if(qTime<=5) t.className = "timer danger";
 else if(qTime<=10) t.className = "timer warn";
}

// ===== JAVOB =====
function pickAns(sel){
 if(answered) return;
 answered = true;
 clearInterval(qTimer);
 var q = quizQs[qIdx];
 var btns = document.querySelectorAll("#qAns button");
 btns.forEach(function(b,i){
  b.disabled = true;
  if(i===q.c) b.classList.add("correct");
  if(i===sel && sel!==q.c) b.classList.add("wrong");
 });
 var feed = document.getElementById("qFeed");
 feed.classList.remove("hidden");
 if(sel===q.c){
  qScore += 10; qRight++;
  feed.textContent = "✅ To'g'ri! +10 ball";
  feed.style.background = "#dcfce7";
 } else {
  feed.textContent = (sel===-1 ? "⏰ Vaqt tugadi! " : "❌ Xato. ") + "To'g'ri javob: " + q.a[q.c];
  feed.style.background = "#fee2e2";
 }
 document.getElementById("qNext").classList.remove("hidden");
 updateLiveBoard();
}

// ===== KEYINGI =====
function nextQ(){
 qIdx++;
 if(qIdx >= quizQs.length) finishQ();
 else showQ();
}

// ===== LIVE BOARD =====
function updateLiveBoard(){
 var all = [{name: currentUser || "Siz", score: qScore, isUser: true, status: qIdx < quizQs.length ? "active" : "finished"}];
 bots.forEach(function(b){ all.push({name: b.name, score: b.score, isUser: false, status: b.status}); });
 all.sort(function(a,b){ return b.score - a.score; });
 var board = document.getElementById("qBoard");
 if(!board) return;
 board.innerHTML = "";
 all.forEach(function(p,i){
  var d = document.createElement("div");
  d.className = "row";
  var cls = p.isUser ? "" : "bot";
  var st = p.status==="finished" ? "✅" : "⏳";
  d.innerHTML = "<span class='rank'>"+(i+1)+"</span><span class='name "+cls+"'>"+p.name+" "+st+"</span><span class='score "+(p.score===0?'zero':'')+"'>"+p.score+"</span>";
  board.appendChild(d);
 });
}

// ===== CHIQISH =====
function confirmExit(){
 if(!confirm("Testni tashlab chiqmoqchimisiz?")) return;
 clearInterval(qTimer);
 bots.forEach(function(b){ if(b.timer) clearTimeout(b.timer); });
 go("subjects");
}

// ===== YAKUNLASH =====
function finishQ(){
 clearInterval(qTimer);
 bots.forEach(function(b){ if(b.timer) clearTimeout(b.timer); });
 results.push({name: currentUser, subject: activeSubj.id, score: qScore, correct: qRight, date: new Date().toLocaleString(), isBot: false});
 bots.forEach(function(b){
  results.push({name: b.name, subject: activeSubj.id, score: b.score, correct: b.correct, date: new Date().toLocaleString(), isBot: true});
 });
 localStorage.setItem("qb4_results", JSON.stringify(results));
 document.getElementById("qBox").classList.add("hidden");
 document.getElementById("qLive").classList.add("hidden");
 document.getElementById("qResult").classList.remove("hidden");
 document.getElementById("rScore").textContent = qScore;
 document.getElementById("rCorrect").textContent = qRight;
 var bestBot = 0;
 bots.forEach(function(b){ if(b.score > bestBot) bestBot = b.score; });
 document.getElementById("rBot").textContent = bestBot;
 var msg = "";
 if(qScore > bestBot) msg = "🏆 Siz botlardan ustun keldiniz!";
 else if(qScore === bestBot) msg = "🤝 Durang!";
 else msg = "🤖 Botlar sizdan tezroq edi. Yana urinib ko'ring!";
 document.getElementById("rMsg").textContent = msg;
 var all = [{name: currentUser, score: qScore, isUser: true}];
 bots.forEach(function(b){ all.push({name: b.name, score: b.score}); });
 all.sort(function(a,b){ return b.score - a.score; });
 var board = document.getElementById("rBoard");
 board.innerHTML = "";
 all.forEach(function(p,i){
  var d = document.createElement("div");
  d.className = "row";
  var cls = p.isUser ? "" : "bot";
  d.innerHTML = "<span class='rank'>"+(i+1)+"</span><span class='name "+cls+"'>"+p.name+"</span><span class='score'>"+p.score+" ball</span>";
  board.appendChild(d);
 });
}

// ===== UMUMIY REYTING =====
function renderRating(){
 var box = document.getElementById("ratingList");
 box.innerHTML = "";
 if(!results.length){box.innerHTML="<p>Natijalar yo'q.</p>";return;}
 var best = {};
 results.forEach(function(r){
  if(!best[r.name] || r.score > best[r.name].score) best[r.name] = r;
 });
 var list = Object.values(best).sort(function(a,b){ return b.score - a.score; });
 list.forEach(function(r,i){
  var d = document.createElement("div");
  d.className = "row";
  var isBot = r.isBot || r.name.indexOf("🤖")===0;
  d.innerHTML = "<span class='rank'>"+(i+1)+"</span><span class='name "+(isBot?'bot':'')+"'>"+r.name+"</span><span class='score "+(r.score===0?'zero':'')+"'>"+r.score+" ball</span>";
  box.appendChild(d);
 });
}


// ===== ZAKOVAT O'YINI: VARIANTLI SAVOLLAR =====
var ZAKOVAT_QUESTIONS = [
 {q:"Bir oilada 5 ta opa-singil bor. Ularning har birining bittadan ukasi bor. Oilada jami nechta farzand bor?",a:["5 ta","6 ta","10 ta","11 ta"],c:1},
 {q:"Qaysi oyda 28 kun bor?",a:["Faqat fevralda","Yanvar va fevralda","Hamma oyda","Dekabrda"],c:2},
 {q:"Stolning 4 ta burchagi bor. Bitta burchagi kesib tashlansa, nechta burchak qoladi?",a:["3 ta","4 ta","5 ta","6 ta"],c:2},
 {q:"Ikki ota va ikki o'g'il baliq oviga chiqdi. Ular jami 3 kishi bo'lishi mumkinmi?",a:["Yo'q, kamida 4 kishi","Ha, bobo, ota va o'g'il","Ha, aka-uka va ota","Yo'q, 5 kishi"],c:1},
 {q:"Qancha ko'p olsangiz, shuncha kattalashadi. Bu nima?",a:["Qop","Chuqur","Savat","Xona"],c:1},
 {q:"Bir kilogramm paxta og'irmi yoki bir kilogramm temir?",a:["Paxta","Temir","Ikkalasi teng","Aniqlab bo'lmaydi"],c:2},
 {q:"Qaysi narsaning tili bor, lekin gapira olmaydi?",a:["Kitob","Poyabzal","Telefon","Soat"],c:1},
 {q:"Elektr poyezdi sharqqa qarab ketmoqda. Tutun qaysi tomonga ketadi?",a:["Sharqqa","G'arbga","Shimolga","Tutun chiqmaydi"],c:3},
 {q:"Daraxtda 10 ta qush o'tirgan edi. Bittasi cho'chib uchib ketdi. Daraxtda nechta qush qoldi?",a:["9 ta","10 ta","1 ta","0 ta"],c:3},
 {q:"Qorong'i xonada sham, chiroq va pech bor. Sizda bitta gugurt bor. Avval nimani yoqasiz?",a:["Shamni","Chiroqni","Pechni","Gugurtni"],c:3}
];
var zIndex=0, zScore=0, zCorrect=0, zName="", zTimeLeft=60, zTimer=null, zAnswered=false;

function openZakovat(){
 go("zakovat");
 var field=document.getElementById("zName");
 if(!field.value.trim()) field.value="Ishtirokchi";
 startZakovat();
}
function startZakovat(){
 var name=document.getElementById("zName").value.trim();
 if(!name){alert("Ism yoki jamoa nomini kiriting!");return;}
 zName=name; zIndex=0; zScore=0; zCorrect=0;
 document.getElementById("zResult").classList.add("hidden");
 document.getElementById("zGame").classList.remove("hidden");
 showZakovatQuestion();
}
function startZakovatAgain(){
 document.getElementById("zName").value=zName;
 startZakovat();
}
function showZakovatQuestion(){
 clearInterval(zTimer);
 zAnswered=false; zTimeLeft=60;
 var item=ZAKOVAT_QUESTIONS[zIndex];
 if(!item){
  finishZakovat();
  return;
 }
 document.getElementById("zQuestion").textContent="Savol yuklanmoqda...";
 document.getElementById("zNum").textContent="Savol "+(zIndex+1)+"/"+ZAKOVAT_QUESTIONS.length;
 document.getElementById("zQuestion").textContent=item.q;
 document.getElementById("zProg").style.width=(zIndex/ZAKOVAT_QUESTIONS.length*100)+"%";
 document.getElementById("zFeedback").classList.add("hidden");
 document.getElementById("zNext").classList.add("hidden");
 var options=document.getElementById("zOptions");
 options.innerHTML="";
 item.a.forEach(function(answer,i){
   var button=document.createElement("button");
   button.type="button";
   button.className="answer";
   button.textContent=String.fromCharCode(65+i)+") "+answer;
   button.onclick=function(){submitZakovat(i,false);};
head>
    <meta name="viewport" content="width=   options.appendChild(button);
 });
 updateZakovatTimer();
 zTimer=setInterval(function(){
  zTimeLeft--; updateZakovatTimer();
  if(zTimeLeft<=0) submitZakovat(-1,true);
 },1000);
}
function updateZakovatTimer(){
 var el=document.getElementById("zTime");
 el.textContent=zTimeLeft+"s";
 el.className="timer"+(zTimeLeft<=5?" danger":zTimeLeft<=15?" warn":"");
}
function submitZakovat(selected,timeout){
 if(zAnswered)return;
 zAnswered=true; clearInterval(zTimer);
 var item=ZAKOVAT_QUESTIONS[zIndex];
 var buttons=document.querySelectorAll("#zOptions button");
 buttons.forEach(function(button,i){
  button.disabled=true;
  if(i===item.c)button.classList.add("correct");
  if(i===selected && selected!==item.c)button.classList.add("wrong");
 });
 var feedback=document.getElementById("zFeedback");
 feedback.classList.remove("hidden");
 if(selected===item.c){
  zScore+=10; zCorrect++;
  feedback.textContent="✅ To'g'ri javob! +10 ball";
  feedback.style.background="#dcfce7";
 }else{
  feedback.textContent=(timeout?"⏰ Vaqt tugadi. ":"❌ Noto'g'ri javob. ")+"To'g'ri javob: "+item.a[item.c];
  feedback.style.backg
