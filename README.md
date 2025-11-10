<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>🌲 Noche de Adivinanzas  — Bosque</title>

  <!-- Fuentes / librerías -->
  <link href="https://fonts.googleapis.com/css2?family=Comfortaa:wght@400;700&display=swap" rel="stylesheet">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/howler/2.2.3/howler.min.js"></script>

  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- INTRO -->
  <div id="intro-screen">
    <div id="intro-layer">
      <div class="door left-door"></div>
      <div class="door right-door"></div>

      <div id="center-glow"></div>
      <canvas id="intro-particles"></canvas>

      <div class="intro-text">
        <h1>🌿 Bienvenida al bosque nocturno</h1>
        <p>Abre la puerta... una dimensión mágica espera.</p>
      </div>
    </div>
  </div>

  <!-- Fondo -->
  <div id="forest-bg"></div>

  <!-- UI -->
  <div id="ui" class="hidden">
    <header class="topbar">

      <h2 class="brand">🌲 Adivinanzas  </h2>
      <h2 "-br"></h2>
      <div class="controls">
        <button id="btn-music" class="btn">🎵 Música</button>
        <button id="btn-voice" class="btn">🔊 Voz</button>
        <button id="btn-theme" class="btn">🌗 Tema</button>
      </div>
      <div class="score">Puntos: <span id="score">0</span></div>
    </header>

    <main id="game" class="game-hidden">

      <section id="riddle-area">
        <div class="card" id="riddle-card">
          <div class="card-inner">
            <div class="card-front">
              <p id="riddle-text">Cargando adivinanza...</p>
            </div>
            <div class="card-back">
              <p id="riddle-answer"></p>
            </div>
          </div>
        </div>
      </section>

      <!-- ✅ CONTENEDOR NUEVO PARA LAS OPCIONES -->
      <div id="choices-box" class="hidden choices-box"></div>

      <section id="controls">
        <button id="reveal" class="btn">🔁 Revelar</button>
        <button id="next" class="btn">➡ Siguiente</button>
        <button id="auto" class="btn">▶ Auto-lectura</button>

        <!-- ✅ NUEVO BOTÓN -->
        <button id="choices-btn" class="btn">🧩 Opciones</button>
      </section>

    </main>
  </div>

  <!-- Pantalla final -->
  <div id="final-screen" class="hidden">
    <div id="final-card">
      <canvas id="magic-portal"></canvas>
      <h1>✨ Fin de las Adivinanzas 🌟</h1>
      <p>¡Gracias por jugar!</p>
      <h2 id="final-score">Tu puntaje final: 0 puntos</h2>
      <button id="restart" class="btn">🔁 Reiniciar</button>
    </div>
  </div>

  <script src="script.js"></script>
</body>
</html>

/* ===============================
   Recursos de audio
=============================== */
const ambient = new Howl({ src: ['https://cdn.pixabay.com/audio/2023/03/19/audio_8a6392b2fa.mp3'], loop:true, volume:0.35 });
const doorSound = new Howl({ src: ['https://cdn.pixabay.com/download/audio/2023/06/09/audio_3a6cf3e0f0.mp3'], volume:0.6 });
const burstSound = new Howl({ src: ['https://cdn.pixabay.com/download/audio/2022/03/15/audio_49a7e0e70d.mp3'], volume:0.5 });
const revealSfx = new Howl({ src: ['https://cdn.pixabay.com/download/audio/2022/03/28/audio_08d146a4b5.mp3'], volume:0.7 });

/* ===============================
   Partículas intro
=============================== */
const introCanvas = document.getElementById('intro-particles');
const introCtx = introCanvas.getContext('2d');

function resizeIntroCanvas(){
  introCanvas.width = window.innerWidth;
  introCanvas.height = window.innerHeight;
}
resizeIntroCanvas();
window.addEventListener('resize', resizeIntroCanvas);

let burstParticles = [];

