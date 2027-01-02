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
canvas#gameCanvas{position:fixed;inset:0;width:100%;height:100%;display:block;touch-action:none;}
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
    color:white;padding:7px 9px;border-radius:11px;font-weight:800;font-size:11px;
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

/* 摇杆 */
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
            左下摇杆移动 · 右半屏滑动转视角 · 准星对准方块挖掘/放置<br>
            右下跳跃/冲刺/攻击/斗技 · 右上背包/斗技/视角/昼夜/存档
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
            <button id="interactBtn" class="toolBtn">⚡ 交互</button>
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
            <button id="tabCultivation" class="tabBtn">炼丹/异火/突破</button>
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
   CONFIG & UTILS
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
   BLOCK REGISTRY & TEXTURE ATLAS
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
    tex.needsUpdate = true;
    return tex;
}

function getTileUV(tileIndex){
    const col = tileIndex % TILE_COUNT;
    const row = Math.floor(tileIndex / TILE_COUNT);
    const pad = 0.1;
    return {
        u0: (col * TILE_SIZE + pad) / (TILE_COUNT * TILE_SIZE),
        u1: ((col + 1) * TILE_SIZE - pad) / (TILE_COUNT * TILE_SIZE),
        v1: 1 - (row * TILE_SIZE + pad) / (TILE_COUNT * TILE_SIZE),
        v0: 1 - ((row + 1) * TILE_SIZE - pad) / (TILE_COUNT * TILE_SIZE)
    };
}

/* =====================================================
   CULTIVATION & ZONES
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
   ITEM / QUALITY / EQUIPMENT / INVENTORY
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
   3D WORLD DATA & CHUNK MESHING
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
function isOpaqueSolid(x, y, z){
    if(!inWorld(x, y, z)) return false;
    const def = BlockRegistry.byId[worldData[idx3(x, y, z)]];
    return def.solid && !def.transparent;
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

/* Three.js globals */
let scene = null, camera = null, renderer = null;
let sunLight = null, ambientLight = null, hemiLight = null;
let skyDome = null, cloudGroup = null, starPoints = null;
let atlasMatOpaque = null, atlasMatLeaves = null, atlasMatEmissive = null;
let highlightBox = null;
let timeOfDay = 0; // 0 day, 1 dusk, 2 night

const chunkMeshes = new Map();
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
                        [uvRect.u0, uvRect.v0],
                        [uvRect.u1, uvRect.v0],
                        [uvRect.u1, uvRect.v1],
                        [uvRect.u0, uvRect.v1]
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
    addBucket(buckets.leaves, atlasMatLeaves, true);

    chunkMeshes.set(key, { meshes });
    refreshRaycastMeshes();
}

function refreshRaycastMeshes(){
    raycastMeshes.length = 0;
    for(const entry of chunkMeshes.values()){
        for(const m of entry.meshes) raycastMeshes.push(m);
    }
}

function rebuildChunkAtBlock(x, z){
    if(!inWorld(x, 0, z)) return;
    const cx = Math.floor(x / CONFIG.CHUNK_SIZE);
    const cz = Math.floor(z / CONFIG.CHUNK_SIZE);
    if(chunkMeshes.has(cx + "," + cz)) buildChunkMesh(cx, cz);
}

function setBlockWorld(x, y, z, id, recordEdit = true){
    if(!inWorld(x, y, z)) return false;
    worldData[idx3(x, y, z)] = id;
    if(recordEdit) worldEdits.set(`${x},${y},${z}`, id);
    rebuildChunkAtBlock(x, z);
    if(x % CONFIG.CHUNK_SIZE === 0) rebuildChunkAtBlock(x - 1, z);
    if(x % CONFIG.CHUNK_SIZE === CONFIG.CHUNK_SIZE - 1) rebuildChunkAtBlock(x + 1, z);
    if(z % CONFIG.CHUNK_SIZE === 0) rebuildChunkAtBlock(x, z - 1);
    if(z % CONFIG.CHUNK_SIZE === CONFIG.CHUNK_SIZE - 1) rebuildChunkAtBlock(x, z + 1);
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
   EFFECTS & DROPS (3D)
===================================================== */
const Effects = (() => {
    const items = [];
    const rings = [];
    const pendingNukes = [];

    function spawnRing(x, y, z, radius, color, life = 0.4){
        const mat = new THREE.MeshBasicMaterial({ color, transparent:true, opacity:0.85, side:THREE.DoubleSide });
        const mesh = new THREE.Mesh(new THREE.RingGeometry(radius * 0.72, radius, 28), mat);
        mesh.rotation.x = -Math.PI / 2;
        mesh.position.set(x, y, z);
        scene.add(mesh);
        rings.push({ mesh, life, maxLife:life, radius });
    }

    function spawnSphereBurst(x, y, z, radius, color, life = 0.35){
        const mat = new THREE.MeshBasicMaterial({ color, transparent:true, opacity:0.65 });
        const mesh = new THREE.Mesh(new THREE.SphereGeometry(radius, 16, 12), mat);
        mesh.position.set(x, y, z);
        scene.add(mesh);
        rings.push({ mesh, life, maxLife:life, radius, expand:true });
    }

    function spawnFireLotus(x, y, z){
        const grp = new THREE.Group();
        const coreMat = new THREE.MeshBasicMaterial({ color:0xff5a2b, transparent:true, opacity:0.9 });
        const core = new THREE.Mesh(new THREE.SphereGeometry(0.55, 12, 10), coreMat);
        grp.add(core);
        const petals = 6;
        for(let i = 0; i < petals; i++){
            const pMat = new THREE.MeshBasicMaterial({ color:0xffb020, transparent:true, opacity:0.8 });
            const petal = new THREE.Mesh(new THREE.ConeGeometry(0.35, 1.1, 6), pMat);
            const a = (i / petals) * Math.PI * 2;
            petal.position.set(Math.cos(a) * 0.7, 0.25, Math.sin(a) * 0.7);
            petal.rotation.z = Math.PI / 3;
            petal.rotation.y = -a;
            grp.add(petal);
        }
        const ringMat = new THREE.MeshBasicMaterial({ color:0x66f0ff, transparent:true, opacity:0.7, side:THREE.DoubleSide });
        const ring = new THREE.Mesh(new THREE.RingGeometry(0.8, 1.05, 24), ringMat);
        ring.rotation.x = -Math.PI / 2;
        grp.add(ring);
        grp.position.set(x, y + 0.8, z);
        scene.add(grp);
        pendingNukes.push({ group:grp, x, y:y + 0.5, z, timer:0.8, radius:7.5 });
    }

    function update(dt){
        for(let i = rings.length - 1; i >= 0; i--){
            const r = rings[i];
            r.life -= dt;
            const t = 1 - r.life / r.maxLife;
            r.mesh.material.opacity = clamp(r.life / r.maxLife, 0, 1) * 0.85;
            if(r.expand){
                const s = 1 + t * 1.6;
                r.mesh.scale.setScalar(s);
            }else{
                r.mesh.scale.setScalar(1 + t * 0.35);
            }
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
                spawnSphereBurst(n.x, n.y, n.z, n.radius, 0xff6b2b, 0.55);
                spawnRing(n.x, n.y + 0.08, n.z, n.radius * 1.35, 0xffd36b, 0.55);
                n.group.traverse(o => { if(o.isMesh){ o.geometry.dispose(); o.material.dispose(); } });
                pendingNukes.splice(i, 1);
            }
        }
    }
    return { rings, pendingNukes, spawnRing, spawnSphereBurst, spawnFireLotus, update };
})();

