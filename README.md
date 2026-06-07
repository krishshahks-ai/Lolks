<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>💖 Personality Quiz</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<script src="https://cdn.emailjs.com/dist/email.min.js"></script>

<script>
(function(){
emailjs.init("YOUR_PUBLIC_KEY"); // 🔴 replace this
})();
</script>

<style>
body{
margin:0;
font-family:Poppins;
background:linear-gradient(135deg,#ffb6c1,#ffd6e7,#ffe9f0);
display:flex;
justify-content:center;
align-items:center;
min-height:100vh;
overflow:hidden;
}

.hearts span{
position:absolute;
font-size:20px;
animation:float 8s linear infinite;
}

@keyframes float{
0%{transform:translateY(100vh);opacity:0;}
50%{opacity:1;}
100%{transform:translateY(-100px);opacity:0;}
}

.container{
width:90%;
max-width:500px;
background:rgba(255,255,255,0.3);
backdrop-filter:blur(15px);
padding:25px;
border-radius:25px;
text-align:center;
box-shadow:0 10px 30px rgba(0,0,0,0.2);
}

h1{color:white;}

.progress{
height:10px;
background:rgba(255,255,255,0.5);
border-radius:10px;
margin-bottom:20px;
overflow:hidden;
}

.progress-fill{
height:100%;
width:20%;
background:white;
transition:0.3s;
}

.question{display:none;}
.question.active{display:block;}

button{
width:100%;
padding:12px;
margin:8px 0;
border:none;
border-radius:12px;
font-size:16px;
background:white;
cursor:pointer;
}

.result{display:none;color:white;}

.restart{
margin-top:15px;
background:#ff5c8a;
color:white;
}
</style>
</head>

<body>

<div class="hearts">
<span style="left:10%">💖</span>
<span style="left:30%">💕</span>
<span style="left:50%">💗</span>
<span style="left:70%">💖</span>
<span style="left:90%">💕</span>
</div>

<div class="container">

<h1>✨ Personality Quiz ✨</h1>

<div class="progress">
<div class="progress-fill" id="progress"></div>
</div>

<div id="quiz">

<div class="question active">
<h3>Pick one</h3>
<button onclick="select('q1','stitch')">💙 Stitch</button>
<button onclick="select('q1','kuromi')">💜 Kuromi</button>
<button onclick="select('q1','kitty')">🩷 Hello Kitty</button>
<button onclick="select('q1','doraemon')">💛 Doraemon</button>
</div>

<div class="question">
<h3>Weekend vibe?</h3>
<button onclick="select('q2','stitch')">Adventure</button>
<button onclick="select('q2','kuromi')">Shopping</button>
<button onclick="select('q2','kitty')">Relax</button>
<button onclick="select('q2','doraemon')">Family time</button>
</div>

<div class="question">
<h3>Color?</h3>
<button onclick="select('q3','stitch')">Blue</button>
<button onclick="select('q3','kuromi')">Purple</button>
<button onclick="select('q3','kitty')">Pink</button>
<button onclick="select('q3','doraemon')">Yellow</button>
</div>

<div class="question">
<h3>Personality?</h3>
<button onclick="select('q4','stitch')">Fun</button>
<button onclick="select('q4','kuromi')">Bold</button>
<button onclick="select('q4','kitty')">Kind</button>
<button onclick="select('q4','doraemon')">Loyal</button>
</div>

<div class="question">
<h3>Gift?</h3>
<button onclick="select('q5','stitch')">Fun item</button>
<button onclick="select('q5','kuromi')">Stylish</button>
<button onclick="select('q5','kitty')">Cute plush</button>
<button onclick="select('q5','doraemon')">Useful gift</button>
</div>

</div>

<div class="result" id="result">
<h2 id="title"></h2>
<p id="text"></p>
<button class="restart" onclick="location.reload()">Restart</button>
</div>

</div>

<script>
let current = 0;

let scores = {stitch:0, kuromi:0, kitty:0, doraemon:0};
let answers = {};

const questions = document.querySelectorAll(".question");

function select(q, val){

answers[q] = val;
scores[val]++;

questions[current].classList.remove("active");
current++;

if(current < questions.length){
document.getElementById("progress").style.width = ((current+1)/questions.length)*100 + "%";
questions[current].classList.add("active");
}else{
document.getElementById("progress").style.width = "100%";
showResult();
}
}

function showResult(){

document.getElementById("quiz").style.display="none";
document.getElementById("result").style.display="block";

let winner = Object.keys(scores).reduce((a,b)=>scores[a]>scores[b]?a:b);

const resultText = {
stitch:["💙 Stitch","You are fun and adventurous!"],
kuromi:["💜 Kuromi","You are bold and stylish!"],
kitty:["🩷 Hello Kitty","You are sweet and caring!"],
doraemon:["💛 Doraemon","You are loyal and kind!"]
};

document.getElementById("title").innerText = resultText[winner][0];
document.getElementById("text").innerText = resultText[winner][1];

sendEmail(winner);
}

function sendEmail(result){

emailjs.send(
"YOUR_SERVICE_ID",
"YOUR_TEMPLATE_ID",
{
q1: answers.q1,
q2: answers.q2,
q3: answers.q3,
q4: answers.q4,
q5: answers.q5,
result: result
}
);

}
</script>

</body>
</html>