function spawnBurst(x, y, amount=120){
  for(let i=0;i<amount;i++){
    const angle = Math.random()*Math.PI*2;
    const speed = 2+Math.random()*6;
    burstParticles.push({
      x, y,
      vx: Math.cos(angle)*speed,
      vy: Math.sin(angle)*speed,
      life: 60 + Math.random()*60,
      size: 2 + Math.random()*3,
      hue: 110 + Math.random()*60
    });
  }
  burstSound.play();
}

function updateBurst(){
  introCtx.clearRect(0,0,introCanvas.width,introCanvas.height);
  for(let i = burstParticles.length-1;i>=0;i--){
    const p = burstParticles[i];
    p.x += p.vx;
    p.y += p.vy;
    p.vx *= 0.98; 
    p.vy *= 0.98;
    p.life--;

    introCtx.beginPath();
    introCtx.fillStyle = `hsla(${p.hue},75%,60%,${p.life/120})`;
    introCtx.arc(p.x, p.y, p.size, 0, Math.PI*2);
    introCtx.fill();

    if(p.life <= 0) burstParticles.splice(i,1);
  }
  requestAnimationFrame(updateBurst);
}
updateBurst();

/* ===============================
   Intro Puertas
=============================== */
const leftDoor = document.querySelector('.left-door');
const rightDoor = document.querySelector('.right-door');
const centerGlow = document.getElementById('center-glow');
const introScreen = document.getElementById('intro-screen');
const ui = document.getElementById('ui');

function openDoorsWithBurst(){

  gsap.to(centerGlow, {opacity:1, scale:1, duration:0.6});

  doorSound.play();

  gsap.to(leftDoor, {x:'-100%', duration:1.8});
  gsap.to(rightDoor, {x:'100%', duration:1.8});

  setTimeout(()=> {
    spawnBurst(window.innerWidth/2, window.innerHeight/2, 200);
    burstSound.play();

    gsap.to(introScreen, {
      opacity:0,
      duration:1.2,
      delay:0.6,
      onComplete: () => {

        introScreen.style.display = 'none';
        ui.classList.remove('hidden');

        document.getElementById('game').classList.remove('game-hidden');
        startGame(); // ✅ ahora el juego inicia aquí

        ambient.play();
      }
    });
  }, 1200);
}

window.addEventListener('load', ()=>{
  setTimeout(openDoorsWithBurst, 2400);
});

/* ===============================
   Fondo Three.js
=============================== */
let scene, camera, renderer, fireflies;