const Drops = (() => {
    const list = [];
    function makeDropMesh(kind, payload){
        const grp = new THREE.Group();
        if(kind === "stack"){
            const mat = new THREE.MeshLambertMaterial({ color:0xffd36b });
            const box = new THREE.Mesh(new THREE.BoxGeometry(0.28, 0.28, 0.28), mat);
            grp.add(box);
        }else{
            const q = QUALITIES[payload.quality] || QUALITIES[0];
            const mat = new THREE.MeshLambertMaterial({ color:new THREE.Color(q.color) });
            const oct = new THREE.Mesh(new THREE.OctahedronGeometry(0.26, 0), mat);
            grp.add(oct);
        }
        scene.add(grp);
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
                scene.remove(d.mesh);
                list.splice(i, 1);
                continue;
            }
            if(!Player.dead && d.pickupDelay <= 0 && dist2D(Player.x, Player.z, d.x, d.z) < 1.3 && Math.abs(Player.y - d.y) < 2.2){
                let ok = false;
                if(d.kind === "stack") ok = Inventory.addStack(d.itemId, d.count);
                else ok = Inventory.addEquip(d.equip);
                if(ok){
                    const label = d.kind === "stack"
                        ? `${ITEM_META[d.itemId].icon} ${ITEM_META[d.itemId].name} ×${d.count}`
                        : `${d.equip.icon} ${d.equip.name}`;
                    UI.showMessage(`拾取：${label}`);
                    scene.remove(d.mesh);
                    list.splice(i, 1);
                }
            }
        }
    }
    function serialize(){
        return list.map(d => ({ kind:d.kind, x:d.x, y:d.y, z:d.z, itemId:d.itemId, count:d.count, equip:d.equip }));
    }
    function deserialize(arr){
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
    return { list, spawn, spawnEquip, update, serialize, deserialize };
})();

function findTopSolidY(bx, bz){
    for(let y = CONFIG.WORLD_Z - 1; y >= 0; y--){
        if(isSolidAt(bx, y, bz)) return y + 1;
    }
    return 0;
}

