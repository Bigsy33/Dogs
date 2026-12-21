# Dogs
Dogs of the Seas test
index.html (Complete Single-File Game)

html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Dogs of the Sea" />
  <title>Dogs of the Sea</title>
  <style>
    :root {
      --bg-dark: #0b192c;
      --bg-panel: #132743;
      --bg-card: #1b365d;
      --accent-gold: #f5b041;
      --accent-red: #e74c3c;
      --accent-green: #2ecc71;
      --accent-blue: #3498db;
      --text-light: #ecf0f1;
      --text-muted: #95a5a6;
      --border: #2c4c7a;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg-dark);
      color: var(--text-light);
      height: 100dvh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      padding-top: env(safe-area-inset-top);
      padding-bottom: env(safe-area-inset-bottom);
    }

    /* Top Resource Header */
    header {
      background: var(--bg-panel);
      border-bottom: 1px solid var(--border);
      padding: 8px 12px;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
      font-size: 12px;
      font-weight: 700;
      z-index: 10;
    }

    .res-pill {
      background: rgba(0, 0, 0, 0.3);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 5px 6px;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .res-label {
      font-size: 9px;
      text-transform: uppercase;
      color: var(--text-muted);
      letter-spacing: 0.5px;
    }

    .res-val {
      font-size: 13px;
      color: var(--accent-gold);
      margin-top: 1px;
    }

    /* Main Viewport */
    main {
      flex: 1;
      overflow-y: auto;
      padding: 12px;
      position: relative;
    }

    .tab-content {
      display: none;
      flex-direction: column;
      gap: 12px;
      padding-bottom: 20px;
    }

    .tab-content.active {
      display: flex;
    }

    h2 {
      font-size: 18px;
      color: var(--accent-gold);
      border-bottom: 1px solid var(--border);
      padding-bottom: 6px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.25);
    }

    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
    }

    .card-title {
      font-weight: 700;
      font-size: 15px;
    }

    .card-sub {
      font-size: 12px;
      color: var(--text-muted);
      margin-bottom: 10px;
      line-height: 1.4;
    }

    button {
      background: var(--accent-gold);
      color: #111;
      border: none;
      border-radius: 8px;
      padding: 10px 14px;
      font-weight: 700;
      font-size: 13px;
      cursor: pointer;
      transition: transform 0.1s, opacity 0.2s;
      width: 100%;
    }

    button:active {
      transform: scale(0.97);
    }

    button:disabled {
      background: #4a5568;
      color: #a0aec0;
      cursor: not-allowed;
      transform: none;
    }

    button.btn-danger {
      background: var(--accent-red);
      color: white;
    }

    button.btn-blue {
      background: var(--accent-blue);
      color: white;
    }

    button.btn-green {
      background: var(--accent-green);
      color: #0b192c;
    }

    .btn-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    /* Sea Map Canvas */
    #sea-canvas-wrap {
      position: relative;
      width: 100%;
      height: 340px;
      background: radial-gradient(circle at center, #144272 0%, #0a2647 100%);
      border: 2px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
    }

    /* Combat Overlay */
    #combat-modal {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(8, 18, 32, 0.96);
      z-index: 100;
      flex-direction: column;
      justify-content: space-between;
      padding: calc(16px + env(safe-area-inset-top)) 16px calc(16px + env(safe-area-inset-bottom));
    }

    #combat-modal.active {
      display: flex;
    }

    .hp-bar-bg {
      width: 100%;
      height: 14px;
      background: #222;
      border-radius: 7px;
      overflow: hidden;
      border: 1px solid #444;
      margin-top: 4px;
    }

    .hp-bar-fill {
      height: 100%;
      background: var(--accent-green);
      transition: width 0.25s ease;
    }

    .hp-bar-fill.enemy {
      background: var(--accent-red);
    }

    #combat-log {
      flex: 1;
      background: rgba(0, 0, 0, 0.4);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px;
      margin: 12px 0;
      overflow-y: auto;
      font-size: 13px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .log-entry {
      padding-bottom: 4px;
      border-bottom: 1px solid rgba(255,255,255,0.06);
    }

    /* Bottom Navigation */
    nav {
      background: var(--bg-panel);
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      padding: 6px 4px;
    }

    .nav-btn {
      background: transparent;
      color: var(--text-muted);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
      font-size: 11px;
      padding: 6px 2px;
      border-radius: 8px;
    }

    .nav-btn.active {
      color: var(--accent-gold);
      background: rgba(245, 176, 65, 0.12);
    }

    .nav-icon {
      font-size: 18px;
    }

    /* Toast Notification */
    #toast {
      position: fixed;
      top: calc(64px + env(safe-area-inset-top));
      left: 50%;
      transform: translateX(-50%);
      background: var(--accent-gold);
      color: #111;
      padding: 8px 16px;
      border-radius: 20px;
      font-weight: 700;
      font-size: 13px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.4);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s;
      z-index: 200;
      white-space: nowrap;
    }

    #toast.show {
      opacity: 1;
    }
  </style>