function initForestScene(){
  scene = new THREE.Scene();
  camera = new THREE.PerspectiveCamera(60, window.innerWidth/window.innerHeight, 0.1, 1000);
  camera.position.z = 8;

  renderer = new THREE.WebGLRenderer({ alpha:true, antialias:true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  document.getElementById('forest-bg').appendChild(renderer.domElement);

  const fireCount = 900;
  const positions = new Float32Array(fireCount*3);
  const sizes = new Float32Array(fireCount);

  for(let i=0;i<fireCount;i++){
    positions[i*3] = (Math.random()-0.5)*60;
    positions[i*3+1] = (Math.random()-0.5)*30;
    positions[i*3+2] = (Math.random()-0.5)*40;
    sizes[i] = Math.random()*0.6 + 0.05;
  }

  const geometry = new THREE.BufferGeometry();
  geometry.setAttribute('position', new THREE.BufferAttribute(positions,3));
  geometry.setAttribute('size', new THREE.BufferAttribute(sizes,1));

  const material = new THREE.ShaderMaterial({
    transparent:true,
    depthWrite:false,
    uniforms:{uTime:{value:0}},
    vertexShader:`
      attribute float size;
      uniform float uTime;
      varying float vAlpha;
      void main(){
        vAlpha = 0.6 + 0.4*sin(uTime + position.x*0.1);
        vec4 mvPosition = modelViewMatrix * vec4(position,1.0);
        gl_PointSize = size * (300.0 / -mvPosition.z);
        gl_Position = projectionMatrix * mvPosition;
      }
    `,
    fragmentShader:`
      varying float vAlpha;
      void main(){
        float d = length(gl_PointCoord - vec2(0.5));
        float a = smoothstep(0.5,0.0,d);
        gl_FragColor = vec4(0.9,1.0,0.6,a*vAlpha);
      }
    `
  });

  fireflies = new THREE.Points(geometry, material);
  scene.add(fireflies);

  window.addEventListener('resize', ()=>{
    camera.aspect = window.innerWidth/window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  });
}

function renderForest(time){
  requestAnimationFrame(renderForest);
  if(fireflies) fireflies.material.uniforms.uTime.value = time*0.001;
  renderer.render(scene,camera);
}

initForestScene();
renderForest(0);

/* ===============================
 ✅ CARGAR AUTOMÁTICAMENTE script2.js
=============================== */
function startGame(){
  let extra = document.createElement("script");
  extra.src = "script2.js";
  document.body.appendChild(extra);
}

/* ===============================
   ✅ SISTEMA DE MODOS (niños / normal / difícil)
=============================== */

let currentMode = prompt(
  "Elige un modo de juego:\n\n⚪ niños\n⚪ normal\n⚪ difícil"
);

if (!currentMode) {
  alert("Juego cancelado.");
  throw new Error("Juego cancelado por el usuario.");
}

// normalizar acentos / espacios
currentMode = currentMode.toLowerCase().trim().normalize("NFD").replace(/[\u0300-\u036f]/g,"");

if (currentMode !== "niños" && currentMode !== "ninos" &&
    currentMode !== "normal" && currentMode !== "dificil") {

  alert("Modo inválido. El juego se canceló.");
  throw new Error("Modo inválido");
}

if (currentMode === "ninos") currentMode = "niños";
if (currentMode === "dificil") currentMode = "difícil";


/* ===============================
   ✅ Adivinanzas por modo
=============================== */

const riddlesKids = [
  { q:"Blanca por dentro, verde por fuera...", a:"La pera" },
  { q:"Vuelo de noche, duermo en el día...", a:"El murciélago" },
  { q:"Agua pasa por mi casa...", a:"El aguacate" },
  { q:"Tiene dientes y no come...", a:"El peine" },
  { q:"Oro parece, plata no es...", a:"El plátano" },
  { q:"Cae al suelo y no se rompe...", a:"La lluvia" },
  { q:"Es redonda como el queso, y alumbra el universo...", a:"La luna" },
  { q:"Va por el agua y no se moja...", a:"La sombra" },
  { q:"Tiene patas y no camina...", a:"La mesa" },
  { q:"Sube llena y baja vacía...", a:"La cuchara" },
];

const riddlesNormal = [
  { q:"Alta como un pino, pesa menos que un comino...", a:"El humo" },
  { q:"No es cama ni es león, y desaparece en un rincón...", a:"El camaleón" },
  { q:"Blanca soy y de leche me hicieron...", a:"La manteca" },
  { q:"¿Qué es algo que se moja mientras seca?", a:"La toalla" }
];

const riddlesHard = [
  { q:"Me ves en el agua, pero nunca me mojo...", a:"El reflejo" },
  { q:"Vuelo sin alas, lloro sin ojos...", a:"Las nubes" },
  { q:"Tengo ciudades pero no casas, montañas pero no árboles, agua pero no peces...", a:"El mapa" }
];


/* ===============================
   ✅ PARTE 2 — AÑADIR +100 ADIVINANZAS
=============================== */

riddlesKids.push(
  { q:"Tiene agujas pero no cose.", a:"El reloj" },
  { q:"Tengo cabeza pero no cuerpo.", a:"El ajo" },
  { q:"Tiene hojas pero no es árbol.", a:"El libro" },
  { q:"Pasa por el agua y no se moja.", a:"La sombra" },
  { q:"Lava sin agua, seca sin sol.", a:"El viento" },
  { q:"Siempre sube y nunca baja.", a:"La edad" },
  { q:"Tiene llave pero no cerradura.", a:"El piano" },
  { q:"Dos en uno y en el agua hago camino.", a:"Las tijeras" },
  { q:"Tiene corona pero no es rey.", a:"La naranja" },
  { q:"Si me nombras, desaparezco.", a:"El silencio" }
);

riddlesNormal.push(
  { q:"Tiene llaves pero no puertas.", a:"El piano" },
  { q:"Va por el agua sin mojarse.", a:"La sombra" },
  { q:"Siempre corre pero nunca llega.", a:"El reloj" },
  { q:"Entra blanco y sale negro.", a:"La pizarra" },
  { q:"Es tuyo pero lo usan más los demás.", a:"Tu nombre" },
  { q:"Viajo por el mundo sin moverme.", a:"El mapa" },
  { q:"Tiene dientes y no come.", a:"La sierra" },
  { q:"Si lo nombras, se rompe.", a:"El silencio" },
  { q:"Mientras más me quitas, más grande soy.", a:"Un agujero" },
  { q:"Tiene manos y no aplaude.", a:"El reloj" }
);

riddlesHard.push(
  { q:"Tiene raíces que nadie ve y crece sin hojas.", a:"La montaña" },
  { q:"No tengo boca y puedo gritar.", a:"La sirena" },
  { q:"Camina sin mover las piernas.", a:"El camino" },
  { q:"Tiene principio y fin, pero no corazón.", a:"La historia" },
  { q:"Entre más me doy, menos tengo.", a:"El secreto" },
  { q:"Puede romperse sin tocarla.", a:"La promesa" },
  { q:"Siempre va en la cama pero no duerme.", a:"El río" },
  { q:"Nace en invierno y muere en verano.", a:"La escarcha" },
  { q:"Mientras más me das, más te pertenece.", a:"La confianza" },
  { q:"No se ve, no se toca, pero arruina hogares.", a:"La envidia" }
);


/* ===============================
   ✅ UNIR ADIVINANZAS SEGÚN MODO
=============================== */
let riddles = [];

if (currentMode === "niños") riddles = [...riddlesKids];
if (currentMode === "normal") riddles = [...riddlesNormal];
if (currentMode === "difícil") riddles = [...riddlesHard];


/* ===============================
   ✅ VARIABLES DEL JUEGO
=============================== */
let idx = 0;
let score = 0;
let startTime = 0;

const riddleTextEl = document.getElementById('riddle-text');
const riddleAnswerEl = document.getElementById('riddle-answer');
const cardEl = document.getElementById('riddle-card');
const scoreEl = document.getElementById('score');
const finalScreen = document.getElementById('final-screen');


/* ===============================
   ✅ BANCO GLOBAL DE DISTRACCIONES
=============================== */
const wrongPoolGlobal = [
  "El sol","La noche","La nube","El río","La pelota","El tigre","La silla",
  "La luna","El pan","La hoja","El árbol","El fuego","La lluvia","El viento",
  "El reloj","El piano","La taza","La mesa","La puerta","El gato",
  "El perro","La casa","La cama","La estrella","La roca","La llave",
  "El libro","La ventana","La cuchara","La flor","La cebolla","El hielo",
  "La montaña","El lago","La cueva","El espejo","La semilla","La uva",
  "La manzana","La naranja","El plátano","El zapato","La espada","El castillo",
  "El rey","La reina","El príncipe","La princesa","El robot","El fantasma",
  "La bicicleta","El barco","La lámpara","El juguete","El tren","La moto"
];


/* ===============================
   ✅ GENERADOR DE OPCIONES
=============================== */

const choicesBox = document.getElementById("choices-box");
const choicesBtn = document.getElementById("choices-btn");

choicesBtn.onclick = () => {
  choicesBox.classList.toggle("hidden");
};

function generateChoices(){
  const correct = riddles[idx].a;

  let wrong = [];
  const pool = [...wrongPoolGlobal];

  while(wrong.length < 2 && pool.length){
    const pickIndex = Math.floor(Math.random()*pool.length);
    const pick = pool.splice(pickIndex,1)[0];
    if(pick !== correct && !wrong.includes(pick)) wrong.push(pick);
  }

  if(wrong.length < 2){
    for(let r of riddles){
      if(wrong.length >= 2) break;
      if(r.a !== correct) wrong.push(r.a);
    }
  }

  const options = [correct,...wrong].sort(() => Math.random() - 0.5);

  choicesBox.innerHTML = "";

  options.forEach(opt => {
    const div = document.createElement("div");
    div.className = "choice-option";
    div.textContent = opt;

    div.onclick = () => {

      if(opt === correct){
        div.classList.add("choice-correct");
        cardEl.classList.add("flipped");
        revealSfx.play();

        let pts = currentMode === "niños" ? 5 :
                  currentMode === "normal" ? 10 : 15;

        score += pts;
        scoreEl.textContent = score;

        setTimeout(()=> choicesBox.classList.add("hidden"), 700);

      } else {
        div.classList.add("choice-wrong");

        setTimeout(()=>{
          [...choicesBox.children].forEach(c=>{
            if(c.textContent === correct) c.classList.add("choice-correct");
          });
        }, 600);
      }
    };

    choicesBox.appendChild(div);
  });
}


/* ===============================
   ✅ MOSTRAR ADIVINANZA
=============================== */
function showRiddle(){
  if(idx >= riddles.length){
    finalScreen.classList.remove("hidden");
    document.getElementById("game").classList.add("game-hidden");
    document.getElementById("final-score").textContent = `Tu puntaje final: ${score}`;
    return;
  }

  cardEl.classList.remove("flipped");
  riddleTextEl.textContent = riddles[idx].q;
  riddleAnswerEl.textContent = riddles[idx].a;

  generateChoices();
}


/* ===============================
   ✅ BOTONES DE CONTROL
=============================== */

document.getElementById("reveal").onclick = () => {
  if (cardEl.classList.contains("flipped")) return;
  cardEl.classList.add("flipped");
  revealSfx.play();
};

document.getElementById("next").onclick = () => {
  idx++;
  showRiddle();
};


/* ===============================
   ✅ VOZ
=============================== */
function speakText(text){
  return new Promise(res=>{
    if(!("speechSynthesis" in window)) return res();
    let u = new SpeechSynthesisUtterance(text);
    u.lang = "es-ES";
    let voices = speechSynthesis.getVoices();
    let spanish = voices.find(v=>v.lang.startsWith("es"));
    if(spanish) u.voice = spanish;
    u.onend = res;
    speechSynthesis.speak(u);
  });
}

document.getElementById("btn-voice").onclick = () => {
  speakText(riddles[idx].q);
};


/* ===============================
   ✅ AUTO-LECTURA
=============================== */
document.getElementById("auto").onclick = async () => {

  for(let i=idx;i<riddles.length;i++){
    idx=i;
    showRiddle();
    await speakText(riddles[i].q);
    cardEl.classList.add("flipped");
    await new Promise(r=>setTimeout(r,900));
    await speakText("La respuesta es " + riddles[i].a);
    await new Promise(r=>setTimeout(r,700));
  }

  idx = riddles.length;
  showRiddle();
};


/* ===============================
   ✅ BOTONES EXTRA
=============================== */

document.getElementById("btn-music").onclick = () => {
  ambient.playing() ? ambient.pause() : ambient.play();
};

document.getElementById("btn-theme").onclick = () => {
  document.body.classList.toggle("light-mode");
};

document.getElementById("restart").onclick = () => {
  idx = 0;
  score = 0;
  scoreEl.textContent = score;
  finalScreen.classList.add("hidden");
  document.getElementById("game").classList.remove("game-hidden");
  showRiddle();
};


/* ===============================
   ✅ INICIAR PRIMERA ADIVINANZA
=============================== */
scoreEl.textContent = score;
showRiddle();

:root{
  --accent-1: #8de68d;
  --accent-2: #59c98a;
  --bg-dark: linear-gradient(180deg,#051b10,#00110b);
  --glass: rgba(255,255,255,0.06);
  --glass-strong: rgba(255,255,255,0.12);
}

*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;width:100%;overflow:hidden;font-family:'Comfortaa',cursive;background:var(--bg-dark);color:#e6f5ea}

/* INTRO SCREEN */
#intro-screen{
  position:fixed;inset:0;z-index:40;display:flex;align-items:center;justify-content:center;
  background: radial-gradient(circle at 50% 30%, rgba(10,30,20,0.6), rgba(0,0,0,0.9));
}
#intro-layer{position:relative;width:100%;height:100%;display:flex;align-items:center;justify-content:center;overflow:hidden}

/* Doors */
.door{
  position:absolute;top:0;height:100%;width:50%;background:linear-gradient(180deg,#234b34,#163a28);box-shadow:inset 0 0 60px rgba(255,255,255,0.03);
  transition:transform 1s ease;
}
.left-door{left:0;border-right:3px solid rgba(143,214,172,0.12)}
.right-door{right:0;border-left:3px solid rgba(143,214,172,0.12)}

/* center glow — circle that expands during open */
#center-glow{
  position:absolute;width:260px;height:260px;border-radius:50%;left:50%;top:50%;transform:translate(-50%,-50%);pointer-events:none;
  background: radial-gradient(circle at 50% 40%, rgba(170,255,180,0.95) 0%, rgba(120,230,150,0.45) 10%, rgba(80,200,120,0.08) 40%, rgba(0,0,0,0) 60%);
  filter: blur(12px); opacity:0.0; mix-blend-mode:screen;
  box-shadow:0 0 40px rgba(130,240,150,0.6), inset 0 0 40px rgba(200,255,210,0.2);
}

/* intro particle canvas sits above background but under doors text */
#intro-particles{position:absolute;left:0;top:0;width:100%;height:100%;pointer-events:none;z-index:25}

/* intro text */
.intro-text{position:relative;z-index:30;text-align:center;color:var(--accent-1);text-shadow:0 0 20px rgba(120,220,150,0.18)}
.intro-text h1{font-size:2.6rem;margin-bottom:0.25rem}
.intro-text p{opacity:0.9}

/* Forest background container for Three.js */
#forest-bg{position:fixed;inset:0;z-index:0}

/* UI */
#ui{position:relative;z-index:35;padding:20px;display:flex;flex-direction:column;height:100vh;justify-content:flex-start;align-items:center;gap:18px}
.topbar{display:flex;align-items:center;justify-content:space-between;width:100%;padding:18px 36px}
.brand{font-weight:700;color:var(--accent-1)}
.controls{display:flex;gap:10px;align-items:center}
.btn{background:linear-gradient(180deg,var(--accent-1),var(--accent-2));border:0;padding:10px 14px;border-radius:14px;color:#04331f;font-weight:700;cursor:pointer;box-shadow:0 8px 20px rgba(0,0,0,0.35)}
.score{font-weight:700;color:#dfffe3;margin-left:auto;padding-right:30px}

/* Game layout */
#game{display:flex;flex-direction:column;align-items:center;gap:18px;width:100%}
#riddle-area{margin-top:20px;width:100%;display:flex;justify-content:center}
.card{width:360px;height:220px;perspective:1200px}
.card-inner{width:100%;height:100%;transform-style:preserve-3d;transition:transform 900ms cubic-bezier(.2,.9,.25,1)}
.card.flipped .card-inner{transform:rotateY(180deg)}
.card-front,.card-back{position:absolute;inset:0;border-radius:18px;padding:22px;background:linear-gradient(180deg,rgba(14,60,30,0.6),rgba(8,30,20,0.6));box-shadow:0 14px 40px rgba(0,0,0,0.6);backface-visibility:hidden;display:flex;align-items:center;justify-content:center;font-size:1.2rem;color:#e9f7ee}
.card-back{transform:rotateY(180deg);background:linear-gradient(180deg,rgba(40,90,50,0.75),rgba(18,60,30,0.75));color:#cfffe1}

/* Controls row */
#controls{display:flex;gap:12px;justify-content:center;margin-top:10px}

/* Final screen */
#final-screen{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,0.55);z-index:60}
#final-card{padding:28px;border-radius:18px;background:linear-gradient(180deg,rgba(255,255,255,0.04),rgba(255,255,255,0.02));box-shadow:0 20px 60px rgba(0,0,0,0.7);text-align:center}

/* small responsive */
@media (max-width:520px){
  .card{width:92%;height:200px}
  .intro-text h1{font-size:1.6rem}
}



#final-card {
  position: relative;
  padding: 40px 50px;
  border-radius: 22px;
  background: linear-gradient(180deg, rgba(255,255,255,0.05), rgba(255,255,255,0.02));
  box-shadow: 0 0 60px rgba(120,255,180,0.4), inset 0 0 20px rgba(255,255,255,0.05);
  text-align: center;
  color: #dfffe6;
  overflow: hidden;
}

#magic-portal {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  z-index: 0;
  pointer-events: none;
  opacity: 0.3;
}

#final-card h1 {
  font-size: 2.2rem;
  margin-bottom: 10px;
  z-index: 1;
  position: relative;
  text-shadow: 0 0 12px rgba(140,255,180,0.6);
}

#final-card h2 {
  font-size: 1.6rem;
  margin: 20px 0 25px;
  color: #a6ffbe;
  z-index: 1;
  position: relative;
}

#final-card p {
  font-size: 1.1rem;
  opacity: 0.9;
  z-index: 1;
  position: relative;
}

.hidden {
  display: none !important;
}

.game-hidden {
  display: none !important;
}

.choices-box {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  width: 90%;
  max-width: 350px;
}

.choice-option {
  padding: 12px;
  background: linear-gradient(180deg, rgba(255,255,255,0.08), rgba(255,255,255,0.04));
  border-radius: 14px;
  cursor: pointer;
  text-align: center;
  color: #e6ffe6;
  font-weight: 700;
  box-shadow: 0 6px 12px rgba(0,0,0,0.3);
  transition: 0.2s ease;
}

.choice-option:hover {
  transform: scale(1.04);
}

.choice-wrong {
  animation: shake 0.25s;
  background: rgba(255,0,0,0.2) !important;
}

.choice-correct {
  background: rgba(0,255,100,0.25) !important;
}

@keyframes shake {
  0% { transform: translateX(0); }
  25% { transform: translateX(-6px); }
  50% { transform: translateX(6px); }
  75% { transform: translateX(-6px); }
  100% { transform: translateX(0); }
}
/* ✅ Opciones de respuesta */
.choices-box {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  width: 90%;
  max-width: 350px;
}

.choice-option {
  padding: 12px;
  background: linear-gradient(180deg, rgba(255,255,255,0.08), rgba(255,255,255,0.04));
  border-radius: 14px;
  cursor: pointer;
  text-align: center;
  color: #e6ffe6;
  font-weight: 700;
  box-shadow: 0 6px 12px rgba(0,0,0,0.3);
  transition: 0.2s ease;
}

.choice-option:hover {
  transform: scale(1.04);
}

.choice-wrong {
  animation: shake 0.25s;
  background: rgba(255,0,0,0.2) !important;
}

.choice-correct {
  background: rgba(0,255,100,0.25) !important;
}

@keyframes shake {
  0% { transform: translateX(0); }
  25% { transform: translateX(-6px); }
  50% { transform: translateX(6px); }
  75% { transform: translateX(-6px); }
  100% { transform: translateX(0); }
}

/* ==========================================================
   ✅ HACER TODO RESPONSIVE: Celulares, tablets y laptops
   ========================================================== */

/* ✅ Ajustar tarjeta en pantallas pequeñas */
@media (max-width: 480px) {

  #game {
    width: 100%;
    padding: 0 10px;
  }

  .card {
    width: 95%;
    height: auto;
    min-height: 180px;
  }

  .card-front, .card-back {
    padding: 16px;
    font-size: 1rem;
  }

  #riddle-text, #riddle-answer {
    font-size: 1.1rem;
    text-align: center;
  }

  /* Contenedor de botones */
  #controls {
    flex-wrap: wrap;
    gap: 8px;
  }

  #controls .btn {
    flex: 1 1 calc(50% - 10px);
    font-size: 0.9rem;
    padding: 10px;
  }

  /* Opciones múltiples */
  .choices-box {
    max-width: 100%;
    width: 100%;
    margin-top: 12px;
  }

  .choice-option {
    font-size: 0.95rem;
    padding: 10px;
  }

  /* Encabezado */
  .topbar {
    flex-direction: column;
    gap: 10px;
    padding: 12px 10px;
  }
}