/* =====================================================
   PLAYER & 3D MODEL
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
    hurtFlash: 0,
    dead: false,
    viewMode: 0,
    attackCooldown: 0,
    mesh: null,
    flameAura: null,
    walkTime: 0,

    recalcStats(fill = false){
        const base = Cultivation.getBaseStats(this.realmIndex, this.realmStage, this.flameLevel);
        const eq = Inventory.getEquipBonus();
        this.maxHp = base.maxHp + eq.hp;
        this.maxQi = base.maxQi + eq.qi;
        this.atk = base.atk + eq.atk;
        this.def = base.def + eq.def;
        this.skillMult = base.skillMult + eq.skillBoost;
        if(fill){
            this.hp = this.maxHp;
            this.qi = this.maxQi;
        }else{
            this.hp = Math.min(this.hp, this.maxHp);
            this.qi = Math.min(this.qi, this.maxQi);
        }
    },

    takeDamage(rawDamage){
        if(this.dead || this.invuln > 0) return;
        const dmg = Math.max(1, Math.round(rawDamage * (1 - this.def / (this.def + 140))));
        this.hp = Math.max(0, this.hp - dmg);
        this.hurtFlash = 0.28;
        this.invuln = 0.35;
        UI.addDamageFloat(this.x, this.y + 1.8, this.z, `-${dmg}`, "#ff6b6b");
        if(this.hp <= 0) this.die();
    },

    die(){
        this.dead = true;
        this.vy = 0;
        el.deathOverlay.style.display = "flex";
    },

    respawn(){
        this.dead = false;
        this.x = 64.5;
        this.z = 64.5;
        this.y = findTopSolidY(64, 64);
        this.vy = 0;
        this.onGround = true;
        this.fallStartY = this.y;
        this.hp = this.maxHp;
        this.qi = this.maxQi;
        this.invuln = 2.0;
        el.deathOverlay.style.display = "none";
        UI.showMessage("已在乌坦城安全区复活", true);
    },

    jump(){
        if(this.dead) return;
        if(this.onGround){
            this.vy = CONFIG.JUMP_V;
            this.onGround = false;
            this.fallStartY = this.y;
        }
    },

    toggleSprint(){
        if(this.dead) return;
        this.sprintTimer = 3.0;
        this.sprinting = true;
        UI.showMessage("💨 冲刺！", true);
    },

    toggleView(){
        this.viewMode = (this.viewMode + 1) % 2;
        if(this.mesh) this.mesh.visible = (this.viewMode === 0);
        el.viewTag.textContent = this.viewMode === 0 ? "第三人称" : "第一人称";
        UI.showMessage(`视角：${this.viewMode === 0 ? "第三人称" : "第一人称"}`, true);
    }
};

function createPlayerMesh(){
    const g = new THREE.Group();
    const matCloth = new THREE.MeshLambertMaterial({ color:0x161d2b });
    const matPants = new THREE.MeshLambertMaterial({ color:0x12141c });
    const matSkin  = new THREE.MeshLambertMaterial({ color:0xe5b08a });
    const matHair  = new THREE.MeshLambertMaterial({ color:0x141414 });
    const matBelt  = new THREE.MeshLambertMaterial({ color:0xb03426 });

    const legGeo = new THREE.BoxGeometry(0.24, 0.72, 0.24);
    const legL = new THREE.Mesh(legGeo, matPants); legL.position.set(-0.14, 0.36, 0);
    const legR = new THREE.Mesh(legGeo, matPants); legR.position.set(0.14, 0.36, 0);
    g.add(legL, legR);

    const body = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.72, 0.3), matCloth);
    body.position.set(0, 1.08, 0);
    g.add(body);

    const belt = new THREE.Mesh(new THREE.BoxGeometry(0.6, 0.12, 0.34), matBelt);
    belt.position.set(0, 0.78, 0);
    g.add(belt);

    const armGeo = new THREE.BoxGeometry(0.2, 0.68, 0.22);
    const armL = new THREE.Mesh(armGeo, matCloth); armL.position.set(-0.42, 1.08, 0);
    const armR = new THREE.Mesh(armGeo, matCloth); armR.position.set(0.42, 1.08, 0);
    g.add(armL, armR);

    const head = new THREE.Mesh(new THREE.BoxGeometry(0.46, 0.46, 0.46), matSkin);
    head.position.set(0, 1.72, 0);
    g.add(head);

    const hair = new THREE.Mesh(new THREE.BoxGeometry(0.5, 0.16, 0.5), matHair);
    hair.position.set(0, 1.95, 0);
    g.add(hair);

    const auraMat = new THREE.MeshBasicMaterial({ color:0x66f0ff, transparent:true, opacity:0.32, side:THREE.DoubleSide });
    const aura = new THREE.Mesh(new THREE.RingGeometry(0.62, 0.84, 24), auraMat);
    aura.rotation.x = -Math.PI / 2;
    aura.position.y = 0.06;
    aura.visible = false;
    g.add(aura);
    Player.flameAura = aura;

    g.traverse(o => { if(o.isMesh){ o.castShadow = true; o.receiveShadow = true; } });
    g.userData.legL = legL;
    g.userData.legR = legR;
    g.userData.armL = armL;
    g.userData.armR = armR;

    scene.add(g);
    Player.mesh = g;
}

/* =====================================================
   3D COLLISION & PHYSICS
===================================================== */
function collidesAt(x, y, z){
    const r = CONFIG.PLAYER_R;
    const h = CONFIG.PLAYER_H;
    const minX = Math.floor(x - r), maxX = Math.floor(x + r);
    const minY = Math.floor(y),     maxY = Math.floor(y + h);
    const minZ = Math.floor(z - r), maxZ = Math.floor(z + r);

    for(let by = minY; by <= maxY; by++){
        for(let bz = minZ; bz <= maxZ; bz++){
            for(let bx = minX; bx <= maxX; bx++){
                if(isSolidAt(bx, by, bz)){
                    if(
                        x + r > bx && x - r < bx + 1 &&
                        y + h > by && y < by + 1 &&
                        z + r > bz && z - r < bz + 1
                    ){
                        return { bx, by, bz };
                    }
                }
            }
        }
    }
    return null;
}

function checkZoneAccess(px, pz){
    const zone = getZoneByBlock(Math.floor(px), Math.floor(pz));
    if(Player.realmIndex < zone.minRealm){
        UI.showMessage(`⛔ 需要【${Cultivation.REALMS[zone.minRealm].name}】才能进入 ${zone.name}`);
        return false;
    }
    return true;
}

function updatePlayerPhysics(dt){
    if(Player.dead) return;
    if(Player.invuln > 0) Player.invuln -= dt;
    if(Player.hurtFlash > 0) Player.hurtFlash -= dt;
    if(Player.attackCooldown > 0) Player.attackCooldown -= dt;
    if(Player.sprintTimer > 0){
        Player.sprintTimer -= dt;
        if(Player.sprintTimer <= 0) Player.sprinting = false;
    }

    let ix = joystickX;
    let iy = joystickY;
    if(Math.abs(ix) < 0.1 && Math.abs(iy) < 0.1){
        ix = (keys["d"] ? 1 : 0) - (keys["a"] ? 1 : 0);
        iy = (keys["s"] ? 1 : 0) - (keys["w"] ? 1 : 0);
    }

    const forwardX = -Math.sin(camYaw);
    const forwardZ = -Math.cos(camYaw);
    const rightX = Math.cos(camYaw);
    const rightZ = -Math.sin(camYaw);

    let moveX = forwardX * (-iy) + rightX * ix;
    let moveZ = forwardZ * (-iy) + rightZ * ix;
    const mlen = Math.hypot(moveX, moveZ);

    if(mlen > 0.05){
        moveX /= mlen; moveZ /= mlen;
        Player.facing = Math.atan2(moveX, moveZ);
        const speed = Player.sprinting ? Player.speed * 1.55 : Player.speed;
        const stepX = moveX * speed * dt;
        const stepZ = moveZ * speed * dt;

        const nx = Player.x + stepX;
        if(nx > 1.2 && nx < CONFIG.WORLD_W - 1.2 && checkZoneAccess(nx, Player.z)){
            if(!collidesAt(nx, Player.y, Player.z)) Player.x = nx;
        }
        const nz = Player.z + stepZ;
        if(nz > 1.2 && nz < CONFIG.WORLD_H - 1.2 && checkZoneAccess(Player.x, nz)){
            if(!collidesAt(Player.x, Player.y, nz)) Player.z = nz;
        }
        Player.walkTime += dt * (Player.sprinting ? 14 : 9);
    }else{
        Player.walkTime = 0;
    }

    // 重力
    Player.vy -= CONFIG.GRAVITY * dt;
    let ny = Player.y + Player.vy * dt;
    if(ny < 0){ ny = 0; Player.vy = 0; }

    if(Player.vy <= 0){
        const hit = collidesAt(Player.x, ny, Player.z);
        if(hit){
            const top = hit.by + 1;
            if(!Player.onGround){
                const fallDist = Player.fallStartY - top;
                if(fallDist > 4.5){
                    const dmg = Math.max(1, Math.round((fallDist - 3.5) * 4.2));
                    UI.addDamageFloat(Player.x, top + 2, Player.z, `坠落 -${dmg}`, "#ff8a3d");
                    Player.takeDamage(dmg);
                }
            }
            ny = top;
            Player.vy = 0;
            Player.onGround = true;
            Player.fallStartY = ny;
        }else{
            Player.onGround = false;
        }
    }else{
        const hit = collidesAt(Player.x, ny, Player.z);
        if(hit){
            ny = hit.by - CONFIG.PLAYER_H - 0.01;
            Player.vy = 0;
        }
        Player.onGround = false;
    }
    Player.y = ny;
    Player.qi = Math.min(Player.maxQi, Player.qi + 9 * dt);
}

