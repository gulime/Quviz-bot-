
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quiz Battle - Quiz Bot</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f1f5ff;color:#172554}
header{background:linear-gradient(120deg,#123c9c,#2563eb);color:white;padding:22px 15px;text-align:center}
header h1{margin:0;font-size:27px}
header p{margin:8px 0 0}
nav{background:#fff;padding:12px;display:flex;justify-content:center;gap:8px;flex-wrap:wrap;box-shadow:0 3px 12px #0001}
button{border:0;border-radius:9px;padding:11px 16px;background:#2563eb;color:white;font-weight:bold;cursor:pointer}
button:hover{background:#1746a0}
button:disabled{opacity:.5;cursor:not-allowed}
nav button{background:#e8efff;color:#1746a0}
nav button:hover{background:#cbdcff}
.container{max-width:1050px;margin:22px auto;padding:12px}
.panel,.card{background:white;padding:20px;border-radius:15px;margin-bottom:17px;box-shadow:0 4px 16px #173b8010}
h2{color:#1746a0;margin-top:0}
input,select,textarea{width:100%;padding:12px;margin:7px 0 13px;border:1px solid #cbd5e1;border-radius:8px;font-size:15px}
textarea{min-height:65px}
label{font-weight:bold;font-size:14px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:15px}
.subject{border:2px solid #dbeafe;cursor:pointer;transition:.2s}
.subject:hover{transform:translateY(-3px);border-color:#2563eb}
.subject h3{color:#1746a0}
.subject .emoji{font-size:36px}
.hidden{display:none!important}
.option{display:block;width:100%;text-align:left;background:#edf3ff;color:#173b80;margin:10px 0;padding:15px;border:2px solid transparent}
.option:hover{background:#dce8ff}
.option.correct{background:#dcfce7;border-color:#16a34a;color:#166534}
.option.wrong{background:#fee2e2;border-color:#dc2626;color:#991b1b}
.info{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;font-weight:bold;color:#1746a0}
.timer{font-size:24px;color:#dc2626}
.progress{height:10px;background:#dbeafe;border-radius:10px;overflow:hidden;margin:12px 0}
.progress div{height:100%;background:#2563eb;width:0;transition:width .3s}
.result{text-align:center}
.big{font-size:35px;color:#2563eb;font-weight:bold}
table{width:100%;border-collapse:collapse}
td,th{padding:11px;border-bottom:1px solid #e2e8f0;text-align:left}
th{background:#edf3ff}
.small{font-size:13px;color:#64748b}
footer{text-align:center;color:#64748b;padding:20px}
@media(max-width:500px){header h1{font-size:22px}.panel,.card{padding:15px}button{padding:10px}}
</style>
</head>
<body>

<header>
<h1>⚔️ QUIZ BATTLE</h1>
<p>Onlayn bilimlar bellashuvi | Quiz Bot</p>
<p>📚 Bilimingizni sinang va g‘olib bo‘ling!</p>
</header>

<nav>
<button onclick="showPage('home')">🏠 Bosh sahifa</button>
<button onclick="showPage('subjects')">📚 Fanlar</button>
<button onclick="showPage('teacher')">👨‍🏫 O‘qituvchi</button>
<button onclick="showPage('rating')">🏆 Reyting</button>
<button onclick="showPage('zakovat')">🧠 Zakovat</button>
</nav>

<div class="container">

<!-- BOSH SAHIFA -->
<section id="home" class="page">
<div class="panel">
<h2>⚔️ Quiz Battle platformasiga xush kelibsiz!</h2>
<p>Bu platformada fanlar bo‘yicha test ishlashingiz, botlar bilan bellashishingiz va bilimlaringizni tekshirishingiz mumkin.</p>

<label>Ismingiz va familiyangiz</label>
<input id="playerName" placeholder="Ism familiyangizni kiriting">

<label>Botlar soni</label>
<select id="botCount">
<option value="1">1 ta bot</option>
<option value="2" selected>2 ta bot</option>
<option value="3">3 ta bot</option>
</select>

<button onclick="enterGame()">Kirish →</button>
<p id="welcome" class="small"></p>
</div>

<div class="grid">
<div class="card"><h3>📚 Fanlar</h3><p>Turli fanlardan test ishlang.</p></div>
<div class="card"><h3>🤖 Quiz Bot</h3><p>Botlar bilan bellashing.</p></div>
<div class="card"><h3>🏆 Reyting</h3><p>Natijalaringizni ko‘ring.</p></div>
<div class="card"><h3>🧠 Zakovat</h3><p>Bilimlar bellashuvida qatnashing.</p></div>
</div>
<div class="panel">
<h2>📋 O‘yin qoidalari</h2>
<p>✅ Har bir testda 10 ta savol.</p>
<p>⏰ Har bir savolga 20 soniya.</p>
<p>💯 To‘g‘ri javob uchun 10 ball.</p>
<p>🤖 Botlar bilan birgalikda bellashish.</p>
</div>
</section>

<!-- FANLAR -->
<section id="subjects" class="page hidden">
<div class="panel">
<h2>📚 Fanlarni tanlang</h2>
<p>Fan ustiga bosing va testni boshlang.</p>
<div class="grid" id="subjectList"></div>
</div>
</section>

<!-- O'QITUVCHI -->
<section id="teacher" class="page hidden">
<div class="panel">
<h2>👨‍🏫 O‘qituvchi paneli</h2>
<p class="small">Bu demo panelda qo‘shilgan savollar ushbu brauzerda saqlanadi.</p>

<label>Fan tanlang</label>
<select id="newSubject">
<option>Web tizimlari</option>
<option>Informatika</option>
<option>Mobil hisoblash</option>
</select>

<label>Savol matni</label>
<textarea id="newQuestion" placeholder="Savolni kiriting"></textarea>

<label>A varianti</label>
<input id="optA" placeholder="A javob">
<label>B varianti</label>
<input id="optB" placeholder="B javob">
<label>C varianti</label>
<input id="optC" placeholder="C javob">
<label>D varianti</label>
<input id="optD" placeholder="D javob">

<label>To‘g‘ri javob</label>
<select id="correctAnswer">
<option value="0">A</option>
<option value="1">B</option>
<option value="2">C</option>
<option value="3">D</option>
</select>

<button onclick="addQuestion()">➕ Savol qo‘shish</button>
<h3>Saqlangan savollar</h3>
<div id="teacherQuestions"></div>
</div>
</section>

<!-- TEST -->
<section id="quiz" class="page hidden">
<div class="panel">
<div class="info">
<span id="quizSubject">Fan</span>
<span id="questionNumber">1/10</span>
<span class="timer" id="timer">20</span>
</div>
<div class="progress"><div id="progressBar"></div></div>
<h2 id="questionText">Savol</h2>
<div id="answers"></div>
<p id="feedback"></p>
<button id="nextButton" onclick="nextQuestion()" class="hidden">Keyingi savol →</button>
<button onclick="stopQuiz()">← Chiqish</button>
</div>
<div class="panel">
<h3>🏆 Jonli natijalar</h3>
<div id="liveScores"></div>
</div>
</section>

<!-- NATIJA -->
<section id="result" class="page hidden">
<div class="panel result">
<h2>🏆 Test yakunlandi!</h2>
<p id="resultName"></p>
<div class="big" id="resultScore">0 ball</div>
<p id="resultCorrect"></p>
<p id="resultBot"></p>
<button onclick="showPage('subjects')">Fanlarga qaytish</button>
<button onclick="showPage('rating')">Reytingni ko‘rish</button>
</div>
</section>

<!-- REYTING -->
<section id="rating" class="page hidden">
<div class="panel">
<h2>🏆 Umumiy reyting</h2>
<div id="ratingTable"></div>
<button onclick="clearHistory()">Tarixni tozalash</button>
</div>
</section>

<!-- ZAKOVAT -->
<section id="zakovat" class="page hidden">
<div class="panel" id="zakovatStart">
<h2>🧠 ZAKOVAT</h2>
<p>15 ta savol, 20 soniya va har bir to‘g‘ri javob uchun 10 ball.</p>
<label>Ismingiz yoki jamoa nomi</label>
<input id="zakovatName" placeholder="Ism yoki jamoa nomi">
<button onclick="startZakovat()">O‘yinni boshlash</button>
</div>

<div class="panel hidden" id="zakovatGame">
<div class="info">
<span id="zNumber">1/15</span>
<span class="timer" id="zTimer">20</span>
</div>
<div class="progress"><div id="zProgress"></div></div>
<h2 id="zQuestion"></h2>
<div id="zAnswers"></div>
<p id="zFeedback"></p>
<button class="hidden" id="zNext" onclick="nextZakovat()">Keyingi savol →</button>
</div>

<div class="panel result hidden" id="zakovatResult">
<h2>🏆 Zakovat yakunlandi!</h2>
<div class="big" id="zScore">0 ball</div>
<p id="zCorrect"></p>
<button onclick="startZakovat()">Qayta o‘ynash</button>
<button onclick="showPage('subjects')">Fanlarga qaytish</button>
</div>
</section>

</div>
<footer>© 2026 Quiz Battle | Bilim — kelajak kaliti</footer>

<script>
// ================= SAVOLLAR BAZASI =================

const defaults = {
"Web tizimlari":[
["HTML nima?",["Dasturlash tili","Belgilash tili","Operatsion tizim","Brauzer"],1],
["CSS nima uchun kerak?",["Dizayn uchun","Hisoblash uchun","Server uchun","Ma'lumotlar bazasi"],0],
["JavaScript nima?",["Rasm muharriri","Dasturlash tili","Brauzer","Operatsion tizim"],1],
["HTML hujjati qaysi teg bilan boshlanadi?",["<body>","<html>","<p>","<div>"],1],
["Havola yaratish tegi?",["<a>","<img>","<h1>","<br>"],0],
["Rasm qo‘yish tegi?",["<table>","<img>","<a>","<p>"],1],
["CSS da rang berish xususiyati?",["font","color","size","link"],1],
["JavaScript da o‘zgaruvchi e'lon qilish?",["let","style","html","body"],0],
["Saytni internetga joylash xizmati?",["Hosting","Paint","Word","Kalkulyator"],0],
["HTML da sarlavha tegi?",["<h1>","<img>","<a>","<input>"],0]
],
"Informatika":[
["Kompyuterning miyasi nima?",["Monitor","Protsessor","Klaviatura","Sichqoncha"],1],
["1 bayt necha bit?",["4","8","16","32"],1],
["Ma'lumot nima?",["Axborot","Qurilma","Dastur","Tarmoq"],0],
["Operatsion tizimga misol?",["Windows","HTML","CSS","Google"],0],
["Algoritm nima?",["Amallar ketma-ketligi","Rasm","Qurilma","Fayl"],0],
["RAM nima?",["Tezkor xotira","Doimiy xotira","Monitor","Printer"],0],
["Kompyuterga ma'lumot kiritish qurilmasi?",["Klaviatura","Monitor","Printer","Karnay"],0],
["Internet nima?",["Global tarmoq","Matn muharriri","Kalkulyator","O‘yin"],0],
["PDF nima?",["Fayl formati","Protsessor","Brauzer","Tarmoq"],0],
["Dasturlash tili qaysi?",["C++","Windows","Google","Excel"],0]
],
"Mobil hisoblash":[
["Android nima?",["Operatsion tizim","Brauzer","Printer","Protsessor"],0],
["Mobil ilova nima?",["Telefon dasturi","Monitor","Kabel","Klaviatura"],0],
["Wi-Fi nima?",["Simsiz tarmoq","Fayl","Dastur","Xotira"],0],
["GPS nima uchun ishlatiladi?",["Joylashuvni aniqlash","Matn yozish","Rasm chizish","Musiqa"],0],
["APK nima?",["Android ilova paketi","Rasm","Video","Brauzer"],0],
["Sensor ekran nima?",["Tegishga sezgir ekran","Printer","Kamera","Mikrofon"],0],
["Bluetooth nima?",["Simsiz aloqa","Operatsion tizim","Fayl","Xotira"],0],
["Mobil ilovalar qayerda ishlaydi?",["Smartfonda","Faqat printerda","Faqat televizorda","Skanerda"],0],
["QR-kod nima?",["Ikki o‘lchamli kod","Ovoz","Video","Klaviatura"],0],
["Ilova interfeysi nima?",["Foydalanuvchi oynasi","Batareya","Kabel","Protsessor"],0]
]
};

const zakovatQuestions = [
["O‘zbekiston poytaxti qaysi shahar?",["Samarqand","Toshkent","Buxoro","Xiva"],1],
["Bir yilda necha oy bor?",["10","11","12","13"],2],
["Quyosh qaysi tomondan chiqadi?",["G‘arb","Sharq","Shimol","Janub"],1],
["Suvning kimyoviy formulasi?",["CO2","O2","H2O","NaCl"],2],
["Eng katta okean qaysi?",["Atlantika","Hind","Tinch","Shimoliy Muz"],2],
["Haftada necha kun bor?",["5","6","7","8"],2],
["Yerning tabiiy yo‘ldoshi?",["Quyosh","Oy","Mars","Venera"],1],
["Alisher Navoiy kim bo‘lgan?",["Shoir","Rassom","Olim","Sayyoh"],0],
["Kompyuterning asosiy hisoblash qurilmasi?",["Monitor","Protsessor","Sichqoncha","Printer"],1],
["Kamalakda nechta asosiy rang bor?",["5","6","7","8"],2],
["O‘zbekiston bayrog‘ida nechta yulduz bor?",["10","12","14","16"],1],
["Eng kichik tub son?",["1","2","3","4"],1],
["Bir soatda necha daqiqa bor?",["30","45","60","90"],2],
["Yer qaysi sayyoralar tizimida?",["Quyosh tizimi","Oy tizimi","Mars tizimi","Yulduz tizimi"],0],
["Suv necha darajada muzlaydi?",["0°C","10°C","50°C","100°C"],0]
];

// ================= SAQLASH =================

let custom = JSON.parse(localStorage.getItem("qb_custom") || "{}");
let history = JSON.parse(localStorage.getItem("qb_history") || "[]");
let player = localStorage.getItem("qb_player") || "";
let quiz = [], index = 0, score = 0, correct = 0;
let seconds = 20, clock = null, answered = false, bots = [];
let currentSubject = "";
let zIndex = 0, zScore = 0, zCorrect = 0, zName = "";

// ================= SAHIFALAR =================

function showPage(id){
clearInterval(clock);
document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));
document.getElementById(id).classList.remove("hidden");
if(id==="subjects") renderSubjects();
if(id==="rating") renderRating();
if(id==="teacher") renderTeacher();
window.scrollTo(0,0);
}

function enterGame(){
let name=document.getElementById("playerName").value.trim();
if(!name){alert("Iltimos, ismingizni kiriting!");return;}
player=name;
localStorage.setItem("qb_player",player);
document.getElementById("welcome").textContent="Xush kelibsiz, "+player+"!";
showPage("subjects");
}

function allSubjects(){
return [...new Set([...Object.keys(defaults),...Object.keys(custom)])];
}

function getQuestions(subject){
return [...(defaults[subject]||[]),...(custom[subject]||[])];
}

function renderSubjects(){
let el=document.getElementById("subjectList");
let emojis=["🌐","💻","📱","📚"];
el.innerHTML=allSubjects().map((s,i)=>`
<div class="card subject" onclick="startQuiz('${s.replace(/'/g,"\\'")}')">
<div class="emoji">${emojis[i%emojis.length]}</div>
<h3>${s}</h3>
<p>${getQuestions(s).length} ta savol mavjud</p>
<button>Testni boshlash →</button>
</div>`).join("");
}

// ================= TEST TIZIMI =================

function startQuiz(subject){
if(!player){
let n=prompt("Ismingizni kiriting:");
if(!n||!n.trim())return;
player=n.trim();
localStorage.setItem("qb_player",player);
}
let all=getQuestions(subject);
if(all.length===0){alert("Bu fanda hali savollar yo‘q.");return;}
currentSubject=subject;
quiz=[...all].sort(()=>Math.random()-.5).slice(0,Math.min(10,all.length));
index=0;score=0;correct=0;answered=false;
let count=Number(document.getElementById("botCount")?.value||2);
bots=Array.from({length:count},(_,i)=>({name:"Bot "+(i+1),score:0}));
document.getElementById("quizSubject").textContent=subject;
showPage("quiz");
renderQuestion();
}

function renderQuestion(){
clearInterval(clock);
answered=false;
seconds=20;
let q=quiz[index];
document.getElementById("questionNumber").textContent=(index+1)+"/"+quiz.length;
document.getElementById("questionText").textContent=q[0];
document.getElementById("timer").textContent=seconds;
document.getElementById("progressBar").style.width=(index/quiz.length*100)+"%";
document.getElementById("feedback").textContent="";
document.getElementById("nextButton").classList.add("hidden");
document.getElementById("answers").innerHTML=q[1].map((a,i)=>
`<button class="option" onclick="answerQuestion(${i},this)">${"ABCD"[i]}. ${a}</button>`
).join("");
updateLive();
clock=setInterval(()=>{
seconds--;
document.getElementById("timer").textContent=seconds;
if(seconds<=0){clearInterval(clock);answerQuestion(-1,null);}
},1000);
}

function answerQuestion(choice,btn){
if(answered)return;
answered=true;
clearInterval(clock);
let q=quiz[index];
let buttons=document.querySelectorAll("#answers button");
buttons.forEach((b,i)=>{
b.disabled=true;
if(i===q[2])b.classList.add("correct");
});
if(choice===q[2]){
score+=10;correct++;
if(btn)btn.classList.add("correct");
document.getElementById("feedback").textContent="✅ To‘g‘ri javob! +10 ball";
}else{
if(btn)btn.classList.add("wrong");
document.getElementById("feedback").textContent="❌ Noto‘g‘ri javob. To‘g‘ri javob: "+q[1][q[2]];
}
bots.forEach(b=>{
if(Math.random()<0.55)b.score+=10;
});
updateLive();
document.getElementById("nextButton").classList.remove("hidden");
document.getElementById("nextButton").textContent=index===quiz.length-1?"Natijani ko‘rish":"Keyingi savol →";
}

function nextQuestion(){
if(!answered)return;
index++;
if(index>=quiz.length){finishQuiz();return;}
renderQuestion();
}

function updateLive(){
let html=[{name:player,score},...bots].sort((a,b)=>b.score-a.score);
document.getElementById("liveScores").innerHTML=html.map((x,i)=>
`<p>${i+1}. ${x.name} — <b>${x.score} ball</b></p>`).join("");
}

function finishQuiz(){
clearInterval(clock);
let best=Math.max(0,...bots.map(b=>b.score));
document.getElementById("resultName").textContent=player+" | "+currentSubject;
document.getElementById("resultScore").textContent=score+" ball";
document.getElementById("resultCorrect").textContent=correct+" ta to‘g‘ri javob";
document.getElementById("resultBot").textContent="Eng yaxshi bot natijasi: "+best+" ball";
history.push({name:player,subject:currentSubject,score,date:new Date().toLocaleString("uz-UZ")});
localStorage.setItem("qb_history",JSON.stringify(history));
showPage("result");
}

function stopQuiz(){
if(confirm("Testdan chiqmoqchimisiz?"))showPage("subjects");
}

// ================= O‘QITUVCHI PANELI =================

function addQuestion(){
let s=document.getElementById("newSubject").value;
let q=document.getElementById("newQuestion").value.trim();
let options=[0,1,2,3].map(i=>document.getElementById(["optA","optB","optC","optD"][i]).value.trim());
let answer=Number(document.getElementById("correctAnswer").value);
if(!q||options.some(x=>!x)){alert("Barcha maydonlarni to‘ldiring!");return;}
if(!custom[s])custom[s]=[];
custom[s].push([q,options,answer]);
localStorage.setItem("qb_custom",JSON.stringify(custom));
document.getElementById("newQuestion").value="";
["optA","optB","optC","optD"].forEach(id=>document.getElementById(id).value="");
renderTeacher();
alert("Savol muvaffaqiyatli saqlandi!");
}

function renderTeacher(){
let el=document.getElementById("teacherQuestions");
let html="";
Object.keys(custom).forEach(s=>{
custom[s].forEach((q,i)=>{
html+=`<div class="card">
<b>${s}</b><p>${q[0]}</p>
<p class="small">To‘g‘ri javob: ${"ABCD"[q[2]]}</p>
<button onclick="deleteQuestion('${s.replace(/'/g,"\\'")}',${i})">🗑 O‘chirish</button>
</div>`;
});
});
el.innerHTML=html||"<p>Hozircha qo‘shimcha savollar yo‘q.</p>";
}

function deleteQuestion(s,i){
if(!confirm("Savol o‘chirilsinmi?"))return;
custom[s].splice(i,1);
if(!custom[s].length)delete custom[s];
localStorage.setItem("qb_custom",JSON.stringify(custom));
renderTeacher();
}

// ================= REYTING =================

function renderRating(){
let sorted=[...history].sort((a,b)=>b.score-a.score);
document.getElementById("ratingTable").innerHTML=sorted.length?
`<table><tr><th>№</th><th>Ism</th><th>Fan</th><th>Ball</th></tr>
${sorted.map((x,i)=>`<tr><td>${i+1}</td><td>${escapeHTML(x.name)}</td><td>${escapeHTML(x.subject)}</td><td>${x.score}</td></tr>`).join("")}</table>`:
"<p>Hali natijalar mavjud emas.</p>";
}

function clearHistory(){
if(!confirm("Barcha natijalar o‘chirilsinmi?"))return;
history=[];
localStorage.setItem("qb_history","[]");
renderRating();
}

function escapeHTML(s){
return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}

// ================= ZAKOVAT =================

function startZakovat(){
zName=document.getElementById("zakovatName").value.trim()||player||"Ishtirokchi";
zIndex=0;zScore=0;zCorrect=0;
document.getElementById("zakovatStart").classList.add("hidden");
document.getElementById("zakovatResult").classList.add("hidden");
document.getElementById("zakovatGame").classList.remove("hidden");
renderZakovat();
}

function renderZakovat(){
clearInterval(clock);
let q=zakovatQuestions[zIndex];
let answeredZ=false, secondsZ=20;
document.getElementById("zNumber").textContent=(zIndex+1)+"/15";
document.getElementById("zTimer").textContent=20;
document.getElementById("zProgress").style.width=(zIndex/15*100)+"%";
document.getElementById("zQuestion").textContent=q[0];
document.getElementById("zFeedback").textContent="";
document.getElementById("zNext").classList.add("hidden");
document.getElementById("zAnswers").innerHTML=q[1].map((a,i)=>
`<button class="option" onclick="answerZakovat(${i},this)">${"ABCD"[i]}. ${a}</button>`).join("");

function tick(){
secondsZ--;
document.getElementById("zTimer").textContent=secondsZ;
if(secondsZ<=0){clearInterval(clock);answerZakovat(-1,null);}
}
clock=setInterval(tick,1000);

window.answerZakovat=function(choice,btn){
if(answeredZ)return;
answeredZ=true;clearInterval(clock);
let buttons=document.querySelectorAll("#zAnswers button");
buttons.forEach((b,i)=>{
b.disabled=true;
if(i===q[2])b.classList.add("correct");
});
if(choice===q[2]){
zScore+=10;zCorrect++;
document.getElementById("zFeedback").textContent="✅ To‘g‘ri! +10 ball";
}else{
if(btn)btn.classList.add("wrong");
document.getElementById("zFeedback").textContent="❌ To‘g‘ri javob: "+q[1][q[2]];
}
document.getElementById("zNext").classList.remove("hidden");
document.getElementById("zNext").textContent=zIndex===14?"Natijani ko‘rish":"Keyingi savol →";
};
}

function nextZakovat(){
zIndex++;
if(zIndex>=15){
clearInterval(clock);
document.getElementById("zakovatGame").classList.add("hidden");
document.getElementById("zakovatResult").classList.remove("hidden");
document.getElementById("zScore").textContent=zScore+" ball";
document.getElementById("zCorrect").textContent=zCorrect+"/15 ta to‘g‘ri javob";
history.push({name:zName,subject:"Zakovat",score:zScore,date:new Date().toLocaleString("uz-UZ")});
localStorage.setItem("qb_history",JSON.stringify(history));
return;
}
renderZakovat();
}

// ================= BOSHLANG‘ICH HOLAT =================

if(player)document.getElementById("welcome").textContent="Xush kelibsiz, "+player+"!";
renderSubjects();
showPage("home");
</script>
</body>
</html>