/* ✅ Adaptación a tablets */
@media (max-width: 768px) {

  .card {
    width: 80%;
    height: 200px;
  }

  #controls .btn {
    padding: 12px 14px;
  }

  .topbar {
    padding: 14px;
  }
}

/* ✅ Pantallas grandes */
@media (min-width: 1200px) {

  .card {
    width: 420px;
    height: 260px;
  }

  .choice-option {
    font-size: 1.15rem;
    padding: 14px;
  }
}

/* ✅ Mantener texto centrado en móviles */
.intro-text h1, .intro-text p {
  padding: 0 10px;
}

/* ✅ Evitar que nada se desborde en pantallas muy pequeñas */
body {
  overflow-y: auto;
}

#forest-bg canvas {
  width: 100% !important;
  height: 100% !important;
}

/* ============================================================================
   ✅ ADAPTACIÓN MODERNA PARA TODAS LAS PANTALLAS
   Diseño fluido estilo app, elegante y centrado.
   ============================================================================ */


/* ✅ Contenedor principal */
#ui {
  width: 100%;
  max-width: 900px;
  margin: 0 auto;
}


/* ✅ Tipografía fluida (moderna) */
html {
  font-size: clamp(14px, 1.6vw, 18px);
}


/* ✅ Tarjeta responsive moderna */
.card {
  width: min(90%, 420px);
  height: min(55vw, 260px);
  max-height: 260px;
}