function updatePlayerMesh(){
    if(!Player.mesh) return;
    Player.mesh.position.set(Player.x, Player.y, Player.z);
    Player.mesh.rotation.y = Player.facing;

    const walking = Math.abs(joystickX) > 0.1 || Math.abs(joystickY) > 0.1 ||
                    keys["w"] || keys["a"] || keys["s"] || keys["d"];
    const swing = walking ? Math.sin(Player.walkTime) * 0.65 : 0;
    const ud = Player.mesh.userData;
    if(ud.legL) ud.legL.rotation.x = swing;
    if(ud.legR) ud.legR.rotation.x = -swing;
    if(ud.armL) ud.armL.rotation.x = -swing * 0.8;
    if(ud.armR){
        ud.armR.rotation.x = swing * 0.8;
        if(Player.attackCooldown > 0.12) ud.armR.rotation.x = -1.4;
    }
    if(Player.flameAura) Player.flameAura.visible = Player.flameLevel > 0;
}

/* =====================================================
   MOBS (一阶~九阶 3D 魔兽)
===================================================== */
const TIER_NAMES = ["","一阶","二阶","三阶","四阶","五阶","六阶","七阶","八阶","九阶"];

function createMobMesh(tier){
    const g = new THREE.Group();
    const colors = [
        0x8b4a42, 0xa8423c, 0x7e468b, 0x3a6f8b,
        0x4b8b3a, 0x8b7b2e, 0x8b542e, 0xb03a3a, 0xc77dff
    ];
    const baseColor = colors[clamp(tier - 1, 0, 8)];
    const scale = 0.75 + tier * 0.13;

    const bodyMat = new THREE.MeshLambertMaterial({ color:baseColor });
    const eyeMat = new THREE.MeshBasicMaterial({ color: tier >= 7 ? 0xffd36b : 0xff4d4d });

    const body = new THREE.Mesh(new THREE.BoxGeometry(0.95, 0.75, 1.15), bodyMat);
    body.position.y = 0.65;
    g.add(body);

    const head = new THREE.Mesh(new THREE.SphereGeometry(0.42, 10, 8), bodyMat);
    head.position.set(0, 0.95, 0.6);
    g.add(head);

    const eyeL = new THREE.Mesh(new THREE.BoxGeometry(0.12, 0.1, 0.08), eyeMat);
    eyeL.position.set(-0.16, 1.02, 0.98);
    const eyeR = eyeL.clone();
    eyeR.position.x = 0.16;
    g.add(eyeL, eyeR);

    // 角/耳朵
    const hornMat = new THREE.MeshLambertMaterial({ color: tier >= 6 ? 0x2b2233 : 0x4d2c27 });
    const hornGeo = new THREE.ConeGeometry(0.12, 0.45, 5);
    const hornL = new THREE.Mesh(hornGeo, hornMat);
    hornL.position.set(-0.24, 1.28, 0.55);
    hornL.rotation.z = 0.25;
    const hornR = hornL.clone();
    hornR.position.x = 0.24;
    hornR.rotation.z = -0.25;
    g.add(hornL, hornR);

    // 四腿
    const legGeo = new THREE.BoxGeometry(0.2, 0.45, 0.2);
    const legPos = [[-0.3,0.25,0.35],[0.3,0.25,0.35],[-0.3,0.25,-0.35],[0.3,0.25,-0.35]];
    for(const [lx, ly, lz] of legPos){
        const leg = new THREE.Mesh(legGeo, bodyMat);
        leg.position.set(lx, ly, lz);
        g.add(leg);
    }

    // 高阶光环/背刺
    if(tier >= 5){
        const spikeMat = new THREE.MeshLambertMaterial({ color: tier >= 8 ? 0xff5a2b : 0x59357a });
        for(let i = -1; i <= 1; i++){
            const spike = new THREE.Mesh(new THREE.ConeGeometry(0.16, 0.55 + tier * 0.03, 5), spikeMat);
            spike.position.set(0, 1.15, i * 0.3 - 0.1);
            g.add(spike);
        }
    }

    g.scale.setScalar(scale);
    g.traverse(o => { if(o.isMesh){ o.castShadow = true; o.receiveShadow = true; } });
    return g;
}

