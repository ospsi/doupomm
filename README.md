<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport"
      content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>斗破·苍穹方块世界 V3</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
html,body{
    width:100%;height:100%;margin:0;overflow:hidden;background:#0b1420;
    touch-action:none;user-select:none;-webkit-user-select:none;
    font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
}
canvas#gameCanvas{position:fixed;inset:0;width:100%;height:100%;display:block;touch-action:none;z-index:0;}
canvas#fxCanvas{position:fixed;inset:0;width:100%;height:100%;display:block;pointer-events:none;z-index:5;}

/* 开始界面 */
#startScreen{
    position:fixed;inset:0;z-index:1000;display:flex;align-items:center;justify-content:center;
    background:linear-gradient(rgba(10,30,50,.3),rgba(5,10,20,.88)),linear-gradient(#6db7df,#173047);
}
.startBox{
    width:min(540px,90vw);padding:26px;text-align:center;
    background:rgba(7,14,23,.92);border:1px solid rgba(255,255,255,.2);
    border-radius:24px;box-shadow:0 25px 80px rgba(0,0,0,.55);
}
.startTitle{font-size:30px;font-weight:900;color:#fff;}
.startSub{margin-top:8px;color:#ffd36b;font-size:14px;}
#startButton{
    margin-top:20px;width:100%;height:58px;border:0;border-radius:16px;
    color:white;font-size:20px;font-weight:900;
    background:linear-gradient(135deg,#d66a35,#8f2d22);
    box-shadow:0 8px 25px rgba(180,60,30,.35);
}
#startButton:active{transform:scale(.96);}
.startTips{margin-top:12px;color:#9eabb7;font-size:12px;line-height:1.6;}

#engineError{
    display:none;position:fixed;inset:0;z-index:3000;
    background:#140c12;color:#ff9b9b;align-items:center;justify-content:center;
    text-align:center;font-size:17px;font-weight:900;padding:24px;
}

/* HUD */
#hud{position:fixed;inset:0;pointer-events:none;z-index:10;}
.panel{
    background:rgba(7,15,24,.72);border:1px solid rgba(255,255,255,.16);
    border-radius:14px;backdrop-filter:blur(8px);-webkit-backdrop-filter:blur(8px);
}
#playerInfo{
    position:absolute;left:calc(10px + env(safe-area-inset-left));
    top:calc(10px + env(safe-area-inset-top));width:250px;padding:8px 10px;
}
.playerName{font-size:14px;font-weight:900;color:#fff;display:flex;justify-content:space-between;}
.realmRow{margin-top:2px;display:flex;justify-content:space-between;align-items:center;font-size:11px;color:#ffd36b;}
.flameTag{color:#66f0ff;font-size:10px;}
.bar{width:100%;height:7px;margin-top:5px;overflow:hidden;background:#18222e;border-radius:10px;}
.barFill{width:100%;height:100%;border-radius:10px;transition:width .1s linear;}
.hp{background:#e84c4c;}
.qi{background:#48a4ff;}
.xp{background:#bd6cff;}
.stats{margin-top:5px;display:flex;justify-content:space-between;font-size:10px;color:#c5d1dd;}
.stats2{margin-top:3px;display:flex;justify-content:space-between;font-size:10px;color:#ffd36b;gap:4px;}

/* 顶部按钮 */
#topButtons{
    position:absolute;right:calc(10px + env(safe-area-inset-right));
    top:calc(10px + env(safe-area-inset-top));display:flex;gap:6px;pointer-events:auto;flex-wrap:wrap;justify-content:flex-end;max-width:65vw;
}
.uiButton{
    border:1px solid rgba(255,255,255,.2);background:rgba(8,15,24,.82);
    color:white;padding:7px 9px;border-radius:11px;font-weight:800;font-size:11px;touch-action:none;
}
.uiButton:active{transform:scale(.92);}

/* 小地图 */
#miniMap{
    position:absolute;right:calc(10px + env(safe-area-inset-right));
    top:calc(52px + env(safe-area-inset-top));width:112px;height:112px;padding:4px;pointer-events:none;
}
#mapCanvas{width:100%;height:100%;border-radius:8px;display:block;background:#1b2a1e;}

/* 准星与挖掘进度 */
#crosshair{
    position:absolute;left:50%;top:50%;width:22px;height:22px;margin:-11px 0 0 -11px;
    pointer-events:none;opacity:.85;
}
#crosshair::before,#crosshair::after{
    content:"";position:absolute;background:rgba(255,255,255,.85);
    box-shadow:0 0 3px rgba(0,0,0,.8);
}
#crosshair::before{left:10px;top:2px;width:2px;height:18px;}
#crosshair::after{left:2px;top:10px;width:18px;height:2px;}

#mineProgress{
    position:absolute;left:50%;top:calc(50% + 24px);transform:translateX(-50%);
    width:130px;height:18px;border-radius:10px;background:rgba(0,0,0,.6);
    border:1px solid rgba(255,255,255,.25);overflow:hidden;display:none;
}
#mineProgressFill{height:100%;width:0%;background:linear-gradient(90deg,#ffd36b,#ff7b3d);}
#mineProgressText{
    position:absolute;inset:0;text-align:center;font-size:10px;line-height:18px;
    color:#fff;font-weight:900;text-shadow:0 1px 2px #000;
}

/* 摇杆（修复了之前重复的 width 声明） */
#joystick{
    position:absolute;left:calc(18px + env(safe-area-inset-left));
    bottom:calc(18px + env(safe-area-inset-bottom));
    width:124px;
    height:124px;
    border-radius:50%;background:rgba(255,255,255,.08);
    border:1px solid rgba(255,255,255,.22);pointer-events:auto;touch-action:none;
}
#joystickKnob{
    position:absolute;left:37px;top:37px;width:50px;height:50px;border-radius:50%;
    background:rgba(220,235,255,.45);border:1px solid rgba(255,255,255,.45);pointer-events:none;
}

/* 左侧挖掘/放置栏 */
#buildDock{
    position:absolute;left:calc(152px + env(safe-area-inset-left));
    bottom:calc(18px + env(safe-area-inset-bottom));display:flex;flex-direction:column;gap:5px;pointer-events:auto;
}
.dockRow{display:flex;gap:5px;align-items:center;}
.toolBtn{
    border:1px solid rgba(255,255,255,.24);background:rgba(8,18,28,.86);
    color:#eef5ff;padding:7px 9px;border-radius:11px;font-size:11px;font-weight:800;touch-action:none;
}
.toolBtn.active{background:linear-gradient(135deg,#2b7a4b,#1b4d32);border-color:#7cf0a8;color:#fff;}
.toolBtn:active{transform:scale(.94);}
.blockBtn{
    width:34px;height:32px;padding:0;border-radius:9px;border:1px solid rgba(255,255,255,.22);
    background:rgba(8,18,28,.86);color:#fff;font-size:15px;font-weight:900;touch-action:none;
}
.blockBtn.active{border-color:#ffd36b;background:rgba(120,84,20,.78);}

/* 右侧技能/动作 */
#actions{
    position:absolute;right:calc(12px + env(safe-area-inset-right));
    bottom:calc(14px + env(safe-area-inset-bottom));display:flex;align-items:flex-end;gap:7px;pointer-events:auto;
}
.actionCol{display:flex;flex-direction:column;gap:7px;}
.action{
    width:58px;height:58px;border-radius:50%;border:1px solid rgba(255,255,255,.25);
    color:white;font-weight:900;font-size:11px;line-height:1.15;background:rgba(30,70,120,.86);
    position:relative;overflow:hidden;touch-action:none;
}
.action:active{transform:scale(.9);}
.attack{width:78px;height:78px;background:linear-gradient(135deg,#c44c2a,#76251f);}
.miniAct{
    width:54px;height:38px;border-radius:12px;border:1px solid rgba(255,255,255,.25);
    color:#fff;font-weight:900;font-size:11px;background:rgba(20,48,70,.86);touch-action:none;
}
.miniAct:active{transform:scale(.92);}
.cdMask{
    position:absolute;left:0;right:0;bottom:0;background:rgba(0,0,0,.55);pointer-events:none;height:0%;
}

/* 消息 */
#message{
    position:absolute;left:50%;bottom:calc(118px + env(safe-area-inset-bottom));
    transform:translateX(-50%);padding:7px 13px;opacity:0;transition:.2s;
    white-space:nowrap;font-size:12px;color:#fff;pointer-events:none;max-width:90vw;overflow:hidden;text-overflow:ellipsis;
}

/* 弹窗 */
.modalOverlay{
    position:fixed;inset:0;z-index:500;display:none;align-items:center;justify-content:center;
    background:rgba(0,0,0,.58);pointer-events:auto;
}
.modalBox{width:min(640px,94vw);max-height:88vh;overflow-y:auto;padding:14px;}
.modalHeader{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;}
.modalTitle{font-size:18px;font-weight:900;color:#fff;}
.closeButton{
    padding:8px 12px;border:0;border-radius:10px;background:#26384b;color:white;font-weight:800;font-size:12px;
}
.tabRow{display:flex;gap:6px;margin-bottom:10px;flex-wrap:wrap;}
.tabBtn{
    padding:6px 10px;border-radius:10px;border:1px solid rgba(255,255,255,.18);
    background:rgba(255,255,255,.07);color:#dce8f5;font-size:12px;font-weight:800;
}
.tabBtn.active{background:#2b5c88;border-color:#7cc4ff;color:#fff;}

/* 装备栏 */
.equipGrid{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin-bottom:10px;}
.equipSlot{
    border:1px solid rgba(255,255,255,.16);background:rgba(255,255,255,.06);
    border-radius:10px;padding:6px;font-size:11px;color:#dce8f5;min-height:68px;cursor:pointer;
}
.equipSlot.selected{border-color:#66f0ff;background:rgba(102,240,255,.12);}
.equipSlot small{display:block;color:#8fa5b8;font-size:10px;margin-top:2px;}

/* 背包 */
.inventoryGrid{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;}
.slot{
    border-radius:10px;border:1px solid rgba(255,255,255,.14);
    background:rgba(255,255,255,.07);padding:6px;font-size:11px;color:#dfe9f3;
    text-align:center;position:relative;min-height:76px;cursor:pointer;
}
.slot.selected{border-color:#ffd36b;background:rgba(255,211,107,.14);}
.slotIcon{font-size:20px;display:block;margin-bottom:2px;}
.slotCount{position:absolute;right:5px;top:3px;font-size:10px;font-weight:900;color:#ffd36b;}
.slotSub{font-size:9px;color:#9bb0c2;margin-top:2px;}

.itemActionBar{
    margin-top:10px;padding:8px;border-radius:12px;background:rgba(255,255,255,.06);
    border:1px solid rgba(255,255,255,.12);
}
.itemActionTitle{font-size:12px;font-weight:900;color:#fff;margin-bottom:6px;}
.itemActionBtns{display:flex;gap:6px;flex-wrap:wrap;}
.smallBtn{
    border:1px solid rgba(255,255,255,.22);background:#213b52;color:#fff;
    padding:7px 10px;border-radius:9px;font-size:11px;font-weight:800;
}
.smallBtn.danger{background:#5a2424;}
.smallBtn.good{background:#245a3b;}

/* 斗技/修炼列表 */
.listCol{display:flex;flex-direction:column;gap:7px;}
.listItem{
    padding:9px 10px;border-radius:11px;border:1px solid rgba(255,255,255,.14);
    background:rgba(255,255,255,.06);color:#eef5ff;font-size:12px;line-height:1.45;
}
.listItem b{color:#ffd36b;}
.listItem span{color:#9fc8e8;font-size:11px;}
.itemRowBtns{display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;}

/* 死亡遮罩 */
#deathOverlay{
    position:fixed;inset:0;z-index:900;display:none;align-items:center;justify-content:center;
    flex-direction:column;background:rgba(20,0,0,.78);color:#fff;pointer-events:auto;text-align:center;padding:20px;
}
#deathOverlay h2{font-size:28px;margin:0 0 8px;color:#ff5d5d;}
#deathOverlay p{color:#ffd36b;margin:0 0 16px;font-size:13px;}
#respawnBtn{
    padding:12px 24px;border:0;border-radius:14px;background:linear-gradient(135deg,#d66a35,#8f2d22);
    color:#fff;font-weight:900;font-size:16px;
}

/* 横屏提示 */
#portraitWarning{
    display:none;position:fixed;inset:0;z-index:2000;align-items:center;justify-content:center;
    background:#08111b;color:white;text-align:center;font-size:20px;font-weight:900;
}
@media (orientation:portrait){#portraitWarning{display:flex;}}
</style>
</head>
<body>

<div id="startScreen">
    <div class="startBox">
        <div class="startTitle">斗破·苍穹方块世界 V3</div>
        <div class="startSub">真 3D 方块沙盒 × 斗破修炼 Mod</div>
        <button id="startButton">⚔️ 进入苍穹大陆</button>
        <div class="startTips">
            左下摇杆移动 · 右侧滑动转视角 · 准星对准方块挖掘/放置<br>
            按住「⛏️/🧱」或点右侧屏幕可挖/放 · 右下跳跃/冲刺/攻击/斗技
        </div>
    </div>
</div>

<canvas id="gameCanvas"></canvas>
<canvas id="fxCanvas"></canvas>

<div id="engineError">3D 引擎加载失败，请检查网络后刷新页面</div>

<div id="hud">
    <div id="playerInfo" class="panel">
        <div class="playerName">
            <span>萧炎 · 流浪者</span>
            <span id="viewTag" style="font-size:10px;color:#9fd7ff;">第三人称</span>
        </div>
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
            <span>✦ <span id="xpText">0</span></span>
        </div>
        <div class="stats2">
            <span>⚔️ <span id="atkText">15</span></span>
            <span>🛡️ <span id="defText">4</span></span>
            <span id="zoneText">乌坦城外围</span>
        </div>
    </div>

    <div id="topButtons">
        <button id="inventoryButton" class="uiButton">🎒 背包</button>
        <button id="skillButton" class="uiButton">📜 斗技</button>
        <button id="viewButton" class="uiButton">👁️ 视角</button>
        <button id="timeButton" class="uiButton">🌤️ 昼夜</button>
        <button id="saveButton" class="uiButton">💾 存档</button>
    </div>

    <div id="miniMap" class="panel">
        <canvas id="mapCanvas" width="224" height="224"></canvas>
    </div>

    <div id="crosshair"></div>
    <div id="mineProgress">
        <div id="mineProgressFill"></div>
        <div id="mineProgressText">挖掘中 0%</div>
    </div>

    <div id="joystick">
        <div id="joystickKnob"></div>
    </div>

    <div id="buildDock">
        <div class="dockRow">
            <button id="modeMine" class="toolBtn active">⛏️ 破坏</button>
            <button id="modePlace" class="toolBtn">🧱 放置</button>
            <button id="blockActionBtn" class="toolBtn">⚡ 挖掘(按住)</button>
        </div>
        <div class="dockRow">
            <span style="font-size:10px;color:#c5d1dd;">方块:</span>
            <button id="selGrass" class="blockBtn active" title="草方块">🟩</button>
            <button id="selDirt" class="blockBtn" title="泥土">🟫</button>
            <button id="selStone" class="blockBtn" title="石头">🪨</button>
            <button id="selWood" class="blockBtn" title="原木">🪵</button>
            <button id="selPlank" class="blockBtn" title="木板">🟧</button>
        </div>
    </div>

    <div id="actions">
        <div class="actionCol">
            <button id="jumpBtn" class="miniAct">⬆️ 跳</button>
            <button id="sprintBtn" class="miniAct">💨 冲</button>
        </div>
        <div class="actionCol">
            <button id="skill1" class="action"><span id="s1Label">🔥<br>吹火掌</span><div id="s1Mask" class="cdMask"></div></button>
            <button id="skill2" class="action"><span id="s2Label">💥<br>八极崩</span><div id="s2Mask" class="cdMask"></div></button>
        </div>
        <button id="attack" class="action attack">⚔️<br>攻击</button>
    </div>

    <div id="message" class="panel"></div>
</div>

<div id="inventoryModal" class="modalOverlay">
    <div class="modalBox panel">
        <div class="modalHeader">
            <div class="modalTitle">🎒 背包与装备</div>
            <button id="closeInventory" class="closeButton">关闭</button>
        </div>
        <div id="equipGrid" class="equipGrid"></div>
        <div id="inventoryGrid" class="inventoryGrid"></div>
        <div id="itemActionBar" class="itemActionBar">
            <div id="itemActionTitle" class="itemActionTitle">点击物品查看操作</div>
            <div id="itemActionBtns" class="itemActionBtns"></div>
        </div>
    </div>
</div>

<div id="skillModal" class="modalOverlay">
    <div class="modalBox panel">
        <div class="modalHeader">
            <div class="modalTitle">📜 斗技与修炼</div>
            <button id="closeSkill" class="closeButton">关闭</button>
        </div>
        <div class="tabRow">
            <button id="tabSkills" class="tabBtn active">斗技</button>
            <button id="tabCultivation" class="tabBtn">炼丹/异火</button>
        </div>
        <div id="skillList" class="listCol"></div>
        <div id="cultivationPanel" class="listCol" style="display:none;"></div>
    </div>
</div>

<div id="deathOverlay">
    <h2>💀 你已陨落</h2>
    <p id="deathInfo">可在乌坦城安全区复活</p>
    <button id="respawnBtn">🔄 复活</button>
</div>

<div id="portraitWarning">📱<br>请将手机横屏游玩</div>

<script>
/* =====================================================
   引擎检测
===================================================== */
if(typeof THREE === "undefined"){
    document.getElementById("engineError").style.display = "flex";
}

/* =====================================================
   基础工具
===================================================== */
const CONFIG = {
    WORLD_W: 128,
    WORLD_H: 128,
    WORLD_Z: 32,
    CHUNK_SIZE: 16,
    VIEW_RADIUS: 2,
    GRAVITY: 24,
    JUMP_V: 8.2,
    PLAYER_R: 0.3,
    PLAYER_H: 1.7,
    INTERACT_RANGE: 5.5
};

const canvas = document.getElementById("gameCanvas");
const fxCanvas = document.getElementById("fxCanvas");
const fxCtx = fxCanvas.getContext("2d");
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
    atkText: document.getElementById("atkText"),
    defText: document.getElementById("defText"),
    zoneText: document.getElementById("zoneText"),
    viewTag: document.getElementById("viewTag"),
    message: document.getElementById("message"),
    inventoryModal: document.getElementById("inventoryModal"),
    skillModal: document.getElementById("skillModal"),
    equipGrid: document.getElementById("equipGrid"),
    inventoryGrid: document.getElementById("inventoryGrid"),
    itemActionTitle: document.getElementById("itemActionTitle"),
    itemActionBtns: document.getElementById("itemActionBtns"),
    skillList: document.getElementById("skillList"),
    cultivationPanel: document.getElementById("cultivationPanel"),
    mineProgress: document.getElementById("mineProgress"),
    mineProgressFill: document.getElementById("mineProgressFill"),
    mineProgressText: document.getElementById("mineProgressText"),
    s1Label: document.getElementById("s1Label"),
    s2Label: document.getElementById("s2Label"),
    s1Mask: document.getElementById("s1Mask"),
    s2Mask: document.getElementById("s2Mask"),
    deathOverlay: document.getElementById("deathOverlay"),
    startScreen: document.getElementById("startScreen"),
    engineError: document.getElementById("engineError")
};

window.addEventListener("contextmenu", e => e.preventDefault());

function clamp(v, min, max){ return Math.max(min, Math.min(max, v)); }
function dist2D(ax, az, bx, bz){ return Math.hypot(ax - bx, az - bz); }
function rand(min, max){ return Math.random() * (max - min) + min; }
function hash2(x, z, seed = 1337){
    let h = (x * 374761393 + z * 668265263 + seed * 1442695041) | 0;
    h = Math.imul(h ^ (h >>> 13), 1274126177);
    return ((h ^ (h >>> 16)) >>> 0) / 4294967295;
}

function resize(){
    const w = window.innerWidth;
    const h = window.innerHeight;
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    fxCanvas.width = Math.floor(w * dpr);
    fxCanvas.height = Math.floor(h * dpr);
    fxCanvas.style.width = w + "px";
    fxCanvas.style.height = h + "px";
    fxCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
    if(renderer){
        renderer.setSize(w, h, false);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.5));
    }
    if(camera){
        camera.aspect = w / h;
        camera.updateProjectionMatrix();
    }
}
window.addEventListener("resize", resize);

/* =====================================================
   方块注册表与贴图集
===================================================== */
const BlockRegistry = (() => {
    const defs = [
        { id:0,  key:"air",       name:"空气",   solid:false, hardness:0,   transparent:true,  top:0, side:0, bottom:0 },
        { id:1,  key:"grass",     name:"草方块", solid:true,  hardness:1.1, transparent:false, top:0, side:1, bottom:2, drop:"grass", count:1, icon:"🟩" },
        { id:2,  key:"dirt",      name:"泥土",   solid:true,  hardness:0.9, transparent:false, top:2, side:2, bottom:2, drop:"dirt",  count:1, icon:"🟫" },
        { id:3,  key:"stone",     name:"石头",   solid:true,  hardness:2.4, transparent:false, top:3, side:3, bottom:3, drop:"stone", count:1, icon:"🪨" },
        { id:4,  key:"wood",      name:"原木",   solid:true,  hardness:1.8, transparent:false, top:5, side:4, bottom:5, drop:"wood",  count:1, icon:"🪵" },
        { id:5,  key:"leaves",    name:"树叶",   solid:true,  hardness:0.45,transparent:true,  top:6, side:6, bottom:6, drop:"herb",  count:1, icon:"🌿" },
        { id:6,  key:"ore",       name:"青灵石矿",solid:true, hardness:3.2, transparent:false, top:7, side:7, bottom:3, drop:"ore",   count:2, icon:"💎" },
        { id:7,  key:"flame_ore", name:"异火矿", solid:true,  hardness:4.2, transparent:false, top:8, side:8, bottom:3, drop:"flame", count:1, icon:"🔥", emissive:true },
        { id:8,  key:"plank",     name:"木板",   solid:true,  hardness:1.5, transparent:false, top:9, side:9, bottom:9, drop:"plank", count:1, icon:"🟧" },
        { id:9,  key:"sand",      name:"沙块",   solid:true,  hardness:0.8, transparent:false, top:10,side:10,bottom:10,drop:"sand",  count:1, icon:"🟨" },
        { id:10, key:"darkstone", name:"黑石",   solid:true,  hardness:3.5, transparent:false, top:11,side:11,bottom:11,drop:"stone", count:1, icon:"⬛" }
    ];
    const byId = {}, byKey = {};
    for(const d of defs){ byId[d.id] = d; byKey[d.key] = d; }
    return { defs, byId, byKey };
})();

const TILE_COUNT = 8;
const TILE_SIZE = 16;

function createAtlasTexture(){
    const c = document.createElement("canvas");
    c.width = TILE_COUNT * TILE_SIZE;
    c.height = TILE_COUNT * TILE_SIZE;
    const g = c.getContext("2d");

    function drawTile(index, fn){
        const col = index % TILE_COUNT;
        const row = Math.floor(index / TILE_COUNT);
        g.save();
        g.translate(col * TILE_SIZE, row * TILE_SIZE);
        g.beginPath();
        g.rect(0, 0, TILE_SIZE, TILE_SIZE);
        g.clip();
        fn(g);
        g.restore();
    }
    function noiseFill(g, base, spots){
        g.fillStyle = base;
        g.fillRect(0, 0, 16, 16);
        for(let i = 0; i < 45; i++){
            const x = Math.floor(Math.random() * 16);
            const y = Math.floor(Math.random() * 16);
            g.fillStyle = spots[Math.floor(Math.random() * spots.length)];
            g.fillRect(x, y, 1 + (Math.random() > 0.7 ? 1 : 0), 1);
        }
    }

    drawTile(0, g => noiseFill(g, "#4ea64f", ["#57b858", "#469747", "#63c464"]));
    drawTile(1, g => {
        noiseFill(g, "#7d5233", ["#6d462a", "#8a5c3b", "#604026"]);
        g.fillStyle = "#4ea64f"; g.fillRect(0,0,16,4);
        g.fillStyle = "#3f8f43";
        for(let x=0;x<16;x+=2) if(Math.random()>0.4) g.fillRect(x,4,2,1+Math.floor(Math.random()*2));
    });
    drawTile(2, g => noiseFill(g, "#7d5233", ["#6d462a", "#8a5c3b", "#604026"]));
    drawTile(3, g => noiseFill(g, "#808991", ["#6f7880", "#939ca5", "#5f676f"]));
    drawTile(4, g => {
        g.fillStyle = "#6b4626"; g.fillRect(0,0,16,16);
        g.fillStyle = "#57381d";
        for(let x=1;x<16;x+=4) g.fillRect(x,0,2,16);
        g.fillStyle = "#7d5530";
        for(let x=3;x<16;x+=5) g.fillRect(x,2,1,12);
    });
    drawTile(5, g => {
        g.fillStyle = "#a87b4c"; g.fillRect(0,0,16,16);
        g.strokeStyle = "#6b4626"; g.lineWidth = 1.5;
        g.strokeRect(2.5,2.5,11,11); g.strokeRect(5.5,5.5,5,5);
    });
    drawTile(6, g => noiseFill(g, "#2c7a45", ["#215f35", "#3b9456", "#184a29"]));
    drawTile(7, g => {
        noiseFill(g, "#757f88", ["#636c74", "#89939c"]);
        g.fillStyle = "#5ff2d6";
        g.fillRect(3,3,2,2); g.fillRect(10,5,2,2); g.fillRect(6,11,2,2); g.fillRect(12,11,2,1);
    });
    drawTile(8, g => {
        noiseFill(g, "#3d3338", ["#2d2529", "#4d4046"]);
        g.fillStyle = "#ff8a3d";
        g.fillRect(3,4,2,2); g.fillRect(10,3,2,2); g.fillRect(7,9,3,2); g.fillRect(12,11,2,2);
        g.fillStyle = "#ff3d2e";
        g.fillRect(4,5,1,1); g.fillRect(8,10,1,1);
    });
    drawTile(9, g => {
        g.fillStyle = "#c4925a"; g.fillRect(0,0,16,16);
        g.fillStyle = "#9c6d3e";
        g.fillRect(0,4,16,1); g.fillRect(0,9,16,1); g.fillRect(0,14,16,1);
        g.fillRect(6,0,1,4); g.fillRect(11,5,1,4); g.fillRect(4,10,1,4);
    });
    drawTile(10, g => noiseFill(g, "#dec57a", ["#cfb467", "#eed68c", "#c4aa62"]));
    drawTile(11, g => noiseFill(g, "#3c3740", ["#2c2830", "#4d4752", "#5a4f63"]));

    const tex = new THREE.CanvasTexture(c);
    tex.magFilter = THREE.NearestFilter;
    tex.minFilter = THREE.NearestFilter;
    tex.generateMipmaps = false;
    tex.needsUpdate = true;
    return tex;
}

function getTileUV(tileIndex){
    const col = tileIndex % TILE_COUNT;
    const row = Math.floor(tileIndex / TILE_COUNT);
    const pad = 0.001;
    return {
        u0: (col * TILE_SIZE) / (TILE_COUNT * TILE_SIZE) + pad,
        u1: ((col + 1) * TILE_SIZE) / (TILE_COUNT * TILE_SIZE) - pad,
        vTop: 1 - (row * TILE_SIZE) / (TILE_COUNT * TILE_SIZE) - pad,
        vBot: 1 - ((row + 1) * TILE_SIZE) / (TILE_COUNT * TILE_SIZE) + pad
    };
}

/* =====================================================
   修炼境界与区域
===================================================== */
const Cultivation = (() => {
    const REALMS = [
        { name:"斗之气", color:"#ffd36b" },
        { name:"斗者",   color:"#9fe8ff" },
        { name:"斗师",   color:"#7cf0a8" },
        { name:"大斗师", color:"#66f0ff" },
        { name:"斗灵",   color:"#c77dff" },
        { name:"斗王",   color:"#ff9f5a" },
        { name:"斗皇",   color:"#ff6b6b" },
        { name:"斗宗",   color:"#ffd36b" },
        { name:"斗尊",   color:"#bd6cff" },
        { name:"半圣",   color:"#66f0ff" },
        { name:"斗圣",   color:"#ffe066" },
        { name:"斗帝",   color:"#ffffff" }
    ];
    function getRealmName(idx, stage){
        const r = REALMS[clamp(idx, 0, REALMS.length - 1)];
        if(idx === 0) return `${r.name} ${stage}段`;
        if(idx === REALMS.length - 1 && stage >= 9) return "斗帝 圆满";
        return `${r.name} ${stage}星`;
    }
    function getStageNeed(idx, stage){
        return Math.round(100 + idx * 85 + stage * 22);
    }
    function getBaseStats(idx, stage, flameLv){
        return {
            maxHp: Math.round(100 + idx * 130 + stage * 14 + flameLv * 15),
            maxQi: Math.round(100 + idx * 95 + stage * 10 + flameLv * 12),
            atk: Math.round(15 + idx * 26 + stage * 4 + flameLv * 7),
            def: Math.round(4 + idx * 12 + stage * 2 + flameLv * 3),
            skillMult: 1 + idx * 0.24 + stage * 0.035 + flameLv * 0.08
        };
    }
    function addXp(player, amount){
        player.xp += amount;
        let leveled = false;
        while(true){
            if(player.realmIndex >= REALMS.length - 1 && player.realmStage >= 9) break;
            const need = getStageNeed(player.realmIndex, player.realmStage);
            if(player.xp < need) break;
            player.xp -= need;
            if(player.realmStage >= 9){
                player.realmIndex++;
                player.realmStage = 1;
            }else{
                player.realmStage++;
            }
            leveled = true;
        }
        if(leveled){
            Player.recalcStats(true);
            UI.showMessage(`✨ 境界提升！当前：${getRealmName(player.realmIndex, player.realmStage)}`, true);
            Effects.spawnRing(Player.x, Player.y + 0.1, Player.z, 3.2, 0xffd36b, 0.6);
        }
        return leveled;
    }
    return { REALMS, getRealmName, getStageNeed, getBaseStats, addXp };
})();

const ZONES = [
    { name:"乌坦城外围",   distMax:24, minRealm:0, mobMin:1, mobMax:2, terrain:"grass" },
    { name:"魔兽山脉外围", distMax:44, minRealm:1, mobMin:2, mobMax:3, terrain:"forest" },
    { name:"魔兽山脉深处", distMax:64, minRealm:2, mobMin:4, mobMax:5, terrain:"mountain" },
    { name:"塔戈尔沙漠",   distMax:82, minRealm:4, mobMin:6, mobMax:7, terrain:"desert" },
    { name:"黑角域",       distMax:96, minRealm:6, mobMin:7, mobMax:8, terrain:"dark" },
    { name:"中州外围",     distMax:999,minRealm:8, mobMin:8, mobMax:9, terrain:"dark" }
];

function getZoneByBlock(bx, bz){
    const d = Math.hypot(bx - CONFIG.WORLD_W / 2, bz - CONFIG.WORLD_H / 2);
    for(let i = 0; i < ZONES.length; i++){
        if(d <= ZONES[i].distMax) return { index:i, ...ZONES[i] };
    }
    return { index:ZONES.length - 1, ...ZONES[ZONES.length - 1] };
}

/* =====================================================
   物品、品质、装备、背包
===================================================== */
const QUALITIES = [
    { key:"common",   name:"普通", color:"#b8c2cc", mult:1.0 },
    { key:"uncommon", name:"优秀", color:"#4cd964", mult:1.25 },
    { key:"rare",     name:"稀有", color:"#3a9dff", mult:1.55 },
    { key:"epic",     name:"史诗", color:"#bd6cff", mult:1.95 },
    { key:"legend",   name:"传说", color:"#ffb020", mult:2.5 }
];

const ITEM_META = {
    grass:  { icon:"🟩", name:"草方块", type:"block", blockId:1, desc:"可放置 3D 方块" },
    dirt:   { icon:"🟫", name:"泥土", type:"block", blockId:2, desc:"可放置 3D 方块" },
    stone:  { icon:"🪨", name:"石头", type:"block", blockId:3, desc:"可放置 3D 方块" },
    wood:   { icon:"🪵", name:"原木", type:"block", blockId:4, desc:"可放置 3D 方块" },
    plank:  { icon:"🟧", name:"木板", type:"block", blockId:8, desc:"可放置 3D 方块" },
    sand:   { icon:"🟨", name:"沙块", type:"block", blockId:9, desc:"可放置 3D 方块" },
    herb:   { icon:"🌿", name:"药草", type:"material", desc:"炼丹材料" },
    ore:    { icon:"💎", name:"青灵石", type:"material", desc:"异火升级" },
    core:   { icon:"💜", name:"魔核", type:"material", desc:"魔兽掉落/炼丹" },
    meat:   { icon:"🍖", name:"魔兽肉", type:"material", desc:"炼丹材料" },
    flame:  { icon:"🔥", name:"异火碎片", type:"material", desc:"升级异火" },
    pill:   { icon:"🧪", name:"聚气散", type:"consumable", desc:"使用：回斗气+修为" },
    heal:   { icon:"❤️", name:"回血丹", type:"consumable", desc:"使用：回生命" }
};

function rollQuality(tierBonus = 0){
    const r = Math.random() + tierBonus * 0.055;
    if(r > 0.96) return 4;
    if(r > 0.85) return 3;
    if(r > 0.65) return 2;
    if(r > 0.38) return 1;
    return 0;
}

const EQUIP_NAMES = {
    weapon:   ["木剑","玄铁重尺","青锋剑","焰陨尺","佛怒火莲尺"],
    armor:    ["粗布衣","玄重甲","青鳞甲","地心甲","苍穹圣甲"],
    ring:     ["纳戒","青灵戒","骨灵戒","异火戒","帝品纳戒"],
    necklace: ["兽牙项链","灵玉吊坠","魔核项链","魂殿坠","圣灵项圈"]
};

function createEquipment(slotType, qualityIdx, tier = 1){
    const q = QUALITIES[qualityIdx];
    const names = EQUIP_NAMES[slotType] || ["神秘装备"];
    const idx = Math.min(names.length - 1, Math.floor((Math.max(1, tier) - 1) / 2));
    const name = `${q.name}·${names[idx]}`;
    const scale = q.mult * (0.85 + tier * 0.26);
    const eq = {
        uid: "eq_" + Date.now().toString(36) + "_" + Math.floor(Math.random() * 1e6),
        slot: slotType, quality: qualityIdx, tier, name,
        icon: slotType === "weapon" ? "⚔️" : slotType === "armor" ? "🛡️" : slotType === "ring" ? "💍" : "📿",
        atk: 0, def: 0, hpBonus: 0, qiBonus: 0, skillBoost: 0, desc: ""
    };
    if(slotType === "weapon"){
        eq.atk = Math.round((8 + tier * 6) * scale);
        eq.skillBoost = +(0.05 * q.mult).toFixed(2);
        eq.desc = `攻击 +${eq.atk}，斗技增幅 +${Math.round(eq.skillBoost * 100)}%`;
    }else if(slotType === "armor"){
        eq.def = Math.round((5 + tier * 4) * scale);
        eq.hpBonus = Math.round((25 + tier * 18) * scale);
        eq.desc = `防御 +${eq.def}，生命 +${eq.hpBonus}`;
    }else if(slotType === "ring"){
        eq.qiBonus = Math.round((18 + tier * 14) * scale);
        eq.skillBoost = +(0.04 * q.mult).toFixed(2);
        eq.desc = `斗气 +${eq.qiBonus}，斗技增幅 +${Math.round(eq.skillBoost * 100)}%`;
    }else{
        eq.hpBonus = Math.round((15 + tier * 10) * scale);
        eq.def = Math.round((2 + tier * 2) * scale);
        eq.atk = Math.round((3 + tier * 3) * scale);
        eq.desc = `生命 +${eq.hpBonus}，攻 +${eq.atk}，防 +${eq.def}`;
    }
    return eq;
}

const Inventory = (() => {
    const MAX_SLOTS = 24;
    const items = [];
    const equipment = { weapon:null, armor:null, ring:null, necklace:null };

    function addStack(itemId, count = 1){
        if(!ITEM_META[itemId] || count <= 0) return true;
        const existing = items.find(it => it.kind === "stack" && it.itemId === itemId);
        if(existing){ existing.count += count; return true; }
        if(items.length < MAX_SLOTS){
            items.push({ kind:"stack", itemId, count });
            return true;
        }
        return false;
    }
    function addEquip(eq){
        if(items.length >= MAX_SLOTS) return false;
        items.push({ kind:"equip", equip:eq });
        return true;
    }
    function removeStack(itemId, count = 1){
        const idx = items.findIndex(it => it.kind === "stack" && it.itemId === itemId);
        if(idx < 0) return false;
        items[idx].count -= count;
        if(items[idx].count <= 0) items.splice(idx, 1);
        return true;
    }
    function countOf(itemId){
        let c = 0;
        for(const it of items) if(it.kind === "stack" && it.itemId === itemId) c += it.count;
        return c;
    }
    function equipAt(index){
        const it = items[index];
        if(!it || it.kind !== "equip") return false;
        const eq = it.equip;
        const old = equipment[eq.slot];
        items.splice(index, 1);
        equipment[eq.slot] = eq;
        if(old) items.push({ kind:"equip", equip:old });
        Player.recalcStats(false);
        UI.showMessage(`装备了 ${eq.name}`, true);
        return true;
    }
    function unequip(slot){
        const eq = equipment[slot];
        if(!eq) return false;
        if(items.length >= MAX_SLOTS){ UI.showMessage("背包已满"); return false; }
        equipment[slot] = null;
        items.push({ kind:"equip", equip:eq });
        Player.recalcStats(false);
        UI.showMessage(`卸下了 ${eq.name}`, true);
        return true;
    }
    function useStack(index){
        const it = items[index];
        if(!it || it.kind !== "stack") return false;
        if(it.itemId === "pill"){
            it.count--; if(it.count <= 0) items.splice(index, 1);
            Player.qi = Player.maxQi;
            Cultivation.addXp(Player, 60);
            UI.showMessage("服用聚气散：斗气回满，修为增加", true);
            return true;
        }
        if(it.itemId === "heal"){
            if(Player.hp >= Player.maxHp){ UI.showMessage("生命值已满"); return false; }
            it.count--; if(it.count <= 0) items.splice(index, 1);
            Player.hp = Math.min(Player.maxHp, Player.hp + 70);
            UI.showMessage("服用回血丹：生命回复", true);
            return true;
        }
        return false;
    }
    function discardAt(index){
        const it = items[index];
        if(!it) return;
        if(it.kind === "stack"){
            const { itemId, count } = it;
            items.splice(index, 1);
            Drops.spawn(Player.x + Math.sin(Player.facing) * 1.2, Player.y + 0.6, Player.z + Math.cos(Player.facing) * 1.2, itemId, count);
        }else{
            const eq = it.equip;
            items.splice(index, 1);
            Drops.spawnEquip(Player.x + Math.sin(Player.facing) * 1.2, Player.y + 0.6, Player.z + Math.cos(Player.facing) * 1.2, eq);
        }
        UI.showMessage("已丢弃物品");
    }
    function getEquipBonus(){
        let atk = 0, def = 0, hp = 0, qi = 0, skillBoost = 0;
        for(const slot of Object.keys(equipment)){
            const eq = equipment[slot];
            if(!eq) continue;
            atk += eq.atk || 0; def += eq.def || 0;
            hp += eq.hpBonus || 0; qi += eq.qiBonus || 0;
            skillBoost += eq.skillBoost || 0;
        }
        return { atk, def, hp, qi, skillBoost };
    }
    function serialize(){
        return {
            items: items.map(it => it.kind === "stack"
                ? { kind:"stack", itemId:it.itemId, count:it.count }
                : { kind:"equip", equip:it.equip }),
            equipment: { ...equipment }
        };
    }
    function deserialize(data){
        items.length = 0;
        for(const k of Object.keys(equipment)) equipment[k] = null;
        if(!data) return;
        if(Array.isArray(data.items)){
            for(const it of data.items){
                if(it.kind === "stack" && ITEM_META[it.itemId]){
                    items.push({ kind:"stack", itemId:it.itemId, count:Math.max(1, it.count | 0) });
                }else if(it.kind === "equip" && it.equip){
                    items.push({ kind:"equip", equip:it.equip });
                }
            }
        }
        if(data.equipment){
            for(const k of Object.keys(equipment)){
                if(data.equipment[k]) equipment[k] = data.equipment[k];
            }
        }
    }
    function initStarter(){
        if(items.length > 0) return;
        addStack("grass", 12);
        addStack("dirt", 16);
        addStack("stone", 12);
        addStack("wood", 10);
        addStack("plank", 10);
        addStack("herb", 4);
        addStack("pill", 2);
        addStack("heal", 2);
        addEquip(createEquipment("weapon", 0, 1));
        addEquip(createEquipment("armor", 0, 1));
    }
    return {
        items, equipment, MAX_SLOTS,
        addStack, addEquip, removeStack, countOf,
        equipAt, unequip, useStack, discardAt,
        getEquipBonus, serialize, deserialize, initStarter
    };
})();

/* =====================================================
   3D 世界数据生成
===================================================== */
let worldData = null;
const worldEdits = new Map();

function idx3(x, y, z){ return (y * CONFIG.WORLD_H + z) * CONFIG.WORLD_W + x; }
function inWorld(x, y, z){
    return x >= 0 && x < CONFIG.WORLD_W && y >= 0 && y < CONFIG.WORLD_Z && z >= 0 && z < CONFIG.WORLD_H;
}
function getBlock(x, y, z){
    if(!inWorld(x, y, z)) return 0;
    return worldData[idx3(x, y, z)];
}
function isSolidAt(x, y, z){
    if(!inWorld(x, y, z)) return false;
    return BlockRegistry.byId[worldData[idx3(x, y, z)]].solid;
}
function findTopSolidY(bx, bz){
    for(let y = CONFIG.WORLD_Z - 1; y >= 0; y--){
        if(isSolidAt(bx, y, bz)) return y + 1;
    }
    return 0;
}

function calcTerrainHeight(x, z){
    const d = Math.hypot(x - CONFIG.WORLD_W / 2, z - CONFIG.WORLD_H / 2);
    const zone = getZoneByBlock(x, z);
    let base = zone.terrain === "mountain" ? 8 : zone.terrain === "forest" ? 6 : 5;
    const n1 = Math.sin(x * 0.09) * Math.cos(z * 0.08) * 2.2;
    const n2 = Math.sin((x + z) * 0.15) * 1.3;
    const n3 = hash2(x >> 1, z >> 1, 909) * 2.0 - 1.0;
    let h = Math.round(base + n1 + n2 + n3 * (zone.terrain === "mountain" ? 2.4 : 1.1));
    if(d < 7) h = 6;
    return clamp(h, 2, CONFIG.WORLD_Z - 8);
}

function generateWorldData(){
    worldData = new Uint8Array(CONFIG.WORLD_W * CONFIG.WORLD_Z * CONFIG.WORLD_H);
    for(let z = 0; z < CONFIG.WORLD_H; z++){
        for(let x = 0; x < CONFIG.WORLD_W; x++){
            const h = calcTerrainHeight(x, z);
            const zone = getZoneByBlock(x, z);
            const r1 = hash2(x, z, 101);
            const r2 = hash2(x, z, 202);
            for(let y = 0; y <= h; y++){
                let id = 3;
                if(y === h){
                    if(zone.terrain === "desert") id = 9;
                    else if(zone.terrain === "dark") id = 10;
                    else id = 1;
                }else if(y >= h - 2){
                    id = zone.terrain === "desert" ? 9 : 2;
                }else{
                    if(r2 < 0.025 && y < h - 4) id = 7;
                    else if(r2 < 0.09 && y < h - 2) id = 6;
                    else id = 3;
                }
                worldData[idx3(x, y, z)] = id;
            }
            if(zone.terrain !== "grass" && r2 < 0.03 && h + 1 < CONFIG.WORLD_Z){
                worldData[idx3(x, h, z)] = r2 < 0.012 ? 7 : 6;
            }
            const distCenter = Math.hypot(x - CONFIG.WORLD_W / 2, z - CONFIG.WORLD_H / 2);
            if(distCenter > 6 && (zone.terrain === "grass" || zone.terrain === "forest") && r1 > 0.93){
                const trunkH = 3 + Math.floor(r2 * 2);
                const baseY = h + 1;
                if(baseY + trunkH + 2 < CONFIG.WORLD_Z){
                    for(let ty = 0; ty < trunkH; ty++) worldData[idx3(x, baseY + ty, z)] = 4;
                    const topY = baseY + trunkH;
                    for(let dx = -2; dx <= 2; dx++){
                        for(let dz = -2; dz <= 2; dz++){
                            for(let dy = 0; dy <= 2; dy++){
                                if(Math.abs(dx) === 2 && Math.abs(dz) === 2 && dy > 0) continue;
                                const lx = x + dx, ly = topY + dy, lz = z + dz;
                                if(inWorld(lx, ly, lz) && worldData[idx3(lx, ly, lz)] === 0){
                                    worldData[idx3(lx, ly, lz)] = 5;
                                }
                            }
                        }
                    }
                }
            }
        }
    }
    for(const [key, id] of worldEdits.entries()){
        const [x, y, z] = key.split(",").map(Number);
        if(inWorld(x, y, z)) worldData[idx3(x, y, z)] = id;
    }
}

/* =====================================================
   Three.js 场景与区块网格
===================================================== */
let scene = null, camera = null, renderer = null;
let sunLight = null, ambientLight = null, hemiLight = null;
let skyDome = null, cloudGroup = null, starPoints = null;
let atlasMatOpaque = null, atlasMatLeaves = null, atlasMatEmissive = null;
let highlightBox = null;
let timeOfDay = 0;

const chunkMeshes = new Map();
const dirtyChunks = new Set();
const raycastMeshes = [];

const FACES = [
    { name:"top",    dir:[0,1,0],  corners:[[0,1,1],[1,1,1],[1,1,0],[0,1,0]], tileKey:"top" },
    { name:"bottom", dir:[0,-1,0], corners:[[0,0,0],[1,0,0],[1,0,1],[0,0,1]], tileKey:"bottom" },
    { name:"east",   dir:[1,0,0],  corners:[[1,0,1],[1,0,0],[1,1,0],[1,1,1]], tileKey:"side" },
    { name:"west",   dir:[-1,0,0], corners:[[0,0,0],[0,0,1],[0,1,1],[0,1,0]], tileKey:"side" },
    { name:"south",  dir:[0,0,1],  corners:[[0,0,1],[1,0,1],[1,1,1],[0,1,1]], tileKey:"side" },
    { name:"north",  dir:[0,0,-1], corners:[[1,0,0],[0,0,0],[0,1,0],[1,1,0]], tileKey:"side" }
];

function buildChunkMesh(cx, cz){
    if(!scene || !worldData) return;
    const startX = cx * CONFIG.CHUNK_SIZE;
    const startZ = cz * CONFIG.CHUNK_SIZE;
    if(startX < 0 || startZ < 0 || startX >= CONFIG.WORLD_W || startZ >= CONFIG.WORLD_H) return;

    const buckets = {
        opaque:   { pos:[], norm:[], uv:[], idx:[] },
        leaves:   { pos:[], norm:[], uv:[], idx:[] },
        emissive: { pos:[], norm:[], uv:[], idx:[] }
    };

    const endX = Math.min(startX + CONFIG.CHUNK_SIZE, CONFIG.WORLD_W);
    const endZ = Math.min(startZ + CONFIG.CHUNK_SIZE, CONFIG.WORLD_H);

    for(let z = startZ; z < endZ; z++){
        for(let x = startX; x < endX; x++){
            for(let y = 0; y < CONFIG.WORLD_Z; y++){
                const id = worldData[idx3(x, y, z)];
                if(id === 0) continue;
                const def = BlockRegistry.byId[id];
                if(!def) continue;
                const bucket = def.emissive ? buckets.emissive : (id === 5 ? buckets.leaves : buckets.opaque);

                for(const face of FACES){
                    const nx = x + face.dir[0];
                    const ny = y + face.dir[1];
                    const nz = z + face.dir[2];
                    if(face.name === "bottom" && y === 0) continue;

                    if(inWorld(nx, ny, nz)){
                        const nid = worldData[idx3(nx, ny, nz)];
                        const ndef = BlockRegistry.byId[nid];
                        if(ndef && ndef.solid && !ndef.transparent) continue;
                        if(id === 5 && nid === 5) continue;
                    }

                    const tileIndex = def[face.tileKey];
                    const uvRect = getTileUV(tileIndex);
                    const baseIndex = bucket.pos.length / 3;
                    const c = face.corners;
                    const uvs = [
                        [uvRect.u0, uvRect.vBot],
                        [uvRect.u1, uvRect.vBot],
                        [uvRect.u1, uvRect.vTop],
                        [uvRect.u0, uvRect.vTop]
                    ];
                    for(let i = 0; i < 4; i++){
                        bucket.pos.push(x + c[i][0], y + c[i][1], z + c[i][2]);
                        bucket.norm.push(face.dir[0], face.dir[1], face.dir[2]);
                        bucket.uv.push(uvs[i][0], uvs[i][1]);
                    }
                    bucket.idx.push(baseIndex, baseIndex + 1, baseIndex + 2, baseIndex, baseIndex + 2, baseIndex + 3);
                }
            }
        }
    }

    const key = cx + "," + cz;
    const old = chunkMeshes.get(key);
    if(old){
        for(const m of old.meshes){
            scene.remove(m);
            m.geometry.dispose();
        }
        chunkMeshes.delete(key);
    }

    const meshes = [];
    function addBucket(b, mat, castShadow){
        if(b.idx.length === 0) return;
        const geo = new THREE.BufferGeometry();
        geo.setAttribute("position", new THREE.Float32BufferAttribute(b.pos, 3));
        geo.setAttribute("normal", new THREE.Float32BufferAttribute(b.norm, 3));
        geo.setAttribute("uv", new THREE.Float32BufferAttribute(b.uv, 2));
        geo.setIndex(b.idx);
        geo.computeBoundingSphere();
        const mesh = new THREE.Mesh(geo, mat);
        mesh.castShadow = castShadow;
        mesh.receiveShadow = true;
        mesh.userData.isChunkMesh = true;
        mesh.userData.chunkKey = key;
        scene.add(mesh);
        meshes.push(mesh);
    }

    addBucket(buckets.opaque, atlasMatOpaque, true);
    addBucket(buckets.emissive, atlasMatEmissive, false);
    addBucket(buckets.leaves, atlasMatLeaves, false);

    chunkMeshes.set(key, { meshes });
    refreshRaycastMeshes();
}

function refreshRaycastMeshes(){
    raycastMeshes.length = 0;
    for(const entry of chunkMeshes.values()){
        for(const m of entry.meshes) raycastMeshes.push(m);
    }
}

function markChunkDirtyAt(x, z){
    if(!inWorld(x, 0, z)) return;
    const cx = Math.floor(x / CONFIG.CHUNK_SIZE);
    const cz = Math.floor(z / CONFIG.CHUNK_SIZE);
    dirtyChunks.add(cx + "," + cz);
}

function processDirtyChunks(maxCount = 3){
    let processed = 0;
    for(const key of Array.from(dirtyChunks)){
        const [cx, cz] = key.split(",").map(Number);
        buildChunkMesh(cx, cz);
        dirtyChunks.delete(key);
        processed++;
        if(processed >= maxCount) break;
    }
}

function setBlockWorld(x, y, z, id, recordEdit = true){
    if(!inWorld(x, y, z)) return false;
    worldData[idx3(x, y, z)] = id;
    if(recordEdit) worldEdits.set(`${x},${y},${z}`, id);

    markChunkDirtyAt(x, z);
    if(x % CONFIG.CHUNK_SIZE === 0) markChunkDirtyAt(x - 1, z);
    if(x % CONFIG.CHUNK_SIZE === CONFIG.CHUNK_SIZE - 1) markChunkDirtyAt(x + 1, z);
    if(z % CONFIG.CHUNK_SIZE === 0) markChunkDirtyAt(x, z - 1);
    if(z % CONFIG.CHUNK_SIZE === CONFIG.CHUNK_SIZE - 1) markChunkDirtyAt(x, z + 1);

    updateMinimapPixel(x, z);
    return true;
}

function updateVisibleChunks(px, pz, force = false){
    const pcx = Math.floor(px / CONFIG.CHUNK_SIZE);
    const pcz = Math.floor(pz / CONFIG.CHUNK_SIZE);
    const R = CONFIG.VIEW_RADIUS;

    for(let dz = -R; dz <= R; dz++){
        for(let dx = -R; dx <= R; dx++){
            const cx = pcx + dx;
            const cz = pcz + dz;
            const startX = cx * CONFIG.CHUNK_SIZE;
            const startZ = cz * CONFIG.CHUNK_SIZE;
            if(startX < 0 || startZ < 0 || startX >= CONFIG.WORLD_W || startZ >= CONFIG.WORLD_H) continue;
            const key = cx + "," + cz;
            if(force || !chunkMeshes.has(key)) buildChunkMesh(cx, cz);
        }
    }

    const unloadRadius = R + 1;
    for(const [key, entry] of Array.from(chunkMeshes.entries())){
        const [cx, cz] = key.split(",").map(Number);
        if(Math.abs(cx - pcx) > unloadRadius || Math.abs(cz - pcz) > unloadRadius){
            for(const m of entry.meshes){
                scene.remove(m);
                m.geometry.dispose();
            }
            chunkMeshes.delete(key);
        }
    }
    refreshRaycastMeshes();
}

/* =====================================================
   3D 特效与掉落物
===================================================== */
const Effects = (() => {
    const rings = [];
    const pendingNukes = [];

    function spawnRing(x, y, z, radius, color, life = 0.4){
        if(!scene) return;
        const mat = new THREE.MeshBasicMaterial({ color, transparent:true, opacity:0.85, side:THREE.DoubleSide });
        const mesh = new THREE.Mesh(new THREE.RingGeometry(Math.max(0.1, radius * 0.72), Math.max(0.2, radius), 28), mat);
        mesh.rotation.x = -Math.PI / 2;
        mesh.position.set(x, y, z);
        scene.add(mesh);
        rings.push({ mesh, life, maxLife:life, expand:false });
    }

    function spawnSphereBurst(x, y, z, radius, color, life = 0.35){
        if(!scene) return;
        const mat = new THREE.MeshBasicMaterial({ color, transparent:true, opacity:0.65 });
        const mesh = new THREE.Mesh(new THREE.SphereGeometry(radius, 16, 12), mat);
        mesh.position.set(x, y, z);
        scene.add(mesh);
        rings.push({ mesh, life, maxLife:life, expand:true });
    }

    function spawnFireLotus(x, y, z){
        if(!scene) return;
        const grp = new THREE.Group();
        const core = new THREE.Mesh(
            new THREE.SphereGeometry(0.55, 12, 10),
            new THREE.MeshBasicMaterial({ color:0xff5a2b, transparent:true, opacity:0.9 })
        );
        grp.add(core);
        for(let i = 0; i < 6; i++){
            const petal = new THREE.Mesh(
                new THREE.ConeGeometry(0.35, 1.1, 6),
                new THREE.MeshBasicMaterial({ color:0xffb020, transparent:true, opacity:0.8 })
            );
            const a = (i / 6) * Math.PI * 2;
            petal.position.set(Math.cos(a) * 0.7, 0.25, Math.sin(a) * 0.7);
            petal.rotation.z = Math.PI / 3;
            petal.rotation.y = -a;
            grp.add(petal);
        }
        const ring = new THREE.Mesh(
            new THREE.RingGeometry(0.8, 1.05, 24),
            new THREE.MeshBasicMaterial({ color:0x66f0ff, transparent:true, opacity:0.7, side:THREE.DoubleSide })
        );
        ring.rotation.x = -Math.PI / 2;
        grp.add(ring);
        grp.position.set(x, y + 0.8, z);
        scene.add(grp);
        pendingNukes.push({ group:grp, x, y, z, timer:0.8 });
    }

    function update(dt){
        for(let i = rings.length - 1; i >= 0; i--){
            const r = rings[i];
            r.life -= dt;
            const t = 1 - r.life / r.maxLife;
            r.mesh.material.opacity = clamp(r.life / r.maxLife, 0, 1) * 0.85;
            r.mesh.scale.setScalar(r.expand ? 1 + t * 1.6 : 1 + t * 0.35);
            if(r.life <= 0){
                scene.remove(r.mesh);
                r.mesh.geometry.dispose();
                r.mesh.material.dispose();
                rings.splice(i, 1);
            }
        }
        for(let i = pendingNukes.length - 1; i >= 0; i--){
            const n = pendingNukes[i];
            n.timer -= dt;
            n.group.rotation.y += dt * 5;
            n.group.position.y = n.y + 0.8 + Math.sin(performance.now() * 0.02) * 0.1;
            if(n.timer <= 0){
                scene.remove(n.group);
                n.group.traverse(o => { if(o.isMesh){ o.geometry.dispose(); o.material.dispose(); } });
                spawnSphereBurst(n.x, n.y + 0.5, n.z, 2.8, 0xff6b2b, 0.5);
                spawnRing(n.x, n.y + 0.1, n.z, 7.5, 0xffd36b, 0.55);
                pendingNukes.splice(i, 1);
            }
        }
    }

    return { spawnRing, spawnSphereBurst, spawnFireLotus, update };
})();

const Drops = (() => {
    const list = [];
    function makeDropMesh(kind, payload){
        const grp = new THREE.Group();
        if(kind === "stack"){
            const box = new THREE.Mesh(
                new THREE.BoxGeometry(0.28, 0.28, 0.28),
                new THREE.MeshLambertMaterial({ color:0xffd36b })
            );
            grp.add(box);
        }else{
            const q = QUALITIES[payload.quality] || QUALITIES[0];
            const oct = new THREE.Mesh(
                new THREE.OctahedronGeometry(0.26, 0),
                new THREE.MeshLambertMaterial({ color:new THREE.Color(q.color) })
            );
            grp.add(oct);
        }
        if(scene) scene.add(grp);
        return grp;
    }
    function spawn(x, y, z, itemId, count = 1){
        const mesh = makeDropMesh("stack", null);
        mesh.position.set(x, y, z);
        list.push({ kind:"stack", itemId, count, x, y, z, vy:3.2, mesh, life:50, pickupDelay:0.4 });
    }
    function spawnEquip(x, y, z, equip){
        const mesh = makeDropMesh("equip", equip);
        mesh.position.set(x, y, z);
        list.push({ kind:"equip", equip, x, y, z, vy:3.2, mesh, life:65, pickupDelay:0.4 });
    }
    function update(dt){
        for(let i = list.length - 1; i >= 0; i--){
            const d = list[i];
            d.life -= dt;
            d.pickupDelay -= dt;
            d.vy -= CONFIG.GRAVITY * 0.85 * dt;
            d.y += d.vy * dt;
            const groundY = findTopSolidY(Math.floor(d.x), Math.floor(d.z)) + 0.25;
            if(d.y < groundY){ d.y = groundY; d.vy = 0; }
            d.mesh.position.set(d.x, d.y + Math.sin(performance.now() * 0.005 + i) * 0.08, d.z);
            d.mesh.rotation.y += dt * 2.2;

            if(d.life <= 0){
                if(scene) scene.remove(d.mesh);
                list.splice(i, 1);
                continue;
            }
            if(!Player.dead && d.pickupDelay <= 0 &&
               dist2D(Player.x, Player.z, d.x, d.z) < 1.3 && Math.abs(Player.y - d.y) < 2.2){
                const ok = d.kind === "stack"
                    ? Inventory.addStack(d.itemId, d.count)
                    : Inventory.addEquip(d.equip);
                if(ok){
                    const label = d.kind === "stack"
                        ? `${ITEM_META[d.itemId].icon} ${ITEM_META[d.itemId].name} ×${d.count}`
                        : `${d.equip.icon} ${d.equip.name}`;
                    UI.showMessage(`拾取：${label}`);
                    if(scene) scene.remove(d.mesh);
                    list.splice(i, 1);
                }
            }
        }
    }
    function serialize(){
        return list.map(d => ({ kind:d.kind, x:d.x, y:d.y, z:d.z, itemId:d.itemId, count:d.count, equip:d.equip }));
    }
    function deserialize(arr){
        for(const d of list) if(d.mesh && scene) scene.remove(d.mesh);
        list.length = 0;
        if(!Array.isArray(arr)) return;
        for(const d of arr){
            if(d.kind === "stack" && ITEM_META[d.itemId]){
                const mesh = makeDropMesh("stack", null);
                mesh.position.set(d.x, d.y, d.z);
                list.push({ kind:"stack", itemId:d.itemId, count:d.count, x:d.x, y:d.y, z:d.z, vy:0, mesh, life:40, pickupDelay:0.5 });
            }else if(d.kind === "equip" && d.equip){
                const mesh = makeDropMesh("equip", d.equip);
                mesh.position.set(d.x, d.y, d.z);
                list.push({ kind:"equip", equip:d.equip, x:d.x, y:d.y, z:d.z, vy:0, mesh, life:50, pickupDelay:0.5 });
            }
        }
    }
    return { spawn, spawnEquip, update, serialize, deserialize };
})();

/* 魔兽弹幕 */
const Projectiles = (() => {
    const list = [];
    function spawn(x, y, z, vx, vy, vz, dmg, color){
        if(!scene) return;
        const mat = new THREE.MeshBasicMaterial({ color });
        const mesh = new THREE.Mesh(new THREE.SphereGeometry(0.22, 8, 6), mat);
        mesh.position.set(x, y, z);
        scene.add(mesh);
        list.push({ x, y, z, vx, vy, vz, dmg, mesh, life:3.2 });
    }
    function update(dt){
        for(let i = list.length - 1; i >= 0; i--){
            const p = list[i];
            p.x += p.vx * dt; p.y += p.vy * dt; p.z += p.vz * dt;
            p.life -= dt;
            p.mesh.position.set(p.x, p.y, p.z);
            if(p.life <= 0){
                scene.remove(p.mesh);
                p.mesh.geometry.dispose();
                p.mesh.material.dispose();
                list.splice(i, 1);
                continue;
            }
            if(!Player.dead && dist2D(p.x, p.z, Player.x, Player.z) < 0.7 && Math.abs(p.y - (Player.y + 1)) < 1.2){
                Player.takeDamage(p.dmg);
                Effects.spawnRing(p.x, p.y, p.z, 0.8, 0xff6b6b, 0.2);
                scene.remove(p.mesh);
                p.mesh.geometry.dispose();
                p.mesh.material.dispose();
                list.splice(i, 1);
            }
        }
    }
    return { spawn, update };
})();

/* =====================================================
   玩家状态与 3D 模型
===================================================== */
let joystickX = 0, joystickY = 0;
let camYaw = 0, camPitch = 0.38;
const keys = {};

const Player = {
    x: 64.5,
    y: 7,
    z: 64.5,
    vy: 0,
    onGround: true,
    fallStartY: 7,
    facing: 0,
    speed: 4.8,
    sprinting: false,
    sprintTimer: 0,
    hp: 100,
    maxHp: 100,
    qi: 100,
    maxQi: 100,
    xp: 0,
    realmIndex: 0,
    realmStage: 3,
    flameLevel: 0,
    atk: 15,
    def: 4,
    skillMult: 1,
    invuln: 0,