/* ✅ Texto ajustable dentro de tarjeta */
#riddle-text,
#riddle-answer {
  font-size: clamp(1rem, 2.3vw, 1.4rem);
  padding: 10px;
  text-align: center;
}


/* ✅ Botones modernos: adaptables y fluidos */
#controls {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  width: 100%;
  padding: 0 12px;
}

#controls .btn {
  flex: 1 1 calc(50% - 10px);
  padding: clamp(10px, 2vw, 14px);
  font-size: clamp(0.9rem, 1.5vw, 1.2rem);
}


/* ✅ Opciones */
.choices-box {
  width: min(90%, 420px);
  margin-top: 10px;
}

.choice-option {
  padding: clamp(10px, 2vw, 14px);
  font-size: clamp(0.9rem, 1.4vw, 1.2rem);
}


/* ✅ Barra superior moderna */
.topbar {
  width: 100%;
  gap: 14px;
  padding: clamp(10px, 2vw, 20px);
  flex-wrap: wrap;
}



/* ============================================================================
   📱 MÓVILES PEQUEÑOS (hasta 480px)
   ============================================================================ */

@media (max-width: 480px) {

  .topbar {
    justify-content: center;
    text-align: center;
  }

  .controls {
    width: 100%;
    justify-content: center;
    flex-wrap: wrap;
    gap: 8px;
  }

  .controls .btn {
    flex: 1 1 calc(50% - 10px);
    padding: 10px;
  }

  #controls .btn {
    flex: 1 1 100%; /* botones uno debajo del otro */
  }

  .choices-box {
    width: 100%;
  }
}



/* ============================================================================
   📟 TABLETS (481px - 900px)
   ============================================================================ */

@media (min-width: 481px) and (max-width: 900px) {

  .topbar {
    flex-direction: column;
    text-align: center;
  }

  #controls .btn {
    flex: 1 1 calc(50% - 10px);
  }
}



/* ============================================================================
   🖥️ PANTALLAS GRANDES (más de 1200px)
   ============================================================================ */

@media (min-width: 1200px) {

  #ui {
    max-width: 1100px;
  }

  .card {
    width: 430px;
    height: 270px;
  }

  .choice-option {
    font-size: 1.2rem;
  }

  #controls {
    max-width: 600px;
    margin: 0 auto;
  }
}



/* ============================================================================
   ✅ Ajustes para intro, fondo y evitar desbordes
   ============================================================================ */

#forest-bg canvas {
  width: 100% !important;
  height: 100% !important;
}

body {
  overflow-y: auto; /* permite scroll solo cuando es necesario */
}