const Mobs = (() => {
    const list = [];
    let nextId = 1;

    function createMob(tx, tz, tier, id = null){
        const x = tx + 0.5;
        const z = tz + 0.5;
        const y = findTopSolidY(tx, tz);
        const maxHp = Math.round(70 + tier * 65 + tier * tier * 8);
        const mesh = createMobMesh(tier);
        mesh.position.set(x, y, z);
        scene.add(mesh);

        const mob = {
            id: id || ("mob_" + (nextId++)),
            tier,
            name: `${TIER_NAMES[tier]}魔兽`,
            x, y, z,
            hp:maxHp, maxHp,
            atk: Math.round(7 + tier * 6 + tier * tier * 0.55),
            def: Math.round(tier * 3.2),
            speed: 2.2 + tier * 0.25,
            aggroRange: 11 + tier * 1.1,
            attackRange: 1.8 + tier * 0.08,
            attackCooldown: 0,
            skillCooldown: 2 + Math.random() * 3,
            stun: 0,
            hurt: 0,
            state: "idle",
            mesh
        };
        return mob;
    }

    function spawnInitial(){
        for(const m of list) scene.remove(m.mesh);
        list.length = 0;
        let created = 0, tries = 0;
        while(created < 26 && tries < 300){
            tries++;
            const tx = Math.floor(rand(8, CONFIG.WORLD_W - 8));
            const tz = Math.floor(rand(8, CONFIG.WORLD_H - 8));
            if(dist2D(tx, tz, 64, 64) < 10) continue;
            if(isSolidAt(tx, findTopSolidY(tx, tz), tz)) continue;
            const zone = getZoneByBlock(tx, tz);
            const tier = clamp(Math.floor(rand(zone.mobMin, zone.mobMax + 1)), 1, 9);
            list.push(createMob(tx, tz, tier));
            created++;
        }
    }

    function update(dt){
        for(const mob of list){
            if(mob.hurt > 0) mob.hurt -= dt;
            if(mob.stun > 0){ mob.stun -= dt; continue; }
            if(mob.attackCooldown > 0) mob.attackCooldown -= dt;
            if(mob.skillCooldown > 0) mob.skillCooldown -= dt;

            const dx = Player.x - mob.x;
            const dz = Player.z - mob.z;
            const d = Math.hypot(dx, dz) || 1;
            const dy = Math.abs(Player.y - mob.y);

            if(!Player.dead && d < mob.aggroRange && dy < 6){
                mob.state = "chase";
                if(d > mob.attackRange * 0.85){
                    const sx = dx / d, sz = dz / d;
                    const nx = mob.x + sx * mob.speed * dt;
                    const nz = mob.z + sz * mob.speed * dt;
                    if(!isSolidAt(Math.floor(nx), Math.floor(mob.y), Math.floor(nz))){
                        mob.x = clamp(nx, 1.5, CONFIG.WORLD_W - 1.5);
                        mob.z = clamp(nz, 1.5, CONFIG.WORLD_H - 1.5);
                        mob.y += (findTopSolidY(Math.floor(mob.x), Math.floor(mob.z)) - mob.y) * Math.min(1, dt * 10);
                    }
                    mob.mesh.rotation.y = Math.atan2(sx, sz);
                }
                if(d < mob.attackRange && mob.attackCooldown <= 0){
                    Player.takeDamage(mob.atk);
                    mob.attackCooldown = 1.05;
                    mob.mesh.scale.setScalar((0.75 + mob.tier * 0.13) * 1.15);
                }
                if(mob.skillCooldown <= 0 && mob.tier >= 2 && d < 6.5){
                    Player.takeDamage(mob.atk * 1.25);
                    Effects.spawnRing(mob.x, mob.y + 0.2, mob.z, 2.2, 0xc77dff, 0.35);
                    mob.skillCooldown = 4.2;
                }
            }else{
                mob.state = "idle";
            }

            // 材质受击闪白
            const baseColor = mob.hurt > 0 ? 0xffffff : [
                0x8b4a42, 0xa8423c, 0x7e468b, 0x3a6f8b,
                0x4b8b3a, 0x8b7b2e, 0x8b542e, 0xb03a3a, 0xc77dff
            ][clamp(mob.tier - 1, 0, 8)];
            mob.mesh.traverse(o => {
                if(o.isMesh && o.material && o.material.isMeshLambertMaterial && o.material.color.getHex() !== 0x4d2c27){
                    o.material.color.setHex(baseColor);
                }
            });
            mob.mesh.position.set(mob.x, mob.y, mob.z);
        }
    }

    function serialize(){
        return list.map(m => ({ id:m.id, tier:m.tier, x:m.x, y:m.y, z:m.z, hp:m.hp, maxHp:m.maxHp }));
    }
    function deserialize(arr){
        for(const m of list) if(m.mesh) scene.remove(m.mesh);
        list.length = 0;
        if(!Array.isArray(arr) || arr.length === 0){ spawnInitial(); return; }
        for(const m of arr){
            const mob = createMob(Math.floor(m.x), Math.floor(m.z), clamp(m.tier || 1, 1, 9), m.id);
            mob.x = m.x; mob.y = m.y; mob.z = m.z;
            mob.maxHp = m.maxHp || mob.maxHp;
            mob.hp = clamp(m.hp || mob.maxHp, 1, mob.maxHp);
            mob.mesh.position.set(mob.x, mob.y, mob.z);
            list.push(mob);
        }
    }
    return { list, createMob, spawnInitial, update, serialize, deserialize };
})();