</head>
<body>

  <!-- Top Resource Bar -->
  <header>
    <div class="res-pill">
      <span class="res-label">Gold</span>
      <span class="res-val" id="res-gold">250</span>
    </div>
    <div class="res-pill">
      <span class="res-label">Timber</span>
      <span class="res-val" id="res-wood">100</span>
    </div>
    <div class="res-pill">
      <span class="res-label">Iron</span>
      <span class="res-val" id="res-iron">50</span>
    </div>
    <div class="res-pill">
      <span class="res-label">Rum</span>
      <span class="res-val" id="res-rum">40</span>
    </div>
  </header>

  <div id="toast">Notification</div>

  <!-- Main Content Screens -->
  <main>
    <!-- TAB 1: HOME BAY (RESOURCE MANAGEMENT) -->
    <section id="tab-bay" class="tab-content active">
      <h2>Home Bay Production <span>⚓ Lv.<span id="bay-level">1</span></span></h2>
      <p class="card-sub">Your island outpost automatically produces resources every second. Upgrade facilities to fund your fleet and repair battle damage.</p>

      <div class="card">
        <div class="card-header">
          <span class="card-title">🪵 Sawmill (Timber)</span>
          <span style="color:var(--accent-green); font-size:12px;">+<span id="rate-wood">2</span>/sec</span>
        </div>
        <div class="card-sub">Level <span id="lvl-sawmill">1</span> — Harvests tropical hardwood for hull repairs and ship upgrades.</div>
        <button id="btn-up-sawmill" onclick="upgradeBuilding('sawmill')">Upgrade (50 Gold, 30 Timber)</button>
      </div>

      <div class="card">
        <div class="card-header">
          <span class="card-title">⛏️ Iron Foundry (Iron)</span>
          <span style="color:var(--accent-green); font-size:12px;">+<span id="rate-iron">1</span>/sec</span>
        </div>
        <div class="card-sub">Level <span id="lvl-foundry">1</span> — Smelts ore for cannonballs and reinforced armor plating.</div>
        <button id="btn-up-foundry" onclick="upgradeBuilding('foundry')">Upgrade (80 Gold, 50 Timber)</button>
      </div>

      <div class="card">
        <div class="card-header">
          <span class="card-title">🍺 Sugar Distillery (Rum)</span>
          <span style="color:var(--accent-green); font-size:12px;">+<span id="rate-rum">1</span>/sec</span>
        </div>
        <div class="card-sub">Level <span id="lvl-distillery">1</span> — Brews spiced rum to keep crew morale high and sell at ports.</div>
        <button id="btn-up-distillery" onclick="upgradeBuilding('distillery')">Upgrade (60 Gold, 40 Timber)</button>
      </div>

      <div class="card">
        <div class="card-header">
          <span class="card-title">💰 Smuggler's Tax Office</span>
          <span style="color:var(--accent-green); font-size:12px;">+<span id="rate-gold">3</span>/sec</span>
        </div>
        <div class="card-sub">Level <span id="lvl-tax">1</span> — Collects harbor fees from passing privateers.</div>
        <button id="btn-up-tax" onclick="upgradeBuilding('tax')">Upgrade (100 Gold, 40 Iron)</button>
      </div>
    </section>

    <!-- TAB 2: CARIBBEAN SEA (EXPLORATION & COMBAT) -->
    <section id="tab-sea" class="tab-content">
Use code with caution.
Caribbean Waters Hull: 100/100
Tap anywhere on the sea to sail your flagship. Intercept rival ships for plunder or dock at ports to trade.
🔭 Hunt Pirates
🛠️ Repair Hull (25 Timber)
🏴‍☠️ Active Bounty Board

