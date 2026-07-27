<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Turbo League 3D</title>
<style>
  * { box-sizing: border-box; }
  html, body { margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden; background:#04070d; font-family: 'Segoe UI', Arial, sans-serif; }
  #gameCanvas { position: fixed; top:0; left:0; width:100%; height:100%; display:block; }

  .screen {
    position: fixed; inset: 0; display:flex; align-items:center; justify-content:center;
    background: radial-gradient(ellipse at center, rgba(10,16,30,0.92) 0%, rgba(4,6,12,0.97) 100%);
    z-index: 20; color:#fff;
  }
  .hidden { display:none !important; }

  .panel {
    background: rgba(15,20,35,0.85); border: 1px solid rgba(120,170,255,0.25);
    border-radius: 16px; padding: 32px 40px; max-width: 640px; width: 90%;
    box-shadow: 0 0 60px rgba(60,130,255,0.15);
  }
  h1.title {
    font-size: 2.4em; margin: 0 0 6px 0; text-align:center; letter-spacing: 2px;
    background: linear-gradient(90deg, #4fc3ff, #ff8a3d);
    -webkit-background-clip: text; background-clip:text; color:transparent;
  }
  .subtitle { text-align:center; color:#9fb3d1; margin-bottom: 24px; font-size:0.95em; }

  .controls-list { list-style:none; padding:0; margin: 0 0 24px 0; }
  .controls-list li { display:flex; align-items:center; gap:14px; margin: 10px 0; font-size: 0.98em; }
  .key {
    display:inline-block; min-width: 46px; text-align:center; padding: 6px 10px;
    background: linear-gradient(#2a3550, #161e30); border: 1px solid #4a5a80; border-radius: 6px;
    font-weight: bold; box-shadow: 0 2px 0 #0a0f1a;
  }
  .goal-text { text-align:center; color:#ffd27a; margin: 18px 0 22px 0; font-size:0.95em; line-height:1.5; }

  button.bigBtn {
    display:block; width:100%; padding: 14px; font-size: 1.1em; font-weight:bold;
    background: linear-gradient(90deg, #2fa8ff, #1a6fdd); color:#fff; border:none;
    border-radius: 10px; cursor:pointer; letter-spacing:1px; transition: transform .1s, filter .15s;
  }
  button.bigBtn:hover { filter: brightness(1.15); transform: translateY(-1px); }
  button.bigBtn:active { transform: translateY(1px); }
  button.bigBtn.secondary { background: linear-gradient(90deg, #445069, #2b3348); margin-top:10px; }

  h2.stepTitle { text-align:center; margin: 0 0 18px 0; color:#dbe6ff; font-size:1.4em; }

  .car-grid { display:flex; gap:16px; justify-content:center; margin-bottom: 24px; flex-wrap:wrap; }
  .car-card {
    width: 160px; padding: 16px 12px; border-radius: 12px; text-align:center; cursor:pointer;
    background: rgba(255,255,255,0.04); border: 2px solid rgba(255,255,255,0.12); transition: all .15s;
  }
  .car-card:hover { border-color: rgba(120,170,255,0.5); background: rgba(255,255,255,0.07); }
  .car-card.selected { border-color:#4fc3ff; background: rgba(79,195,255,0.12); box-shadow:0 0 18px rgba(79,195,255,0.35); }
  .car-swatch { width: 70px; height: 34px; margin: 0 auto 10px auto; border-radius: 8px 8px 4px 4px; }
  .car-name { font-weight:bold; font-size:1.05em; margin-bottom:6px; }
  .car-stats { font-size:0.78em; color:#9fb3d1; line-height:1.5; text-align:left; padding-left: 6px; }
  .stat-bar { display:flex; align-items:center; gap:6px; margin: 3px 0; }
  .stat-label { width: 46px; }
  .stat-track { flex:1; height:5px; background:#20283e; border-radius:3px; overflow:hidden; }
  .stat-fill { height:100%; background: linear-gradient(90deg,#4fc3ff,#ff8a3d); }

  .option-row { display:flex; gap:10px; justify-content:center; margin-bottom: 22px; flex-wrap:wrap; }
  .option-btn {
    padding: 10px 18px; border-radius: 8px; cursor:pointer; font-weight:bold;
    background: rgba(255,255,255,0.05); border: 2px solid rgba(255,255,255,0.12); color:#dbe6ff;
    transition: all .15s;
  }
  .option-btn:hover { border-color: rgba(120,170,255,0.5); }
  .option-btn.selected { border-color:#4fc3ff; background: rgba(79,195,255,0.15); }
  .option-sub { display:block; font-weight:normal; font-size:0.75em; color:#8ea0c2; margin-top:2px; }
  .section-label { text-align:center; color:#9fb3d1; font-size:0.85em; text-transform:uppercase; letter-spacing:1px; margin: 18px 0 10px 0; }

  #hud { position: fixed; inset:0; pointer-events:none; z-index:10; font-family: 'Segoe UI', Arial, sans-serif; }
  #scoreboard {
    position:absolute; top:16px; left:50%; transform:translateX(-50%);
    display:flex; align-items:center; gap:14px; background: rgba(10,14,24,0.65);
    padding: 8px 22px; border-radius: 30px; border:1px solid rgba(255,255,255,0.12); color:#fff;
  }
  #scoreboard .teamScore { font-size:1.4em; font-weight:bold; min-width:28px; text-align:center; }
  #scoreboard .blueScore { color:#4fc3ff; }
  #scoreboard .orangeScore { color:#ff8a3d; }
  #scoreboard .timer { font-size:1.1em; color:#dbe6ff; min-width:56px; text-align:center; }

  #boostWrap {
    position:absolute; bottom: 26px; left: 26px; width: 200px;
  }
  #boostLabel { color:#ffd27a; font-size:0.8em; margin-bottom:4px; text-shadow: 0 1px 3px #000; }
  #boostTrack { height: 16px; background: rgba(10,14,24,0.65); border-radius:10px; border:1px solid rgba(255,255,255,0.15); overflow:hidden; }
  #boostFill { height:100%; width:100%; background: linear-gradient(90deg,#ffd27a,#ff8a3d); transition: width .05s linear; }

  #speedo { position:absolute; bottom: 26px; right: 26px; color:#dbe6ff; text-align:right; text-shadow: 0 1px 4px #000; }
  #speedo .spd { font-size:2em; font-weight:bold; }
  #speedo .spdlabel { font-size:0.7em; color:#9fb3d1; }

  #banner {
    position:absolute; top: 90px; left:50%; transform:translateX(-50%); font-size:2em; font-weight:bold;
    color:#fff; text-shadow: 0 2px 10px rgba(0,0,0,0.8); opacity:0; transition: opacity .3s;
  }
  #pauseHint { position:absolute; top:16px; right:16px; color:#7f8fac; font-size:0.8em; background: rgba(10,14,24,0.5); padding:6px 12px; border-radius:8px;}

  #pauseScreen, #resultScreen { z-index: 30; }
  .final-score { text-align:center; font-size:2.4em; font-weight:bold; margin: 10px 0 6px 0; }
  .winner-text { text-align:center; font-size:1.2em; margin-bottom: 22px; }
</style>
</head>
<body>

<canvas id="gameCanvas"></canvas>

<!-- INSTRUCTIONS -->
<div id="instructionsScreen" class="screen">
  <div class="panel">
    <h1 class="title">TURBO LEAGUE 3D</h1>
    <div class="subtitle">A boost-powered soccer brawl. Get the ball into the other team's goal.</div>
    <ul class="controls-list">
      <li><span class="key">W</span> Accelerate forward</li>
      <li><span class="key">S</span> Reverse / brake</li>
      <li><span class="key">A</span> Turn left</li>
      <li><span class="key">D</span> Turn right</li>
      <li><span class="key">Space</span> Jump (tap again in the air for a double jump)</li>
      <li><span class="key">Shift</span> Boost (hold — drains your boost meter)</li>
      <li><span class="key">Esc</span> Pause</li>
    </ul>
    <div class="goal-text">Drive over the glowing pads on the field to refill your boost. Ram the ball toward the opponent's goal — your speed at impact matters!</div>
    <button class="bigBtn" id="toCarSelectBtn">CONTINUE</button>
  </div>
</div>

<!-- CAR SELECT -->
<div id="carSelectScreen" class="screen hidden">
  <div class="panel">
    <h2 class="stepTitle">CHOOSE YOUR CAR</h2>
    <div class="car-grid" id="carGrid"></div>
    <button class="bigBtn" id="toSetupBtn">CONTINUE</button>
    <button class="bigBtn secondary" id="backToInstructionsBtn">BACK</button>
  </div>
</div>

<!-- MATCH SETUP -->
<div id="setupScreen" class="screen hidden">
  <div class="panel">
    <h2 class="stepTitle">MATCH SETUP</h2>
    <div class="section-label">Team Size</div>
    <div class="option-row" id="teamSizeRow"></div>
    <div class="section-label">Bot Difficulty</div>
    <div class="option-row" id="difficultyRow"></div>
    <button class="bigBtn" id="startMatchBtn">KICK OFF</button>
    <button class="bigBtn secondary" id="backToCarSelectBtn">BACK</button>
  </div>
</div>

<!-- PAUSE -->
<div id="pauseScreen" class="screen hidden">
  <div class="panel">
    <h2 class="stepTitle">PAUSED</h2>
    <button class="bigBtn" id="resumeBtn">RESUME</button>
    <button class="bigBtn secondary" id="quitBtn">QUIT TO MENU</button>
  </div>
</div>

<!-- RESULT -->
<div id="resultScreen" class="screen hidden">
  <div class="panel">
    <h2 class="stepTitle">FULL TIME</h2>
    <div class="final-score" id="finalScoreText">0 - 0</div>
    <div class="winner-text" id="winnerText"></div>
    <button class="bigBtn" id="rematchBtn">REMATCH</button>
    <button class="bigBtn secondary" id="mainMenuBtn">MAIN MENU</button>
  </div>
</div>

<!-- HUD -->
<div id="hud" class="hidden">
  <div id="scoreboard">
    <span class="teamScore blueScore" id="blueScoreEl">0</span>
    <span class="timer" id="timerEl">4:00</span>
    <span class="teamScore orangeScore" id="orangeScoreEl">0</span>
  </div>
  <div id="pauseHint">Esc to pause</div>
  <div id="banner"></div>
  <div id="boostWrap">
    <div id="boostLabel">BOOST</div>
    <div id="boostTrack"><div id="boostFill"></div></div>
  </div>
  <div id="speedo">
    <div class="spd" id="speedVal">0</div>
    <div class="spdlabel">SPEED</div>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
/* =========================================================================
   TURBO LEAGUE 3D
   A lightweight arcade-physics Rocket-League-style game built with Three.js.
   Everything lives in this one file so it can be dropped straight into a
   GitHub repo and served with GitHub Pages (or opened locally).
   ========================================================================= */

// ---------------------------------------------------------------------
// CONSTANTS
// ---------------------------------------------------------------------
const FIELD_HALF_X   = 42;
const FIELD_HALF_Z   = 62;
const WALL_HEIGHT    = 20;
const GOAL_HALF_W    = 9;
const GOAL_HEIGHT    = 11;
const GOAL_DEPTH     = 9;

const BALL_RADIUS    = 1.8;
const CAR_RADIUS     = 2.5;   // approximate collision sphere for the car
const CAR_REST_Y     = 1.0;

const GRAVITY        = -26;
const BALL_GRAVITY   = -20;

const BASE_MAX_SPEED       = 30;
const BASE_BOOST_MAX_SPEED = 52;
const BASE_ACCEL           = 46;
const BASE_TURN_RATE       = 2.4;
const BASE_JUMP_VELOCITY   = 13;

const BOOST_DRAIN   = 34;   // % per second while boosting
const BOOST_REGEN   = 2.5;  // small passive regen per second
const MATCH_SECONDS = 240;  // 4:00 match

const CAR_TYPES = {
  Octane: {
    color: 0xffffff, accent: 0xffd23f,
    speedMul: 1.00, accelMul: 1.00, turnMul: 1.00, jumpMul: 1.00,
    length: 5.2, width: 3.4, height: 1.35,
    desc: 'The all-rounder. Balanced in every way.'
  },
  Dominus: {
    color: 0xffffff, accent: 0xff5a3d,
    speedMul: 1.08, accelMul: 0.93, turnMul: 0.82, jumpMul: 0.95,
    length: 5.7, width: 3.5, height: 1.5,
    desc: 'A battering ram. High top speed, low agility, big hits.'
  },
  Fennec: {
    color: 0xffffff, accent: 0x3dffb0,
    speedMul: 0.95, accelMul: 1.16, turnMul: 1.22, jumpMul: 1.05,
    length: 5.0, width: 3.3, height: 1.2,
    desc: 'Nimble and quick off the line. Best turning in class.'
  }
};

const DIFFICULTIES = {
  Easy:   { speedMul: 0.55, turnMul: 0.6, accuracy: 0.35, boostChance: 0.15, jumpChance: 0.1 },
  Medium: { speedMul: 0.75, turnMul: 0.8, accuracy: 0.6,  boostChance: 0.3,  jumpChance: 0.25 },
  Hard:   { speedMul: 0.94, turnMul: 0.95,accuracy: 0.82, boostChance: 0.5,  jumpChance: 0.4 },
  Insane: { speedMul: 1.08, turnMul: 1.05,accuracy: 0.97, boostChance: 0.7,  jumpChance: 0.55 }
};

// ---------------------------------------------------------------------
// STATE
// ---------------------------------------------------------------------
let selectedCar = 'Octane';
let selectedTeamSize = 2;    // players per side, 1-4
let selectedDifficulty = 'Medium';

let gameState = 'menu';      // menu | playing | paused | ended
let matchTime = MATCH_SECONDS;
let blueScore = 0, orangeScore = 0;
let kickoffLock = 0;         // brief freeze after a goal

let scene, camera, renderer, clock;
let ball, boostPads = [];
let playerCar = null;
let allCars = [];            // {group, ...} every car, player + bots

const keys = {};

// ---------------------------------------------------------------------
// SCREEN / MENU WIRING
// ---------------------------------------------------------------------
function show(id) {
  document.querySelectorAll('.screen').forEach(el => el.classList.add('hidden'));
  document.getElementById(id).classList.remove('hidden');
}

function buildCarGrid() {
  const grid = document.getElementById('carGrid');
  grid.innerHTML = '';
  Object.keys(CAR_TYPES).forEach(name => {
    const c = CAR_TYPES[name];
    const card = document.createElement('div');
    card.className = 'car-card' + (name === selectedCar ? ' selected' : '');
    card.dataset.car = name;
    card.innerHTML = `
      <div class="car-swatch" style="background:#${c.accent.toString(16).padStart(6,'0')}"></div>
      <div class="car-name">${name}</div>
      <div class="car-stats">
        <div class="stat-bar"><span class="stat-label">Speed</span><div class="stat-track"><div class="stat-fill" style="width:${c.speedMul*70}%"></div></div></div>
        <div class="stat-bar"><span class="stat-label">Accel</span><div class="stat-track"><div class="stat-fill" style="width:${c.accelMul*70}%"></div></div></div>
        <div class="stat-bar"><span class="stat-label">Turn</span><div class="stat-track"><div class="stat-fill" style="width:${c.turnMul*70}%"></div></div></div>
      </div>`;
    card.addEventListener('click', () => {
      selectedCar = name;
      document.querySelectorAll('.car-card').forEach(el => el.classList.remove('selected'));
      card.classList.add('selected');
    });
    grid.appendChild(card);
  });
}

function buildOptionRow(containerId, options, currentVal, onPick, labelFn) {
  const row = document.getElementById(containerId);
  row.innerHTML = '';
  options.forEach(opt => {
    const btn = document.createElement('div');
    btn.className = 'option-btn' + (opt === currentVal ? ' selected' : '');
    btn.innerHTML = labelFn ? labelFn(opt) : opt;
    btn.addEventListener('click', () => {
      onPick(opt);
      row.querySelectorAll('.option-btn').forEach(el => el.classList.remove('selected'));
      btn.classList.add('selected');
    });
    row.appendChild(btn);
  });
}

document.getElementById('toCarSelectBtn').addEventListener('click', () => {
  buildCarGrid();
  show('carSelectScreen');
});
document.getElementById('backToInstructionsBtn').addEventListener('click', () => show('instructionsScreen'));

document.getElementById('toSetupBtn').addEventListener('click', () => {
  buildOptionRow('teamSizeRow', [1,2,3,4], selectedTeamSize, v => selectedTeamSize = v,
    v => `${v}v${v}<span class="option-sub">${v===1?'Duel':v===4?'Full squad':'Team match'}</span>`);
  buildOptionRow('difficultyRow', Object.keys(DIFFICULTIES), selectedDifficulty, v => selectedDifficulty = v);
  show('setupScreen');
});
document.getElementById('backToCarSelectBtn').addEventListener('click', () => show('carSelectScreen'));

document.getElementById('startMatchBtn').addEventListener('click', () => startMatch());
document.getElementById('rematchBtn').addEventListener('click', () => startMatch());
document.getElementById('mainMenuBtn').addEventListener('click', () => {
  document.getElementById('hud').classList.add('hidden');
  buildCarGrid();
  show('carSelectScreen');
});
document.getElementById('resumeBtn').addEventListener('click', () => resumeGame());
document.getElementById('quitBtn').addEventListener('click', () => {
  gameState = 'menu';
  document.getElementById('hud').classList.add('hidden');
  buildCarGrid();
  show('carSelectScreen');
});

window.addEventListener('keydown', e => {
  keys[e.key.toLowerCase()] = true;
  if (e.key === ' ') e.preventDefault();
  if (e.key === 'Escape') {
    if (gameState === 'playing') pauseGame();
    else if (gameState === 'paused') resumeGame();
  }
});
window.addEventListener('keyup', e => { keys[e.key.toLowerCase()] = false; });

function pauseGame() { gameState = 'paused'; show('pauseScreen'); }
function resumeGame() {
  gameState = 'playing';
  document.querySelectorAll('.screen').forEach(el => el.classList.add('hidden'));
}

// ---------------------------------------------------------------------
// THREE.JS SETUP
// ---------------------------------------------------------------------
function initScene() {
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x0a1020);
  scene.fog = new THREE.Fog(0x0a1020, 80, 220);

  camera = new THREE.PerspectiveCamera(70, window.innerWidth / window.innerHeight, 0.1, 500);
  camera.position.set(0, 30, -50);

  renderer = new THREE.WebGLRenderer({ canvas: document.getElementById('gameCanvas'), antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  renderer.shadowMap.enabled = true;

  const ambient = new THREE.AmbientLight(0x8899bb, 0.65);
  scene.add(ambient);

  const sun = new THREE.DirectionalLight(0xffffff, 1.0);
  sun.position.set(60, 90, -40);
  sun.castShadow = true;
  sun.shadow.mapSize.set(2048, 2048);
  sun.shadow.camera.left = -90; sun.shadow.camera.right = 90;
  sun.shadow.camera.top = 90;   sun.shadow.camera.bottom = -90;
  sun.shadow.camera.far = 250;
  scene.add(sun);

  buildArena();
  ball = createBall();

  window.addEventListener('resize', onResize);
  clock = new THREE.Clock();
  animate();
}

function onResize() {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
}

function buildArena() {
  // Field
  const fieldGeo = new THREE.PlaneGeometry(FIELD_HALF_X * 2, FIELD_HALF_Z * 2 + GOAL_DEPTH * 2);
  const fieldMat = new THREE.MeshStandardMaterial({ color: 0x14304a, roughness: 0.9 });
  const field = new THREE.Mesh(fieldGeo, fieldMat);
  field.rotation.x = -Math.PI / 2;
  field.receiveShadow = true;
  scene.add(field);

  // Center line + circle
  const lineMat = new THREE.LineBasicMaterial({ color: 0x4fc3ff });
  const centerLinePts = [ new THREE.Vector3(-FIELD_HALF_X, 0.05, 0), new THREE.Vector3(FIELD_HALF_X, 0.05, 0) ];
  scene.add(new THREE.Line(new THREE.BufferGeometry().setFromPoints(centerLinePts), lineMat));
  const circleGeo = new THREE.RingGeometry(9.9, 10.1, 48);
  const circle = new THREE.Mesh(circleGeo, new THREE.MeshBasicMaterial({ color: 0x4fc3ff, side: THREE.DoubleSide }));
  circle.rotation.x = -Math.PI / 2; circle.position.y = 0.05;
  scene.add(circle);

  // Side walls (glass-like)
  const wallMat = new THREE.MeshStandardMaterial({ color: 0x336699, transparent: true, opacity: 0.18, roughness: 0.3, metalness: 0.2 });
  function makeWall(w, h, d, x, y, z) {
    const wall = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), wallMat);
    wall.position.set(x, y, z);
    scene.add(wall);
  }
  makeWall(1, WALL_HEIGHT, FIELD_HALF_Z * 2, FIELD_HALF_X, WALL_HEIGHT / 2, 0);
  makeWall(1, WALL_HEIGHT, FIELD_HALF_Z * 2, -FIELD_HALF_X, WALL_HEIGHT / 2, 0);

  // End walls either side of the goal opening
  const endWallWidth = FIELD_HALF_X - GOAL_HALF_W;
  makeWall(endWallWidth, WALL_HEIGHT, 1, (FIELD_HALF_X + GOAL_HALF_W) / 2, WALL_HEIGHT / 2, FIELD_HALF_Z);
  makeWall(endWallWidth, WALL_HEIGHT, 1, -(FIELD_HALF_X + GOAL_HALF_W) / 2, WALL_HEIGHT / 2, FIELD_HALF_Z);
  makeWall(endWallWidth, WALL_HEIGHT, 1, (FIELD_HALF_X + GOAL_HALF_W) / 2, WALL_HEIGHT / 2, -FIELD_HALF_Z);
  makeWall(endWallWidth, WALL_HEIGHT, 1, -(FIELD_HALF_X + GOAL_HALF_W) / 2, WALL_HEIGHT / 2, -FIELD_HALF_Z);

  // Goals
  buildGoal(FIELD_HALF_Z, 0xff8a3d);   // orange goal (+z) - blue scores here
  buildGoal(-FIELD_HALF_Z, 0x4fc3ff);  // blue goal (-z) - orange scores here

  // Back nets (solid so ball can't escape)
  const netMat = new THREE.MeshStandardMaterial({ color: 0x222c3d, transparent: true, opacity: 0.5 });
  const backNet1 = new THREE.Mesh(new THREE.BoxGeometry(GOAL_HALF_W * 2 + 2, GOAL_HEIGHT, 1), netMat);
  backNet1.position.set(0, GOAL_HEIGHT / 2, FIELD_HALF_Z + GOAL_DEPTH);
  scene.add(backNet1);
  const backNet2 = backNet1.clone();
  backNet2.position.z = -(FIELD_HALF_Z + GOAL_DEPTH);
  scene.add(backNet2);
  const netSideMat = netMat;
  [1, -1].forEach(side => {
    const s1 = new THREE.Mesh(new THREE.BoxGeometry(1, GOAL_HEIGHT, GOAL_DEPTH), netSideMat);
    s1.position.set(side * GOAL_HALF_W, GOAL_HEIGHT / 2, FIELD_HALF_Z + GOAL_DEPTH / 2);
    scene.add(s1);
    const s2 = s1.clone();
    s2.position.z = -(FIELD_HALF_Z + GOAL_DEPTH / 2);
    scene.add(s2);
  });
  const roofMat = netMat;
  const roof1 = new THREE.Mesh(new THREE.BoxGeometry(GOAL_HALF_W * 2, 1, GOAL_DEPTH), roofMat);
  roof1.position.set(0, GOAL_HEIGHT, FIELD_HALF_Z + GOAL_DEPTH / 2);
  scene.add(roof1);
  const roof2 = roof1.clone();
  roof2.position.z = -(FIELD_HALF_Z + GOAL_DEPTH / 2);
  scene.add(roof2);

  // Simple stands for atmosphere
  const standMat = new THREE.MeshStandardMaterial({ color: 0x1a2233 });
  function stand(x, z, w, d) {
    const s = new THREE.Mesh(new THREE.BoxGeometry(w, 14, d), standMat);
    s.position.set(x, 7, z);
    scene.add(s);
  }
  stand(FIELD_HALF_X + 8, 0, 6, FIELD_HALF_Z * 2.3);
  stand(-FIELD_HALF_X - 8, 0, 6, FIELD_HALF_Z * 2.3);

  // Boost pads
  const padSpecs = [
    { x: 0, z: 0, big: true },
    { x: FIELD_HALF_X - 6, z: FIELD_HALF_Z - 10, big: true },
    { x: -(FIELD_HALF_X - 6), z: FIELD_HALF_Z - 10, big: true },
    { x: FIELD_HALF_X - 6, z: -(FIELD_HALF_Z - 10), big: true },
    { x: -(FIELD_HALF_X - 6), z: -(FIELD_HALF_Z - 10), big: true },
    { x: 0, z: 30, big: false }, { x: 0, z: -30, big: false },
    { x: 20, z: 0, big: false }, { x: -20, z: 0, big: false },
    { x: 14, z: 46, big: false }, { x: -14, z: 46, big: false },
    { x: 14, z: -46, big: false }, { x: -14, z: -46, big: false }
  ];
  padSpecs.forEach(spec => boostPads.push(createBoostPad(spec.x, spec.z, spec.big)));
}

function buildGoal(z, color) {
  const postMat = new THREE.MeshStandardMaterial({ color: 0xffffff, emissive: color, emissiveIntensity: 0.3 });
  const postGeo = new THREE.CylinderGeometry(0.4, 0.4, GOAL_HEIGHT, 12);
  const p1 = new THREE.Mesh(postGeo, postMat); p1.position.set(GOAL_HALF_W, GOAL_HEIGHT / 2, z); scene.add(p1);
  const p2 = new THREE.Mesh(postGeo, postMat); p2.position.set(-GOAL_HALF_W, GOAL_HEIGHT / 2, z); scene.add(p2);
  const crossGeo = new THREE.CylinderGeometry(0.4, 0.4, GOAL_HALF_W * 2, 12);
  const cross = new THREE.Mesh(crossGeo, postMat);
  cross.rotation.z = Math.PI / 2;
  cross.position.set(0, GOAL_HEIGHT, z);
  scene.add(cross);
}

function createBoostPad(x, z, big) {
  const radius = big ? 2.6 : 1.6;
  const geo = new THREE.CylinderGeometry(radius, radius, 0.3, 20);
  const mat = new THREE.MeshStandardMaterial({ color: 0xffd23f, emissive: 0xffaa00, emissiveIntensity: 0.8, transparent: true, opacity: 0.9 });
  const mesh = new THREE.Mesh(geo, mat);
  mesh.position.set(x, 0.16, z);
  scene.add(mesh);
  return { mesh, x, z, big, radius: radius + CAR_RADIUS - 1.2, cooldown: 0, amount: big ? 100 : 25 };
}

function createBall() {
  const geo = new THREE.SphereGeometry(BALL_RADIUS, 24, 24);
  const mat = new THREE.MeshStandardMaterial({ color: 0xf2f2f2, roughness: 0.35, metalness: 0.1 });
  const mesh = new THREE.Mesh(geo, mat);
  mesh.castShadow = true;
  const wire = new THREE.Mesh(
    new THREE.SphereGeometry(BALL_RADIUS * 1.001, 8, 6),
    new THREE.MeshBasicMaterial({ color: 0x222222, wireframe: true, transparent: true, opacity: 0.25 })
  );
  mesh.add(wire);
  scene.add(mesh);
  return { mesh, position: mesh.position, velocity: new THREE.Vector3(0, 0, 0) };
}

// ---------------------------------------------------------------------
// CAR CREATION
// ---------------------------------------------------------------------
function createCarMesh(typeName, teamColor) {
  const stats = CAR_TYPES[typeName];
  const group = new THREE.Group();

  const bodyMat = new THREE.MeshStandardMaterial({ color: teamColor, roughness: 0.4, metalness: 0.3 });
  const accentMat = new THREE.MeshStandardMaterial({ color: stats.accent, roughness: 0.3, metalness: 0.5, emissive: stats.accent, emissiveIntensity: 0.15 });

  const body = new THREE.Mesh(new THREE.BoxGeometry(stats.width, stats.height, stats.length), bodyMat);
  body.position.y = stats.height / 2 + 0.35;
  body.castShadow = true;
  group.add(body);

  const cabin = new THREE.Mesh(new THREE.BoxGeometry(stats.width * 0.72, stats.height * 0.7, stats.length * 0.45), accentMat);
  cabin.position.set(0, stats.height + 0.35, -stats.length * 0.05);
  cabin.castShadow = true;
  group.add(cabin);

  const stripe = new THREE.Mesh(new THREE.BoxGeometry(stats.width * 1.01, 0.15, stats.length * 0.9), accentMat);
  stripe.position.y = stats.height * 0.55 + 0.35;
  group.add(stripe);

  const wheelGeo = new THREE.CylinderGeometry(0.75, 0.75, 0.55, 16);
  const wheelMat = new THREE.MeshStandardMaterial({ color: 0x111111, roughness: 0.8 });
  const wheelOffsets = [
    [stats.width / 2 + 0.05, 0.75, stats.length / 2 - 1.0],
    [-stats.width / 2 - 0.05, 0.75, stats.length / 2 - 1.0],
    [stats.width / 2 + 0.05, 0.75, -stats.length / 2 + 1.0],
    [-stats.width / 2 - 0.05, 0.75, -stats.length / 2 + 1.0]
  ];
  const wheels = wheelOffsets.map(o => {
    const w = new THREE.Mesh(wheelGeo, wheelMat);
    w.rotation.z = Math.PI / 2;
    w.position.set(o[0], o[1], o[2]);
    w.castShadow = true;
    group.add(w);
    return w;
  });

  // boost flame (hidden unless boosting)
  const flame = new THREE.Mesh(
    new THREE.ConeGeometry(0.5, 1.6, 10),
    new THREE.MeshBasicMaterial({ color: 0x66ccff, transparent: true, opacity: 0.85 })
  );
  flame.rotation.x = Math.PI / 2;
  flame.position.set(0, stats.height * 0.5 + 0.35, stats.length / 2 + 0.8);
  flame.visible = false;
  group.add(flame);

  scene.add(group);
  return { group, wheels, flame, stats };
}

function makeCar(typeName, team, isPlayer) {
  const teamColor = team === 'blue' ? 0x2f6fe0 : 0xe0691f;
  const mesh = createCarMesh(typeName, teamColor);
  const car = {
    ...mesh,
    team,
    isPlayer,
    typeName,
    velocity: new THREE.Vector3(0, 0, 0),
    yaw: team === 'blue' ? 0 : Math.PI,
    grounded: true,
    jumpsUsed: 0,
    maxJumps: 2,
    boost: 100,
    controls: { forward: 0, turn: 0, jump: false, boost: false },
    prevJumpKey: false,
    role: 'attacker',
    aiNoise: (Math.random() - 0.5) * 0.6
  };
  allCars.push(car);
  return car;
}

function resetCarKickoff(car, index, total) {
  const spread = (index - (total - 1) / 2) * 9;
  const z = car.team === 'blue' ? -26 : 26;
  car.group.position.set(spread, CAR_REST_Y, z);
  car.yaw = car.team === 'blue' ? 0 : Math.PI;
  car.group.rotation.y = car.yaw;
  car.velocity.set(0, 0, 0);
  car.grounded = true;
  car.jumpsUsed = 0;
}

// ---------------------------------------------------------------------
// MATCH SETUP
// ---------------------------------------------------------------------
function clearCars() {
  allCars.forEach(c => scene.remove(c.group));
  allCars = [];
}

function startMatch() {
  if (!scene) initScene();
  clearCars();
  blueScore = 0; orangeScore = 0;
  matchTime = MATCH_SECONDS;
  kickoffLock = 1.2;

  const carNames = Object.keys(CAR_TYPES);

  const blueCars = [];
  const orangeCars = [];

  playerCar = makeCar(selectedCar, 'blue', true);
  blueCars.push(playerCar);
  for (let i = 1; i < selectedTeamSize; i++) {
    blueCars.push(makeCar(carNames[Math.floor(Math.random() * carNames.length)], 'blue', false));
  }
  for (let i = 0; i < selectedTeamSize; i++) {
    orangeCars.push(makeCar(carNames[Math.floor(Math.random() * carNames.length)], 'orange', false));
  }

  if (blueCars.length > 1) blueCars[blueCars.length - 1].role = 'defender';
  if (orangeCars.length > 1) orangeCars[orangeCars.length - 1].role = 'defender';

  blueCars.forEach((c, i) => resetCarKickoff(c, i, blueCars.length));
  orangeCars.forEach((c, i) => resetCarKickoff(c, i, orangeCars.length));

  resetBall();

  document.getElementById('hud').classList.remove('hidden');
  document.querySelectorAll('.screen').forEach(el => el.classList.add('hidden'));
  gameState = 'playing';
}

function resetBall() {
  ball.position.set(0, BALL_RADIUS + 6, 0);
  ball.velocity.set(0, 0, 0);
}

function endMatch() {
  gameState = 'ended';
  document.getElementById('finalScoreText').textContent = `${blueScore} - ${orangeScore}`;
  const winnerEl = document.getElementById('winnerText');
  if (blueScore > orangeScore) winnerEl.textContent = 'BLUE WINS!';
  else if (orangeScore > blueScore) winnerEl.textContent = 'ORANGE WINS!';
  else winnerEl.textContent = 'DRAW!';
  document.getElementById('hud').classList.add('hidden');
  show('resultScreen');
}

// ---------------------------------------------------------------------
// PHYSICS
// ---------------------------------------------------------------------
function updateCarPhysics(car, dt) {
  const stats = car.stats;
  const ctl = car.controls;

  const turnRate = BASE_TURN_RATE * stats.turnMul * (car.isPlayer ? 1 : (car.aiTurnMul || 1));

  car.yaw += ctl.turn * turnRate * dt;
  car.group.rotation.y = car.yaw;

  const forward = new THREE.Vector3(Math.sin(car.yaw), 0, Math.cos(car.yaw));

  const boosting = ctl.boost && car.boost > 0 && ctl.forward > 0;
  const maxSpeed = (boosting ? BASE_BOOST_MAX_SPEED : BASE_MAX_SPEED) * stats.speedMul;
  const accel = (boosting ? BASE_ACCEL * 1.8 : BASE_ACCEL) * stats.accelMul;

  if (ctl.forward !== 0) {
    car.velocity.x += forward.x * ctl.forward * accel * dt;
    car.velocity.z += forward.z * ctl.forward * accel * dt;
  } else {
    // friction
    car.velocity.x *= Math.max(0, 1 - dt * 2.2);
    car.velocity.z *= Math.max(0, 1 - dt * 2.2);
  }

  const horizSpeed = Math.sqrt(car.velocity.x * car.velocity.x + car.velocity.z * car.velocity.z);
  if (horizSpeed > maxSpeed) {
    const scale = maxSpeed / horizSpeed;
    car.velocity.x *= scale;
    car.velocity.z *= scale;
  }

  if (boosting) {
    car.boost = Math.max(0, car.boost - BOOST_DRAIN * dt);
    car.flame.visible = true;
  } else {
    car.boost = Math.min(100, car.boost + BOOST_REGEN * dt);
    car.flame.visible = false;
  }

  // jump (edge-triggered)
  if (ctl.jump && !car.prevJumpKey && car.jumpsUsed < car.maxJumps) {
    car.velocity.y = BASE_JUMP_VELOCITY * stats.jumpMul * (car.jumpsUsed === 0 ? 1 : 0.78);
    car.jumpsUsed++;
    car.grounded = false;
  }
  car.prevJumpKey = ctl.jump;

  car.velocity.y += GRAVITY * dt;
  car.group.position.x += car.velocity.x * dt;
  car.group.position.y += car.velocity.y * dt;
  car.group.position.z += car.velocity.z * dt;

  if (car.group.position.y <= CAR_REST_Y) {
    car.group.position.y = CAR_REST_Y;
    car.velocity.y = 0;
    car.grounded = true;
    car.jumpsUsed = 0;
  }

  const limX = FIELD_HALF_X - 2;
  const limZ = FIELD_HALF_Z + GOAL_DEPTH - 2;
  if (car.group.position.x > limX) { car.group.position.x = limX; car.velocity.x *= -0.3; }
  if (car.group.position.x < -limX) { car.group.position.x = -limX; car.velocity.x *= -0.3; }
  if (car.group.position.z > limZ) { car.group.position.z = limZ; car.velocity.z *= -0.3; }
  if (car.group.position.z < -limZ) { car.group.position.z = -limZ; car.velocity.z *= -0.3; }

  // wheel roll animation
  const rollSpeed = horizSpeed * dt * 0.6;
  car.wheels.forEach(w => w.rotation.x += rollSpeed);
}

function updateBallPhysics(dt) {
  ball.velocity.y += BALL_GRAVITY * dt;
  ball.position.x += ball.velocity.x * dt;
  ball.position.y += ball.velocity.y * dt;
  ball.position.z += ball.velocity.z * dt;

  if (ball.position.y <= BALL_RADIUS) {
    ball.position.y = BALL_RADIUS;
    ball.velocity.y = Math.abs(ball.velocity.y) * 0.72;
    ball.velocity.x *= 0.985;
    ball.velocity.z *= 0.985;
  }

  const limX = FIELD_HALF_X - BALL_RADIUS;
  if (ball.position.x > limX) { ball.position.x = limX; ball.velocity.x *= -0.75; }
  if (ball.position.x < -limX) { ball.position.x = -limX; ball.velocity.x *= -0.75; }

  const inGoalX = Math.abs(ball.position.x) < GOAL_HALF_W - BALL_RADIUS * 0.4;
  const limZ = FIELD_HALF_Z - BALL_RADIUS;
  const netLimZ = FIELD_HALF_Z + GOAL_DEPTH - BALL_RADIUS;

  if (!inGoalX) {
    if (ball.position.z > limZ) { ball.position.z = limZ; ball.velocity.z *= -0.75; }
    if (ball.position.z < -limZ) { ball.position.z = -limZ; ball.velocity.z *= -0.75; }
  } else {
    if (ball.position.z > netLimZ) { ball.position.z = netLimZ; ball.velocity.z *= -0.6; }
    if (ball.position.z < -netLimZ) { ball.position.z = -netLimZ; ball.velocity.z *= -0.6; }
  }

  // gentle rolling spin for visual feedback
  const speed = Math.sqrt(ball.velocity.x ** 2 + ball.velocity.z ** 2);
  if (speed > 0.05) {
    const axis = new THREE.Vector3(-ball.velocity.z, 0, ball.velocity.x).normalize();
    ball.mesh.rotateOnWorldAxis(axis, speed * dt * 0.15);
  }

  // air drag
  ball.velocity.x *= 0.999;
  ball.velocity.z *= 0.999;
}

function handleCarBallCollisions() {
  allCars.forEach(car => {
    const carPos = car.group.position;
    const diff = new THREE.Vector3().subVectors(ball.position, carPos);
    diff.y *= 0.6; // flatten a little so ground hits feel right
    const dist = diff.length();
    const minDist = BALL_RADIUS + CAR_RADIUS;
    if (dist < minDist && dist > 0.0001) {
      const normal = diff.clone().normalize();
      const overlap = minDist - dist;
      ball.position.addScaledVector(normal, overlap);

      const carSpeed = car.velocity.length();
      const impact = Math.max(carSpeed * 1.5, 8) + 4;
      ball.velocity.addScaledVector(normal, impact);
      ball.velocity.y += Math.max(impact * 0.22, 2);

      car.velocity.multiplyScalar(0.82);
    }
  });
}

function updateBoostPads(dt) {
  boostPads.forEach(pad => {
    if (pad.cooldown > 0) {
      pad.cooldown -= dt;
      pad.mesh.visible = false;
      if (pad.cooldown <= 0) pad.mesh.visible = true;
      return;
    }
    allCars.forEach(car => {
      const dx = car.group.position.x - pad.x;
      const dz = car.group.position.z - pad.z;
      if (Math.sqrt(dx * dx + dz * dz) < pad.radius && car.boost < 100) {
        car.boost = Math.min(100, car.boost + pad.amount);
        pad.cooldown = pad.big ? 8 : 4;
      }
    });
    pad.mesh.rotation.y += dt * 1.2;
  });
}

function checkGoals() {
  if (kickoffLock > 0) return;
  const inGoalX = Math.abs(ball.position.x) < GOAL_HALF_W;
  if (inGoalX && ball.position.z > FIELD_HALF_Z + GOAL_DEPTH * 0.55) {
    blueScore++;
    flashBanner('BLUE SCORES!', '#4fc3ff');
    resetAfterGoal();
  } else if (inGoalX && ball.position.z < -(FIELD_HALF_Z + GOAL_DEPTH * 0.55)) {
    orangeScore++;
    flashBanner('ORANGE SCORES!', '#ff8a3d');
    resetAfterGoal();
  }
}

function resetAfterGoal() {
  resetBall();
  const blueCars = allCars.filter(c => c.team === 'blue');
  const orangeCars = allCars.filter(c => c.team === 'orange');
  blueCars.forEach((c, i) => resetCarKickoff(c, i, blueCars.length));
  orangeCars.forEach((c, i) => resetCarKickoff(c, i, orangeCars.length));
  kickoffLock = 1.5;
}

function flashBanner(text, color) {
  const b = document.getElementById('banner');
  b.textContent = text;
  b.style.color = color;
  b.style.opacity = '1';
  setTimeout(() => { b.style.opacity = '0'; }, 1400);
}

// ---------------------------------------------------------------------
// INPUT (PLAYER)
// ---------------------------------------------------------------------
function readPlayerInput() {
  const c = playerCar.controls;
  c.forward = 0;
  if (keys['w']) c.forward += 1;
  if (keys['s']) c.forward -= 1;
  c.turn = 0;
  if (keys['a']) c.turn -= 1;
  if (keys['d']) c.turn += 1;
  c.jump = !!keys[' '];
  c.boost = !!keys['shift'];
}

// ---------------------------------------------------------------------
// BOT AI
// ---------------------------------------------------------------------
function normalizeAngle(a) {
  while (a > Math.PI) a -= Math.PI * 2;
  while (a < -Math.PI) a += Math.PI * 2;
  return a;
}

function updateBotAI(car, dt) {
  const diff = DIFFICULTIES[selectedDifficulty];
  car.aiTurnMul = diff.turnMul;

  const attackSign = car.team === 'blue' ? 1 : -1; // direction of opponent goal
  let targetX, targetZ;

  const ballOnOpponentSide = (ball.position.z * attackSign) > 6;

  if (car.role === 'defender' && ballOnOpponentSide) {
    targetX = ball.position.x * 0.35;
    targetZ = -attackSign * (FIELD_HALF_Z - 18);
  } else {
    const predicted = new THREE.Vector3(
      ball.position.x + ball.velocity.x * 0.25,
      0,
      ball.position.z + ball.velocity.z * 0.25
    );
    targetX = predicted.x + car.aiNoise * (1 - diff.accuracy) * 10;
    targetZ = predicted.z + car.aiNoise * (1 - diff.accuracy) * 10;
  }

  const dx = targetX - car.group.position.x;
  const dz = targetZ - car.group.position.z;
  const dist = Math.sqrt(dx * dx + dz * dz);
  const desiredYaw = Math.atan2(dx, dz);
  const yawDiff = normalizeAngle(desiredYaw - car.yaw);

  car.controls.turn = Math.max(-1, Math.min(1, yawDiff * 2.2));
  car.controls.forward = dist > 2 ? 1 : (dist > 0.5 ? 0.3 : 0);

  const ballDist = ball.position.distanceTo(car.group.position);
  car.controls.boost = dist > 14 && car.boost > 25 && Math.random() < diff.boostChance * dt * 12;
  car.controls.jump = ballDist < 7 && ball.position.y > 2.5 && Math.random() < diff.jumpChance * dt * 10;

}

// ---------------------------------------------------------------------
// CAMERA
// ---------------------------------------------------------------------
const camTarget = new THREE.Vector3();
const camDesired = new THREE.Vector3();
function updateCamera(dt) {
  if (!playerCar) return;
  const forward = new THREE.Vector3(Math.sin(playerCar.yaw), 0, Math.cos(playerCar.yaw));
  camDesired.copy(playerCar.group.position)
    .addScaledVector(forward, -16)
    .add(new THREE.Vector3(0, 8.5, 0));
  camera.position.lerp(camDesired, Math.min(1, dt * 4));
  camTarget.copy(playerCar.group.position).addScaledVector(forward, 6).add(new THREE.Vector3(0, 1.5, 0));
  camera.lookAt(camTarget);
}

// ---------------------------------------------------------------------
// HUD
// ---------------------------------------------------------------------
function updateHUD() {
  document.getElementById('blueScoreEl').textContent = blueScore;
  document.getElementById('orangeScoreEl').textContent = orangeScore;
  const mm = Math.floor(Math.max(0, matchTime) / 60);
  const ss = Math.floor(Math.max(0, matchTime) % 60).toString().padStart(2, '0');
  document.getElementById('timerEl').textContent = `${mm}:${ss}`;
  document.getElementById('boostFill').style.width = playerCar ? playerCar.boost + '%' : '0%';
  if (playerCar) {
    const spd = Math.round(Math.sqrt(playerCar.velocity.x ** 2 + playerCar.velocity.z ** 2) * 11);
    document.getElementById('speedVal').textContent = spd;
  }
}

// ---------------------------------------------------------------------
// MAIN LOOP
// ---------------------------------------------------------------------
function animate() {
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(), 0.05);

  if (gameState === 'playing') {
    if (kickoffLock > 0) kickoffLock -= dt;

    readPlayerInput();
    allCars.forEach(car => {
      if (!car.isPlayer) updateBotAI(car, dt);
      updateCarPhysics(car, dt);
    });

    if (kickoffLock <= 0) {
      updateBallPhysics(dt);
      handleCarBallCollisions();
      checkGoals();
    } else {
      ball.velocity.set(0, ball.velocity.y, 0);
      updateBallPhysics(dt);
    }

    updateBoostPads(dt);
    updateCamera(dt);
    updateHUD();

    matchTime -= dt;
    if (matchTime <= 0) endMatch();
  }

  renderer.render(scene, camera);
}

// Kick things off at the instructions screen (already visible by default).
</script>
</body>
</html>
