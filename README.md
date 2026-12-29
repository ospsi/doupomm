<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport"
      content="width=device-width,
      initial-scale=1,
      maximum-scale=1,
      user-scalable=no,
      viewport-fit=cover">
<title>斗破·苍穹方块世界</title>
<style>
*{
    box-sizing:border-box;
    -webkit-tap-highlight-color:transparent;
}
html,body{
    width:100%;
    height:100%;
    margin:0;
    overflow:hidden;
    background:#111;
    touch-action:none;
    user-select:none;
    -webkit-user-select:none;
    font-family:-apple-system,BlinkMacSystemFont,"PingFang SC",
                "Microsoft YaHei",sans-serif;
}
canvas#gameCanvas{
    position:fixed;
    inset:0;
    width:100%;
    height:100%;
    display:block;
}

/* 开始界面 */
#startScreen{
    position:fixed;
    inset:0;
    z-index:1000;
    display:flex;
    align-items:center;
    justify-content:center;
    background:
        linear-gradient(rgba(10,30,50,.25),rgba(5,10,20,.85)),
        linear-gradient(#6db7df,#173047);
}
.startBox{
    width:min(520px,88vw);
    padding:28px 26px;
    text-align:center;
    background:rgba(7,14,23,.88);
    border:1px solid rgba(255,255,255,.2);
    border-radius:24px;
    box-shadow:0 25px 80px rgba(0,0,0,.55);
}
.startTitle{
    font-size:32px;
    font-weight:900;
    color:#fff;
}
.startSub{
    margin-top:10px;
    color:#ffd36b;
    font-size:14px;
}
#startButton{
    margin-top:24px;
    width:100%;
    height:60px;
    border:0;
    border-radius:16px;
    color:white;
    font-size:20px;
    font-weight:900;
    background:linear-gradient(135deg,#d66a35,#8f2d22);
    box-shadow:0 8px 25px rgba(180,60,30,.35);
}
#startButton:active{transform:scale(.96);}
.startTips{
    margin-top:14px;
    color:#9eabb7;
    font-size:12px;
    line-height:1.6;
}

/* HUD */
#hud{
    position:fixed;
    inset:0;
    pointer-events:none;
}
.panel{
    background:rgba(7,15,24,.74);
    border:1px solid rgba(255,255,255,.15);
    border-radius:14px;
    backdrop-filter:blur(8px);
    -webkit-backdrop-filter:blur(8px);
}
#playerInfo{
    position:absolute;
    left:calc(12px + env(safe-area-inset-left));
    top:calc(12px + env(safe-area-inset-top));
    width:238px;
    padding:9px 11px;
}
.playerName{
    font-size:15px;
    font-weight:900;
    color:#fff;
}
.realmRow{
    margin-top:2px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    font-size:11px;
    color:#ffd36b;
}
.flameTag{
    color:#66f0ff;
    font-size:10px;
}
.bar{
    width:100%;
    height:7px;
    margin-top:6px;
    overflow:hidden;
    background:#18222e;
    border-radius:10px;
}
.barFill{
    width:100%;
    height:100%;
    border-radius:10px;
    transition:width .12s linear;
}
.hp{background:#e84c4c;}
.qi{background:#48a4ff;}
.xp{background:#bd6cff;}
.stats{
    margin-top:6px;
    display:flex;
    justify-content:space-between;
    font-size:11px;
    color:#c5d1dd;
}

/* 顶部按钮 */
#topButtons{
    position:absolute;
    right:calc(12px + env(safe-area-inset-right));
    top:calc(12px + env(safe-area-inset-top));
    display:flex;
    gap:7px;
    pointer-events:auto;
}
.uiButton{
    border:1px solid rgba(255,255,255,.2);
    background:rgba(8,15,24,.82);
    color:white;
    padding:8px 11px;
    border-radius:12px;
    font-weight:800;
    font-size:12px;
}
.uiButton:active{transform:scale(.92);}

/* 小地图 */
#miniMap{
    position:absolute;
    right:calc(12px + env(safe-area-inset-right));
    top:calc(56px + env(safe-area-inset-top));
    width:118px;
    height:118px;
    padding:4px;
    pointer-events:none;
}
#mapCanvas{
    width:100%;
    height:100%;
    border-radius:9px;
    display:block;
}

/* 摇杆 */
#joystick{
    position:absolute;
    left:calc(20px + env(safe-area-inset-left));
    bottom:calc(20px + env(safe-area-inset-bottom));
    width:128px;
    height:128px;
    border-radius:50%;
    background:rgba(255,255,255,.08);
    border:1px solid rgba(255,255,255,.2);
    pointer-events:auto;
}
#joystickKnob{
    position:absolute;
    left:38px;
    top:38px;
    width:52px;
    height:52px;
    border-radius:50%;
    background:rgba(220,235,255,.4);
    border:1px solid rgba(255,255,255,.4);
    pointer-events:none;
}

/* 挖掘/放置工具栏 */
#buildDock{
    position:absolute;
    left:calc(162px + env(safe-area-inset-left));
    bottom:calc(22px + env(safe-area-inset-bottom));
    display:flex;
    flex-direction:column;
    gap:6px;
    pointer-events:auto;
}
.dockRow{
    display:flex;
    gap:6px;
    align-items:center;
}
.toolBtn{
    border:1px solid rgba(255,255,255,.24);
    background:rgba(8,18,28,.84);
    color:#eef5ff;
    padding:8px 10px;
    border-radius:12px;
    font-size:12px;
    font-weight:800;
}
.toolBtn.active{
    background:linear-gradient(135deg,#2b7a4b,#1b4d32);
    border-color:#7cf0a8;
    color:#fff;
}
.toolBtn:active{transform:scale(.94);}
.blockBtn{
    width:38px;
    height:36px;
    padding:0;
    border-radius:10px;
    border:1px solid rgba(255,255,255,.22);
    background:rgba(8,18,28,.84);
    color:#fff;
    font-size:17px;
    font-weight:900;
}
.blockBtn.active{
    border-color:#ffd36b;
    background:rgba(120,84,20,.72);
}

/* 技能按钮 */
#actions{
    position:absolute;
    right:calc(16px + env(safe-area-inset-right));
    bottom:calc(16px + env(safe-area-inset-bottom));
    display:flex;
    align-items:flex-end;
    gap:9px;
    pointer-events:auto;
}
.action{
    width:64px;
    height:64px;
    border-radius:50%;
    border:1px solid rgba(255,255,255,.25);
    color:white;
    font-weight:900;
    font-size:12px;
    line-height:1.2;
    background:rgba(30,70,120,.86);
}
.action:active{transform:scale(.9);}
.attack{
    width:82px;
    height:82px;
    background:linear-gradient(135deg,#c44c2a,#76251f);
}

/* 提示消息 */
#message{
    position:absolute;
    left:50%;
    bottom:calc(130px + env(safe-area-inset-bottom));
    transform:translateX(-50%);
    padding:8px 14px;
    opacity:0;
    transition:.2s;
    white-space:nowrap;
    font-size:13px;
    color:#fff;
    pointer-events:none;
}

/* 弹窗（背包/炼丹） */
.modalOverlay{
    position:fixed;
    inset:0;
    z-index:500;
    display:none;
    align-items:center;
    justify-content:center;
    background:rgba(0,0,0,.55);
    pointer-events:auto;
}
.modalBox{
    width:min(560px,90vw);
    max-height:84vh;
    overflow-y:auto;
    padding:16px;
}
.inventoryTitle{
    font-size:20px;
    font-weight:900;
    margin-bottom:12px;
    color:#fff;
}
.inventoryGrid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:8px;
}
.slot{
    border-radius:10px;
    border:1px solid rgba(255,255,255,.14);
    background:rgba(255,255,255,.07);
    padding:8px 6px;
    font-size:11px;
    color:#dfe9f3;
    text-align:center;
    position:relative;
}
.slotIcon{
    font-size:21px;
    display:block;
    margin-bottom:3px;
}
.slotCount{
    position:absolute;
    right:6px;
    top:4px;
    font-size:11px;
    font-weight:900;
    color:#ffd36b;
}
.closeButton{
    margin-top:14px;
    width:100%;
    padding:11px;
    border:0;
    border-radius:10px;
    background:#26384b;
    color:white;
    font-weight:800;
}