Patrolling calm waters. Tap "Hunt Pirates" or steer into an enemy ship on the map to engage!
Flagship & Armory Sloop
🛡️ Reinforced Hull
Max HP: 100

Increases ship durability in prolonged naval duels.
Upgrade Hull (100 Gold, 60 Timber)
💣 Heavy Broadside Cannons
Damage: 18

Increases standard cannon volley damage.
Upgrade Cannons (120 Gold, 50 Iron)
⚔️ Cutlass & Crew Morale
Boarding Power: 22

Boosts close-quarters boarding attacks and loot bonuses.
Train Crew (90 Gold, 50 Rum)
Port Royal Exchange
Sell surplus island goods for gold or buy emergency war supplies.
Sell 50 Timber
+40 Gold

Sell Timber
Sell 30 Iron
+55 Gold

Sell Iron
Sell 30 Rum
+65 Gold

Sell Rum
Buy Emergency Supply Crate
+40 Timber, +25 Iron

Buy Crate (100 Gold)

Pirate Brigantine


Enemy Hull
100 / 100





Your Flagship Hull
100 / 100




💣 Broadside (5 Iron)
⚔️ Board Ship (5 Rum)


🛠️ Brace & Patch (10 Wood)
🏳️ Flee Battle


🏝️
Home Bay


🧭
Sea Map


⛵
Shipyard


⚖️
Trade