/* =====================================================
   COMBAT & SKILLS (7 大斗技)
===================================================== */
const Combat = (() => {
    function damageMob(mob, rawDmg, sourceX, sourceZ, knock = 0.6){
        if(!mob || mob.hp <= 0) return false;
        const dmg = Math.max(1, Math.round(rawDmg * (100 / (100 + (mob.def || 0)))));
        mob.hp = Math.max(0, mob.hp - dmg);
        mob.hurt = 0.2;
        UI.addDamageFloat(mob.x, mob.y + 2.1, mob.z, `-${dmg}`, "#ffd36b");

        const dx = mob.x - sourceX;
        const dz = mob.z - sourceZ;
        const d = Math.hypot(dx, dz) || 1;
        if(knock > 0){
            const nx = mob.x + dx / d * knock;
            const nz = mob.z + dz / d * knock;
            if(!isSolidAt(Math.floor(nx), Math.floor(mob.y), Math.floor(nz))){
                mob.x = clamp(nx, 1.5, CONFIG.WORLD_W - 1.5);
                mob.z = clamp(nz, 1.5, CONFIG.WORLD_H - 1.5);
            }
        }

        if(mob.hp <= 0){ onMobKilled(mob); return true; }
        return false;
    }

    function onMobKilled(mob){
        const xpGain = Math.round(45 + mob.tier * 38 + mob.tier * mob.tier * 4);
        Cultivation.addXp(Player, xpGain);
        UI.addDamageFloat(mob.x, mob.y + 2.5, mob.z, `+${xpGain} 修为`, "#bd6cff");

        Drops.spawn(mob.x, mob.y + 0.8, mob.z, "core", 1 + Math.floor(mob.tier / 3));
        if(Math.random() < 0.55) Drops.spawn(mob.x + 0.4, mob.y + 0.8, mob.z + 0.2, "meat", 1);
        if(Math.random() < 0.2 + mob.tier * 0.03) Drops.spawn(mob.x - 0.4, mob.y + 0.8, mob.z + 0.3, "flame", 1);
        if(mob.tier >= 4 && Math.random() < 0.35) Drops.spawn(mob.x, mob.y + 0.8, mob.z - 0.3, "ore", 1);

        if(Math.random() < 0.22 + mob.tier * 0.025){
            const slots = ["weapon","armor","ring","necklace"];
            const slot = slots[Math.floor(Math.random() * slots.length)];
            const eq = createEquipment(slot, rollQuality(Math.min(4, mob.tier)), Math.min(9, Math.max(1, mob.tier)));
            Drops.spawnEquip(mob.x + 0.5, mob.y + 0.8, mob.z - 0.3, eq);
        }
        UI.showMessage(`击败${mob.name}！掉落魔核与修为`);

        // 重生远处
        let tx, tz, tries = 0;
        do{
            tx = Math.floor(rand(8, CONFIG.WORLD_W - 8));
            tz = Math.floor(rand(8, CONFIG.WORLD_H - 8));
            tries++;
        }while(tries < 20 && dist2D(tx, tz, Player.x, Player.z) < 16);

        const zone = getZoneByBlock(tx, tz);
        const nt = clamp(Math.floor(rand(zone.mobMin, zone.mobMax + 1)), 1, 9);
        mob.tier = nt;
        mob.name = `${TIER_NAMES[nt]}魔兽`;
        mob.maxHp = Math.round(70 + nt * 65 + nt * nt * 8);
        mob.hp = mob.maxHp;
        mob.atk = Math.round(7 + nt * 6 + nt * nt * 0.55);
        mob.def = Math.round(nt * 3.2);
        mob.x = tx + 0.5; mob.z = tz + 0.5;
        mob.y = findTopSolidY(tx, tz);
        mob.mesh.position.set(mob.x, mob.y, mob.z);
        mob.mesh.scale.setScalar(0.75 + nt * 0.13);
        scene.remove(mob.mesh);
        mob.mesh = createMobMesh(nt);
        mob.mesh.position.set(mob.x, mob.y, mob.z);
        scene.add(mob.mesh);
    }

    function normalAttack(){
        if(Player.dead || Player.attackCooldown > 0) return;
        if(Player.qi < 4){ UI.showMessage("斗气不足！"); return; }
        Player.attackCooldown = 0.34;
        Player.qi = Math.max(0, Player.qi - 4);

        const fx = Math.sin(Player.facing);
        const fz = Math.cos(Player.facing);
        Effects.spawnRing(Player.x + fx * 1.1, Player.y + 0.4, Player.z + fz * 1.1, 1.35, 0xffd36b, 0.2);

        const dmg = Math.round(Player.atk * 1.15);
        let hit = false;
        for(const mob of Mobs.list){
            if(mob.hp <= 0) continue;
            const dx = mob.x - Player.x, dz = mob.z - Player.z;
            const d = Math.hypot(dx, dz);
            if(d > 2.6 + mob.tier * 0.08) continue;
            const angle = Math.atan2(dx, dz);
            let diff = Math.abs(angle - Player.facing);
            while(diff > Math.PI) diff = Math.abs(diff - Math.PI * 2);
            if(d > 1.3 && diff > 1.1) continue;
            damageMob(mob, dmg, Player.x, Player.z, 0.5);
            hit = true;
        }
        if(!hit) UI.showMessage("⚔️ 攻击落空");
    }

    return { damageMob, normalAttack };
})();