/* 炼丹/突破面板 */
.recipeList{
    display:flex;
    flex-direction:column;
    gap:8px;
}
.recipeBtn{
    width:100%;
    text-align:left;
    padding:10px 12px;
    border-radius:12px;
    border:1px solid rgba(255,255,255,.16);
    background:rgba(255,255,255,.07);
    color:#eef5ff;
    font-size:13px;
    line-height:1.4;
}
.recipeBtn:active{transform:scale(.98);}
.recipeBtn b{color:#ffd36b;}
.recipeBtn span{color:#9fc8e8;font-size:11px;}

/* 横屏提示 */
#portraitWarning{
    display:none;
    position:fixed;
    inset:0;
    z-index:2000;
    align-items:center;
    justify-content:center;
    background:#08111b;
    color:white;
    text-align:center;
    font-size:20px;
    font-weight:900;
}
@media (orientation:portrait){
    #portraitWarning{display:flex;}
}
</style>
</head>
<body>

<!-- 开始界面 -->
<div id="startScreen">
    <div class="startBox">
        <div class="startTitle">斗破·苍穹方块世界</div>
        <div class="startSub">Minecraft 风格 × 斗破苍穹 Mod</div>
        <button id="startButton">⚔️ 开始游戏</button>
        <div class="startTips">
            左下摇杆移动 · 右下攻击/技能<br>
            点地图或 ⛏️ 采集资源 · 切换 🧱 放置方块建房子<br>
            右上 🎒 背包 / 🧪 炼丹突破 / 💾 存档
        </div>
    </div>
</div>

<!-- 画布 -->
<canvas id="gameCanvas"></canvas>

<!-- HUD -->
<div id="hud">
    <div id="playerInfo" class="panel">
        <div class="playerName">萧炎 · 流浪者</div>
        <div class="realmRow">
            <span id="realm">斗之气 3段</span>
            <span id="flameText" class="flameTag">异火 Lv.0</span>
        </div>
        <div class="bar"><div id="hpBar" class="barFill hp"></div></div>
        <div class="bar"><div id="qiBar" class="barFill qi"></div></div>
        <div class="bar"><div id="xpBar" class="barFill xp"></div></div>
        <div class="stats">
            <span>❤️ <span id="hpText">100</span></span>
            <span>⚡ <span id="qiText">100</span></span>
            <span>✦ <span id="xpText">120</span></span>
        </div>
    </div>

    <div id="topButtons">
        <button id="inventoryButton" class="uiButton">🎒 背包</button>
        <button id="alchemyButton" class="uiButton">🧪 炼丹</button>
        <button id="saveButton" class="uiButton">💾 存档</button>
    </div>

    <div id="miniMap" class="panel">
        <canvas id="mapCanvas" width="236" height="236"></canvas>
    </div>

    <!-- 摇杆 -->
    <div id="joystick">
        <div id="joystickKnob"></div>
    </div>

    <!-- 挖掘/建房子工具栏 -->
    <div id="buildDock">
        <div class="dockRow">
            <button id="modeMine" class="toolBtn active">⛏️ 采集/挖掘</button>
            <button id="modePlace" class="toolBtn">🧱 放置</button>
        </div>
        <div class="dockRow">
            <span style="font-size:11px;color:#c5d1dd;">方块:</span>
            <button id="selWood" class="blockBtn active" title="原木方块">🪵</button>
            <button id="selStone" class="blockBtn" title="石块">🪨</button>
        </div>
    </div>

    <!-- 技能 -->
    <div id="actions">
        <button id="skill1" class="action">🔥<br>八极崩</button>
        <button id="skill2" class="action">🌪️<br>风刃</button>
        <button id="attack" class="action attack">⚔️<br>攻击</button>
    </div>

    <div id="message" class="panel"></div>
</div>

<!-- 背包 -->
<div id="inventory" class="modalOverlay">
    <div class="modalBox panel">
        <div class="inventoryTitle">🎒 背包（点消耗品可使用）</div>
        <div id="inventoryGrid" class="inventoryGrid"></div>
        <button id="closeInventory" class="closeButton">关闭</button>
    </div>
</div>

<!-- 炼丹/突破 -->
<div id="alchemyModal" class="modalOverlay">
    <div class="modalBox panel">
        <div class="inventoryTitle">🧪 炼药与境界突破</div>
        <div id="recipeList" class="recipeList"></div>
        <button id="closeAlchemy" class="closeButton">关闭</button>
    </div>
</div>

<div id="portraitWarning">
    📱<br>请将手机横屏游玩
</div>

<script>
/* =====================================================
   基础与缓存
===================================================== */
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");
const mapCanvas = document.getElementById("mapCanvas");
const mapCtx = mapCanvas.getContext("2d");

const el = {
    hpBar: document.getElementById("hpBar"),
    qiBar: document.getElementById("qiBar"),
    xpBar: document.getElementById("xpBar"),
    hpText: document.getElementById("hpText"),
    qiText: document.getElementById("qiText"),
    xpText: document.getElementById("xpText"),
    realm: document.getElementById("realm"),
    flameText: document.getElementById("flameText"),
    message: document.getElementById("message"),
    inventory: document.getElementById("inventory"),
    inventoryGrid: document.getElementById("inventoryGrid"),
    alchemyModal: document.getElementById("alchemyModal"),
    recipeList: document.getElementById("recipeList"),
    startScreen: document.getElementById("startScreen")
};

window.addEventListener("contextmenu", e => e.preventDefault());

let WIDTH = 0;
let HEIGHT = 0;

function resize(){
    WIDTH = window.innerWidth;
    HEIGHT = window.innerHeight;
    const dpr = Math.min(window.devicePixelRatio || 1, 2);

    canvas.width = Math.floor(WIDTH * dpr);
    canvas.height = Math.floor(HEIGHT * dpr);
    canvas.style.width = WIDTH + "px";
    canvas.style.height = HEIGHT + "px";
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
}
window.addEventListener("resize", resize);
resize();

/* =====================================================
   游戏状态与世界参数
===================================================== */
let running = false;
let modalOpen = false;
let lastTime = 0;

const TILE = 40;
const WORLD_WIDTH = 100;
const WORLD_HEIGHT = 100;
const WORLD_PX_W = WORLD_WIDTH * TILE;
const WORLD_PX_H = WORLD_HEIGHT * TILE;

const camera = { x: 0, y: 0 };

function random(min, max){
    return Math.random() * (max - min) + min;
}

function clamp(v, min, max){
    return Math.max(min, Math.min(max, v));
}

function distance(ax, ay, bx, by){
    return Math.hypot(ax - bx, ay - by);
}

/* =====================================================
   玩家与背包
===================================================== */
const player = {
    x: WORLD_WIDTH * TILE / 2,
    y: WORLD_HEIGHT * TILE / 2,
    hp: 100,
    maxHp: 100,
    qi: 100,
    maxQi: 100,
    xp: 120,
    speed: 190,
    realmLevel: 3,
    flameLevel: 0,
    invuln: 0,
    hurtFlash: 0,
    facing: 0
};

// 物品定义
const ITEM_META = {
    herb:   { icon: "🌿", name: "药草", desc: "炼丹材料" },
    wood:   { icon: "🪵", name: "原木", desc: "可放置建屋" },
    stone:  { icon: "🪨", name: "石块", desc: "可放置建屋" },
    ore:    { icon: "💎", name: "青灵石", desc: "异火升级材料" },
    core:   { icon: "💜", name: "魔核", desc: "魔兽掉落" },
    meat:   { icon: "🍖", name: "魔兽肉", desc: "炼丹材料" },
    flame:  { icon: "🔥", name: "异火碎片", desc: "异火升级" },
    pill:   { icon: "🧪", name: "聚气散", desc: "点击使用：+斗气/经验" },
    heal:   { icon: "❤️", name: "回血丹", desc: "点击使用：回复生命" }
};

const inventory = {
    herb: 2,
    wood: 2,
    stone: 2,
    ore: 0,
    core: 0,
    meat: 0,
    flame: 0,
    pill: 0,
    heal: 0
};

/* 交互模式 */
let buildMode = "mine"; // 'mine' | 'place'
let selectedBlock = "wood"; // 'wood' | 'stone'
let targetTile = null; // {tx, ty}

/* =====================================================
   世界资源与方块
===================================================== */
const trees = [];
const rocks = [];
const herbs = [];
const mobs = [];
const placedBlocks = new Map(); // key "tx,ty" -> "wood" | "stone"
const effects = [];
const floatTexts = [];

let blockId = 0;

function spawnTrees(){
    for(let i = 0; i < 240; i++){
        const tx = Math.floor(random(4, WORLD_WIDTH - 4));
        const ty = Math.floor(random(4, WORLD_HEIGHT - 4));
        // 出生点周围留空地
        const cx = WORLD_WIDTH / 2 * TILE;
        const cy = WORLD_HEIGHT / 2 * TILE;
        if(distance(tx * TILE, ty * TILE, cx, cy) < 180) continue;
        trees.push({
            id: ++blockId,
            tx, ty,
            x: tx * TILE + TILE / 2,
            y: ty * TILE + TILE / 2,
            hp: 2,
            maxHp: 2,
            alive: true,
            respawn: 0,
            radius: 22
        });
    }
}

function spawnRocks(){
    for(let i = 0; i < 140; i++){
        const tx = Math.floor(random(4, WORLD_WIDTH - 4));
        const ty = Math.floor(random(4, WORLD_HEIGHT - 4));
        const cx = WORLD_WIDTH / 2 * TILE;
        const cy = WORLD_HEIGHT / 2 * TILE;
        if(distance(tx * TILE, ty * TILE, cx, cy) < 180) continue;
        rocks.push({
            id: ++blockId,
            tx, ty,
            x: tx * TILE + TILE / 2,
            y: ty * TILE + TILE / 2,
            hp: 2,
            maxHp: 2,
            alive: true,
            respawn: 0,
            radius: 20
        });
    }
}

function spawnHerbs(){
    for(let i = 0; i < 70; i++){
        const tx = Math.floor(random(3, WORLD_WIDTH - 3));
        const ty = Math.floor(random(3, WORLD_HEIGHT - 3));
        herbs.push({
            id: ++blockId,
            tx, ty,
            x: tx * TILE + TILE / 2,
            y: ty * TILE + TILE / 2,
            alive: true,
            respawn: 0
        });
    }
}

function createMob(x, y, elite = false){
    return {
        x, y,
        hp: elite ? 160 : 95,
        maxHp: elite ? 160 : 95,
        elite,
        attackCooldown: 0,
        hurt: 0,
        radius: 16,
        speed: elite ? 72 : 62
    };
}

function spawnMobs(){
    for(let i = 0; i < 26; i++){
        let x = random(10, 90) * TILE;
        let y = random(10, 90) * TILE;
        // 不在出生点正中刷怪
        const cx = WORLD_WIDTH / 2 * TILE;
        const cy = WORLD_HEIGHT / 2 * TILE;
        if(distance(x, y, cx, cy) < 320){
            x += 360;
            y += 360;
        }
        mobs.push(createMob(
            clamp(x, TILE * 2, WORLD_PX_W - TILE * 2),
            clamp(y, TILE * 2, WORLD_PX_H - TILE * 2),
            i < 4
        ));
    }
}

spawnTrees();
spawnRocks();
spawnHerbs();
spawnMobs();

/* =====================================================
   摇杆与键盘
===================================================== */
const joystick = document.getElementById("joystick");
const joystickKnob = document.getElementById("joystickKnob");
let joystickPointer = null;
let joystickX = 0;
let joystickY = 0;

function updateJoystick(clientX, clientY){
    const rect = joystick.getBoundingClientRect();
    const centerX = rect.left + rect.width / 2;
    const centerY = rect.top + rect.height / 2;
    let dx = clientX - centerX;
    let dy = clientY - centerY;
    const max = 40;
    const length = Math.hypot(dx, dy);
    if(length > max){
        dx = dx / length * max;
        dy = dy / length * max;
    }
    joystickX = dx / max;
    joystickY = dy / max;
    joystickKnob.style.transform = `translate(${dx}px,${dy}px)`;
}

function resetJoystick(){
    joystickPointer = null;
    joystickX = 0;
    joystickY = 0;
    joystickKnob.style.transform = "translate(0,0)";
}

joystick.addEventListener("pointerdown", e => {
    e.preventDefault();
    joystickPointer = e.pointerId;
    try{ joystick.setPointerCapture(e.pointerId); }catch(_){}
    updateJoystick(e.clientX, e.clientY);
});
joystick.addEventListener("pointermove", e => {
    if(e.pointerId !== joystickPointer) return;
    e.preventDefault();
    updateJoystick(e.clientX, e.clientY);
});
joystick.addEventListener("pointerup", resetJoystick);
joystick.addEventListener("pointercancel", resetJoystick);

const keys = {};
window.addEventListener("keydown", e => {
    keys[e.key.toLowerCase()] = true;
});
window.addEventListener("keyup", e => {
    keys[e.key.toLowerCase()] = false;
});

/* =====================================================
   相机与坐标转换
===================================================== */
function updateCamera(){
    const maxX = Math.max(0, WORLD_PX_W - WIDTH);
    const maxY = Math.max(0, WORLD_PX_H - HEIGHT);
    camera.x = clamp(player.x - WIDTH / 2, 0, maxX);
    camera.y = clamp(player.y - HEIGHT / 2, 0, maxY);
}

function screenToWorld(clientX, clientY){
    const rect = canvas.getBoundingClientRect();
    return {
        x: clientX - rect.left + camera.x,
        y: clientY - rect.top + camera.y
    };
}

/* =====================================================
   消息与特效
===================================================== */
let messageTimer = 0;
let lastMessage = "";
let lastMessageTime = 0;

function showMessage(text, force = false){
    const now = performance.now();
    if(!force && text === lastMessage && now - lastMessageTime < 900){
        return;
    }
    lastMessage = text;
    lastMessageTime = now;
    el.message.textContent = text;
    el.message.style.opacity = "1";
    messageTimer = 2.2;
}

function addFloatText(x, y, text, color = "#fff"){
    floatTexts.push({ x, y, text, color, life: 0.9, vy: -34 });
}

function addRingEffect(x, y, radius, color, life = 0.32){
    effects.push({ type: "ring", x, y, radius, color, life, maxLife: life });
}

function addSlashEffect(x, y, angle, range, color, life = 0.22){
    effects.push({ type: "slash", x, y, angle, range, color, life, maxLife: life });
}

/* =====================================================
   伤害结算
===================================================== */
function getRealmDamageBonus(){
    return (player.realmLevel - 3) * 6 + player.flameLevel * 8;
}

function damagePlayer(amount){
    if(player.invuln > 0) return;
    player.hp = Math.max(0, player.hp - amount);
    player.hurtFlash = 0.28;
    player.invuln = 0.35;

    if(player.hp <= 0){
        respawnPlayer();
    }
}

function respawnPlayer(){
    player.x = WORLD_WIDTH * TILE / 2;
    player.y = WORLD_HEIGHT * TILE / 2;
    player.hp = player.maxHp;
    player.qi = player.maxQi;
    player.invuln = 1.5;
    showMessage("💀 你被击倒了，已在安全区重生", true);
}

function damageMob(mob, damage, sourceX = player.x, sourceY = player.y){
    if(mob.hp <= 0) return false;

    const finalDmg = Math.max(1, Math.round(damage));
    mob.hp = Math.max(0, mob.hp - finalDmg);
    mob.hurt = 0.18;

    addFloatText(mob.x, mob.y - 20, `-${finalDmg}`, "#ffd36b");

    // 击退效果
    const dx = mob.x - sourceX;
    const dy = mob.y - sourceY;
    const d = Math.hypot(dx, dy) || 1;
    mob.x = clamp(mob.x + dx / d * 10, TILE, WORLD_PX_W - TILE);
    mob.y = clamp(mob.y + dy / d * 10, TILE, WORLD_PX_H - TILE);

    if(mob.hp <= 0){
        const expGain = mob.elite ? 160 : 90;
        player.xp += expGain;
        inventory.core += 1;
        if(Math.random() < 0.65) inventory.meat += 1;
        if(Math.random() < (mob.elite ? 0.55 : 0.22)) inventory.flame += 1;
        if(Math.random() < 0.35) inventory.ore += 1;

        addFloatText(mob.x, mob.y - 36, `+${expGain} 修为`, "#bd6cff");
        showMessage(`击败${mob.elite ? "精英" : ""}魔兽！获得魔核与修为`);

        // 重生到远处
        let nx, ny;
        do{
            nx = random(10, 90) * TILE;
            ny = random(10, 90) * TILE;
        }while(distance(nx, ny, player.x, player.y) < 420);

        mob.hp = mob.maxHp;
        mob.x = clamp(nx, TILE * 2, WORLD_PX_W - TILE * 2);
        mob.y = clamp(ny, TILE * 2, WORLD_PX_H - TILE * 2);
        return true;
    }
    return false;
}

/* =====================================================
   挖掘、采集与放置方块
===================================================== */
function getPlacedBlock(tx, ty){
    return placedBlocks.get(`${tx},${ty}`) || null;
}

function isTileOccupiedByLiving(tx, ty){
    const cx = tx * TILE + TILE / 2;
    const cy = ty * TILE + TILE / 2;
    if(distance(cx, cy, player.x, player.y) < 30) return true;
    for(const mob of mobs){
        if(distance(cx, cy, mob.x, mob.y) < 28) return true;
    }
    return false;
}

function tryPlaceBlock(tx, ty){
    if(tx < 1 || ty < 1 || tx >= WORLD_WIDTH - 1 || ty >= WORLD_HEIGHT - 1){
        showMessage("超出世界边界");
        return false;
    }
    if(getPlacedBlock(tx, ty)){
        showMessage("这里已有方块");
        return false;
    }
    if(isTileOccupiedByLiving(tx, ty)){
        showMessage("有生物挡着，无法放置");
        return false;
    }

    const count = inventory[selectedBlock] || 0;
    if(count <= 0){
        showMessage(`没有${ITEM_META[selectedBlock].name}了，先去采集`);
        return false;
    }

    // 距离检查
    const cx = tx * TILE + TILE / 2;
    const cy = ty * TILE + TILE / 2;
    if(distance(cx, cy, player.x, player.y) > TILE * 5.2){
        showMessage("距离太远，靠近一点再放置");
        return false;
    }

    // 不能被树/石/药草占着
    for(const t of trees){
        if(t.alive && t.tx === tx && t.ty === ty){ showMessage("这里有树，先砍掉"); return false; }
    }
    for(const r of rocks){
        if(r.alive && r.tx === tx && r.ty === ty){ showMessage("这里有石头，先挖掉"); return false; }
    }

    inventory[selectedBlock] -= 1;
    placedBlocks.set(`${tx},${ty}`, selectedBlock);
    addRingEffect(cx, cy, 22, selectedBlock === "wood" ? "#d6a45c" : "#b7c2cc", 0.2);
    showMessage(`放置了 ${ITEM_META[selectedBlock].icon} ${ITEM_META[selectedBlock].name}`);

    // 简易建屋成就检测：周围 3 格内至少 8 个玩家方块
    let nearbyBlocks = 0;
    for(let dy = -3; dy <= 3; dy++){
        for(let dx = -3; dx <= 3; dx++){
            if(getPlacedBlock(tx + dx, ty + dy)) nearbyBlocks++;
        }
    }
    if(nearbyBlocks === 8){
        showMessage("🏠 简易庇护所搭建完成！", true);
        player.xp += 50;
    }
    return true;
}

function tryMineOrInteract(tx, ty, fromButton = false){
    const cx = tx * TILE + TILE / 2;
    const cy = ty * TILE + TILE / 2;
    const maxRange = TILE * 5.2;

    // 1. 先找点击位置附近的资源
    let bestTarget = null;
    let bestDist = 9999;

    function checkNode(node, type){
        if(!node.alive) return;
        const d = distance(cx, cy, node.x, node.y);
        const pDist = distance(player.x, player.y, node.x, node.y);
        if(d < 38 && pDist < maxRange && d < bestDist){
            bestDist = d;
            bestTarget = { node, type };
        }
    }

    for(const h of herbs) checkNode(h, "herb");
    for(const t of trees) checkNode(t, "tree");
    for(const r of rocks) checkNode(r, "rock");

    // 如果是从按钮点且没精确点中，自动找玩家周围最近资源
    if(!bestTarget && fromButton){
        for(const h of herbs){
            if(!h.alive) continue;
            const d = distance(player.x, player.y, h.x, h.y);
            if(d < TILE * 4.2 && d < bestDist){ bestDist = d; bestTarget = { node: h, type: "herb" }; }
        }
        for(const t of trees){
            if(!t.alive) continue;
            const d = distance(player.x, player.y, t.x, t.y);
            if(d < TILE * 4.2 && d < bestDist){ bestDist = d; bestTarget = { node: t, type: "tree" }; }
        }
        for(const r of rocks){
            if(!r.alive) continue;
            const d = distance(player.x, player.y, r.x, r.y);
            if(d < TILE * 4.2 && d < bestDist){ bestDist = d; bestTarget = { node: r, type: "rock" }; }
        }
    }

    if(bestTarget){
        const { node, type } = bestTarget;
        const pDist = distance(player.x, player.y, node.x, node.y);
        if(pDist > maxRange){
            showMessage("距离太远，靠近再采集");
            return;
        }

        if(type === "herb"){
            node.alive = false;
            node.respawn = 18;
            inventory.herb += 1;
            player.xp += 12;
            addFloatText(node.x, node.y - 14, "+1 🌿", "#7cf08b");
            addRingEffect(node.x, node.y, 18, "#7cf08b", 0.22);
            showMessage("采集到 🌿 药草");
            return;
        }

        if(type === "tree"){
            node.hp -= 1;
            addSlashEffect(node.x, node.y, Math.atan2(player.y - node.y, player.x - node.x), 34, "#e6c27a");
            if(node.hp <= 0){
                node.alive = false;
                node.respawn = 22;
                const gain = node.elite ? 3 : 2;
                inventory.wood += 2;
                player.xp += 18;
                addFloatText(node.x, node.y - 18, "+2 🪵", "#e6c27a");
                showMessage("砍倒树木，获得 🪵 原木 ×2");
            }else{
                showMessage("继续砍伐...");
            }
            return;
        }

        if(type === "rock"){
            node.hp -= 1;
            addSlashEffect(node.x, node.y, Math.atan2(player.y - node.y, player.x - node.x), 32, "#c8d4de");
            if(node.hp <= 0){
                node.alive = false;
                node.respawn = 24;
                inventory.stone += 2;
                if(Math.random() < 0.35) inventory.ore += 1;
                player.xp += 20;
                addFloatText(node.x, node.y - 16, "+2 🪨", "#c8d4de");
                showMessage("挖碎石块，获得 🪨 石块 ×2");
            }else{
                showMessage("继续挖掘...");
            }
            return;
        }
    }

    // 2. 检查玩家放置的方块
    const key = `${tx},${ty}`;
    if(placedBlocks.has(key)){
        if(distance(cx, cy, player.x, player.y) > maxRange){
            showMessage("距离太远");
            return;
        }
        const type = placedBlocks.get(key);
        placedBlocks.delete(key);
        inventory[type] = (inventory[type] || 0) + 1;
        addFloatText(cx, cy - 10, `+1 ${ITEM_META[type].icon}`, "#fff");
        showMessage(`回收了 ${ITEM_META[type].name}`);
        return;
    }

    // 3. 没有目标
    if(!fromButton){
        showMessage("这里没有可挖掘的资源");
    }else{
        showMessage("附近没有可采集的资源");
    }
}

/* =====================================================
   战斗与技能
===================================================== */
let attackCooldown = 0;
let bajiCooldown = 0;
let windCooldown = 0;

function normalAttack(){
    if(attackCooldown > 0) return;
    if(player.qi < 5){
        showMessage("斗气不足！");
        return;
    }
    attackCooldown = 0.34;
    player.qi = Math.max(0, player.qi - 5);

    const angle = Math.atan2(joystickY || 0, joystickX || 1);
    addSlashEffect(player.x, player.y, angle, 78, "#ffd36b", 0.2);

    let hit = false;
    const dmg = 22 + getRealmDamageBonus();

    for(const mob of mobs){
        const d = distance(mob.x, mob.y, player.x, player.y);
        if(d < 96){
            damageMob(mob, dmg);
            hit = true;
        }
    }

    if(!hit){
        showMessage("⚔️ 攻击落空");
    }
}

function skillBaji(){
    if(bajiCooldown > 0) return;
    const cost = 24;
    if(player.qi < cost){
        showMessage("斗气不足！");
        return;
    }
    bajiCooldown = 1.15;
    player.qi -= cost;

    const color = player.flameLevel > 0 ? "#66f0ff" : "#ff7b3d";
    addRingEffect(player.x, player.y, 135, color, 0.36);
    addRingEffect(player.x, player.y, 85, "#ffd36b", 0.26);

    let count = 0;
    const dmg = 52 + getRealmDamageBonus() * 2;

    for(const mob of mobs){
        const d = distance(mob.x, mob.y, player.x, player.y);
        if(d < 145){
            damageMob(mob, dmg);
            count++;
        }
    }

    showMessage(`🔥 八极崩！命中 ${count} 个目标`, true);
}

function skillWind(){
    if(windCooldown > 0) return;
    const cost = 16;
    if(player.qi < cost){
        showMessage("斗气不足！");
        return;
    }
    windCooldown = 0.85;
    player.qi -= cost;

    const angle = Math.atan2(joystickY || 0, joystickX || 1);
    addSlashEffect(player.x, player.y, angle, 165, "#9fe8ff", 0.28);

    let count = 0;
    const dmg = 34 + Math.round(getRealmDamageBonus() * 1.5);

    for(const mob of mobs){
        const d = distance(mob.x, mob.y, player.x, player.y);
        if(d < 175){
            damageMob(mob, dmg);
            count++;
        }
    }

    showMessage(`🌪️ 风刃！命中 ${count} 个目标`, true);
}

/* =====================================================
   魔兽 AI
===================================================== */
function updateMobs(dt){
    for(const mob of mobs){
        mob.attackCooldown -= dt;
        if(mob.hurt > 0) mob.hurt -= dt;

        const dx = player.x - mob.x;
        const dy = player.y - mob.y;
        const dist = Math.hypot(dx, dy) || 1;

        if(dist < 260 && dist > 42){
            mob.x += dx / dist * mob.speed * dt;
            mob.y += dy / dist * mob.speed * dt;
        }

        // 边界限制
        mob.x = clamp(mob.x, TILE, WORLD_PX_W - TILE);
        mob.y = clamp(mob.y, TILE, WORLD_PX_H - TILE);

        // 与放置方块碰撞
        resolveEntityBlockCollision(mob, mob.radius);

        // 攻击玩家
        if(dist < 48 && mob.attackCooldown <= 0){
            const dmg = mob.elite ? 12 : 8;
            damagePlayer(dmg);
            mob.attackCooldown = 1.0;
            addSlashEffect(player.x, player.y, Math.atan2(-dy, -dx), 30, "#ff5b5b", 0.16);
        }
    }
}

/* =====================================================
   碰撞处理
===================================================== */
function resolveEntityBlockCollision(entity, radius){
    // 与树/石头圆形碰撞
    for(const t of trees){
        if(!t.alive) continue;
        pushOutCircle(entity, t.x, t.y, radius + t.radius);
    }
    for(const r of rocks){
        if(!r.alive) continue;
        pushOutCircle(entity, r.x, r.y, radius + r.radius);
    }

    // 与玩家放置方块碰撞
    const eTx = Math.floor(entity.x / TILE);
    const eTy = Math.floor(entity.y / TILE);
    for(let dy = -1; dy <= 1; dy++){
        for(let dx = -1; dx <= 1; dx++){
            const tx = eTx + dx;
            const ty = eTy + dy;
            if(!placedBlocks.has(`${tx},${ty}`)) continue;

            const bx = tx * TILE + TILE / 2;
            const by = ty * TILE + TILE / 2;
            const half = TILE / 2;
            const overlapX = half + radius - Math.abs(entity.x - bx);
            const overlapY = half + radius - Math.abs(entity.y - by);
            if(overlapX > 0 && overlapY > 0){
                if(overlapX < overlapY){
                    entity.x += (entity.x < bx ? -overlapX : overlapX);
                }else{
                    entity.y += (entity.y < by ? -overlapY : overlapY);
                }
            }
        }
    }
}

function pushOutCircle(entity, cx, cy, minDist){
    const dx = entity.x - cx;
    const dy = entity.y - cy;
    const d = Math.hypot(dx, dy) || 0.001;
    if(d < minDist){
        entity.x = cx + dx / d * minDist;
        entity.y = cy + dy / d * minDist;
    }
}

/* =====================================================
   玩家更新
===================================================== */
function updatePlayer(dt){
    if(player.invuln > 0) player.invuln -= dt;
    if(player.hurtFlash > 0) player.hurtFlash -= dt;

    let x = joystickX;
    let y = joystickY;

    if(Math.abs(x) < 0.1 && Math.abs(y) < 0.1){
        x = (keys["d"] ? 1 : 0) - (keys["a"] ? 1 : 0);
        y = (keys["s"] ? 1 : 0) - (keys["w"] ? 1 : 0);
    }

    const length = Math.hypot(x, y);
    if(length > 0){
        x /= length;
        y /= length;
        player.facing = Math.atan2(y, x);
        player.x += x * player.speed * dt;
        player.y += y * player.speed * dt;
    }

    player.x = clamp(player.x, TILE, WORLD_PX_W - TILE);
    player.y = clamp(player.y, TILE, WORLD_PX_H - TILE);

    resolveEntityBlockCollision(player, 14);

    player.qi = Math.min(player.maxQi, player.qi + 9 * dt);
}

/* =====================================================
   资源重生与计时
===================================================== */
function updateResources(dt){
    for(const h of herbs){
        if(!h.alive){
            h.respawn -= dt;
            if(h.respawn <= 0) h.alive = true;
        }
    }
    for(const t of trees){
        if(!t.alive){
            t.respawn -= dt;
            if(t.respawn <= 0){
                t.alive = true;
                t.hp = t.maxHp;
            }
        }
    }
    for(const r of rocks){
        if(!r.alive){
            r.respawn -= dt;
            if(r.respawn <= 0){
                r.alive = true;
                r.hp = r.maxHp;
            }
        }
    }
    if(attackCooldown > 0) attackCooldown -= dt;
    if(bajiCooldown > 0) bajiCooldown -= dt;
    if(windCooldown > 0) windCooldown -= dt;

    for(let i = effects.length - 1; i >= 0; i--){
        effects[i].life -= dt;
        if(effects[i].life <= 0) effects.splice(i, 1);
    }

    for(let i = floatTexts.length - 1; i >= 0; i--){
        const ft = floatTexts[i];
        ft.life -= dt;
        ft.y += ft.vy * dt;
        if(ft.life <= 0) floatTexts.splice(i, 1);
    }
}

/* =====================================================
   渲染
===================================================== */
function terrainColor(tx, ty){
    const n = Math.sin(tx * 0.37) + Math.sin(ty * 0.51) + Math.sin((tx + ty) * 0.17);
    if(n > 1.25) return "#b99a58";
    if(n < -1.25) return "#367343";
    return "#4d944d";
}

function drawGround(){
    // 天空色背景形成方块网格线
    ctx.fillStyle = "#79b9d7";
    ctx.fillRect(0, 0, WIDTH, HEIGHT);

    const startX = Math.floor(camera.x / TILE) - 1;
    const endX = Math.ceil((camera.x + WIDTH) / TILE) + 1;
    const startY = Math.floor(camera.y / TILE) - 1;
    const endY = Math.ceil((camera.y + HEIGHT) / TILE) + 1;

    for(let y = startY; y <= endY; y++){
        for(let x = startX; x <= endX; x++){
            if(x < 0 || y < 0 || x >= WORLD_WIDTH || y >= WORLD_HEIGHT) continue;
            ctx.fillStyle = terrainColor(x, y);
            ctx.fillRect(
                x * TILE - camera.x,
                y * TILE - camera.y,
                TILE - 1,
                TILE - 1
            );
        }
    }
}

function drawTargetHighlight(){
    if(!targetTile) return;
    const { tx, ty } = targetTile;
    const x = tx * TILE - camera.x;
    const y = ty * TILE - camera.y;
    ctx.save();
    ctx.strokeStyle = buildMode === "place" ? "#ffd36b" : "#7cf0ff";
    ctx.lineWidth = 2;
    ctx.strokeRect(x + 2, y + 2, TILE - 5, TILE - 5);
    ctx.restore();
}

function drawPlacedBlock(tx, ty, type){
    const x = tx * TILE - camera.x;
    const y = ty * TILE - camera.y;

    if(x < -TILE || x > WIDTH + TILE || y < -TILE || y > HEIGHT + TILE) return;

    if(type === "wood"){
        ctx.fillStyle = "#7a5230";
        ctx.fillRect(x + 3, y + 3, TILE - 7, TILE - 7);
        ctx.fillStyle = "#a97846";
        ctx.fillRect(x + 6, y + 6, TILE - 13, 6);
        ctx.fillRect(x + 6, y + 20, TILE - 13, 6);
    }else{
        ctx.fillStyle = "#69747d";
        ctx.fillRect(x + 3, y + 3, TILE - 7, TILE - 7);
        ctx.fillStyle = "#93a0aa";
        ctx.fillRect(x + 6, y + 6, TILE - 13, 7);
        ctx.fillRect(x + 6, y + 21, 12, 7);
    }
}

function drawTree(tree){
    const x = tree.x - camera.x;
    const y = tree.y - camera.y;
    if(x < -60 || x > WIDTH + 60 || y < -80 || y > HEIGHT + 80) return;
    if(!tree.alive) return;

    ctx.fillStyle = "#62442d";
    ctx.fillRect(x - 5, y, 10, 34);
    ctx.fillStyle = "#215f38";
    ctx.fillRect(x - 22, y - 24, 44, 34);
    ctx.fillStyle = "#2d8248";
    ctx.fillRect(x - 15, y - 37, 30, 26);
}

function drawRock(rock){
    const x = rock.x - camera.x;
    const y = rock.y - camera.y;
    if(x < -40 || x > WIDTH + 40 || y < -40 || y > HEIGHT + 40) return;
    if(!rock.alive) return;

    ctx.fillStyle = "#69747d";
    ctx.fillRect(x - 12, y - 8, 24, 16);
    ctx.fillStyle = "#89949b";
    ctx.fillRect(x - 6, y - 11, 12, 8);
}

function drawHerb(herb){
    const x = herb.x - camera.x;
    const y = herb.y - camera.y;
    if(x < -20 || x > WIDTH + 20 || y < -20 || y > HEIGHT + 20) return;
    if(!herb.alive) return;

    ctx.fillStyle = "#7cf08b";
    ctx.fillRect(x - 4, y - 8, 8, 15);
    ctx.fillStyle = "#c9ffd2";
    ctx.fillRect(x - 2, y - 11, 4, 4);
}

function drawMob(mob){
    const x = mob.x - camera.x;
    const y = mob.y - camera.y;
    if(x < -50 || x > WIDTH + 50 || y < -50 || y > HEIGHT + 50) return;

    ctx.fillStyle = mob.hurt > 0 ? "#ffb3b3" : (mob.elite ? "#5e2b7a" : "#843d37");
    ctx.fillRect(x - 16, y - 13, 32, 26);

    // 角/耳朵
    ctx.fillStyle = mob.elite ? "#b56cff" : "#5c2824";
    ctx.fillRect(x - 12, y - 19, 6, 6);
    ctx.fillRect(x + 6, y - 19, 6, 6);

    // 眼睛
    ctx.fillStyle = mob.elite ? "#66f0ff" : "#ff5147";
    ctx.fillRect(x - 9, y - 8, 5, 5);
    ctx.fillRect(x + 4, y - 8, 5, 5);

    // 血条（clamp）
    const ratio = clamp(mob.hp / mob.maxHp, 0, 1);
    ctx.fillStyle = "#151515";
    ctx.fillRect(x - 20, y - 29, 40, 5);
    ctx.fillStyle = mob.elite ? "#bd6cff" : "#e64d4d";
    ctx.fillRect(x - 20, y - 29, 40 * ratio, 5);
}

function drawPlayer(){
    const x = player.x - camera.x;
    const y = player.y - camera.y;

    // 受伤闪红
    ctx.save();
    if(player.hurtFlash > 0){
        ctx.globalAlpha = 0.65 + Math.sin(performance.now() * 0.05) * 0.25;
    }

    // 身体
    ctx.fillStyle = "#161d2b";
    ctx.fillRect(x - 14, y - 10, 28, 38);

    // 头
    ctx.fillStyle = "#e5b08a";
    ctx.fillRect(x - 10, y - 34, 20, 20);

    // 头发
    ctx.fillStyle = "#161616";
    ctx.fillRect(x - 12, y - 40, 24, 9);

    // 腰带（异火等级高了变青色）
    ctx.fillStyle = player.flameLevel > 0 ? "#66f0ff" : "#d4af4d";
    ctx.fillRect(x - 18, y - 5, 36, 5);

    // 异火环绕
    if(player.flameLevel > 0){
        ctx.strokeStyle = "rgba(102,240,255,.65)";
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.arc(x, y - 4, 24 + Math.sin(performance.now() * 0.006) * 2, 0, Math.PI * 2);
        ctx.stroke();
    }

    ctx.restore();
}

function drawEffects(){
    for(const ef of effects){
        const a = ef.life / ef.maxLife;
        if(ef.type === "ring"){
            ctx.save();
            ctx.globalAlpha = a;
            ctx.strokeStyle = ef.color;
            ctx.lineWidth = 4;
            ctx.beginPath();
            ctx.arc(ef.x - camera.x, ef.y - camera.y, ef.radius * (1.15 - a * 0.5), 0, Math.PI * 2);
            ctx.stroke();
            ctx.restore();
        }else if(ef.type === "slash"){
            ctx.save();
            ctx.globalAlpha = a;
            ctx.strokeStyle = ef.color;
            ctx.lineWidth = 5;
            ctx.beginPath();
            ctx.arc(
                ef.x - camera.x,
                ef.y - camera.y,
                ef.range,
                ef.angle - 0.6,
                ef.angle + 0.6
            );
            ctx.stroke();
            ctx.restore();
        }
    }

    for(const ft of floatTexts){
        ctx.save();
        ctx.globalAlpha = clamp(ft.life / 0.9, 0, 1);
        ctx.fillStyle = ft.color;
        ctx.font = "bold 13px sans-serif";
        ctx.textAlign = "center";
        ctx.fillText(ft.text, ft.x - camera.x, ft.y - camera.y);
        ctx.restore();
    }
}

function render(){
    updateCamera();
    drawGround();

    // 收集可见对象并按 Y 排序
    const renderList = [];

    for(const [key, type] of placedBlocks.entries()){
        const [tx, ty] = key.split(",").map(Number);
        const wx = tx * TILE + TILE / 2;
        const wy = ty * TILE + TILE / 2;
        if(
            wx > camera.x - TILE && wx < camera.x + WIDTH + TILE &&
            wy > camera.y - TILE && wy < camera.y + HEIGHT + TILE
        ){
            renderList.push({
                y: wy,
                draw: () => drawPlacedBlock(tx, ty, type)
            });
        }
    }

    for(const t of trees){
        if(!t.alive) continue;
        renderList.push({ y: t.y + 14, draw: () => drawTree(t) });
    }
    for(const r of rocks){
        if(!r.alive) continue;
        renderList.push({ y: r.y + 8, draw: () => drawRock(r) });
    }
    for(const h of herbs){
        if(!h.alive) continue;
        renderList.push({ y: h.y + 4, draw: () => drawHerb(h) });
    }
    for(const mob of mobs){
        renderList.push({ y: mob.y + 12, draw: () => drawMob(mob) });
    }

    renderList.push({ y: player.y + 18, draw: drawPlayer });

    renderList.sort((a, b) => a.y - b.y);
    for(const item of renderList){
        item.draw();
    }

    drawTargetHighlight();
    drawEffects();
}

/* =====================================================
   UI 更新
===================================================== */
function realmName(level){
    if(level < 10) return `斗之气 ${level}段`;
    const stars = ((level - 10) % 9) + 1;
    const tiers = ["斗者", "斗师", "大斗师", "斗灵", "斗王", "斗皇"];
    const idx = Math.min(tiers.length - 1, Math.floor((level - 10) / 9));
    return `${tiers[idx]} ${stars}星`;
}

function updateUI(){
    el.hpBar.style.width = clamp(player.hp / player.maxHp * 100, 0, 100) + "%";
    el.qiBar.style.width = clamp(player.qi / player.maxQi * 100, 0, 100) + "%";

    const needXp = 500 + (player.realmLevel - 3) * 180;
    const modXp = player.xp % needXp;
    el.xpBar.style.width = clamp(modXp / needXp * 100, 0, 100) + "%";

    el.hpText.textContent = Math.round(player.hp);
    el.qiText.textContent = Math.round(player.qi);
    el.xpText.textContent = Math.round(player.xp);

    el.realm.textContent = realmName(player.realmLevel);
    el.flameText.textContent = `异火 Lv.${player.flameLevel}`;
}

/* =====================================================
   小地图
===================================================== */
function drawMiniMap(){
    const size = 236;
    mapCtx.fillStyle = "#397447";
    mapCtx.fillRect(0, 0, size, size);

    // 道路十字
    mapCtx.fillStyle = "#b79559";
    mapCtx.fillRect(0, size * 0.45, size, 14);
    mapCtx.fillRect(size * 0.45, 0, 14, size);

    // 玩家建造方块
    for(const [key] of placedBlocks.entries()){
        const [tx, ty] = key.split(",").map(Number);
        const mx = tx / WORLD_WIDTH * size;
        const my = ty / WORLD_HEIGHT * size;
        mapCtx.fillStyle = "#ffd36b";
        mapCtx.fillRect(mx, my, 3, 3);
    }

    // 药草
    mapCtx.fillStyle = "#7cf08b";
    for(const h of herbs){
        if(!h.alive) continue;
        mapCtx.fillRect(
            h.x / WORLD_PX_W * size - 1,
            h.y / WORLD_PX_H * size - 1,
            2,
            2
        );
    }

    // 魔兽
    for(const mob of mobs){
        mapCtx.fillStyle = mob.elite ? "#c77dff" : "#e84b43";
        mapCtx.fillRect(
            mob.x / WORLD_PX_W * size - 2,
            mob.y / WORLD_PX_H * size - 2,
            4,
            4
        );
    }

    // 玩家
    mapCtx.fillStyle = "#ffffff";
    mapCtx.fillRect(
        player.x / WORLD_PX_W * size - 4,
        player.y / WORLD_PX_H * size - 4,
        8,
        8
    );
}

/* =====================================================
   背包与炼丹面板
===================================================== */
function renderInventory(){
    el.inventoryGrid.innerHTML = "";
    for(const key of Object.keys(ITEM_META)){
        const meta = ITEM_META[key];
        const count = inventory[key] || 0;

        const slot = document.createElement("div");
        slot.className = "slot";
        slot.innerHTML = `
            <span class="slotCount">${count}</span>
            <span class="slotIcon">${meta.icon}</span>
            <div>${meta.name}</div>
            <div style="color:#8fa5b8;font-size:10px;margin-top:2px;">${meta.desc}</div>
        `;

        if(key === "pill" || key === "heal"){
            slot.style.cursor = "pointer";
            slot.addEventListener("pointerdown", e => {
                e.preventDefault();
                useConsumable(key);
            });
        }

        el.inventoryGrid.appendChild(slot);
    }
}

function useConsumable(key){
    if((inventory[key] || 0) <= 0){
        showMessage("数量不足");
        return;
    }
    if(key === "pill"){
        inventory.pill -= 1;
        player.qi = player.maxQi;
        player.xp += 80;
        showMessage("服用聚气散：斗气回满，修为 +80", true);
    }else if(key === "heal"){
        if(player.hp >= player.maxHp){
            showMessage("生命值已满");
            return;
        }
        inventory.heal -= 1;
        player.hp = Math.min(player.maxHp, player.hp + 55);
        showMessage("服用回血丹：生命 +55", true);
    }
    renderInventory();
}

function openInventory(){
    modalOpen = true;
    resetJoystick();
    renderInventory();
    el.inventory.style.display = "flex";
}

function closeInventory(){
    modalOpen = false;
    el.inventory.style.display = "none";
}

function nextBreakthroughXp(){
    return 300 + (player.realmLevel - 2) * 180;
}

function renderAlchemy(){
    const breakthroughNeed = nextBreakthroughXp();
    el.recipeList.innerHTML = "";

    const recipes = [
        {
            title: "🧪 炼制聚气散",
            desc: `需要 3 🌿药草 + 1 💜魔核（当前 ${inventory.herb}药草 / ${inventory.core}魔核）`,
            action: () => {
                if(inventory.herb >= 3 && inventory.core >= 1){
                    inventory.herb -= 3;
                    inventory.core -= 1;
                    inventory.pill += 1;
                    showMessage("炼制成功：获得 🧪 聚气散", true);
                    renderAlchemy();
                }else{
                    showMessage("材料不足，无法炼制聚气散");
                }
            }
        },
        {
            title: "❤️ 炼制回血丹",
            desc: `需要 2 🌿药草 + 1 🍖魔兽肉（当前 ${inventory.herb}药草 / ${inventory.meat}魔兽肉）`,
            action: () => {
                if(inventory.herb >= 2 && inventory.meat >= 1){
                    inventory.herb -= 2;
                    inventory.meat -= 1;
                    inventory.heal += 1;
                    showMessage("炼制成功：获得 ❤️ 回血丹", true);
                    renderAlchemy();
                }else{
                    showMessage("材料不足，无法炼制回血丹");
                }
            }
        },
        {
            title: "🔥 升级异火",
            desc: `需要 5 🔥异火碎片 + 2 💎青灵石（当前 ${inventory.flame}碎片 / ${inventory.ore}青灵石）`,
            action: () => {
                if(inventory.flame >= 5 && inventory.ore >= 2){
                    inventory.flame -= 5;
                    inventory.ore -= 2;
                    player.flameLevel += 1;
                    showMessage(`异火提升至 Lv.${player.flameLevel}！攻击附带异火伤害`, true);
                    renderAlchemy();
                }else{
                    showMessage("异火材料不足");
                }
            }
        },
        {
            title: "⚡ 境界突破",
            desc: `当前修为 ${Math.round(player.xp)} / 需要 ${breakthroughNeed} 突破（消耗 ${breakthroughNeed} 修为）`,
            action: () => {
                if(player.xp >= breakthroughNeed){
                    player.xp -= breakthroughNeed;
                    player.realmLevel += 1;
                    player.maxHp += 25;
                    player.maxQi += 20;
                    player.hp = player.maxHp;
                    player.qi = player.maxQi;
                    showMessage(`⚡ 突破成功！当前境界：${realmName(player.realmLevel)}`, true);
                    renderAlchemy();
                }else{
                    showMessage("修为不足，继续历练吧");
                }
            }
        }
    ];

    for(const r of recipes){
        const btn = document.createElement("button");
        btn.className = "recipeBtn";
        btn.innerHTML = `<b>${r.title}</b><br><span>${r.desc}</span>`;
        btn.addEventListener("pointerdown", e => {
            e.preventDefault();
            r.action();
        });
        el.recipeList.appendChild(btn);
    }
}

function openAlchemy(){
    modalOpen = true;
    resetJoystick();
    renderAlchemy();
    el.alchemyModal.style.display = "flex";
}

function closeAlchemy(){
    modalOpen = false;
    el.alchemyModal.style.display = "none";
}

/* =====================================================
   存档与读档
===================================================== */
function saveGame(){
    try{
        const saveData = {
            x: player.x,
            y: player.y,
            hp: player.hp,
            maxHp: player.maxHp,
            qi: player.qi,
            maxQi: player.maxQi,
            xp: player.xp,
            realmLevel: player.realmLevel,
            flameLevel: player.flameLevel,
            inventory: { ...inventory },
            placedBlocks: Array.from(placedBlocks.entries())
        };
        localStorage.setItem("doupo_cube_save_v2", JSON.stringify(saveData));
        showMessage("💾 已保存游戏", true);
    }catch(e){
        console.warn("保存失败", e);
        showMessage("保存失败：浏览器限制本地存储");
    }
}

function loadGame(){
    try{
        const raw = localStorage.getItem("doupo_cube_save_v2");
        if(!raw) return;
        const data = JSON.parse(raw);
        if(!data || typeof data !== "object") return;

        if(typeof data.x === "number") player.x = clamp(data.x, TILE, WORLD_PX_W - TILE);
        if(typeof data.y === "number") player.y = clamp(data.y, TILE, WORLD_PX_H - TILE);
        if(typeof data.maxHp === "number") player.maxHp = Math.max(100, data.maxHp);
        if(typeof data.maxQi === "number") player.maxQi = Math.max(100, data.maxQi);
        if(typeof data.hp === "number") player.hp = clamp(data.hp, 1, player.maxHp);
        if(typeof data.qi === "number") player.qi = clamp(data.qi, 0, player.maxQi);
        if(typeof data.xp === "number") player.xp = Math.max(0, data.xp);
        if(typeof data.realmLevel === "number") player.realmLevel = Math.max(3, data.realmLevel);
        if(typeof data.flameLevel === "number") player.flameLevel = Math.max(0, data.flameLevel);

        if(data.inventory && typeof data.inventory === "object"){
            for(const k of Object.keys(ITEM_META)){
                if(typeof data.inventory[k] === "number"){
                    inventory[k] = Math.max(0, Math.floor(data.inventory[k]));
                }
            }
        }

        placedBlocks.clear();
        if(Array.isArray(data.placedBlocks)){
            for(const entry of data.placedBlocks){
                if(Array.isArray(entry) && entry.length === 2){
                    const [key, type] = entry;
                    if(type === "wood" || type === "stone"){
                        placedBlocks.set(key, type);
                    }
                }
            }
        }
    }catch(e){
        console.warn("读档失败", e);
    }
}

/* =====================================================
   按钮绑定
===================================================== */
function bindPress(id, callback){
    const element = document.getElementById(id);
    if(!element) return;
    element.addEventListener("pointerdown", e => {
        e.preventDefault();
        e.stopPropagation();
        callback();
    });
}

bindPress("attack", normalAttack);
bindPress("skill1", skillBaji);
bindPress("skill2", skillWind);
bindPress("inventoryButton", openInventory);
bindPress("closeInventory", closeInventory);
bindPress("alchemyButton", openAlchemy);
bindPress("closeAlchemy", closeAlchemy);
bindPress("saveButton", saveGame);

// 模式切换
const modeMineBtn = document.getElementById("modeMine");
const modePlaceBtn = document.getElementById("modePlace");
const selWoodBtn = document.getElementById("selWood");
const selStoneBtn = document.getElementById("selStone");

function refreshToolUI(){
    modeMineBtn.classList.toggle("active", buildMode === "mine");
    modePlaceBtn.classList.toggle("active", buildMode === "place");
    selWoodBtn.classList.toggle("active", selectedBlock === "wood");
    selStoneBtn.classList.toggle("active", selectedBlock === "stone");
}

bindPress("modeMine", () => {
    buildMode = "mine";
    refreshToolUI();
    showMessage("切换：⛏️ 采集/挖掘模式");
});
bindPress("modePlace", () => {
    buildMode = "place";
    refreshToolUI();
    showMessage("切换：🧱 放置方块模式，点地图放置");
});
bindPress("selWood", () => {
    selectedBlock = "wood";
    buildMode = "place";
    refreshToolUI();
    showMessage(`已选择方块：🪵 原木（剩余 ${inventory.wood}）`);
});
bindPress("selStone", () => {
    selectedBlock = "stone";
    buildMode = "place";
    refreshToolUI();
    showMessage(`已选择方块：🪨 石块（剩余 ${inventory.stone}）`);
});

// 点击画布进行挖掘/放置
canvas.addEventListener("pointerdown", e => {
    if(!running || modalOpen) return;
    e.preventDefault();

    const w = screenToWorld(e.clientX, e.clientY);
    const tx = Math.floor(w.x / TILE);
    const ty = Math.floor(w.y / TILE);
    targetTile = { tx, ty };

    if(buildMode === "place"){
        tryPlaceBlock(tx, ty);
    }else{
        tryMineOrInteract(tx, ty, false);
    }
});

// 也可直接点按钮自动找最近资源
bindPress("modeMine", () => {
    // 原绑定已切模式，这里不再额外挖掘
});

/* 开始游戏 */
document.getElementById("startButton").addEventListener("pointerdown", e => {
    e.preventDefault();
    running = true;
    el.startScreen.style.display = "none";
    showMessage("欢迎来到苍穹大陆！先去采集药草与木材建个房子吧", true);
});

/* =====================================================
   游戏主循环
===================================================== */
function gameLoop(time){
    if(!lastTime) lastTime = time;

    const dt = Math.min((time - lastTime) / 1000, 0.033);
    lastTime = time;

    if(running && !modalOpen){
        updatePlayer(dt);
        updateMobs(dt);
        updateResources(dt);
        render();
        drawMiniMap();
        updateUI();

        if(messageTimer > 0){
            messageTimer -= dt;
            if(messageTimer <= 0){
                el.message.style.opacity = "0";
            }
        }
    }else if(running && modalOpen){
        render();
        drawMiniMap();
        updateUI();
    }

    requestAnimationFrame(gameLoop);
}

/* =====================================================
   启动
===================================================== */
loadGame();
refreshToolUI();
updateUI();
render();
drawMiniMap();

requestAnimationFrame(gameLoop);
</script>
</body>
</html>
