# Fnaf<script>
let leftClosed = false;
let rightClosed = false;
let gameOver = false;

const rooms = ["Palco", "Corredor", "Porta"];

let animatronics = {
  Foxy: { side: "left", pos: 0, img: "foxy.png", speed: 3000 },
  Bonnie: { side: "left", pos: 0, img: "bonnie.png", speed: 5000 },
  Freddy: { side: "right", pos: 0, img: "freddy.png", speed: 6000 },
  Chica: { side: "right", pos: 0, img: "chica.png", speed: 5500 }
};

function startGame() {
  document.getElementById("game").style.display = "block";
  document.querySelector("button").style.display = "none";

  for (let a in animatronics) {
    moveAnimatronic(a);
  }
}

function toggleLeft() {
  leftClosed = !leftClosed;
  document.getElementById("leftDoor").style.background =
    leftClosed ? "black" : "rgba(0,0,0,0.5)";
}

function toggleRight() {
  rightClosed = !rightClosed;
  document.getElementById("rightDoor").style.background =
    rightClosed ? "black" : "rgba(0,0,0,0.5)";
}

function checkCamera() {
  let cam = "<h3>Câmeras</h3>";
  for (let a in animatronics) {
    cam += `${a}: ${rooms[animatronics[a].pos]}<br>`;
  }
  document.getElementById("camera").innerHTML = cam;
}

function moveAnimatronic(name) {
  let a = animatronics[name];

  setInterval(() => {
    if (gameOver) return;

    if (Math.random() > 0.5) {
      a.pos++;
    }

    if (a.pos >= rooms.length - 1) {
      attack(name);
    }
  }, a.speed);
}

function attack(name) {
  let a = animatronics[name];

  if (
    (a.side === "left" && leftClosed) ||
    (a.side === "right" && rightClosed)
  ) {
    a.pos = 0;
  } else {
    gameOver = true;
    showJumpscare(a.img);
  }
}

function showJumpscare(img) {
  const jump = document.getElementById("jumpscare");
  const imgTag = document.getElementById("jumpscareImg");

  imgTag.src = img;
  jump.style.display = "block";

  setTimeout(() => {
    location.reload();
  }, 3000);
}
</script><div id="jumpscare">
  <img id="jumpscareImg">
</div><div id="jumpscare">
  <img id="jumpscareImg">
  <button id="restartBtn" onclick="restartGame()">Reiniciar Noite</button>
</div>[31/12, 10:24] Enzo: #restartBtn {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  padding: 15px 25px;
  font-size: 18px;
  background: darkred;
  color: white;
  border: none;
  cursor: pointer;
}

#restartBtn:hover {
  background: red;
}
[31/12, 10:26] Enzo: function startGame() {
  document.getElementById("menu").style.display = "none";
  document.getElementById("game").style.display = "block";

  startClock();

  for (let a in animatronics) {
    moveAnimatronic(a);
  }
}
[31/12, 10:27] Enzo: <div id="victory">
  <h1>6 AM</h1>
  <p>Você sobreviveu à noite!</p>
  <button onclick="restartGame()">Jogar Novamente</button>
</div>

<audio id="victorySound" src="victory.mp3"></audio>
[31/12, 10:27] Enzo: #victory {
  display: none;
  position: fixed;
  inset: 0;
  background: black;
  color: white;
  z-index: 20;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

#victory h1 {
  font-size: 80px;
  margin: 0;
}

#victory p {
  font-size: 22px;
  margin: 20px 0;
}

#victory button {
  padding: 15px 40px;
  font-size: 20px;
  background: green;
  color: white;
  border: none;
  cursor: pointer;
}

#victory button:hover {
  background: limegreen;
}
[31/12, 10:27] Enzo: function startClock() {
  setInterval(() => {
    if (gameOver) return;

    hour++;

    if (hour >= 6) {
      winGame();
      return;
    }

    document.title = "Noite Assombrada - " + hoursText[hour];
  }, 30000); // 30s = 1 hora
}
[31/12, 10:28] Enzo: function winGame() {
  gameOver = true;

  document.getElementById("game").style.display = "none";
  document.getElementById("victory").style.display = "flex";

  const sound = document.getElementById("victorySound");
  sound.currentTime = 0;
  sound.volume = 0.8;
  sound.play();
}
[31/12, 10:29] Enzo: function restartGame() {
  location.reload();
}
[31/12, 10:29] Enzo: step.mp3
door.mp3
camera.mp3
bonnie.mp3
foxy.mp3
chica.mp3
freddy.mp3
[31/12, 10:29] Enzo: <audio id="stepSound" src="step.mp3"></audio>
<audio id="doorSound" src="door.mp3"></audio>
<audio id="cameraSound" src="camera.mp3"></audio>