const SkillSystem = (() => {
    const SKILLS = [
        { id:"chuihuo", name:"吹火掌", icon:"🔥", qiCost:12, cooldown:0.7, dmgMult:1.35, range:3.2, type:"cone", learnRealm:0, desc:"向前喷出火焰掌风。" },
        { id:"baji",    name:"八极崩", icon:"💥", qiCost:24, cooldown:1.15, dmgMult:2.25, range:3.5, type:"aoe", learnRealm:0, desc:"近身爆发暗劲，范围高伤。" },
        { id:"xizhang", name:"吸掌",   icon:"🌀", qiCost:20, cooldown:2.2, dmgMult:1.15, range:5.0, type:"pull", learnRealm:1, desc:"将周围魔兽吸向身前。" },
        { id:"fengren", name:"风刃",   icon:"🌪️", qiCost:16, cooldown:0.8, dmgMult:1.55, range:5.2, type:"slash", learnRealm:1, desc:"斩出高速风刃。" },
        { id:"shihu",   name:"狮虎碎金吟", icon:"🦁", qiCost:34, cooldown:3.2, dmgMult:2.05, range:6.0, type:"roar", learnRealm:2, desc:"音波震慑并眩晕魔兽。" },
        { id:"yanfen",  name:"焰分噬浪尺", icon:"🌊🔥", qiCost:46, cooldown:4.0, dmgMult:3.2, range:6.5, type:"wave", learnRealm:4, desc:"玄重尺卷起焰浪斩击。" },
        { id:"fonu",    name:"佛怒火莲", icon:"🪷🔥", qiCost:78, cooldown:8.0, dmgMult:5.5, range:7.8, type:"nuke", learnRealm:6, needFlame:1, desc:"异火融合火莲，延迟爆炸毁灭范围。" }
    ];
    const learned = new Set(["chuihuo","baji"]);
    const cooldowns = {};
    const equipped = ["chuihuo","baji"];

    function getById(id){ return SKILLS.find(s => s.id === id); }
    function canLearn(skill){
        if(learned.has(skill.id)) return { ok:false, reason:"已学会" };
        if(Player.realmIndex < skill.learnRealm) return { ok:false, reason:`需要 ${Cultivation.REALMS[skill.learnRealm].name}` };
        if(skill.needFlame && Player.flameLevel < skill.needFlame) return { ok:false, reason:`需要异火 Lv.${skill.needFlame}` };
        return { ok:true, reason:"" };
    }
    function learnSkill(id){
        const s = getById(id);
        if(!s) return false;
        const chk = canLearn(s);
        if(!chk.ok){ UI.showMessage(`无法学习：${chk.reason}`); return false; }
        learned.add(id);
        UI.showMessage(`📜 学会斗技【${s.name}】！`, true);
        return true;
    }
    function equipSlot(slotIndex, id){
        if(!learned.has(id)){ UI.showMessage("尚未学会该斗技"); return; }
        equipped[slotIndex] = id;
        UI.showMessage(`快捷槽 ${slotIndex + 1} 已装备【${getById(id).name}】`, true);
        UI.refreshSkillButtons();
    }
    function castSlot(slotIndex){
        const id = equipped[slotIndex];
        if(id && learned.has(id)) castSkill(id);
    }
    function castSkill(id){
        const s = getById(id);
        if(!s || Player.dead) return;
        const now = performance.now();
        if((cooldowns[id] || 0) > now){ UI.showMessage(`${s.name} 冷却中...`); return; }
        if(Player.qi < s.qiCost){ UI.showMessage("斗气不足！"); return; }

        Player.qi -= s.qiCost;
        cooldowns[id] = now + s.cooldown * 1000;

        const fx = Math.sin(Player.facing);
        const fz = Math.cos(Player.facing);
        const baseDmg = Player.atk * s.dmgMult * Player.skillMult;

        if(s.type === "nuke"){
            Effects.spawnFireLotus(Player.x + fx * 2.5, Player.y + 0.2, Player.z + fz * 2.5);
            setTimeout(() => {
                for(const mob of Mobs.list){
                    if(mob.hp <= 0) continue;
                    if(dist2D(mob.x, mob.z, Player.x + fx * 2.5, Player.z + fz * 2.5) <= s.range){
                        Combat.damageMob(mob, baseDmg, Player.x + fx * 2.5, Player.z + fz * 2.5, 1.4);
                    }
                }
            }, 800);
            UI.showMessage("🪷 佛怒火莲！即将爆炸", true);
            return;
        }

        if(s.type === "aoe"){
            Effects.spawnRing(Player.x, Player.y + 0.15, Player.z, s.range, 0xff9f5a, 0.36);
        }else if(s.type === "cone" || s.type === "slash" || s.type === "wave" || s.type === "roar"){
            Effects.spawnRing(Player.x + fx * 1.5, Player.y + 0.4, Player.z + fz * 1.5, s.range * 0.75, 0xffd36b, 0.32);
        }else if(s.type === "pull"){
            Effects.spawnRing(Player.x, Player.y + 0.2, Player.z, s.range, 0x66f0ff, 0.4);
        }

        let hitCount = 0;
        for(const mob of Mobs.list){
            if(mob.hp <= 0) continue;
            const dx = mob.x - Player.x, dz = mob.z - Player.z;
            const d = Math.hypot(dx, dz);
            if(d > s.range + 0.6) continue;

            if(s.type === "cone" || s.type === "slash" || s.type === "wave"){
                const angle = Math.atan2(dx, dz);
                let diff = Math.abs(angle - Player.facing);
                while(diff > Math.PI) diff = Math.abs(diff - Math.PI * 2);
                if(d > 1.4 && diff > 1.1) continue;
            }
            const falloff = clamp(1 - (d / (s.range + 1)) * 0.25, 0.75, 1);
            Combat.damageMob(mob, Math.round(baseDmg * falloff), Player.x, Player.z, 0.8);
            hitCount++;

            if(s.type === "pull" && d > 0.8){
                mob.x = Player.x + dx / d * 1.4;
                mob.z = Player.z + dz / d * 1.4;
            }
            if(s.type === "roar") mob.stun = Math.max(mob.stun || 0, 1.4);
        }
        UI.showMessage(`${s.icon} ${s.name}！命中 ${hitCount} 个目标`, true);
    }
    function getCooldownRatio(id){
        const until = cooldowns[id] || 0;
        const now = performance.now();
        if(until <= now) return 0;
        const s = getById(id);
        return clamp((until - now) / (s.cooldown * 1000), 0, 1);
    }
    function serialize(){ return { learned:Array.from(learned), equipped:[...equipped] }; }
    function deserialize(data){
        if(!data) return;
        if(Array.isArray(data.learned)){
            learned.clear();
            for(const id of data.learned) if(getById(id)) learned.add(id);
            if(learned.size === 0){ learned.add("chuihuo"); learned.add("baji"); }
        }
        if(Array.isArray(data.equipped) && data.equipped.length === 2){
            equipped[0] = getById(data.equipped[0]) ? data.equipped[0] : "chuihuo";
            equipped[1] = getById(data.equipped[1]) ? data.equipped[1] : "baji";
        }
    }
    return {
        SKILLS, learned, equipped,
        getById, canLearn, learnSkill, equipSlot, castSlot, castSkill,
        getCooldownRatio, serialize, deserialize
    };
})();

/* =====================================================
   MINING / PLACING / RAYCAST
===================================================== */
let buildMode = "mine";
let selectedBlockKey = "grass";
let currentTarget = null; // { bx, by, bz, nx, ny, nz }
let miningKey = null;
let miningProgress = 0;

const raycaster = new THREE.Raycaster();
const centerNDC = new THREE.Vector2(0, 0);

function updateRaycastTarget(){
    if(!camera || !raycastMeshes.length){ currentTarget = null; return; }
    raycaster.setFromCamera(centerNDC, camera);
    raycaster.far = CONFIG.INTERACT_RANGE + 1.5;
    const hits = raycaster.intersectObjects(raycastMeshes, false);
    if(hits.length > 0 && hits[0].distance <= CONFIG.INTERACT_RANGE){
        const hit = hits[0];
        const p = hit.point;
        const n = hit.face.normal;
        // 命中的方块坐标（向内偏移）
        const bx = Math.floor(p.x - n.x * 0.5);
        const by = Math.floor(p.y - n.y * 0.5);
        const bz = Math.floor(p.z - n.z * 0.5);
        currentTarget = {
            bx, by, bz,
            nx: Math.round(n.x), ny: Math.round(n.y), nz: Math.round(n.z)
        };
    }else{
        currentTarget = null;
    }

    if(highlightBox){
        if(currentTarget){
            highlightBox.visible = true;
            highlightBox.position.set(
                currentTarget.bx + 0.5,
                currentTarget.by + 0.5,
                currentTarget.bz + 0.5
            );
        }else{
            highlightBox.visible = false;
        }
    }
}

