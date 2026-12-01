
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>24 jours d'amour ❤️</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:20px;background:#f6eee7;color:#493b37;font-family:Georgia,serif}
main{max-width:650px;margin:auto}
header{text-align:center;background:#902d40;color:white;padding:25px;border-radius:20px}
h1{color:#f5d89d}
nav{display:flex;gap:8px;margin:20px 0}
button{border:0;border-radius:10px;padding:12px;cursor:pointer;background:#92394a;color:white;font-size:15px}
nav button{flex:1}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:20px 0}
.day{aspect-ratio:1;font-size:24px;background:#983d4d}
.day.locked{background:#d6cec4;color:#777}
.day.opened{background:#d6b575;color:#513b2c}
.card{background:#fffaf2;border-radius:20px;padding:20px;margin-top:18px}
#letter{display:none;line-height:1.9;white-space:pre-wrap;text-align:center;padding:20px;background:#fff;border:1px solid #d6b575;border-radius:15px}
#letter.visible{display:block}
footer{text-align:center;color:#8e3546;margin:25px}
.snowflake{
  position:fixed;
  top:-30px;
  color:white;
  font-size:18px;
  pointer-events:none;
  z-index:10;
  animation:fall 8s linear forwards;
}
@keyframes fall{
  to{transform:translateY(110vh) rotate(360deg);opacity:0}
}
.day{
  transition:transform .25s,background .25s;
}
.day:active{
  transform:scale(.88);
}
#letter.visible{
  animation:appear .6s ease;
}
@keyframes appear{
  from{opacity:0;transform:translateY(15px)}
  to{opacity:1;transform:translateY(0)}
}</style>
</head>
<body>
<main>
<header>
<div style="font-size:35px">🎄 ✨ 🎄</div>
<h1>24 jours d'amour</h1>
<p>Un petit mot de Maman, chaque jour ❤️</p>
</header>

<nav>
<button onclick="selectCalendar('son')">Pour mon fils ❤️</button>
<button onclick="selectCalendar('daughter')">Pour ma fille 💕</button>
</nav>

<section class="card">
<h2 id="heading">Mon calendrier de l'Avent</h2>
<p id="intro">Une surprise chaque jour jusqu'à Noël.</p>
<div class="grid" id="grid"></div>
<div id="letter"></div>
</section>
<footer>Avec tout mon amour, Maman ❤️</footer>
</main>

<script>
const messages={
son:[
"Mon grand, tu n'as pas besoin d'être parfait pour que je sois fière de toi. Je t'aime pour la personne que tu es, pas pour tes résultats. Maman ❤️",
"Une erreur ne fait pas de toi quelqu'un qui a échoué. Elle fait de toi quelqu'un qui apprend.",
"Ne mesure jamais ta valeur à tes notes ou tes réussites. Tu es bien plus que tout cela.",
"Tu n'as pas besoin d'être meilleur que les autres. Ton chemin t'appartient.",
"Imagine que ton meilleur ami fasse une erreur. Offre-toi la même bienveillance.",
"Tu as aussi le droit de souffler et de profiter de la vie.",
"J'aimerais que tu puisses voir toutes les belles qualités que tu possèdes.",
"Chaque petit pas compte. Sois fier de tes progrès.",
"Ne laisse pas le regard des autres définir ta valeur.",
"La perfection n'existe pas. Tes imperfections font aussi de toi quelqu'un d'unique.",
"Même lorsque tu doutes, rappelle-toi toutes les ressources que tu portes en toi.",
"Une mauvaise journée ne signifie pas une mauvaise vie.",
"Je vois tes efforts, même ceux dont tu ne parles pas.",
"Tu as le droit de poser tes limites et de dire non.",
"Ne te mets pas la pression en regardant les autres avancer.",
"Tu as le droit de ressentir les choses intensément.",
"Tu mérites autant de respect de ta part que de la part des autres.",
"Le courage, c'est aussi oser essayer.",
"Tu n'as pas besoin d'en faire toujours plus pour mériter ta place.",
"Prends soin de ton corps, de ton esprit et de ton cœur.",
"Même lorsque tu doutes de toi, je continuerai à croire en toi.",
"Construis ta vie avec tes envies et tes rêves.",
"Je suis fière de toi pour la belle personne que tu deviens.",
"Mon grand, tu n'as rien à prouver. Tu es aimé profondément et inconditionnellement. Je serai toujours là pour toi. Maman ❤️"
],
daughter:[
"Ma chérie, tu as le droit de choisir, de décider et de construire ta vie. Fais-toi confiance. Maman ❤️",
"Tu n'as pas besoin d'avoir toujours la bonne réponse. Tu as simplement besoin d'être toi.",
"Personne ne peut être toi. Et c'est justement ce qui fait ta richesse.",
"Apprends à te regarder avec douceur. Aime aussi ce que tu es déjà.",
"Ta vie t'appartient. Écoute-toi.",
"Changer d'avis signifie parfois que tu apprends à mieux te connaître.",
"Ne laisse personne te faire douter de la belle personne que tu es.",
"Tu n'as pas besoin d'être comme les autres. Ta différence est une richesse.",
"Sois aussi douce avec toi-même que tu l'es avec les personnes que tu aimes.",
"Ne cherche pas à être parfaite. Cherche simplement à être heureuse.",
"Tu as le droit de te tromper et de recommencer.",
"Ne laisse pas la peur de décevoir guider tes décisions.",
"Tu mérites d'être aimée sans avoir à changer ta personnalité.",
"Prends le temps de découvrir qui tu es vraiment.",
"Tu n'as pas à comparer ton corps ou ta personnalité à ceux des autres.",
"Apprends à te choisir, sans culpabiliser.",
"Tu peux être forte et avoir besoin d'être rassurée.",
"Ne doute pas de ta valeur lorsque quelqu'un ne sait pas la reconnaître.",
"Tu n'es pas en retard dans ta vie. Chacun avance à son rythme.",
"Je serai toujours là pour t'écouter, même si tes choix sont différents des miens.",
"J'espère qu'un jour tu te regarderas avec autant d'amour que celui que j'ai pour toi.",
"Ne t'oublie jamais en essayant de rendre tout le monde heureux.",
"Je souhaite simplement que tu sois heureuse dans la vie que tu construis.",
"Ma chérie, tu as le droit d'être toi-même. Tu pourras toujours compter sur mon amour. Maman ❤️"
]
};

let current="son";

const today=new Date();
const activeDate=today.getFullYear()===2026 && today.getMonth()===11;
const unlocked=activeDate ? today.getDate() : 0;

// Récupération des cases déjà ouvertes
const saved=JSON.parse(localStorage.getItem("calendrierAmour") || '{"son":[],"daughter":[]}');

const opened={
  son:saved.son || [],
  daughter:saved.daughter || []
};

function saveOpened(){
  localStorage.setItem("calendrierAmour",JSON.stringify(opened));
}

function selectCalendar(person){
 current=person;
 document.getElementById("heading").textContent=
 person==="son"?"Un petit mot pour mon fils ❤️":"Un petit mot pour ma fille 💕";
 document.getElementById("letter").classList.remove("visible");
 draw();
}
function draw(){
 const grid=document.getElementById("grid");
 grid.innerHTML="";
 messages[current].forEach((message,index)=>{
 const n=index+1;
 const button=document.createElement("button");
 button.className="day";
 if(n>unlocked){
 button.classList.add("locked");
 button.textContent="🔒";
 button.disabled=true;
 }else{
 button.textContent=opened[current].includes(n)?"❤️ "+n:"🎁 "+n;
 button.classList.toggle("opened",opened[current].includes(n));
 button.onclick=()=>openMessage(n);
 }
 grid.appendChild(button);
 });
}
function openMessage(n){
 if(!opened[current].includes(n)){
  opened[current].push(n);
  saveOpened();
}
 const letter=document.getElementById("letter");
 letter.textContent="💌\n\n"+messages[current][n-1]+"\n\nAvec tout mon amour,\nMaman ❤️";
 letter.classList.add("visible");
 draw();
}
function snow(){
  const s=document.createElement("div");
  s.className="snowflake";
  s.textContent="❄";
  s.style.left=Math.random()*100+"vw";
  s.style.animationDuration=(5+Math.random()*5)+"s";
  document.body.appendChild(s);
  setTimeout(()=>s.remove(),10000);
}
setInterval(snow,500);  selectCalendar("son");
</script>
</body>
</html>