<audio id="bonnieSound" src="bonnie.mp3"></audio>
<audio id="foxySound" src="foxy.mp3"></audio>
<audio id="chicaSound" src="chica.mp3"></audio>
<audio id="freddySound" src="freddy.mp3"></audio>
[31/12, 10:31] Enzo: function playSound(id, volume = 0.6) {
  const sound = document.getElementById(id);
  sound.currentTime = 0;
  sound.volume = volume;
  sound.play();
}
[31/12, 10:34] Enzo: playSound("stepSound", 0.4);
[31/12, 10:37] Enzo: if (Math.random() > 0.5) {
  a.pos++;
  playSound("stepSound", 0.4);
}
[31/12, 10:37] Enzo: if (name === "Bonnie") playSound("bonnieSound");
if (name === "Foxy") playSound("foxySound");
if (name === "Chica") playSound("chicaSound");
if (name === "Freddy") playSound("freddySound");
[31/12, 10:37] Enzo: function attack(name) {
  let a = animatronics[name];

  if (
    (a.side === "left" && leftClosed) ||
    (a.side === "right" && rightClosed)
  ) {
    a.pos = 0;
  } else {
    if (name === "Bonnie") playSound("bonnieSound");
    if (name === "Foxy") playSound("foxySound");
    if (name === "Chica") playSound("chicaSound");
    if (name === "Freddy") playSound("freddySound");

    gameOver = true;
    showJumpscare(a.img);
  }
}
[31/12, 10:39] Enzo: function toggleLeft() {
  leftClosed = !leftClosed;
  playSound("doorSound", 0.7);

  document.getElementById("leftDoor").style.background =
    leftClosed ? "black" : "rgba(0,0,0,0.5)";
}

function toggleRight() {
  rightClosed = !rightClosed;
  playSound("doorSound", 0.7);

  document.getElementById("rightDoor").style.background =
    rightClosed ? "black" : "rgba(0,0,0,0.5)";
}
[31/12, 10:39] Enzo: function checkCamera() {
  playSound("cameraSound", 0.5);

  let cam = `<h3>Câmeras - ${hoursText[hour]}</h3>`;
  for (let a in animatronics) {
    cam += `${a}: ${rooms[animatronics[a].pos]}<br>`;
  }
  document.getElementById("camera").innerHTML = cam;
}
[31/12, 10:40] Enzo: let foxyAnger = 0;
let lastCameraCheck = Date.now();
[31/12, 10:40] Enzo: function checkCamera() {
  playSound("cameraSound", 0.5);
  lastCameraCheck = Date.now();
  foxyAnger = 0;

  let cam = `<h3>Câmeras - ${hoursText[hour]}</h3>`;
  for (let a in animatronics) {
    cam += `${a}: ${rooms[animatronics[a].pos]}<br>`;
  }
  document.getElementById("camera").innerHTML = cam;
}
[31/12, 10:41] Enzo: setInterval(() => {
  if (gameOver) return;
  if (hour < 2) return;

  const timeWithoutCamera = Date.now() - lastCameraCheck;

  if (timeWithoutCamera > 10000) { // 10s sem câmera
    foxyAnger++;

    if (foxyAnger >= 3) {
      foxyRun();
      foxyAnger = 0;
    }
  }
}, 5000);
[31/12, 10:41] Enzo: function foxyRun() {
  if (leftClosed) {
    playSound("doorSound", 1.0);
    animatronics.Foxy.pos = 0;
  } else {
    playSound("foxySound", 1.0);
    showJumpscare(animatronics.Foxy.img);
  }
}
[31/12, 10:42] Enzo: function winGame() {
  gameOver = true;

  if (night < 5) {
    night++;
    localStorage.setItem("night", night);
  }

  document.getElementById("game").style.display = "none";
  document.getElementById("victory").style.display = "flex";

  const sound = document.getElementById("victorySound");
  sound.currentTime = 0;
  sound.volume = 0.8;
  sound.play();
}
[31/12, 10:43] Enzo: <p>Noite <span id="nightNum"></span></p>
[31/12, 10:43] Enzo: document.getElementById("nightNum").innerText = night;
[31/12, 10:44] Enzo: let power = 100;
let powerInterval;
[31/12, 10:44] Enzo: <div id="power">Energia: 100%</div>
[31/12, 10:44] Enzo: #power {
  margin-top: 10px;
  font-size: 18px;
  color: lime;
}
[31/12, 10:45] Enzo: function startPowerDrain() {
  powerInterval = setInterval(() => {
    if (gameOver) return;

    let drain = 1;

    if (leftClosed) drain += 1;
    if (rightClosed) drain += 1;

    power -= drain;

    if (power <= 0) {
      power = 0;
      powerOut();
    }

    document.getElementById("power").innerText = `Energia: ${power}%`;
  }, 3000);
}
[31/12, 10:45] Enzo: <div id="power">Energia: 100%</div>
[31/12, 10:46] Enzo: #power {
  margin-top: 10px;
  font-size: 18px;
  color: lime;
}
[31/12, 10:47] Enzo: function startPowerDrain() {
  powerInterval = setInterval(() => {
    if (gameOver) return;

    let drain = 1;

    if (leftClosed) drain += 1;
    if (rightClosed) drain += 1;

    power -= drain;

    if (power <= 0) {
      power = 0;
      powerOut();
    }

    document.getElementById("power").innerText = `Energia: ${power}%`;
  }, 3000);
}
[31/12, 10:47] Enzo: function powerOut() {
  gameOver = true;
  alert("A energia acabou...");
  showJumpscare(animatronics.Freddy.img);
}
[31/12, 10:48] Enzo: startPowerDrain();
[31/12, 10:48] Enzo: let cameraOpen = false;
[31/12, 10:49] Enzo: function checkCamera() {
  cameraOpen = true;
  playSound("cameraSound", 0.5);
  lastCameraCheck = Date.now();
  foxyAnger = 0;

  let cam = `<h3>Câmeras - ${hoursText[hour]}</h3>`;
  for (let a in animatronics) {
    cam += `${a}: ${rooms[animatronics[a].pos]}<br>`;
  }

  document.getElementById("camera").innerHTML = cam;

  setTimeout(() => {
    cameraOpen = false;
  }, 3000);
}
[31/12, 10:50] Enzo: if (name === "Freddy" && cameraOpen) return;
[31/12, 10:52] Enzo: #camera {
  background: repeating-linear-gradient(
    0deg,
    #111,
    #111 2px,
    #0f0f0f 4px
  );
  border: 2px solid #555;
  font-family: "Courier New", monospace;
  color: #0f0;
  text-shadow: 0 0 3px #0f0;
}