// --- GAME STATE ---
const defaultState = {
gold: 250,
wood: 100,
iron: 50,
rum: 40,
buildings: {
sawmill: 1,
foundry: 1,
distillery: 1,
tax: 1
},
ship: {
hp: 100,
maxHp: 100,
dmg: 18,
crew: 22,
hullLvl: 1,
cannonLvl: 1,
crewLvl: 1
},
wins: 0
};
let state = JSON.parse(localStorage.getItem('dogsOfTheSeaSave')) || JSON.parse(JSON.stringify(defaultState));
function saveGame() {
localStorage.setItem('dogsOfTheSeaSave', JSON.stringify(state));
}
function showToast(msg) {
const t = document.getElementById('toast');
t.textContent = msg;
t.classList.add('show');
setTimeout(() => t.classList.remove('show'), 2200);
}
// --- NAVIGATION ---
function switchTab(tabId, btn) {
document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
document.querySelectorAll('.nav-btn').forEach(el => el.classList.remove('active'));
document.getElementById('tab-' + tabId).classList.add('active');
btn.classList.add('active');
if (tabId === 'sea') resizeCanvas();
updateUI();
}
// --- RESOURCE PRODUCTION LOOP ---
function getRates() {
return {
wood: state.buildings.sawmill * 2,
iron: state.buildings.foundry * 1,
rum: state.buildings.distillery * 1,
gold: state.buildings.tax * 3
};
}
setInterval(() => {
const r = getRates();
state.wood += r.wood;
state.iron += r.iron;
state.rum += r.rum;
state.gold += r.gold;
updateUI();
saveGame();
}, 1000);
// --- BUILDING UPGRADES ---
function getBuildingCost(type) {
const lvl = state.buildings[type];
if (type === 'sawmill') return { gold: lvl * 50, wood: lvl * 30 };
if (type === 'foundry') return { gold: lvl * 80, wood: lvl * 50 };
if (type === 'distillery') return { gold: lvl * 60, wood: lvl * 40 };
if (type === 'tax') return { gold: lvl * 100, iron: lvl * 40 };
}
function upgradeBuilding(type) {
const cost = getBuildingCost(type);
if ((cost.gold && state.gold < cost.gold) ||
(cost.wood && state.wood < cost.wood) ||
(cost.iron && state.iron < cost.iron)) {
showToast("Not enough resources!");
return;
}
if (cost.gold) state.gold -= cost.gold;
if (cost.wood) state.wood -= cost.wood;
if (cost.iron) state.iron -= cost.iron;
state.buildings[type]++;
showToast("Facility Upgraded!");
updateUI();
saveGame();
}
// --- SHIP UPGRADES ---
function upgradeShip(stat) {
if (stat === 'hull') {
const g = state.ship.hullLvl * 100;
const w = state.ship.hullLvl * 60;
if (state.gold < g || state.wood < w) return showToast("Need more Gold & Timber!");
state.gold -= g;
state.wood -= w;
state.ship.hullLvl++;
state.ship.maxHp += 35;
state.ship.hp = state.ship.maxHp;
} else if (stat === 'cannons') {
const g = state.ship.cannonLvl * 120;
const i = state.ship.cannonLvl * 50;
if (state.gold < g || state.iron < i) return showToast("Need more Gold & Iron!");
state.gold -= g;
state.iron -= i;
state.ship.cannonLvl++;
state.ship.dmg += 8;
} else if (stat === 'crew') {
const g = state.ship.crewLvl * 90;
const r = state.ship.crewLvl * 50;
if (state.gold < g || state.rum < r) return showToast("Need more Gold & Rum!");
state.gold -= g;
state.rum -= r;
state.ship.crewLvl++;
state.ship.crew += 10;
}
showToast("Flagship Upgraded!");
updateUI();
saveGame();
}
function repairShip() {
if (state.ship.hp >= state.ship.maxHp) return showToast("Hull already at 100%!");
if (state.wood < 25) return showToast("Need 25 Timber to repair!");
state.wood -= 25;
state.ship.hp = Math.min(state.ship.maxHp, state.ship.hp + 40);
showToast("Hull repaired (+40 HP)");
updateUI();
saveGame();
}
// --- TRADING ---
function tradeResource(res, amount, goldGain) {
if (state[res] < Math.abs(amount)) return showToast("Not enough " + res + "!");
state[res] += amount;
state.gold += goldGain;
showToast(Sold for +${goldGain} Gold!);
updateUI();
saveGame();
}
function buyCrate() {
if (state.gold < 100) return showToast("Need 100 Gold!");
state.gold -= 100;
state.wood += 40;
state.iron += 25;
showToast("Supply crate delivered!");
updateUI();
saveGame();
}
// --- SEA MAP & NAVIGATION ---
const canvas = document.getElementById('sea-canvas');
const ctx = canvas.getContext('2d');
let playerPos = { x: 150, y: 170, tx: 150, ty: 170 };
let enemies = [
{ x: 240, y: 90, name: "Smuggler Sloop", tier: 1 },
{ x: 80, y: 260, name: "Corsair Brigantine", tier: 2 }
];
function resizeCanvas() {
const rect = canvas.parentElement.getBoundingClientRect();
canvas.width = rect.width;
canvas.height = rect.height;
}
canvas.addEventListener('pointerdown', (e) => {
const rect = canvas.getBoundingClientRect();
playerPos.tx = e.clientX - rect.left;
playerPos.ty = e.clientY - rect.top;
});
function spawnEnemy() {
const names = ["Cutthroat Sloop", "Armada Schooner", "Blackbeard's Galleon", "Ironclad Privateer"];
const tier = Math.min(4, Math.floor(state.wins / 2) + 1);
enemies.push({
x: 40 + Math.random() * (canvas.width - 80),
y: 40 + Math.random() * (canvas.height - 80),
name: names[Math.floor(Math.random() * names.length)],
tier: tier
});
showToast("Enemy vessel spotted on horizon!");
}
function seaLoop() {
if (document.getElementById('tab-sea').classList.contains('active')) {
ctx.clearRect(0, 0, canvas.width, canvas.height);
// Draw Home Island
ctx.fillStyle = "#2ecc71";
ctx.beginPath();
ctx.arc(45, 50, 26, 0, Math.PI * 2);
ctx.fill();
ctx.fillStyle = "#fff";
ctx.font = "11px sans-serif";
ctx.fillText("Home Bay", 20, 88);
// Move Player Ship
const dx = playerPos.tx - playerPos.x;
const dy = playerPos.ty - playerPos.y;
const dist = Math.hypot(dx, dy);
if (dist > 2) {
playerPos.x += (dx / dist) * 1.8;
playerPos.y += (dy / dist) * 1.8;
}
// Draw Destination Marker
if (dist > 5) {
ctx.strokeStyle = "rgba(245, 176, 65, 0.5)";
ctx.beginPath();
ctx.arc(playerPos.tx, playerPos.ty, 8, 0, Math.PI * 2);
ctx.stroke();
}
// Draw Player Ship
ctx.fillStyle = "#f5b041";
ctx.beginPath();
ctx.arc(playerPos.x, playerPos.y, 11, 0, Math.PI * 2);
ctx.fill();
ctx.fillStyle = "#fff";
ctx.fillText("You", playerPos.x - 10, playerPos.y - 15);
// Draw & Check Enemies
for (let i = enemies.length - 1; i >= 0; i--) {
const en = enemies[i];
ctx.fillStyle = "#e74c3c";
ctx.beginPath();
ctx.arc(en.x, en.y, 11, 0, Math.PI * 2);
ctx.fill();
ctx.fillStyle = "#ffcccc";
ctx.fillText(en.name, en.x - 30, en.y - 15);
if (Math.hypot(playerPos.x - en.x, playerPos.y - en.y) < 22) {
enemies.splice(i, 1);
startCombat(en);
break;
}
}
}
requestAnimationFrame(seaLoop);
}
// --- TACTICAL COMBAT SYSTEM ---
let currentEnemy = null;
function startCombat(enemy) {
if (state.ship.hp <= 10) {
showToast("Ship too damaged! Repair at Home Bay first.");
return;
}
const scale = 1 + (state.wins * 0.15);
currentEnemy = {
name: enemy.name,
hp: Math.round(75 * scale),
maxHp: Math.round(75 * scale),
dmg: Math.round(12 * scale),
rewardGold: Math.round(90 * scale),
rewardRes: Math.round(35 * scale)
};
document.getElementById('enemy-name').textContent = currentEnemy.name;
document.getElementById('combat-log').innerHTML = <div class="log-entry">⚔️ Engaged <strong>${currentEnemy.name}</strong>! Choose your tactical maneuver.</div>;
updateCombatUI();
document.getElementById('combat-modal').classList.add('active');
}
function addLog(msg) {
const log = document.getElementById('combat-log');
log.innerHTML += <div class="log-entry">${msg}</div>;
log.scrollTop = log.scrollHeight;
}
function combatAction(type) {
if (!currentEnemy) return;
if (type === 'broadside') {
if (state.iron < 5) return showToast("Need 5 Iron for cannonballs!");
state.iron -= 5;
const dmg = state.ship.dmg + Math.floor(Math.random() * 8);
currentEnemy.hp -= dmg;
addLog(💣 You fired a broadside for <strong>${dmg} damage</strong>!);
} else if (type === 'board') {
if (state.rum < 5) return showToast("Need 5 Rum to rally crew!");
state.rum -= 5;
const dmg = state.ship.crew + Math.floor(Math.random() * 12);
currentEnemy.hp -= dmg;
addLog(⚔️ Your crew swung aboard for <strong>${dmg} melee damage</strong>!);
} else if (type === 'repair') {
if (state.wood < 10) return showToast("Need 10 Timber!");
state.wood -= 10;
const heal = 25;
state.ship.hp = Math.min(state.ship.maxHp, state.ship.hp + heal);
addLog(🛠️ Crew patched the hull for <strong>+${heal} HP</strong>!);
} else if (type === 'flee') {
addLog(🏳️ You turned into the wind and escaped!);
setTimeout(endCombat, 700);
return;
}
// Check Victory
if (currentEnemy.hp <= 0) {
currentEnemy.hp = 0;
updateCombatUI();
state.gold += currentEnemy.rewardGold;
state.wood += currentEnemy.rewardRes;
state.iron += Math.floor(currentEnemy.rewardRes / 2);
state.wins++;
addLog(🏆 <strong>VICTORY!</strong> Plundered +${currentEnemy.rewardGold} Gold & +${currentEnemy.rewardRes} Timber!);
saveGame();
setTimeout(() => {
endCombat();
spawnEnemy();
}, 1400);
return;
}
// Enemy Counter-Attack
const eDmg = Math.max(4, currentEnemy.dmg + Math.floor(Math.random() * 6) - Math.floor(state.ship.hullLvl * 1.5));
state.ship.hp -= eDmg;
addLog(🔥 ${currentEnemy.name} returned fire for <strong>${eDmg} damage</strong>!);
if (state.ship.hp <= 0) {
state.ship.hp = 15;
addLog(💀 Your flagship was crippled and limped back to Home Bay!);
saveGame();
setTimeout(endCombat, 1400);
return;
}
updateCombatUI();
updateUI();
saveGame();
}
function endCombat() {
currentEnemy = null;
document.getElementById('combat-modal').classList.remove('active');
updateUI();
}
function updateCombatUI() {
if (!currentEnemy) return;
document.getElementById('enemy-hp-text').textContent = ${currentEnemy.hp} / ${currentEnemy.maxHp};
document.getElementById('enemy-hp-bar').style.width = ${(currentEnemy.hp / currentEnemy.maxHp) * 100}%;
document.getElementById('player-hp-text').textContent = ${state.ship.hp} / ${state.ship.maxHp};
document.getElementById('player-hp-bar').style.width = ${(state.ship.hp / state.ship.maxHp) * 100}%;
}
// --- UI SYNC ---
function updateUI() {
document.getElementById('res-gold').textContent = Math.floor(state.gold);
document.getElementById('res-wood').textContent = Math.floor(state.wood);
document.getElementById('res-iron').textContent = Math.floor(state.iron);
document.getElementById('res-rum').textContent = Math.floor(state.rum);
const rates = getRates();
document.getElementById('rate-wood').textContent = rates.wood;
document.getElementById('rate-iron').textContent = rates.iron;
document.getElementById('rate-rum').textContent = rates.rum;
document.getElementById('rate-gold').textContent = rates.gold;
document.getElementById('lvl-sawmill').textContent = state.buildings.sawmill;
document.getElementById('lvl-foundry').textContent = state.buildings.foundry;
document.getElementById('lvl-distillery').textContent = state.buildings.distillery;
document.getElementById('lvl-tax').textContent = state.buildings.tax;
const totalLvl = Math.floor((state.buildings.sawmill + state.buildings.foundry + state.buildings.distillery + state.buildings.tax) / 4);
document.getElementById('bay-level').textContent = totalLvl;
const cSaw = getBuildingCost('sawmill');
document.getElementById('btn-up-sawmill').textContent = Upgrade (${cSaw.gold} Gold, ${cSaw.wood} Timber);
const cFnd = getBuildingCost('foundry');
document.getElementById('btn-up-foundry').textContent = Upgrade (${cFnd.gold} Gold, ${cFnd.wood} Timber);
const cDst = getBuildingCost('distillery');
document.getElementById('btn-up-distillery').textContent = Upgrade (${cDst.gold} Gold, ${cDst.wood} Timber);
const cTax = getBuildingCost('tax');
document.getElementById('btn-up-tax').textContent = Upgrade (${cTax.gold} Gold, ${cTax.iron} Iron);
// Ship stats
document.getElementById('ship-hp-badge').textContent = Hull: ${state.ship.hp}/${state.ship.maxHp};
document.getElementById('stat-maxhp').textContent = state.ship.maxHp;
document.getElementById('stat-dmg').textContent = state.ship.dmg;
document.getElementById('stat-crew').textContent = state.ship.crew;
const classes = ["Sloop", "Brigantine", "Frigate", "Galleon", "Man-o'-War"];
document.getElementById('ship-class').textContent = classes[Math.min(classes.length - 1, Math.floor((state.ship.hullLvl + state.ship.cannonLvl) / 3))];
document.getElementById('btn-up-hull').textContent = Upgrade Hull (${state.ship.hullLvl * 100} Gold, ${state.ship.hullLvl * 60} Timber);
document.getElementById('btn-up-cannons').textContent = Upgrade Cannons (${state.ship.cannonLvl * 120} Gold, ${state.ship.cannonLvl * 50} Iron);
document.getElementById('btn-up-crew').textContent = Train Crew (${state.ship.crewLvl * 90} Gold, ${state.ship.crewLvl * 50} Rum);
}
// Initialize
resizeCanvas();
updateUI();
requestAnimationFrame(seaLoop);



### How Combat & Resource Management Connect
* **Resource Loop:** Your **Home Bay** produces **Timber, Iron, Rum, and Gold** automatically.
* **Combat Costs:** Firing broadsides consumes **Iron**, boarding enemy vessels consumes **Rum**, and emergency mid-battle hull patching consumes **Timber**.
* **Progression:** Winning naval battles grants large lump sums of **Gold and Timber**, letting you upgrade your island facilities and transform your starter Sloop into a **Man-o'-War**.

<FollowUp>
If you'd like to expand the game in the next update, I can add:
* **Fleet Management** (hiring AI escort ships that fight alongside you)
* **Boss Sea Monsters** (Kraken and Ghost Ship encounters on the map)
* **Offline Earnings** (calculating resource gains while the app is closed)
</FollowUp>