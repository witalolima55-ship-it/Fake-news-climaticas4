# Fake-news-climaticas4
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Feira de Ciências – Fake News Climáticas</title>
<style>
/* ======================================== */
/* ========== RESET BÁSICO ================ */
/* ======================================== */
*{margin:0;padding:0;box-sizing:border-box;font-family:system-ui, Arial, sans-serif;}
body{background:#0b1020;color:#e8f1ff;text-align:center;overflow-x:hidden;position:relative;}
header,section,footer{position:relative;}

/* ======================================== */
/* ========== PARTICULAS NO FUNDO ========= */
/* ======================================== */
body::before{
  content:"";position:fixed;top:0;left:0;width:100%;height:100%;
  background:
    radial-gradient(circle, rgba(255,255,255,.15) 1px, transparent 1px),
    radial-gradient(circle, rgba(124,241,200,.12) 1px, transparent 1px),
    radial-gradient(circle, rgba(124,200,241,.1) 1px, transparent 1px);
  background-size: 50px 50px, 30px 30px, 70px 70px;
  pointer-events:none;animation: moveParticles 30s linear infinite;z-index:-1;
}
@keyframes moveParticles{
  0%{background-position:0 0,0 0,0 0;}
  100%{background-position:800px 800px,600px 600px,1000px 1000px;}
}

/* ======================================== */
/* ========== CARD PRINCIPAL =============== */
/* ======================================== */
.card{
  width:min(920px,92vw);
  background:linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,.01));
  border:1px solid rgba(255,255,255,.12);
  box-shadow:0 20px 60px rgba(0,0,0,.45);
  border-radius:28px;
  padding:28px 26px 22px;
  margin:20px auto;
  animation: floatCard 4s ease-in-out infinite alternate;
}
@keyframes floatCard{0%{transform:translateY(0px);}50%{transform:translateY(-10px) rotateX(2deg);}100%{transform:translateY(0px);}}