#camera::after {
  content: "";
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.2);
  pointer-events: none;
}
[31/12, 10:52] Enzo: const nightDifficulty = {
  1: 0.4,
  2: 0.55,
  3: 0.7,
  4: 0.85,
  5: 1
};
[31/12, 10:52] Enzo: const difficulty = nightDifficulty[night] || 1;

if (Math.random() < difficulty) {
  a.pos++;
  playSound("stepSound", 0.4);
}
[31/12, 10:53] Enzo: <div id="map">
  <div class="room">Palco</div>
  <div class="room">Corredor</div>
  <div class="room">Porta</div>
</div>
[31/12, 10:53] Enzo: #map {
  display: flex;
  justify-content: space-around;
  margin-top: 10px;
}

.room {
  padding: 5px 10px;
  border: 1px solid #0f0;
  font-size: 12px;
}
[31/12, 10:53] Enzo: function checkCamera() {
  cameraOpen = true;
  playSound("cameraSound", 0.5);
  lastCameraCheck = Date.now();
  foxyAnger = 0;

  let cam = `<h3>Câmeras - ${hoursText[hour]}</h3>`;
  document.querySelectorAll(".room").forEach(r => r.style.background = "transparent");

  for (let a in animatronics) {
    cam += `${a}: ${rooms[animatronics[a].pos]}<br>`;

    document.querySelectorAll(".room").forEach(r => {
      if (r.innerText === rooms[animatronics[a].pos]) {
        r.style.background = "rgba(0,255,0,0.2)";
      }
    });
  }

  document.getElementById("camera").innerHTML = cam + document.getElementById("map").outerHTML;

  setTimeout(() => cameraOpen = false, 3000);
}
[31/12, 10:54] Enzo: <img id="foxyDoor" src="foxy.png">
[31/12, 10:54] Enzo: #foxyDoor {
  position: absolute;
  left: -200px;
  bottom: 0;
  width: 200px;
  display: none;
  animation: foxyHit 0.5s alternate 4;
}

