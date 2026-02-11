<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Islamic Utility App</title>
<style>
body { font-family:'Segoe UI',sans-serif; background:linear-gradient(to bottom,#f0f8ff,#d0e8ff); margin:0; padding:0;}
header {background:#1e90ff; color:white; text-align:center; padding:20px 0; font-size:26px; font-weight:bold;}
h2,h3{ text-align:center; color:#333; margin-bottom:15px;}
.container { max-width:480px; margin:20px auto; text-align:center;}
button.main-btn { display:block; width:100%; padding:15px; margin:10px 0; font-size:16px; font-weight:bold; border:none; border-radius:10px; cursor:pointer; color:white; transition:0.3s;}
button.main-btn:hover { opacity:0.9;}
#prayerBtn { background:#1e90ff; }
#ramadanBtn { background:#20b2aa; }
#zakatBtn { background:#32cd32; }
#gamesBtn { background:#ff8c00; }

input { padding:10px; margin:5px 0; width:90%; border-radius:5px; border:1px solid #ccc; font-size:14px;}
textarea { width:95%; padding:10px; margin-top:10px; border-radius:5px; border:1px solid #ccc; height:150px; resize:none; font-size:14px;}
.section { background:#ffffff; padding:20px; margin-top:20px; border-radius:12px; box-shadow:0px 6px 15px rgba(0,0,0,0.1);}
button.show-btn { background-color:#28a745; color:white; padding:10px 15px; border-radius:8px; border:none; font-weight:bold; cursor:pointer; margin-top:10px;}
button.show-btn:hover{opacity:0.85;}
.quiz-btn {display:block;width:80%;margin:5px auto;padding:10px;border-radius:8px;border:none;font-weight:bold;cursor:pointer;background:#1e90ff;color:white;}
.quiz-btn:hover{opacity:0.9;}
.memory-board{ display:grid; grid-template-columns:repeat(4,60px); gap:10px; justify-content:center; margin-top:15px;}
.memory-card{width:60px; height:60px; background:#20b2aa; border-radius:8px; display:flex; align-items:center; justify-content:center; font-size:24px; color:white; cursor:pointer;}
.puzzle-board{display:grid; grid-template-columns:repeat(3,80px); gap:5px; justify-content:center; margin-top:15px;}
.puzzle-tile{width:80px;height:80px;background:#ff8c00;border-radius:5px;display:flex;align-items:center;justify-content:center;font-size:20px;color:white;cursor:pointer;font-weight:bold;}
</style>
</head>
<body>

<header>🕌 Islamic Utility App</header>
<div class="container">
<button id="prayerBtn" class="main-btn">🕋 5 Waqt Prayer Time</button>
<button id="ramadanBtn" class="main-btn">🌙 Iftar & Sehri Time</button>
<button id="zakatBtn" class="main-btn">💰 Zakat Calculator & Rules</button>
<button id="gamesBtn" class="main-btn">🎮 Islamic Games</button>

<!-- Prayer Section -->
<div id="prayerSection" class="section" style="display:none;">
<h2>5 Waqt Prayer Times</h2>
<input type="text" id="prayerCountry" placeholder="Enter Country">
<input type="text" id="prayerCity" placeholder="Enter City">
<button class="show-btn" onclick="getPrayerTimes()">Show Prayer Times</button>
<textarea id="prayerOutput" readonly></textarea>
</div>

<!-- Ramadan Section -->
<div id="ramadanSection" class="section" style="display:none;">
<h2>Iftar & Sehri Time</h2>
<input type="text" id="ramadanCountry" placeholder="Enter Country">
<input type="text" id="ramadanCity" placeholder="Enter City">
<button class="show-btn" onclick="getRamadanTimes()">Show Ramadan Times</button>
<textarea id="ramadanOutput" readonly></textarea>
</div>

<!-- Zakat Section -->
<div id="zakatSection" class="section" style="display:none;">
<h2>Zakat Calculator & Rules</h2>
<input type="number" id="goldWeight" placeholder="Gold weight (Vori)">
<input type="number" id="silverWeight" placeholder="Silver weight (Vori)">
<input type="number" id="cashAmount" placeholder="Cash Amount (Tk)">
<button class="show-btn" onclick="calculateZakat()">Calculate Zakat</button>
<textarea id="zakatOutput" readonly></textarea>
</div>

<!-- Games Section -->
<div id="gamesSection" class="section" style="display:none;">
<h2>Islamic Games</h2>
<button class="show-btn" onclick="showQuiz()">📝 Islamic Quiz</button>
<button class="show-btn" onclick="showMemoryGame()">🧩 Memory Game</button>
<button class="show-btn" onclick="showPuzzleGame()">🕹️ Puzzle Game</button>

<!-- Quiz -->
<div id="quizSection" style="display:none;">
<h3>Islamic Quiz</h3>
<textarea id="quizOutput" readonly></textarea>
<div id="quizButtons"></div>
<button class="show-btn" onclick="startQuiz()">Start Quiz</button>
</div>

<!-- Memory -->
<div id="memorySection" style="display:none;"><h3>Memory Game</h3><div class="memory-board" id="memoryBoard"></div></div>

<!-- Puzzle -->
<div id="puzzleSection" style="display:none;"><h3>Puzzle Game</h3><div class="puzzle-board" id="puzzleBoard"></div></div>
</div>

<script>
// Section Switch
const sections=["prayerSection","ramadanSection","zakatSection","gamesSection","quizSection","memorySection","puzzleSection"];
function hideAll(){sections.forEach(s=>document.getElementById(s).style.display="none");}
document.getElementById("prayerBtn").onclick=()=>{hideAll();document.getElementById("prayerSection").style.display="block";}
document.getElementById("ramadanBtn").onclick=()=>{hideAll();document.getElementById("ramadanSection").style.display="block";}
document.getElementById("zakatBtn").onclick=()=>{hideAll();document.getElementById("zakatSection").style.display="block";}
document.getElementById("gamesBtn").onclick=()=>{hideAll();document.getElementById("gamesSection").style.display="block";}

// Prayer
function convertTo12Hour(time24){let[h,m]=time24.split(":").map(Number);let ampm=h>=12?'PM':'AM';h=h%12;if(h===0)h=12;return `${h}:${m.toString().padStart(2,'0')} ${ampm}`;}
let prayerTimesObj={}, triggered=new Set();
const beepSound=new Audio("https://www.soundjay.com/buttons/beep-07.mp3");
function getPrayerTimes(){
    const country=document.getElementById("prayerCountry").value;
    const city=document.getElementById("prayerCity").value;
    fetch(`https://api.aladhan.com/v1/timingsByCity?city=${city}&country=${country}&method=1`)
    .then(r=>r.json()).then(data=>{
        const t=data.data.timings;
        prayerTimesObj={"Fajr":[t.Fajr,t.Dhuhr],"Dhuhr":[t.Dhuhr,t.Asr],"Asr":[t.Asr,t.Maghrib],"Maghrib":[t.Maghrib,t.Isha],"Isha":[t.Isha,"23:59"]};
        let out=""; for(let p in prayerTimesObj) out+=`${p}: ${convertTo12Hour(prayerTimesObj[p][0])} - ${convertTo12Hour(prayerTimesObj[p][1])}\n`;
        document.getElementById("prayerOutput").value=out;
    }).catch(()=>alert("Invalid Country/City"));
}
function checkAlarms(){
    const now=new Date();
    const hhmm=now.getHours().toString().padStart(2,'0')+":"+now.getMinutes().toString().padStart(2,'0');
    for(let p in prayerTimesObj){
        const [start,end]=prayerTimesObj[p];
        if(hhmm>=start && hhmm<=end && !triggered.has(p)){alert(`Allahu Akbar! Time for ${p}`); beepSound.play(); triggered.add(p);}
    }
}
setInterval(checkAlarms,60000);

// Ramadan
function getRamadanTimes(){
    const country=document.getElementById("ramadanCountry").value;
    const city=document.getElementById("ramadanCity").value;
    fetch(`https://api.aladhan.com/v1/timingsByCity?city=${city}&country=${country}&method=2`)
    .then(r=>r.json()).then(data=>{
        const t=data.data.timings;
        let out=`Sehri: ${convertTo12Hour(t.Imsak)}\nIftar: ${convertTo12Hour(t.Maghrib)}`;
        document.getElementById("ramadanOutput").value=out;
    }).catch(()=>alert("Invalid Country/City"));
}

// Zakat
function calculateZakat(){
    const gold=parseFloat(document.getElementById("goldWeight").value)||0;
    const silver=parseFloat(document.getElementById("silverWeight").value)||0;
    const cash=parseFloat(document.getElementById("cashAmount").value)||0;
    const total=gold*7000 + silver*100 + cash;
    const zakat=total*0.025;
    document.getElementById("zakatOutput").value=`Total Wealth: ${total.toFixed(2)} Tk\nZakat (2.5%): ${zakat.toFixed(2)} Tk`;
}

// Games Sections
function hideGames(){document.getElementById("quizSection").style.display="none";document.getElementById("memorySection").style.display="none";document.getElementById("puzzleSection").style.display="none";}
function showQuiz(){hideGames();document.getElementById("quizSection").style.display="block"; document.getElementById("quizOutput").value="Click Start Quiz";}
function showMemoryGame(){hideGames();document.getElementById("memorySection").style.display="block"; startMemoryGame();}
function showPuzzleGame(){hideGames();document.getElementById("puzzleSection").style.display="block"; startPuzzleGame();}

// Quiz
async function startQuiz(){
    const quizOutput=document.getElementById("quizOutput");
    const quizButtons=document.getElementById("quizButtons"); quizButtons.innerHTML="";
    quizOutput.value="Loading Islamic Quiz...";
    try{
        const res=await fetch("https://opentdb.com/api.php?amount=10&category=17&type=multiple"); // category=17 Religious (Islamic)
        const data=await res.json(); let score=0; let current=0; const questions=data.results;
        function showQuestion(){
            if(current>=questions.length){quizOutput.value+=`\nQuiz Finished! Score: ${score}/${questions.length}`; return;}
            quizOutput.value=`Q${current+1}: ${questions[current].question}`;
            const answers=[questions[current].correct_answer,...questions[current].incorrect_answers].sort(()=>Math.random()-0.5);
            quizButtons.innerHTML="";
            answers.forEach(ans=>{
                const b=document.createElement("button"); b.className="quiz-btn"; b.innerText=ans;
                b.onclick=()=>{if(ans===questions[current].correct_answer) score++; current++; showQuestion();}
                quizButtons.appendChild(b);
            });
        }
        showQuestion();
    }catch{quizOutput.value="Error loading quiz.";}
}

// Memory Game
function startMemoryGame(){
    const board=document.getElementById("memoryBoard"); board.innerHTML="";
    let cards=['🕌','📖','🌙','✋','🕌','📖','🌙','✋'];
    let flipped=[], matched=[];
    cards.sort(()=>0.5-Math.random());
    cards.forEach((c,i)=>{
        const div=document.createElement("div"); div.className="memory-card"; div.innerText="";
        div.dataset.value=c;
        div.onclick=()=>{
            if(flipped.length<2 && !matched.includes(i) && !flipped.includes(i)){
                div.innerText=c; flipped.push(i);
                if(flipped.length===2){
                    const first=board.children[flipped[0]];
                    const second=board.children[flipped[1]];
                    if(first.dataset.value===second.dataset.value){
                        matched.push(flipped[0],flipped[1]); flipped=[];
                        if(matched.length===cards.length) alert("🎉 Memory Game Completed!");
                    } else setTimeout(()=>{first.innerText=""; second.innerText=""; flipped=[];},700);
                }
            }
        };
        board.appendChild(div);
    });
}

// Puzzle Game
function startPuzzleGame(){
    const board=document.getElementById("puzzleBoard"); board.innerHTML="";
    let tiles=[1,2,3,4,5,6,7,8,""];
    tiles.sort(()=>0.5-Math.random());
    tiles.forEach((t,i)=>{
        const div=document.createElement("div"); div.className="puzzle-tile"; div.innerText=t;
        div.onclick=()=>{
            const emptyIndex=tiles.indexOf("");
            if([i-1,i+1,i-3,i+3].includes(emptyIndex)){
                tiles[emptyIndex]=tiles[i]; tiles[i]="";
                tiles.forEach((v,j)=>board.children[j].innerText=v);
                if(tiles.join("")==="12345678") alert("🎉 Puzzle Solved!");
            }
        };
        board.appendChild(div);
    });
}
</script>

</body>
</html>