.badge{
  display:inline-flex;gap:.5rem;align-items:center;font-weight:700;
  background:rgba(124,241,200,.12);color:#7cf1c8;
  border:1px solid rgba(124,241,200,.35);padding:.35rem .7rem;border-radius:999px;font-size:.88rem;
  animation:pulseBadge 2s infinite alternate;
}
.badge .dot{width:.6rem;height:.6rem;border-radius:50%;background:#7cf1c8;box-shadow:0 0 18px #7cf1c8;}
@keyframes pulseBadge{0%{transform:scale(1);}50%{transform:scale(1.2);}100%{transform:scale(1);}}

/* ======================================== */
/* ========== TITULO ====================== */
/* ======================================== */
.title{
  margin:14px 0 4px;line-height:1.1;font-weight:900;
  font-size:clamp(32px,6.2vw,68px);
  display:flex;flex-wrap:wrap;gap:.35rem .6rem;align-items:baseline;
  animation: glowTitle 3s ease-in-out infinite alternate;
}
.title .glitch{
  text-shadow:-2px 0 #76a7ff,2px 0 #ff6b6b;
  animation: glitch 2.1s infinite ease-in-out alternate, shake 1.5s infinite;
}
@keyframes glitch{0%{transform:translate(0,0) skew(0deg);}50%{transform:translate(.5px,-.5px) skew(.4deg);}100%{transform:translate(-.5px,.5px) skew(-.4deg);}}
@keyframes shake{0%{transform:translate(0,0);}25%{transform:translate(1px,-1px);}50%{transform:translate(-1px,1px);}75%{transform:translate(1px,1px);}100%{transform:translate(0,0);}}
@keyframes glowTitle{0%{text-shadow:0 0 5px #7cf1c8;}50%{text-shadow:0 0 20px #76a7ff,0 0 15px #ff6b6b;}100%{text-shadow:0 0 5px #7cf1c8;}}

.subtitle{font-size:clamp(14px,2.4vw,18px);opacity:.9;margin-top:8px;animation: fadeIn 2s ease-in forwards;}
@keyframes fadeIn{from{opacity:0;transform:translateY(20px);}to{opacity:1;transform:translateY(0);}}

.row{display:flex;gap:14px;margin-top:18px;justify-content:center;flex-wrap:wrap;}
button{border:none;background:rgba(255,255,255,.06);color:#e8f1ff;cursor:pointer;padding:12px 16px;border-radius:14px;font-weight:700;border:1px solid rgba(255,255,255,.14);transition:all .4s ease-in-out;animation:pulseButton 3s infinite alternate;}
button:hover{background:rgba(255,255,255,.12);transform:scale(1.05) rotate(-1deg);}
@keyframes pulseButton{0%{transform:scale(1);}50%{transform:scale(1.08);}100%{transform:scale(1);}}

/* ======================================== */
/* ========== CARDS EXPLICATIVOS ========== */
/* ======================================== */
.cards{display:flex;justify-content:center;gap:20px;margin:40px;flex-wrap:wrap;}
.flip-card{background:transparent;width:220px;height:160px;perspective:1000px;animation:floatFlip 6s ease-in-out infinite alternate;}
@keyframes floatFlip{0%{transform:translateY(0) rotateZ(0);}50%{transform:translateY(-8px) rotateZ(3deg);}100%{transform:translateY(0) rotateZ(0);}}

.flip-inner{position:relative;width:100%;height:100%;text-align:center;transition:transform 0.6s;transform-style:preserve-3d;cursor:pointer;}
.flip-card:hover .flip-inner{transform:rotateY(180deg);}

.flip-front,.flip-back{position:absolute;width:100%;height:100%;backface-visibility:hidden;display:flex;align-items:center;justify-content:center;padding:15px;border-radius:12px;animation:glowCard 4s infinite alternate;}
.flip-front{background:#121833;border:1px solid #7cf1c8;}
.flip-back{background:#ff6b6b;color:white;transform:rotateY(180deg);}
@keyframes glowCard{0%{box-shadow:0 0 5px rgba(124,241,200,.5);}50%{box-shadow:0 0 20px rgba(124,241,200,.9);}100%{box-shadow:0 0 5px rgba(124,241,200,.5);}}

/* ======================================== */
/* ========== QUIZ ======================== */
/* ======================================== */
.quiz{background:#121833;padding:20px;margin:40px auto;border-radius:14px;max-width:500px;animation:floatQuiz 5s ease-in-out infinite alternate;}
@keyframes floatQuiz{0%{transform:translateY(0);}50%{transform:translateY(-6px);}100%{transform:translateY(0);}}

.quiz button{margin-top:10px;padding:10px 15px;border-radius:8px;border:none;cursor:pointer;transition:all .4s ease;}
.correct{background:#7cf1c8;color:#000;animation:correctFlash 1s ease-in-out;}
.incorrect{background:#ff6b6b;color:#fff;animation:incorrectFlash 1s ease-in-out;}
@keyframes correctFlash{0%{background:#000;}50%{background:#7cf1c8;}100%{background:#000;}}
@keyframes incorrectFlash{0%{background:#000;}50%{background:#ff6b6b;}100%{background:#000;}}

/* ======================================== */
/* ========== TIMELINE ==================== */
/* ======================================== */
.timeline{margin:40px auto;max-width:600px;text-align:left;animation:fadeTimeline 3s ease forwards;}
@keyframes fadeTimeline{0%{opacity:0;transform:translateX(-20px);}100%{opacity:1;transform:translateX(0);}}
.timeline li{margin:10px 0;background:rgba(255,255,255,0.1);padding:10px;border-radius:8px;animation:pulseTimeline 4s infinite alternate;}
@keyframes pulseTimeline{0%{transform:scale(1);}50%{transform:scale(1.02);}100%{transform:scale(1);}}

/* ======================================== */
/* ========== RODAPÉ ===================== */
/* ======================================== */
footer{margin-top:50px;padding:15px;background:#121833;font-size:14px;animation:floatFooter 6s ease-in-out infinite alternate;}
@keyframes floatFooter{0%{transform:translateY(0);}50%{transform:translateY(-5px);}100%{transform:translateY(0);}}

/* ================= EXTRA ANIMAÇÕES DECORATIVAS ================= */
.card::after, .flip-card::after, footer::after, .quiz::after {
  content:"";position:absolute;width:8px;height:8px;background:#7cf1c8;border-radius:50%;animation:bounceParticle 4s infinite alternate;}
@keyframes bounceParticle{0%{transform:translate(0,0);}50%{transform:translate(5px,-5px);}100%{transform:translate(0,0);}}
</style>
</head>
<body>
<header>
  <main class="card">
    <span class="badge"><span class="dot"></span> Feira de Ciências 2025</span>
    <h1 class="title">
      <span class="chunk glitch">Fake News</span>
      <span class="chunk">Climáticas 🌎🔎🧪</span>
    </h1>
    <p class="subtitle">Clique nos botões para interagir!</p>
    <div class="row">
      <button id="btnTrocar">Trocar título</button>
      <button id="btnCopiar">Copiar título</button>
    </div>
  </main>
</header>

<section class="cards">
  <div class="flip-card">
    <div class="flip-inner">
      <div class="flip-front">❓ O que são Fake News Climáticas?</div>
      <div class="flip-back">São informações falsas ou distorcidas sobre mudanças climáticas.</div>
    </div>
  </div>
  <div class="flip-card">
    <div class="flip-inner">
      <div class="flip-front">🔥 Exemplo de Fake</div>
      <div class="flip-back">“O aquecimento global é invenção da mídia.” → Isso é falso.</div>
    </div>
  </div>
</section>

<section class="quiz">
  <h2>🎯 Teste seu conhecimento</h2>
  <div id="quiz-container"></div>
  <button id="quiz-reset">Reiniciar Quiz</button>
</section>

<section class="timeline">
  <h2>📅 Linha do Tempo Climática</h2>
  <ul>
    <li><b>1988:</b> ONU cria o IPCC.</li>
    <li><b>2005:</b> Furacão Katrina debate aquecimento global.</li>
    <li><b>2015:</b> Acordo de Paris assinado.</li>
    <li><b>2023:</b> Ano mais quente registrado.</li>
  </ul>
</section>

<footer>🌎 Feito para a Feira de Ciências 2025 | Tema: Fake News Climáticas 🚫🔥❄️</footer>

<script>
// ===== TÍTULO INTERATIVO =====
const ideias=["Clima ou Caô?","Fato ou Fatoide?","Boato Congelado vs Dado Quente"];
const elTitle=document.querySelector(".title .chunk");
let idx=0;

document.getElementById("btnTrocar").addEventListener("click",()=>{
  idx=(idx+1)%ideias.length;
  elTitle.textContent=ideias[idx];
});
document.getElementById("btnCopiar").addEventListener("click",()=>{
  navigator.clipboard.writeText(elTitle.textContent+" Climáticas 🌎🔎🧪");
  alert("Título copiado!");
});

// ===== QUIZ =====
const perguntas=[
  {q:"O aquecimento global é uma invenção?",a:false},
  {q:"O CO₂ é um dos gases responsáveis pelas mudanças climáticas?",a:true},
  {q:"Nevar em um país significa que não existe aquecimento global?",a:false}
];
const quizContainer=document.getElementById("quiz-container");
function carregarQuiz(){quizContainer.innerHTML="";perguntas.forEach((p,i)=>{const div=document.createElement("div");div.innerHTML=`<p>${p.q}</p><button onclick="responder(${i},true)">Verdadeiro</button><button onclick="responder(${i},false)">Falso</button>`;quizContainer.appendChild(div);});}
function responder(i,resposta){const botoes=quizContainer.children[i].querySelectorAll("button");botoes.forEach(btn=>btn.disabled=true);if(resposta===perguntas[i].a){botoes[resposta?0:1].classList.add("correct");}else{botoes[resposta?0:1].classList.add("incorrect");}}
document.getElementById("quiz-reset").addEventListener("click",carregarQuiz);
carregarQuiz();
</script>
</body>
</html>