@keyframes foxyHit {
  from { transform: translateX(0); }
  to { transform: translateX(50px); }
}
[31/12, 10:54] Enzo: function foxyRun() {
  const foxyImg = document.getElementById("foxyDoor");
  foxyImg.style.display = "block";
  playSound("foxySound", 1);

  setTimeout(() => {
    foxyImg.style.display = "none";

    if (leftClosed) {
      playSound("doorSound", 1);
      animatronics.Foxy.pos = 0;
    } else {
      showJumpscare(animatronics.Foxy.img);
    }
  }, 2000);
}
[31/12, 10:56] Enzo: <div id="menu">
  <h1>Noite Assombrada</h1>
  <p>Selecione a noite</p>

  <select id="nightSelect"></select>

  <button onclick="startGame()">Iniciar Noite</button>
</div>
[31/12, 10:57] Enzo: function loadNights() {
  const select = document.getElementById("nightSelect");
  select.innerHTML = "";

  for (let i = 1; i <= night; i++) {
    const opt = document.createElement("option");
    opt.value = i;
    opt.innerText = "Noite " + i;
    select.appendChild(opt);
  }
}

loadNights();
[31/12, 10:58] Enzo: night = parseInt(document.getElementById("nightSelect").value);
[31/12, 10:58] Enzo: #blackout {
  display: none;
  position: fixed;
  inset: 0;
  background: black;
  animation: flicker 0.2s infinite;
  z-index: 15;
}

@keyframes flicker {
  0% { opacity: 0.8; }
  50% { opacity: 1; }
  100% { opacity: 0.7; }
}
[31/12, 10:59] Enzo: <div id="blackout"></div>
[31/12, 11:18] Enzo: function powerOut() {
  gameOver = true;
  document.getElementById("blackout").style.display = "block";

  setTimeout(() => {
    showJumpscare(animatronics.Freddy.img);
  }, 3000);
}
[31/12, 11:18] Enzo: let lightsOff = false;
[31/12, 11:19] Enzo: if (name === "Freddy" && !lightsOff) return;
[31/12, 11:21] Enzo: @media (max-width: 600px) {
  #office {
    height: 220px;
  }

  #controls button {
    width: 90%;
    font-size: 18px;
  }

  #camera {
    font-size: 14px;
  }

  #power {
    font-size: 16px;
  }
}
[31/12, 11:22] Enzo: <button onclick="openCustom()">Custom Night</button>

<div id="customNight">
  <h2>Custom Night</h2>

  <label>Bonnie: <input type="range" id="aiBonnie" min="0" max="20"></label><br>
  <label>Foxy: <input type="range" id="aiFoxy" min="0" max="20"></label><br>
  <label>Chica: <input type="range" id="aiChica" min="0" max="20"></label><br>
  <label>Freddy: <input type="range" id="aiFreddy" min="0" max="20"></label><br>

  <button onclick="saveCustom()">Salvar</button>
  <button onclick="closeCustom()">Voltar</button>
</div>
[31/12, 11:30] Enzo: #customNight {
  display: none;
  position: fixed;
  inset: 0;
  background: black;
  color: white;
  z-index: 30;
  padding-top: 40px;
}

#customNight input {
  width: 200px;
}

#customNight button {
  margin: 10px;
  padding: 10px 25px;
}
[31/12, 11:31] Enzo: function openCustom() {
  document.getElementById("customNight").style.display = "block";

  aiBonnie.value = customAI.Bonnie;
  aiFoxy.value = customAI.Foxy;
  aiChica.value = customAI.Chica;
  aiFreddy.value = customAI.Freddy;
}

function closeCustom() {
  document.getElementById("customNight").style.display = "none";
}

function saveCustom() {
  customAI = {
    Bonnie: parseInt(aiBonnie.value),
    Foxy: parseInt(aiFoxy.value),
    Chica: parseInt(aiChica.value),
    Freddy: parseInt(aiFreddy.value)
  };

  localStorage.setItem("customAI", JSON.stringify(customAI));
  alert("Configuração salva!");
  closeCustom();
}
[31/12, 11:32] Enzo: const ai = customAI[name] / 20;

if (Math.random() < ai) {
  a.pos++;
  playSound("stepSound", 0.4);
}
[31/12, 11:34] Enzo: if (timeWithoutCamera > 8000 - (customAI.Foxy * 200)) {
  foxyAnger++;

  if (foxyAnger >= Math.max(1, 4 - Math.floor(customAI.Foxy / 5))) {
    foxyRun();
    foxyAnger = 0;
  }
}
[31/12, 11:36] Enzo: if (name === "Freddy" && lightsOff) {
  playSound("freddySound", 1);
}
