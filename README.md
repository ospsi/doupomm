<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport"
      content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>斗破·苍穹方块世界 V2</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
html,body{
    width:100%;height:100%;margin:0;overflow:hidden;background:#111;
    touch-action:none;user-select:none;-webkit-user-select:none;
    font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
}
canvas#gameCanvas{position:fixed;inset:0;width:100%;height:100%;display:block;}

/* 开始界面 */
#startScreen{
    position:fixed;inset:0;z-index:1000;display:flex;align-items:center;justify-content:center;
    background:linear-gradient(rgba(10,30,50,.25),rgba(5,10,20,.88)),linear-gradient(#6db7df,#173047);
}
.startBox{
    width:min(540px,90vw);padding:26px;text-align:center;
    background:rgba(7,14,23,.9);border:1px solid rgba(255,255,255,.2);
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

/* HUD */
#hud{position:fixed;inset:0;pointer-events:none;}
.panel{
    background:rgba(7,15,24,.76);border:1px solid rgba(255,255,255,.15);
    border-radius:14px;backdrop-filter:blur(8px);-webkit-backdrop-filter:blur(8px);
}
#playerInfo{
    position:absolute;left:calc(10px + env(safe-area-inset-left));
    top:calc(10px + env(safe-area-inset-top));width:245px;padding:8px 10px;
}
.playerName{font-size:14px;font-weight:900;color:#fff;display:flex;justify-content:space-between;}
.realmRow{margin-top:2px;display:flex;justify-content:space-between;align-items:center;font-size:11px;color:#ffd36b;}
.flameTag{color:#66f0ff;font-size:10px;}
.bar{width:100%;height:7px;margin-top:5px;overflow:hidden;background:#18222e;border-radius:10px;}
.barFill{width:100%;height:100%;border-radius:10px;}
.hp{background:#e84c4c;}
.qi{background:#48a4ff;}
.xp{background:#bd6cff;}
.stats{margin-top:5px;display:flex;justify-content:space-between;font-size:10px;color:#c5d1dd;}
.stats2{margin-top:3px;display:flex;justify-content:space-between;font-size:10px;color:#ffd36b;}

/* 顶部按钮 */
#topButtons{
    position:absolute;right:calc(10px + env(safe-area-inset-right));
    top:calc(10px + env(safe-area-inset-top));display:flex;gap:6px;pointer-events:auto;
}
.uiButton{
    border:1px solid rgba(255,255,255,.2);background:rgba(8,15,24,.84);
    color:white;padding:7px 9px;border-radius:11px;font-weight:800;font-size:11px;
}
.uiButton:active{transform:scale(.92);}

/* 小地图 */
#miniMap{
    position:absolute;right:calc(10px + env(safe-area-inset-right));
    top:calc(50px + env(safe-area-inset-top));width:112px;height:112px;padding:4px;pointer-events:none;
}
#mapCanvas{width:100%;height:100%;border-radius:8px;display:block;}

/* 摇杆 */
#joystick{
    position:absolute;left:calc(18px + env(safe-area-inset-left));
    bottom:calc(18px + env(safe-area-inset-bottom));width:124px;height:124px;
    border-radius:50%;background:rgba(255,255,255,.08);
    border:1px solid rgba(255,255,255,.2);pointer-events:auto;
}
#joystickKnob{
    position:absolute;left:37px;top:37px;width:50px;height:50px;border-radius:50%;
    background:rgba(220,235,255,.4);border:1px solid rgba(255,255,255,.4);pointer-events:none;
}

/* 左侧挖掘/放置栏 */
#buildDock{
    position:absolute;left:calc(152px + env(safe-area-inset-left));
    bottom:calc(18px + env(safe-area-inset-bottom));display:flex;flex-direction:column;gap:5px;pointer-events:auto;
}
.dockRow{display:flex;gap:5px;align-items:center;}
.toolBtn{
    border:1px solid rgba(255,255,255,.24);background:rgba(8,18,28,.86);
    color:#eef5ff;padding:7px 9px;border-radius:11px;font-size:11px;font-weight:800;
}
.toolBtn.active{background:linear-gradient(135deg,#2b7a4b,#1b4d32);border-color:#7cf0a8;color:#fff;}
.toolBtn:active{transform:scale(.94);}
.blockBtn{
    width:34px;height:32px;padding:0;border-radius:9px;border:1px solid rgba(255,255,255,.22);
    background:rgba(8,18,28,.86);color:#fff;font-size:15px;font-weight:900;
}
.blockBtn.active{border-color:#ffd36b;background:rgba(120,84,20,.75);}

/* 右侧技能/动作 */
#actions{
    position:absolute;right:calc(12px + env(safe-area-inset-right));
    bottom:calc(14px + env(safe-area-inset-bottom));display:flex;align-items:flex-end;gap:7px;pointer-events:auto;
}
.actionCol{display:flex;flex-direction:column;gap:7px;}
.action{
    width:58px;height:58px;border-radius:50%;border:1px solid rgba(255,255,255,.25);
    color:white;font-weight:900;font-size:11px;line-height:1.15;background:rgba(30,70,120,.86);
    position:relative;overflow:hidden;
}
.action:active{transform:scale(.9);}
.attack{width:78px;height:78px;background:linear-gradient(135deg,#c44c2a,#76251f);}
.miniAct{
    width:54px;height:38px;border-radius:12px;border:1px solid rgba(255,255,255,.25);
    color:#fff;font-weight:900;font-size:11px;background:rgba(20,48,70,.86);
}
.miniAct:active{transform:scale(.92);}

/* 消息 */
#message{
    position:absolute;left:50%;bottom:calc(120px + env(safe-area-inset-bottom));
    transform:translateX(-50%);padding:7px 13px;opacity:0;transition:.2s;
    white-space:nowrap;font-size:12px;color:#fff;pointer-events:none;max-width:90vw;overflow:hidden;text-overflow:ellipsis;
}

/* 弹窗 */
.modalOverlay{
    position:fixed;inset:0;z-index:500;display:none;align-items:center;justify-content:center;
    background:rgba(0,0,0,.58);pointer-events:auto;
}
.modalBox{width:min(620px,92vw);max-height:86vh;overflow-y:auto;padding:14px;}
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
    border-radius:10px;padding:6px;font-size:11px;color:#dce8f5;min-height:66px;cursor:pointer;
}
.equipSlot small{display:block;color:#8fa5b8;font-size:10px;}

/* 背包 */
.inventoryGrid{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;}
.slot{
    border-radius:10px;border:1px solid rgba(255,255,255,.14);
    background:rgba(255,255,255,.07);padding:6px;font-size:11px;color:#dfe9f3;
    text-align:center;position:relative;min-height:74px;cursor:pointer;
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

/* 品质颜色 */
.q-common{color:#b8c2cc;}
.q-uncommon{color:#4cd964;}
.q-rare{color:#3a9dff;}
.q-epic{color:#bd6cff;}
.q-legend{color:#ffb020;}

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

<!-- 开始界面 -->
<div id="startScreen">
    <div class="startBox">
        <div class="startTitle">斗破·苍穹方块世界 V2</div>
        <div class="startSub">Minecraft 方块沙盒 × 斗破修炼 Mod</div>
        <button id="startButton">⚔️ 进入苍穹大陆</button>
        <div class="startTips">
            左下摇杆移动 · 右下攻击/跳跃/冲刺/斗技<br>
            点地图方块挖掘或放置 · 掉落物靠近自动拾取<br>
            右上背包/斗技修炼/存档 · 注意境界区域限制
        </div>
    </div>
</div>

<canvas id="gameCanvas"></canvas>

<!-- HUD -->
<div id="hud">
    <div id="playerInfo" class="panel">
        <div class="playerName">
            <span>萧炎 · 流浪者</span>
            <span id="viewTag" style="font-size:10px;color:#9fd7ff;">2.5D</span>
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
            <span>⚔️ 攻 <span id="atkText">15</span></span>
            <span>🛡️ 防 <span id="defText">4</span></span>
            <span id="zoneText">乌坦城外围</span>
        </div>
    </div>

    <div id="topButtons">
        <button id="inventoryButton" class="uiButton">🎒 背包</button>
        <button id="skillButton" class="uiButton">📜 斗技</button>
        <button id="viewButton" class="uiButton">👁️ 视角</button>
        <button id="saveButton" class="uiButton">💾 存档</button>
    </div>

    <div id="miniMap" class="panel">
        <canvas id="mapCanvas" width="224" height="224"></canvas>
    </div>

    <div id="joystick">
        <div id="joystickKnob"></div>
    </div>

    <div id="buildDock">
        <div class="dockRow">
            <button id="modeMine" class="toolBtn active">⛏️ 破坏</button>
            <button id="modePlace" class="toolBtn">🧱 放置</button>
            <button id="mineNearBtn" class="toolBtn">⚡ 挖附近</button>
        </div>
        <div class="dockRow">
            <span style="font-size:10px;color:#c5d1dd;">方块:</span>
            <button id="selDirt" class="blockBtn active" title="泥土">🟫</button>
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
            <button id="skill1" class="action">🔥<br>吹火掌</button>
            <button id="skill2" class="action">💥<br>八极崩</button>
        </div>
        <button id="attack" class="action attack">⚔️<br>攻击</button>
    </div>

    <div id="message" class="panel"></div>
</div>

<!-- 背包与装备 -->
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

<!-- 斗技与修炼 -->
<div id="skillModal" class="modalOverlay">
    <div class="modalBox panel">
        <div class="modalHeader">
            <div class="modalTitle">📜 斗技与修炼</div>
            <button id="closeSkill" class="closeButton">关闭</button>
        </div>
        <div class="tabRow">
            <button id="tabSkills" class="tabBtn active">斗技</button>
            <button id="tabCultivation" class="tabBtn">境界突破/异火</button>
        </div>
        <div id="skillList" class="listCol"></div>
        <div id="cultivationPanel" class="listCol" style="display:none;"></div>
    </div>
</div>

<div id="deathOverlay">
    <h2>💀 你已陨落</h2>
    <p id="deathInfo">修为散去，可在乌坦城安全区复活</p>
    <button id="respawnBtn">🔄 复活</button>
</div>

<div id="portraitWarning">📱<br>请将手机横屏游玩</div>

<script>
/* =====================================================
   CONFIG & UTILS
===================================================== */
const CONFIG = {
    TILE: 40,
    BLOCK_H: 24,
    WORLD_W: 128,
    WORLD_H: 128,
    CHUNK_SIZE: 16,
    GRAVITY: 880,
    JUMP_V: 315,
    PLAYER_R: 13,
    PLAYER_H: 42,
    INTERACT_RANGE: 40 * 5.4
};

const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");
const mapCanvas = document.getElementById("mapCanvas");
const mapCtx = mapCanvas.getContext("2d");

let WIDTH = 0, HEIGHT = 0;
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
window.addEventListener("contextmenu", e => e.preventDefault());

function clamp(v, min, max){ return Math.max(min, Math.min(max, v)); }
function dist(ax, ay, bx, by){ return Math.hypot(ax - bx, ay - by); }
function rand(min, max){ return Math.random() * (max - min) + min; }
function hash2(x, y, seed = 1337){
    let h = (x * 374761393 + y * 668265263 + seed * 1442695041) | 0;
    h = Math.imul(h ^ (h >>> 13), 1274126177);
    return ((h ^ (h >>> 16)) >>> 0) / 4294967295;
}

/* =====================================================
   BLOCK REGISTRY
===================================================== */
const BlockRegistry = (() => {
    const defs = [
        { id:0, key:"air", name:"空气", solid:false, hardness:0, top:"transparent", side:"transparent", drop:null },
        { id:1, key:"grass", name:"草方块", solid:true, hardness:1.2, top:"#4da652", side:"#6e472b", sideTop:"#4da652", drop:"dirt", dropCount:1, icon:"🟩" },
        { id:2, key:"dirt", name:"泥土", solid:true, hardness:0.9, top:"#7d5233", side:"#694327", drop:"dirt", dropCount:1, icon:"🟫", placeable:true },
        { id:3, key:"stone", name:"石头", solid:true, hardness:2.4, top:"#808991", side:"#626b73", drop:"stone", dropCount:1, icon:"🪨", placeable:true },
        { id:4, key:"wood", name:"原木", solid:true, hardness:1.8, top:"#a87b4c", side:"#6b4626", drop:"wood", dropCount:1, icon:"🪵", placeable:true },
        { id:5, key:"leaves", name:"树叶", solid:true, hardness:0.45, top:"#2c7a45", side:"#205e34", drop:"herb", dropCount:1, icon:"🌿" },
        { id:6, key:"ore", name:"青灵石矿", solid:true, hardness:3.2, top:"#6d7780", side:"#545d66", sideTop:"#6d7780", specks:"#5ff2d6", drop:"ore", dropCount:2, icon:"💎" },
        { id:7, key:"flame_ore", name:"异火矿", solid:true, hardness:4.2, top:"#3d3338", side:"#2b2327", specks:"#ff8a3d", drop:"flame", dropCount:1, icon:"🔥" },
        { id:8, key:"plank", name:"木板", solid:true, hardness:1.5, top:"#c4925a", side:"#9c6d3e", drop:"plank", dropCount:1, icon:"🟧", placeable:true },
        { id:9, key:"sand", name:"沙块", solid:true, hardness:0.8, top:"#dec57a", side:"#c4aa62", drop:"sand", dropCount:1, icon:"🟨", placeable:true },
        { id:10, key:"darkstone", name:"黑石", solid:true, hardness:3.5, top:"#4a464e", side:"#38353b", drop:"stone", dropCount:1, icon:"⬛", placeable:false }
    ];
    const byId = {};
    const byKey = {};
    for(const d of defs){ byId[d.id] = d; byKey[d.key] = d; }
    return { defs, byId, byKey };
})();

/* =====================================================
   CULTIVATION (12 大境界)
===================================================== */
const Cultivation = (() => {
    const REALMS = [
        { name:"斗之气", minStage:1, maxStage:9, color:"#ffd36b" },
        { name:"斗者",   minStage:1, maxStage:9, color:"#9fe8ff" },
        { name:"斗师",   minStage:1, maxStage:9, color:"#7cf0a8" },
        { name:"大斗师", minStage:1, maxStage:9, color:"#66f0ff" },
        { name:"斗灵",   minStage:1, maxStage:9, color:"#c77dff" },
        { name:"斗王",   minStage:1, maxStage:9, color:"#ff9f5a" },
        { name:"斗皇",   minStage:1, maxStage:9, color:"#ff6b6b" },
        { name:"斗宗",   minStage:1, maxStage:9, color:"#ffd36b" },
        { name:"斗尊",   minStage:1, maxStage:9, color:"#bd6cff" },
        { name:"半圣",   minStage:1, maxStage:9, color:"#66f0ff" },
        { name:"斗圣",   minStage:1, maxStage:9, color:"#ffe066" },
        { name:"斗帝",   minStage:1, maxStage:9, color:"#ffffff" }
    ];

    function getRealmName(idx, stage){
        const r = REALMS[clamp(idx, 0, REALMS.length - 1)];
        if(idx === 0) return `${r.name} ${stage}段`;
        if(idx === REALMS.length - 1 && stage >= 9) return `斗帝 圆满`;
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
            const need = getStageNeed(player.realmIndex, player.realmStage);
            if(player.realmIndex >= REALMS.length - 1 && player.realmStage >= 9) break;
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
            Effects.addRing(player.x, player.y, 120, "#ffd36b", 0.5);
        }
        return leveled;
    }

    return { REALMS, getRealmName, getStageNeed, getBaseStats, addXp };
})();

/* =====================================================
   ZONES (区域、境界门槛、魔兽阶数)
===================================================== */
const ZONES = [
    { name:"乌坦城外围", distMax:18, minRealm:0, mobMin:1, mobMax:2,  terrain:"grass" },
    { name:"魔兽山脉外围", distMax:32, minRealm:1, mobMin:2, mobMax:3, terrain:"forest" },
    { name:"魔兽山脉深处", distMax:46, minRealm:2, mobMin:4, mobMax:5, terrain:"mountain" },
    { name:"塔戈尔/黑角域", distMax:60, minRealm:4, mobMin:6, mobMax:7, terrain:"desert" },
    { name:"中州外围", distMax:74, minRealm:6, mobMin:7, mobMax:8, terrain:"dark" },
    { name:"远古兽域", distMax:999, minRealm:9, mobMin:8, mobMax:9, terrain:"dark" }
];

function getZoneByTile(tx, ty){
    const cx = CONFIG.WORLD_W / 2;
    const cy = CONFIG.WORLD_H / 2;
    const d = Math.hypot(tx - cx, ty - cy);
    for(let i = 0; i < ZONES.length; i++){
        if(d <= ZONES[i].distMax) return { index:i, ...ZONES[i] };
    }
    return { index:ZONES.length - 1, ...ZONES[ZONES.length - 1] };
}

/* =====================================================
   ITEM & EQUIPMENT REGISTRY
===================================================== */
const QUALITIES = [
    { key:"common",   name:"普通", color:"#b8c2cc", mult:1.0 },
    { key:"uncommon", name:"优秀", color:"#4cd964", mult:1.25 },
    { key:"rare",     name:"稀有", color:"#3a9dff", mult:1.55 },
    { key:"epic",     name:"史诗", color:"#bd6cff", mult:1.95 },
    { key:"legend",   name:"传说", color:"#ffb020", mult:2.5 }
];

const ITEM_META = {
    dirt:   { icon:"🟫", name:"泥土", type:"block", blockId:2, desc:"可放置方块" },
    stone:  { icon:"🪨", name:"石头", type:"block", blockId:3, desc:"可放置方块" },
    wood:   { icon:"🪵", name:"原木", type:"block", blockId:4, desc:"可放置方块" },
    plank:  { icon:"🟧", name:"木板", type:"block", blockId:8, desc:"可放置方块" },
    sand:   { icon:"🟨", name:"沙块", type:"block", blockId:9, desc:"可放置方块" },
    herb:   { icon:"🌿", name:"药草", type:"material", desc:"炼丹与突破材料" },
    ore:    { icon:"💎", name:"青灵石", type:"material", desc:"强化装备/异火" },
    core:   { icon:"💜", name:"魔核", type:"material", desc:"魔兽掉落/炼丹" },
    meat:   { icon:"🍖", name:"魔兽肉", type:"material", desc:"炼丹材料" },
    flame:  { icon:"🔥", name:"异火碎片", type:"material", desc:"升级异火" },
    pill:   { icon:"🧪", name:"聚气散", type:"consumable", desc:"使用：回复斗气与修为" },
    heal:   { icon:"❤️", name:"回血丹", type:"consumable", desc:"使用：回复大量生命" }
};

function rollQuality(tierBonus = 0){
    const r = Math.random() + tierBonus * 0.06;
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
    const baseName = names[Math.min(names.length - 1, Math.floor((tier - 1) / 2))] || names[0];
    const name = `${q.name}·${baseName}`;
    const scale = q.mult * (0.85 + tier * 0.28);

    const eq = {
        uid: "eq_" + Date.now().toString(36) + "_" + Math.floor(Math.random()*1e6),
        slot: slotType,
        quality: qualityIdx,
        tier,
        name,
        icon: slotType === "weapon" ? "⚔️" : slotType === "armor" ? "🛡️" : slotType === "ring" ? "💍" : "📿",
        atk: 0, def: 0, hpBonus: 0, qiBonus: 0, skillBoost: 0, flameBoost: 0,
        desc: ""
    };

    if(slotType === "weapon"){
        eq.atk = Math.round((8 + tier * 6) * scale);
        eq.skillBoost = +(0.05 * q.mult).toFixed(2);
        eq.desc = `攻击 +${eq.atk}，斗技伤害 +${Math.round(eq.skillBoost*100)}%`;
    }else if(slotType === "armor"){
        eq.def = Math.round((5 + tier * 4) * scale);
        eq.hpBonus = Math.round((25 + tier * 18) * scale);
        eq.desc = `防御 +${eq.def}，生命 +${eq.hpBonus}`;
    }else if(slotType === "ring"){
        eq.qiBonus = Math.round((18 + tier * 14) * scale);
        eq.skillBoost = +(0.04 * q.mult).toFixed(2);
        eq.desc = `斗气上限 +${eq.qiBonus}，斗技增幅 +${Math.round(eq.skillBoost*100)}%`;
    }else if(slotType === "necklace"){
        eq.hpBonus = Math.round((15 + tier * 10) * scale);
        eq.def = Math.round((2 + tier * 2) * scale);
        eq.atk = Math.round((3 + tier * 3) * scale);
        eq.desc = `生命 +${eq.hpBonus}，攻 +${eq.atk}，防 +${eq.def}`;
    }
    return eq;
}

/* =====================================================
   INVENTORY & EQUIPMENT
===================================================== */
const Inventory = (() => {
    const MAX_SLOTS = 24;
    const items = []; // 堆叠物或装备实例 {kind:'stack'|'equip', itemId, count} or {kind:'equip', equip}
    const equipment = { weapon:null, armor:null, ring:null, necklace:null };

    function addStack(itemId, count = 1){
        if(!ITEM_META[itemId] || count <= 0) return true;
        const meta = ITEM_META[itemId];
        if(meta.type === "block" || meta.type === "material" || meta.type === "consumable"){
            const existing = items.find(it => it.kind === "stack" && it.itemId === itemId);
            if(existing){
                existing.count += count;
                return true;
            }
            if(items.length < MAX_SLOTS){
                items.push({ kind:"stack", itemId, count });
                return true;
            }
        }
        return false;
    }

    function addEquip(eq){
        if(items.length >= MAX_SLOTS) return false;
        items.push({ kind:"equip", equip:eq });
        return true;
    }

    function removeAt(index, count = 1){
        const it = items[index];
        if(!it) return false;
        if(it.kind === "stack"){
            it.count -= count;
            if(it.count <= 0) items.splice(index, 1);
            return true;
        }
        items.splice(index, 1);
        return true;
    }

    function countOf(itemId){
        let c = 0;
        for(const it of items){
            if(it.kind === "stack" && it.itemId === itemId) c += it.count;
        }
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
        if(items.length >= MAX_SLOTS){
            UI.showMessage("背包已满，无法卸下");
            return false;
        }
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
            it.count--;
            if(it.count <= 0) items.splice(index, 1);
            Player.qi = Player.maxQi;
            Cultivation.addXp(Player, 60);
            UI.showMessage("服用聚气散：斗气回满，修为增加", true);
            return true;
        }
        if(it.itemId === "heal"){
            if(Player.hp >= Player.maxHp){
                UI.showMessage("生命值已满");
                return false;
            }
            it.count--;
            if(it.count <= 0) items.splice(index, 1);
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
            const dropItemId = it.itemId;
            const dropCount = it.count;
            items.splice(index, 1);
            Drops.spawn(Player.x + Math.cos(Player.facing) * 26, Player.y + Math.sin(Player.facing) * 26, dropItemId, dropCount);
        }else{
            const eq = it.equip;
            items.splice(index, 1);
            Drops.spawnEquip(Player.x + Math.cos(Player.facing) * 26, Player.y + Math.sin(Player.facing) * 26, eq);
        }
        UI.showMessage("已丢弃物品");
    }

    function getEquipBonus(){
        let atk = 0, def = 0, hp = 0, qi = 0, skillBoost = 0;
        for(const slot of Object.keys(equipment)){
            const eq = equipment[slot];
            if(!eq) continue;
            atk += eq.atk || 0;
            def += eq.def || 0;
            hp += eq.hpBonus || 0;
            qi += eq.qiBonus || 0;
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
                    items.push({ kind:"stack", itemId:it.itemId, count:Math.max(1, it.count|0) });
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
        addStack("dirt", 12);
        addStack("stone", 8);
        addStack("wood", 8);
        addStack("plank", 6);
        addStack("herb", 4);
        addStack("pill", 2);
        addStack("heal", 2);
        addEquip(createEquipment("weapon", 0, 1));
        addEquip(createEquipment("armor", 0, 1));
    }

    return {
        items, equipment, MAX_SLOTS,
        addStack, addEquip, removeAt, countOf,
        equipAt, unequip, useStack, discardAt,
        getEquipBonus, serialize, deserialize, initStarter
    };
})();

/* =====================================================
   CHUNK WORLD (程序生成 + 编辑覆盖)
===================================================== */
const ChunkWorld = (() => {
    const CS = CONFIG.CHUNK_SIZE;
    const WW = CONFIG.WORLD_W;
    const WH = CONFIG.WORLD_H;
    const chunks = new Map(); // key "cx,cy" -> Uint8Array(256)
    const worldEdits = new Map(); // key "tx,ty" -> blockId

    function chunkKey(cx, cy){ return cx + "," + cy; }

    function generateBlock(tx, ty){
        // 世界边界围墙
        if(tx < 1 || ty < 1 || tx >= WW - 1 || ty >= WH - 1) return 10; // darkstone

        const cx = WW / 2;
        const cy = WH / 2;
        const d = Math.hypot(tx - cx, ty - cy);

        // 出生点安全区
        if(d < 4.5) return (hash2(tx, ty, 77) > 0.82) ? 1 : 1;

        const zone = getZoneByTile(tx, ty);
        const h = hash2(tx, ty, 101);
        const h2 = hash2(tx, ty, 202);

        if(zone.terrain === "grass"){
            if(h > 0.955 && d > 6) return 4; // 原木
            if(h > 0.905 && d > 6) return 5; // 树叶
            if(h2 > 0.96) return 3; // 少量石头
            return h2 > 0.35 ? 1 : 2;
        }
        if(zone.terrain === "forest"){
            if(h > 0.89 && d > 10) return 4;
            if(h > 0.80 && d > 10) return 5;
            if(h2 > 0.86) return 3;
            if(h2 < 0.12) return 6; // 青灵石矿
            return 1;
        }
        if(zone.terrain === "mountain"){
            if(h > 0.94) return 4;
            if(h > 0.86) return 5;
            if(h2 > 0.72) return 3;
            if(h2 < 0.16) return 6;
            if(h2 < 0.025) return 7; // 异火矿
            return h > 0.45 ? 3 : 2;
        }
        if(zone.terrain === "desert"){
            if(h > 0.95) return 3;
            if(h2 < 0.10) return 6;
            if(h2 < 0.022) return 7;
            if(h > 0.70) return 9; // 沙块
            return 2;
        }
        // dark
        if(h > 0.92) return 4;
        if(h2 > 0.55) return 10;
        if(h2 < 0.14) return 7;
        if(h2 < 0.30) return 6;
        return 3;
    }

    function getChunk(cx, cy){
        const key = chunkKey(cx, cy);
        let c = chunks.get(key);
        if(c) return c;
        c = new Uint8Array(CS * CS);
        const bx = cx * CS;
        const by = cy * CS;
        for(let y = 0; y < CS; y++){
            for(let x = 0; x < CS; x++){
                const tx = bx + x;
                const ty = by + y;
                const edit = worldEdits.get(tx + "," + ty);
                c[y * CS + x] = edit !== undefined ? edit : generateBlock(tx, ty);
            }
        }
        chunks.set(key, c);
        return c;
    }

    function getBlock(tx, ty){
        if(tx < 0 || ty < 0 || tx >= WW || ty >= WH) return 10;
        const cx = Math.floor(tx / CS);
        const cy = Math.floor(ty / CS);
        const c = getChunk(cx, cy);
        return c[(ty - cy * CS) * CS + (tx - cx * CS)];
    }

    function setBlock(tx, ty, id){
        if(tx < 1 || ty < 1 || tx >= WW - 1 || ty >= WH - 1) return false;
        worldEdits.set(tx + "," + ty, id);
        const cx = Math.floor(tx / CS);
        const cy = Math.floor(ty / CS);
        const c = getChunk(cx, cy);
        c[(ty - cy * CS) * CS + (tx - cx * CS)] = id;
        return true;
    }

    function isSolid(tx, ty){
        const id = getBlock(tx, ty);
        return BlockRegistry.byId[id]?.solid ?? false;
    }

    function serializeEdits(){
        return Array.from(worldEdits.entries());
    }

    function loadEdits(arr){
        worldEdits.clear();
        chunks.clear();
        if(Array.isArray(arr)){
            for(const pair of arr){
                if(Array.isArray(pair) && pair.length === 2){
                    worldEdits.set(pair[0], pair[1]);
                }
            }
        }
    }

    return { CS, getBlock, setBlock, isSolid, serializeEdits, loadEdits };
})();

/* =====================================================
   PLAYER
===================================================== */
const Player = {
    x: CONFIG.WORLD_W / 2 * CONFIG.TILE + CONFIG.TILE / 2,
    y: CONFIG.WORLD_H / 2 * CONFIG.TILE + CONFIG.TILE / 2,
    z: 0,
    vz: 0,
    onGround: true,
    peakZ: 0,
    facing: 0,
    speed: 175,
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
    viewMode: 0, // 0: 2.5D第三人称, 1: 高空俯视
    mining: null, // {tx, ty, progress, blockId}
    attackCooldown: 0,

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

    takeDamage(rawDamage, sourceName = "魔兽"){
        if(this.dead || this.invuln > 0) return;
        const dmg = Math.max(1, Math.round(rawDamage * (1 - this.def / (this.def + 140))));
        this.hp = Math.max(0, this.hp - dmg);
        this.hurtFlash = 0.26;
        this.invuln = 0.32;
        Effects.addFloatText(this.x, this.y - 30, `-${dmg}`, "#ff6b6b");
        if(this.hp <= 0){
            this.die();
        }
    },

    die(){
        this.dead = true;
        this.vz = 0;
        this.z = 0;
        UI.showDeath();
    },

    respawn(){
        this.dead = false;
        this.x = CONFIG.WORLD_W / 2 * CONFIG.TILE + CONFIG.TILE / 2;
        this.y = CONFIG.WORLD_H / 2 * CONFIG.TILE + CONFIG.TILE / 2;
        this.z = 0;
        this.vz = 0;
        this.hp = this.maxHp;
        this.qi = this.maxQi;
        this.invuln = 2.0;
        this.peakZ = 0;
        UI.hideDeath();
        UI.showMessage("已在乌坦城安全区复活", true);
    },

    jump(){
        if(this.dead) return;
        if(this.onGround){
            this.vz = CONFIG.JUMP_V;
            this.onGround = false;
            this.peakZ = this.z;
        }
    },

    toggleSprint(){
        if(this.dead) return;
        this.sprintTimer = 2.6;
        this.sprinting = true;
        UI.showMessage("💨 冲刺！", true);
    }
};

/* =====================================================
   SKILL SYSTEM (7大斗技)
===================================================== */
const SkillSystem = (() => {
    const SKILLS = [
        {
            id:"chuihuo", name:"吹火掌", icon:"🔥",
            qiCost:12, cooldown:0.7, dmgMult:1.35, range:115, type:"cone", knock:18,
            learnRealm:0, desc:"向前喷出火焰掌风，造成范围伤害与击退。"
        },
        {
            id:"baji", name:"八极崩", icon:"💥",
            qiCost:24, cooldown:1.15, dmgMult:2.25, range:135, type:"aoe", knock:34,
            learnRealm:0, desc:"近身爆发暗劲，对周围魔兽造成高额伤害。"
        },
        {
            id:"xizhang", name:"吸掌", icon:"🌀",
            qiCost:20, cooldown:2.2, dmgMult:1.15, range:185, type:"pull",
            learnRealm:1, desc:"将周围魔兽吸向身前并造成伤害。"
        },
        {
            id:"fengren", name:"风刃", icon:"🌪️",
            qiCost:16, cooldown:0.8, dmgMult:1.55, range:180, type:"slash",
            learnRealm:1, desc:"斩出高速风刃，远距离切割敌人。"
        },
        {
            id:"shihu", name:"狮虎碎金吟", icon:"🦁",
            qiCost:34, cooldown:3.2, dmgMult:2.05, range:195, type:"roar",
            learnRealm:2, desc:"音波震慑大范围魔兽并使其短暂眩晕。"
        },
        {
            id:"yanfen", name:"焰分噬浪尺", icon:"🌊🔥",
            qiCost:46, cooldown:4.0, dmgMult:3.2, range:215, type:"wave",
            learnRealm:4, desc:"玄重尺卷起焰浪，大范围高额火焰斩击。"
        },
        {
            id:"fonu", name:"佛怒火莲", icon:"🪷🔥",
            qiCost:78, cooldown:8.0, dmgMult:5.5, range:265, type:"nuke",
            learnRealm:6, needFlame:1, desc:"异火融合成莲，大范围毁灭性爆炸。需要斗宗及异火 Lv.1。"
        }
    ];

    const learned = new Set(["chuihuo", "baji"]);
    const cooldowns = {};
    const equipped = ["chuihuo", "baji"]; // 两个快捷槽

    function getById(id){ return SKILLS.find(s => s.id === id); }

    function canLearn(skill, player){
        if(learned.has(skill.id)) return { ok:false, reason:"已学会" };
        if(player.realmIndex < skill.learnRealm){
            return { ok:false, reason:`需要 ${Cultivation.REALMS[skill.learnRealm].name}` };
        }
        if(skill.needFlame && player.flameLevel < skill.needFlame){
            return { ok:false, reason:`需要异火 Lv.${skill.needFlame}` };
        }
        return { ok:true, reason:"" };
    }

    function learnSkill(id){
        const s = getById(id);
        if(!s) return false;
        const chk = canLearn(s, Player);
        if(!chk.ok){
            UI.showMessage(`无法学习：${chk.reason}`);
            return false;
        }
        learned.add(id);
        UI.showMessage(`📜 学会了斗技【${s.name}】！`, true);
        return true;
    }

    function equipSlot(slotIndex, id){
        if(!learned.has(id)){
            UI.showMessage("尚未学会该斗技");
            return;
        }
        equipped[slotIndex] = id;
        UI.showMessage(`快捷槽 ${slotIndex + 1} 已装备【${getById(id).name}】`, true);
    }

    function castSlot(slotIndex){
        const id = equipped[slotIndex];
        if(!id || !learned.has(id)) return;
        castSkill(id);
    }

    function castSkill(id){
        const s = getById(id);
        if(!s) return;
        if(Player.dead) return;
        const now = performance.now();
        if((cooldowns[id] || 0) > now){
            UI.showMessage(`${s.name} 冷却中...`);
            return;
        }
        if(Player.qi < s.qiCost){
            UI.showMessage("斗气不足！");
            return;
        }

        Player.qi -= s.qiCost;
        cooldowns[id] = now + s.cooldown * 1000;

        const angle = Player.facing;
        const baseDmg = Player.atk * s.dmgMult * Player.skillMult;

        if(s.type === "aoe"){
            Effects.addRing(Player.x, Player.y, s.range, "#ff9f5a", 0.36);
            Effects.addRing(Player.x, Player.y, s.range * 0.65, "#ffd36b", 0.26);
        }else if(s.type === "cone" || s.type === "slash" || s.type === "wave" || s.type === "roar"){
            Effects.addSlash(Player.x, Player.y, angle, s.range, s.type === "wave" ? "#ff8a3d" : "#ffd36b", 0.3);
            if(s.type === "roar") Effects.addRing(Player.x, Player.y, s.range, "#c77dff", 0.32);
        }else if(s.type === "pull"){
            Effects.addRing(Player.x, Player.y, s.range, "#66f0ff", 0.36);
        }else if(s.type === "nuke"){
            Effects.addRing(Player.x, Player.y, s.range, "#ff6b3d", 0.55);
            Effects.addRing(Player.x, Player.y, s.range * 0.72, "#66f0ff", 0.45);
            Effects.addRing(Player.x, Player.y, s.range * 0.42, "#ffffff", 0.35);
        }

        let hitCount = 0;
        for(const mob of Mobs.list){
            if(mob.hp <= 0) continue;
            const dx = mob.x - Player.x;
            const dy = mob.y - Player.y;
            const d = Math.hypot(dx, dy);
            if(d > s.range + mob.radius) continue;

            if(s.type === "cone" || s.type === "slash" || s.type === "wave"){
                const mobAngle = Math.atan2(dy, dx);
                let diff = Math.abs(mobAngle - angle);
                while(diff > Math.PI) diff = Math.abs(diff - Math.PI * 2);
                if(d > 45 && diff > 1.05) continue;
            }

            const distanceFalloff = s.type === "nuke" ? 1 : clamp(1 - (d / (s.range + 1)) * 0.25, 0.75, 1);
            const finalDmg = Math.round(baseDmg * distanceFalloff);
            Combat.damageMob(mob, finalDmg, Player.x, Player.y, s.knock || 12);
            hitCount++;

            if(s.type === "pull" && d > 20){
                mob.x = Player.x + dx / d * Math.min(42, d * 0.35);
                mob.y = Player.y + dy / d * Math.min(42, d * 0.35);
            }
            if(s.type === "roar"){
                mob.stun = Math.max(mob.stun || 0, 1.4);
            }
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

    function serialize(){
        return {
            learned: Array.from(learned),
            equipped: [...equipped],
            cooldowns: {}
        };
    }

    function deserialize(data){
        if(!data) return;
        if(Array.isArray(data.learned)){
            learned.clear();
            for(const id of data.learned){
                if(getById(id)) learned.add(id);
            }
            if(learned.size === 0){
                learned.add("chuihuo");
                learned.add("baji");
            }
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
   EFFECTS & FLOAT TEXTS
===================================================== */
const Effects = (() => {
    const rings = [];
    const slashes = [];
    const floats = [];

    function addRing(x, y, radius, color, life = 0.35){
        rings.push({ x, y, radius, color, life, maxLife:life });
    }
    function addSlash(x, y, angle, range, color, life = 0.24){
        slashes.push({ x, y, angle, range, color, life, maxLife:life });
    }
    function addFloatText(x, y, text, color = "#fff"){
        floats.push({ x, y, text, color, life:0.85, vy:-34 });
    }

    function update(dt){
        for(let i = rings.length - 1; i >= 0; i--){
            rings[i].life -= dt;
            if(rings[i].life <= 0) rings.splice(i, 1);
        }
        for(let i = slashes.length - 1; i >= 0; i--){
            slashes[i].life -= dt;
            if(slashes[i].life <= 0) slashes.splice(i, 1);
        }
        for(let i = floats.length - 1; i >= 0; i--){
            floats[i].life -= dt;
            floats[i].y += floats[i].vy * dt;
            if(floats[i].life <= 0) floats.splice(i, 1);
        }
    }

    function draw(camera, ox, oy){
        for(const r of rings){
            const a = clamp(r.life / r.maxLife, 0, 1);
            ctx.save();
            ctx.globalAlpha = a;
            ctx.strokeStyle = r.color;
            ctx.lineWidth = 4;
            ctx.beginPath();
            ctx.arc(r.x - camera.x + ox, r.y - camera.y + oy, r.radius * (1.15 - a * 0.45), 0, Math.PI * 2);
            ctx.stroke();
            ctx.restore();
        }
        for(const s of slashes){
            const a = clamp(s.life / s.maxLife, 0, 1);
            ctx.save();
            ctx.globalAlpha = a;
            ctx.strokeStyle = s.color;
            ctx.lineWidth = 6;
            ctx.beginPath();
            ctx.arc(s.x - camera.x + ox, s.y - camera.y + oy, s.range, s.angle - 0.6, s.angle + 0.6);
            ctx.stroke();
            ctx.restore();
        }
        for(const f of floats){
            ctx.save();
            ctx.globalAlpha = clamp(f.life / 0.85, 0, 1);
            ctx.fillStyle = f.color;
            ctx.font = "bold 12px sans-serif";
            ctx.textAlign = "center";
            ctx.fillText(f.text, f.x - camera.x + ox, f.y - camera.y + oy);
            ctx.restore();
        }
    }

    return { rings, slashes, floats, addRing, addSlash, addFloatText, update, draw };
})();

/* =====================================================
   DROPS SYSTEM
===================================================== */
const Drops = (() => {
    const list = [];

    function spawn(x, y, itemId, count = 1){
        list.push({
            kind:"stack", x, y, z:14, vz:90,
            itemId, count, life:45, pickupDelay:0.35
        });
    }

    function spawnEquip(x, y, equip){
        list.push({
            kind:"equip", x, y, z:14, vz:90,
            equip, life:60, pickupDelay:0.35
        });
    }

    function update(dt){
        for(let i = list.length - 1; i >= 0; i--){
            const d = list[i];
            d.life -= dt;
            d.pickupDelay -= dt;

            // 重力
            d.vz -= CONFIG.GRAVITY * 0.8 * dt;
            d.z += d.vz * dt;
            if(d.z < 0){ d.z = 0; d.vz = 0; }

            if(d.life <= 0){
                list.splice(i, 1);
                continue;
            }

            if(!Player.dead && d.pickupDelay <= 0){
                const dd = dist(Player.x, Player.y, d.x, d.y);
                if(dd < 48 && Math.abs(Player.z - d.z) < 42){
                    let ok = false;
                    if(d.kind === "stack"){
                        ok = Inventory.addStack(d.itemId, d.count);
                    }else{
                        ok = Inventory.addEquip(d.equip);
                    }
                    if(ok){
                        const label = d.kind === "stack"
                            ? `${ITEM_META[d.itemId].icon} ${ITEM_META[d.itemId].name} ×${d.count}`
                            : `${d.equip.icon} ${d.equip.name}`;
                        UI.showMessage(`拾取：${label}`);
                        list.splice(i, 1);
                    }
                }
            }
        }
    }

    function draw(camera, ox, oy){
        for(const d of list){
            const sx = d.x - camera.x + ox;
            const sy = d.y - camera.y + oy - d.z;
            ctx.save();
            ctx.fillStyle = "rgba(0,0,0,.25)";
            ctx.beginPath();
            ctx.ellipse(sx, sy + d.z + 6, 8, 4, 0, 0, Math.PI * 2);
            ctx.fill();

            ctx.font = "16px sans-serif";
            ctx.textAlign = "center";
            if(d.kind === "stack"){
                ctx.fillText(ITEM_META[d.itemId].icon, sx, sy);
            }else{
                ctx.fillText(d.equip.icon, sx, sy);
                ctx.strokeStyle = QUALITIES[d.equip.quality].color;
                ctx.lineWidth = 1.5;
                ctx.strokeRect(sx - 11, sy - 16, 22, 22);
            }
            ctx.restore();
        }
    }

    function serialize(){
        return list.map(d => ({
            kind:d.kind, x:d.x, y:d.y, itemId:d.itemId, count:d.count, equip:d.equip, life:d.life
        }));
    }

    function deserialize(arr){
        list.length = 0;
        if(!Array.isArray(arr)) return;
        for(const d of arr){
            if(d.kind === "stack" && ITEM_META[d.itemId]){
                list.push({ kind:"stack", x:d.x, y:d.y, z:0, vz:0, itemId:d.itemId, count:d.count, life:d.life || 40, pickupDelay:0.4 });
            }else if(d.kind === "equip" && d.equip){
                list.push({ kind:"equip", x:d.x, y:d.y, z:0, vz:0, equip:d.equip, life:d.life || 50, pickupDelay:0.4 });
            }
        }
    }

    return { list, spawn, spawnEquip, update, draw, serialize, deserialize };
})();

/* =====================================================
   PROJECTILES (高阶魔兽弹幕)
===================================================== */
const Projectiles = (() => {
    const list = [];
    function spawn(x, y, vx, vy, dmg, color, tier){
        list.push({ x, y, vx, vy, dmg, color, life:3.2, radius:8 + tier * 0.6 });
    }
    function update(dt){
        for(let i = list.length - 1; i >= 0; i--){
            const p = list[i];
            p.x += p.vx * dt;
            p.y += p.vy * dt;
            p.life -= dt;
            if(p.life <= 0){ list.splice(i, 1); continue; }
            if(!Player.dead && dist(p.x, p.y, Player.x, Player.y) < 24 + p.radius){
                Player.takeDamage(p.dmg, "魔兽弹幕");
                Effects.addRing(p.x, p.y, 26, p.color, 0.2);
                list.splice(i, 1);
            }
        }
    }
    function draw(camera, ox, oy){
        for(const p of list){
            const sx = p.x - camera.x + ox;
            const sy = p.y - camera.y + oy;
            ctx.fillStyle = p.color;
            ctx.beginPath();
            ctx.arc(sx, sy, p.radius, 0, Math.PI * 2);
            ctx.fill();
        }
    }
    return { list, spawn, update, draw };
})();

/* =====================================================
   MOB SYSTEM (一阶~九阶魔兽)
===================================================== */
const Mobs = (() => {
    const list = [];
    let nextId = 1;

    const TIER_NAMES = ["","一阶","二阶","三阶","四阶","五阶","六阶","七阶","八阶","九阶"];

    function createMob(tx, ty, tier, id = null){
        const wx = tx * CONFIG.TILE + CONFIG.TILE / 2;
        const wy = ty * CONFIG.TILE + CONFIG.TILE / 2;
        const maxHp = Math.round(70 + tier * 65 + tier * tier * 8);
        return {
            id: id || ("mob_" + (nextId++)),
            tier,
            name: `${TIER_NAMES[tier]}魔兽`,
            x: wx, y: wy, z: 0, vz: 0,
            hp: maxHp, maxHp,
            atk: Math.round(7 + tier * 6 + tier * tier * 0.55),
            def: Math.round(tier * 3.2),
            speed: 46 + tier * 5,
            aggroRange: 170 + tier * 14,
            attackRange: 44 + tier * 2,
            attackCooldown: 0,
            skillCooldown: 2 + Math.random() * 3,
            stun: 0,
            hurt: 0,
            radius: 14 + Math.min(8, tier),
            respawnTimer: 0
        };
    }

    function spawnInitial(){
        list.length = 0;
        for(let i = 0; i < 44; i++){
            let tx = Math.floor(rand(8, CONFIG.WORLD_W - 8));
            let ty = Math.floor(rand(8, CONFIG.WORLD_H - 8));
            if(dist(tx, ty, CONFIG.WORLD_W / 2, CONFIG.WORLD_H / 2) < 8) continue;
            const zone = getZoneByTile(tx, ty);
            const tier = Math.floor(rand(zone.mobMin, zone.mobMax + 1));
            const mob = createMob(tx, ty, clamp(tier, 1, 9));
            // 避开实心方块
            if(ChunkWorld.isSolid(tx, ty)) continue;
            list.push(mob);
        }
    }

    function ensureZoneRespawn(){
        if(list.length >= 40) return;
        const tx = Math.floor(rand(6, CONFIG.WORLD_W - 6));
        const ty = Math.floor(rand(6, CONFIG.WORLD_H - 6));
        if(ChunkWorld.isSolid(tx, ty)) return;
        if(dist(tx * CONFIG.TILE, ty * CONFIG.TILE, Player.x, Player.y) < 420) return;
        const zone = getZoneByTile(tx, ty);
        const tier = Math.floor(rand(zone.mobMin, zone.mobMax + 1));
        list.push(createMob(tx, ty, clamp(tier, 1, 9)));
    }

    function update(dt){
        ensureZoneRespawn();

        for(const mob of list){
            if(mob.hp <= 0) continue;
            if(mob.hurt > 0) mob.hurt -= dt;
            if(mob.stun > 0){
                mob.stun -= dt;
                continue;
            }
            if(mob.attackCooldown > 0) mob.attackCooldown -= dt;
            if(mob.skillCooldown > 0) mob.skillCooldown -= dt;

            const dx = Player.x - mob.x;
            const dy = Player.y - mob.y;
            const d = Math.hypot(dx, dy) || 1;

            if(!Player.dead && d < mob.aggroRange && d > mob.attackRange * 0.8){
                const sx = dx / d;
                const sy = dy / d;
                const moveSpeed = mob.speed;
                const nx = mob.x + sx * moveSpeed * dt;
                const ny = mob.y + sy * moveSpeed * dt;
                const ntx = Math.floor(nx / CONFIG.TILE);
                const nty = Math.floor(ny / CONFIG.TILE);
                if(!ChunkWorld.isSolid(ntx, nty)){
                    mob.x = clamp(nx, CONFIG.TILE, CONFIG.WORLD_W * CONFIG.TILE - CONFIG.TILE);
                    mob.y = clamp(ny, CONFIG.TILE, CONFIG.WORLD_H * CONFIG.TILE - CONFIG.TILE);
                }
            }

            // 近战攻击
            if(!Player.dead && d < mob.attackRange && mob.attackCooldown <= 0){
                Player.takeDamage(mob.atk, mob.name);
                mob.attackCooldown = 1.05;
                Effects.addSlash(Player.x, Player.y, Math.atan2(-dy, -dx), 30, "#ff5b5b", 0.18);
            }

            // 魔兽技能
            if(!Player.dead && d < mob.aggroRange && mob.skillCooldown <= 0){
                if(mob.tier >= 2 && d < 110){
                    // 冲锋/震击
                    const nx = Player.x - mob.x;
                    const ny = Player.y - mob.y;
                    const nd = Math.hypot(nx, ny) || 1;
                    mob.x += nx / nd * 34;
                    mob.y += ny / nd * 34;
                    Effects.addRing(mob.x, mob.y, 54 + mob.tier * 4, mob.tier >= 7 ? "#ff8a3d" : "#c77dff", 0.3);
                    if(dist(mob.x, mob.y, Player.x, Player.y) < 72){
                        Player.takeDamage(mob.atk * 1.25, mob.name + "技能");
                    }
                    mob.skillCooldown = 4.2;
                }else if(mob.tier >= 5 && d < 360){
                    // 远程弹幕
                    const nd = d || 1;
                    const color = mob.tier >= 8 ? "#ff6b3d" : mob.tier >= 6 ? "#bd6cff" : "#66f0ff";
                    Projectiles.spawn(
                        mob.x, mob.y,
                        dx / nd * (170 + mob.tier * 12),
                        dy / nd * (170 + mob.tier * 12),
                        Math.round(mob.atk * 0.95),
                        color,
                        mob.tier
                    );
                    mob.skillCooldown = 3.8;
                }else{
                    mob.skillCooldown = 2.6;
                }
            }
        }
    }

    function draw(camera, ox, oy){
        for(const mob of list){
            if(mob.hp <= 0) continue;
            const sx = mob.x - camera.x + ox;
            const sy = mob.y - camera.y + oy;
            if(sx < -70 || sx > WIDTH + 70 || sy < -90 || sy > HEIGHT + 90) continue;

            // 阴影
            ctx.fillStyle = "rgba(0,0,0,.28)";
            ctx.beginPath();
            ctx.ellipse(sx, sy + 8, mob.radius + 4, 7, 0, 0, Math.PI * 2);
            ctx.fill();

            const r = mob.radius;
            const bodyY = sy - r * 1.25;
            const colors = [
                "", "#8b4a42", "#8b3a3a", "#7e468b", "#3a6f8b",
                "#4b8b3a", "#8b7b2e", "#8b542e", "#b03a3a", "#c77dff"
            ];
            const bodyColor = mob.hurt > 0 ? "#ffffff" : colors[mob.tier] || "#8b4a42";

            ctx.fillStyle = bodyColor;
            ctx.fillRect(sx - r, bodyY - r, r * 2, r * 1.8);

            // 角/眼
            ctx.fillStyle = mob.tier >= 7 ? "#ffd36b" : "#ff5b5b";
            ctx.fillRect(sx - r * 0.55, bodyY - r * 0.35, 4, 4);
            ctx.fillRect(sx + r * 0.25, bodyY - r * 0.35, 4, 4);

            // 血条
            const ratio = clamp(mob.hp / mob.maxHp, 0, 1);
            const bw = 42;
            ctx.fillStyle = "#151515";
            ctx.fillRect(sx - bw / 2, bodyY - r - 14, bw, 5);
            ctx.fillStyle = mob.tier >= 6 ? "#ff8a3d" : "#e64d4d";
            ctx.fillRect(sx - bw / 2, bodyY - r - 14, bw * ratio, 5);

            // 阶数标签
            ctx.font = "bold 10px sans-serif";
            ctx.fillStyle = "#ffd36b";
            ctx.textAlign = "center";
            ctx.fillText(`${mob.tier}阶`, sx, bodyY - r - 18);
        }
    }

    function serialize(){
        return list.map(m => ({
            id:m.id, tier:m.tier, x:m.x, y:m.y, hp:m.hp, maxHp:m.maxHp
        }));
    }

    function deserialize(arr){
        list.length = 0;
        if(!Array.isArray(arr) || arr.length === 0){
            spawnInitial();
            return;
        }
        for(const m of arr){
            const mob = createMob(Math.floor(m.x / CONFIG.TILE), Math.floor(m.y / CONFIG.TILE), m.tier, m.id);
            mob.x = m.x;
            mob.y = m.y;
            mob.maxHp = m.maxHp || mob.maxHp;
            mob.hp = clamp(m.hp || mob.maxHp, 1, mob.maxHp);
            list.push(mob);
        }
    }

    return { list, createMob, spawnInitial, update, draw, serialize, deserialize, TIER_NAMES };
})();

/* =====================================================
   COMBAT
===================================================== */
const Combat = (() => {
    function damageMob(mob, rawDmg, sourceX, sourceY, knock = 12){
        if(!mob || mob.hp <= 0) return false;
        const def = mob.def || 0;
        const dmg = Math.max(1, Math.round(rawDmg * (100 / (100 + def))));
        mob.hp = Math.max(0, mob.hp - dmg);
        mob.hurt = 0.18;

        const dx = mob.x - sourceX;
        const dy = mob.y - sourceY;
        const d = Math.hypot(dx, dy) || 1;
        if(knock > 0){
            mob.x = clamp(mob.x + dx / d * knock, CONFIG.TILE, CONFIG.WORLD_W * CONFIG.TILE - CONFIG.TILE);
            mob.y = clamp(mob.y + dy / d * knock, CONFIG.TILE, CONFIG.WORLD_H * CONFIG.TILE - CONFIG.TILE);
        }

        Effects.addFloatText(mob.x, mob.y - 24, `-${dmg}`, "#ffd36b");

        if(mob.hp <= 0){
            onMobKilled(mob);
            return true;
        }
        return false;
    }

    function onMobKilled(mob){
        const xpGain = Math.round(45 + mob.tier * 38 + mob.tier * mob.tier * 4);
        Cultivation.addXp(Player, xpGain);
        Effects.addFloatText(mob.x, mob.y - 38, `+${xpGain} 修为`, "#bd6cff");

        // 掉落魔核与材料
        Drops.spawn(mob.x, mob.y, "core", 1 + Math.floor(mob.tier / 3));
        if(Math.random() < 0.55) Drops.spawn(mob.x + 12, mob.y + 6, "meat", 1);
        if(Math.random() < 0.2 + mob.tier * 0.03) Drops.spawn(mob.x - 10, mob.y + 8, "flame", 1);
        if(mob.tier >= 4 && Math.random() < 0.35) Drops.spawn(mob.x, mob.y - 8, "ore", 1);

        // 装备掉落
        if(Math.random() < 0.22 + mob.tier * 0.025){
            const slots = ["weapon", "armor", "ring", "necklace"];
            const slot = slots[Math.floor(Math.random() * slots.length)];
            const q = rollQuality(Math.min(4, mob.tier));
            const eq = createEquipment(slot, q, Math.min(9, Math.max(1, mob.tier)));
            Drops.spawnEquip(mob.x + 16, mob.y - 8, eq);
        }

        UI.showMessage(`击败${mob.name}！获得魔核与修为`);

        // 重新投放到远处
        let tx, ty;
        let tries = 0;
        do{
            tx = Math.floor(rand(8, CONFIG.WORLD_W - 8));
            ty = Math.floor(rand(8, CONFIG.WORLD_H - 8));
            tries++;
        }while(tries < 20 && (
            ChunkWorld.isSolid(tx, ty) ||
            dist(tx * CONFIG.TILE, ty * CONFIG.TILE, Player.x, Player.y) < 500
        ));

        const zone = getZoneByTile(tx, ty);
        const newTier = clamp(Math.floor(rand(zone.mobMin, zone.mobMax + 1)), 1, 9);
        mob.tier = newTier;
        mob.name = `${Mobs.TIER_NAMES[newTier]}魔兽`;
        mob.maxHp = Math.round(70 + newTier * 65 + newTier * newTier * 8);
        mob.hp = mob.maxHp;
        mob.atk = Math.round(7 + newTier * 6 + newTier * newTier * 0.55);
        mob.def = Math.round(newTier * 3.2);
        mob.x = tx * CONFIG.TILE + CONFIG.TILE / 2;
        mob.y = ty * CONFIG.TILE + CONFIG.TILE / 2;
        mob.stun = 0;
        mob.attackCooldown = 0;
    }

    function normalAttack(){
        if(Player.dead) return;
        if(Player.attackCooldown > 0) return;
        if(Player.qi < 4){
            UI.showMessage("斗气不足！");
            return;
        }
        Player.attackCooldown = 0.32;
        Player.qi = Math.max(0, Player.qi - 4);

        const angle = Player.facing;
        Effects.addSlash(Player.x, Player.y, angle, 82, "#ffd36b", 0.2);

        const dmg = Math.round(Player.atk * 1.15);
        let hit = false;

        for(const mob of Mobs.list){
            if(mob.hp <= 0) continue;
            const dx = mob.x - Player.x;
            const dy = mob.y - Player.y;
            const d = Math.hypot(dx, dy);
            if(d > 98 + mob.radius) continue;

            const mobAngle = Math.atan2(dy, dx);
            let diff = Math.abs(mobAngle - angle);
            while(diff > Math.PI) diff = Math.abs(diff - Math.PI * 2);
            if(d > 48 && diff > 1.15) continue;

            damageMob(mob, dmg, Player.x, Player.y, 14);
            hit = true;
        }

        if(!hit) UI.showMessage("⚔️ 攻击落空");
    }

    return { damageMob, normalAttack };
})();

/* =====================================================
   PLAYER MOVEMENT & PHYSICS
===================================================== */
let joystickX = 0, joystickY = 0;
const keys = {};

function resolveHorizontalCollision(px, py, z){
    const R = CONFIG.PLAYER_R;
    const BLOCK_H = CONFIG.BLOCK_H;
    let nx = px, ny = py;

    const minTx = Math.floor((nx - R) / CONFIG.TILE);
    const maxTx = Math.floor((nx + R) / CONFIG.TILE);
    const minTy = Math.floor((ny - R) / CONFIG.TILE);
    const maxTy = Math.floor((ny + R) / CONFIG.TILE);

    for(let ty = minTy; ty <= maxTy; ty++){
        for(let tx = minTx; tx <= maxTx; tx++){
            if(!ChunkWorld.isSolid(tx, ty)) continue;
            if(z >= BLOCK_H - 4) continue; // 站上方块时不水平阻挡

            const bx1 = tx * CONFIG.TILE;
            const by1 = ty * CONFIG.TILE;
            const bx2 = bx1 + CONFIG.TILE;
            const by2 = by1 + CONFIG.TILE;

            const closestX = clamp(nx, bx1, bx2);
            const closestY = clamp(ny, by1, by2);
            const dx = nx - closestX;
            const dy = ny - closestY;
            const d2 = dx * dx + dy * dy;

            if(d2 < R * R){
                const d = Math.sqrt(d2) || 0.001;
                const overlap = R - d;
                nx += (dx / d) * overlap;
                ny += (dy / d) * overlap;
            }
        }
    }
    return { x:nx, y:ny };
}

function getGroundHeight(px, py, currentZ){
    const R = CONFIG.PLAYER_R - 2;
    const BLOCK_H = CONFIG.BLOCK_H;
    const minTx = Math.floor((px - R) / CONFIG.TILE);
    const maxTx = Math.floor((px + R) / CONFIG.TILE);
    const minTy = Math.floor((py - R) / CONFIG.TILE);
    const maxTy = Math.floor((py + R) / CONFIG.TILE);

    let groundZ = 0;
    for(let ty = minTy; ty <= maxTy; ty++){
        for(let tx = minTx; tx <= maxTx; tx++){
            if(!ChunkWorld.isSolid(tx, ty)) continue;
            const bx1 = tx * CONFIG.TILE;
            const by1 = ty * CONFIG.TILE;
            const bx2 = bx1 + CONFIG.TILE;
            const by2 = by1 + CONFIG.TILE;

            const closestX = clamp(px, bx1, bx2);
            const closestY = clamp(py, by1, by2);
            const dx = px - closestX;
            const dy = py - closestY;
            if(dx * dx + dy * dy <= R * R){
                if(currentZ >= BLOCK_H - 8){
                    groundZ = Math.max(groundZ, BLOCK_H);
                }else{
                    groundZ = Math.max(groundZ, BLOCK_H);
                }
            }
        }
    }
    return groundZ;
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
        ix = (keys["d