function mineCurrentTarget(){
    if(!currentTarget){
        UI.showMessage("请对准 5 格内的方块");
        return;
    }
    const { bx, by, bz } = currentTarget;
    const id = getBlock(bx, by, bz);
    const def = BlockRegistry.byId[id];
    if(!def || !def.solid || def.hardness <= 0){
        UI.showMessage("这里没有可破坏方块");
        return;
    }

    const key = `${bx},${by},${bz}`;
    if(miningKey !== key){
        miningKey = key;
        miningProgress = 0;
    }

    // 每执行一次推进进度；长按会持续调用
    miningProgress += 0.26;
    el.mineProgress.style.display = "block";
    const pct = Math.min(100, Math.round(miningProgress * 100));
    el.mineProgressFill.style.width = pct + "%";
    el.mineProgressText.textContent = `挖掘中 ${pct}%`;

    Effects.spawnRing(bx + 0.5, by + 0.15, bz + 0.5, 0.55, 0xe6f0ff, 0.15);

    if(miningProgress >= 1){
        const dropKey = def.drop;
        const count = def.count || 1;
        setBlockWorld(bx, by, bz, 0, true);
        if(dropKey && ITEM_META[dropKey]){
            Drops.spawn(bx + 0.5, by + 0.7, bz + 0.5, dropKey, count);
        }
        UI.showMessage(`破坏了 ${def.name}`);
        miningKey = null;
        miningProgress = 0;
        el.mineProgress.style.display = "none";
    }
}

function placeCurrentTarget(){
    if(!currentTarget){
        UI.showMessage("请对准要放置的位置");
        return;
    }
    const tx = currentTarget.bx + currentTarget.nx;
    const ty = currentTarget.by + currentTarget.ny;
    const tz = currentTarget.bz + currentTarget.nz;
    if(!inWorld(tx, ty, tz)){
        UI.showMessage("超出世界边界");
        return;
    }
    if(isSolidAt(tx, ty, tz)){
        UI.showMessage("这里已有方块");
        return;
    }
    const meta = ITEM_META[selectedBlockKey];
    if(!meta || meta.type !== "block"){ UI.showMessage("当前方块不可放置"); return; }
    if(Inventory.countOf(selectedBlockKey) <= 0){
        UI.showMessage(`没有 ${meta.name} 了，先去挖掘`);
        return;
    }
    // 避免放在玩家身体里
    if(
        tx === Math.floor(Player.x) &&
        tz === Math.floor(Player.z) &&
        ty >= Math.floor(Player.y) && ty <= Math.floor(Player.y + CONFIG.PLAYER_H)
    ){
        UI.showMessage("不能放在自己身上");
        return;
    }

    setBlockWorld(tx, ty, tz, meta.blockId, true);
    Inventory.removeStack(selectedBlockKey, 1);
    Effects.spawnRing(tx + 0.5, ty + 0.15, tz + 0.5, 0.55, 0xffd36b, 0.2);
    UI.showMessage(`放置了 ${meta.icon} ${meta.name}`);
}

/* =====================================================
   SKY / LIGHTS / TIME
===================================================== */
function applyTimeOfDay(){
    if(!scene || !sunLight || !ambientLight) return;
    const presets = [
        { // 白天
            skyTop:0x4f9be8, skyBot:0xcde8ff,
            sun:0xfff1d0, sunInt:1.25,
            amb:0xbfd8ff, ambInt:0.72,
            hemiSky:0x9fd0ff, hemiGround:0x5a7a4a, hemiInt:0.55,
            sunPos:[38, 62, 26],
            cloudColor:0xffffff
        },
        { // 黄昏
            skyTop:0xb84b2c, skyBot:0xffb56b,
            sun:0xffa64d, sunInt:1.15,
            amb:0xffc8a0, ambInt:0.58,
            hemiSky:0xffa25c, hemiGround:0x4a3528, hemiInt:0.45,
            sunPos:[55, 20, -30],
            cloudColor:0xffd2a6
        },
        { // 夜晚
            skyTop:0x0b1630, skyBot:0x24345c,
            sun:0x7fa4ff, sunInt:0.55,
            amb:0x5e78b8, ambInt:0.48,
            hemiSky:0x4a66a8, hemiGround:0x1f2838, hemiInt:0.35,
            sunPos:[-28, 45, 20],
            cloudColor:0x6f7ea8
        }
    ];
    const p = presets[timeOfDay % presets.length];
    scene.background = new THREE.Color(p.skyBot);
    scene.fog = new THREE.Fog(p.skyBot, 38, 92);

    sunLight.color.setHex(p.sun);
    sunLight.intensity = p.sunInt;
    sunLight.position.set(p.sunPos[0], p.sunPos[1], p.sunPos[2]);

    ambientLight.color.setHex(p.amb);
    ambientLight.intensity = p.ambInt;

    if(hemiLight){
        hemiLight.color.setHex(p.hemiSky);
        hemiLight.groundColor.setHex(p.hemiGround);
        hemiLight.intensity = p.hemiInt;
    }
    if(skyDome){
        skyDome.material.color.setHex(p.skyTop);
    }
    if(cloudGroup){
        cloudGroup.traverse(o => {
            if(o.isMesh && o.material) o.material.color.setHex(p.cloudColor);
        });
    }
    if(starPoints){
        starPoints.visible = (timeOfDay % presets.length === 2);
    }
}

function createSkyAndLights(){
    ambientLight = new THREE.AmbientLight(0xbfd8ff, 0.72);
    scene.add(ambientLight);

    hemiLight = new THREE.HemisphereLight(0x9fd0ff, 0x5a7a4a, 0.55);
    scene.add(hemiLight);

    sunLight = new THREE.DirectionalLight(0xfff1d0, 1.25);
    sunLight.position.set(38, 62, 26);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.width = 1024;
    sunLight.shadow.mapSize.height = 1024;
    sunLight.shadow.camera.near = 1;
    sunLight.shadow.camera.far = 130;
    const d = 26;
    sunLight.shadow.camera.left = -d;
    sunLight.shadow.camera.right = d;
    sunLight.shadow.camera.top = d;
    sunLight.shadow.camera.bottom = -d;
    sunLight.shadow.bias = -0.0008;
    scene.add(sunLight);

    // 天空穹顶
    skyDome = new THREE.Mesh(
        new THREE.SphereGeometry(160, 20, 14),
        new THREE.MeshBasicMaterial({ color:0x4f9be8, side:THREE.BackSide, fog:false })
    );
    scene.add(skyDome);

    // 云朵
    cloudGroup = new THREE.Group();
    const cloudMat = new THREE.MeshLambertMaterial({ color:0xffffff, transparent:true, opacity:0.88 });
    for(let i = 0; i < 22; i++){
        const c = new THREE.Group();
        const n = 2 + Math.floor(Math.random() * 3);
        for(let j = 0; j < n; j++){
            const box = new THREE.Mesh(new THREE.BoxGeometry(6 + Math.random()*5, 1.4, 4 + Math.random()*4), cloudMat);
            box.position.set((
