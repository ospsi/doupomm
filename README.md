<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>斗破·苍穹方块世界 V3 正式版</title>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{width:100%;height:100%;margin:0;overflow:hidden;background:#08131c;touch-action:none;user-select:none;-webkit-user-select:none;font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif}
canvas{position:fixed;inset:0;width:100%;height:100%;display:block;touch-action:none}
#gameCanvas{z-index:0}#fxCanvas{z-index:5;pointer-events:none}
#startScreen{position:fixed;inset:0;z-index:1000;display:flex;align-items:center;justify-content:center;background:radial-gradient(circle at 50% 30%,#1e4962,#08111a 75%)}
.startBox{width:min(530px,90vw);padding:26px;text-align:center;background:linear-gradient(160deg,rgba(12,30,42,.94),rgba(5,12,20,.96));border:1px solid rgba(255,211,107,.4);border-radius:24px;box-shadow:0 25px 80px rgba(0,0,0,.7)}
.startTitle{font-size:28px;font-weight:900;color:#ffe29a}
.startSub{margin-top:8px;color:#7ce0ff;font-size:13px}
#startButton{margin-top:20px;width:100%;height:58px;border:1px solid rgba(255,220,140,.55);border-radius:16px;color:#fff;font-size:19px;font-weight:900;background:linear-gradient(135deg,#d66a35,#8f2d22);touch-action:manipulation;cursor:pointer}
#startButton:active{transform:scale(.96)}
.startTips{margin-top:12px;color:#9cb8c9;font-size:11px;line-height:1.65}
#err{display:none;position:fixed;inset:0;z-index:3000;background:#140c12;color:#ff9b9b;align-items:center;justify-content:center;text-align:center;font-size:16px;font-weight:900;padding:24px}
#hud{position:fixed;inset:0;pointer-events:none;z-index:10}
.panel{background:linear-gradient(160deg,rgba(9,25,36,.82),rgba(5,14,22,.86));border:1px solid rgba(255,211,107,.28);border-radius:13px;backdrop-filter:blur(8px);box-shadow:0 6px 20px rgba(0,0,0,.35)}
#info{position:absolute;left:calc(8px + env(safe-area-inset-left));top:calc(8px + env(safe-area-inset-top));width:242px;padding:7px 9px}
.row{display:flex;justify-content:space-between;align-items:center;font-size:11px;color:#ffd36b}
.name{font-size:13px;font-weight:900;color:#fff}
.bar{width:100%;height:6px;margin-top:4px;overflow:hidden;background:#13202c;border-radius:8px}
.fill{width:100%;height:100%;border-radius:8px}
.hp{background:linear-gradient(90deg,#ff5b5b,#c92a2a)}.qi{background:linear-gradient(90deg,#59b7ff,#2667d8)}.xp{background:linear-gradient(90deg,#d28cff,#7c3aed)}
.small{margin-top:4px;display:flex;justify-content:space-between;font-size:10px;color:#c5d6e3}
#top{position:absolute;right:calc(8px + env(safe-area-inset-right));top:calc(8px + env(safe-area-inset-top));display:flex;gap:5px;pointer-events:auto;flex-wrap:wrap;justify-content:flex-end;max-width:64vw}
.btn,.tool,.bblk,.mini,.sbtn,.tab{cursor:pointer;touch-action:manipulation}
.btn{border:1px solid rgba(255,211,107,.3);background:rgba(8,20,30,.86);color:#f4e7c3;padding:6px 8px;border-radius:10px;font-weight:800;font-size:11px}
#mapBox{position:absolute;right:calc(8px + env(safe-area-inset-right));top:calc(46px + env(safe-area-inset-top));width:104px;height:104px;padding:3px;pointer-events:none}
#mapCanvas{position:static;width:100%;height:100%;border-radius:7px;background:#14271c}
#bossWrap{position:absolute;left:50%;top:calc(12px + env(safe-area-inset-top));transform:translateX(-50%);width:min(300px,42vw);padding:5px 8px;display:none}
#bossName{font-size:11px;font-weight:900;color:#ffd36b;text-align:center;margin-bottom:3px}
#bossBarBg{height:9px;background:#1a0f12;border-radius:6px;overflow:hidden;border:1px solid rgba(255,120,80,.4)}
#bossBarFill{height:100%;width:100%;background:linear-gradient(90deg,#ff4d4d,#ffb020)}
#cross{position:absolute;left:50%;top:50%;width:18px;height:18px;margin:-9px 0 0 -9px}
#cross::before,#cross::after{content:"";position:absolute;background:rgba(255,240,200,.9);box-shadow:0 0 4px #000}
#cross::before{left:8px;top:1px;width:2px;height:16px}#cross::after{left:1px;top:8px;width:16px;height:2px}
#mineBar{position:absolute;left:50%;top:calc(50% + 20px);transform:translateX(-50%);width:124px;height:16px;border-radius:8px;background:rgba(0,0,0,.65);border:1px solid rgba(255,211,107,.45);overflow:hidden;display:none}
#mineFill{height:100%;width:0%;background:linear-gradient(90deg,#ffd36b,#ff7b3d)}
#mineTxt{position:absolute;inset:0;text-align:center;font-size:10px;line-height:16px;color:#fff;font-weight:900}
#joy{position:absolute;left:calc(16px + env(safe-area-inset-left));bottom:calc(16px + env(safe-area-inset-bottom));width:116px;height:116px;border-radius:50%;background:radial-gradient(circle,rgba(255,255,255,.12),rgba(255,255,255,.03));border:1px solid rgba(255,211,107,.35);pointer-events:auto;touch-action:none}
#knob{position:absolute;left:35px;top:35px;width:46px;height:46px;border-radius:50%;background:radial-gradient(circle,#ffe6a8,rgba(255,211,107,.35));border:1px solid rgba(255,255,255,.55);pointer-events:none}
#dock{position:absolute;left:calc(142px + env(safe-area-inset-left));bottom:calc(16px + env(safe-area-inset-bottom));display:flex;flex-direction:column;gap:4px;pointer-events:auto}
.drow{display:flex;gap:4px;align-items:center}
.tool{border:1px solid rgba(255,211,107,.28);background:rgba(8,20,30,.88);color:#eef5ff;padding:6px 8px;border-radius:10px;font-size:11px;font-weight:800}
.tool.on{background:linear-gradient(135deg,#1f6b5c,#134238);border-color:#ffd36b}
.bblk{width:31px;height:29px;padding:0;border-radius:8px;border:1px solid rgba(255,255,255,.22);background:rgba(8,20,30,.88);color:#fff;font-size:14px}
.bblk.on{border-color:#ffd36b;background:rgba(130,90,20,.85)}
#actions{position:absolute;right:calc(10px + env(safe-area-inset-right));bottom:calc(12px + env(safe-area-inset-bottom));display:flex;align-items:flex-end;gap:6px;pointer-events:auto}
.acol{display:flex;flex-direction:column;gap:6px}
.act{width:54px;height:54px;border-radius:50%;border:1px solid rgba(255,211,107,.42);color:#fff;font-weight:900;font-size:10px;line-height:1.15;background:radial-gradient(circle at 35% 30%,rgba(45,105,155,.95),rgba(14,36,60,.95));touch-action:manipulation;position:relative;overflow:hidden}
.atk{width:72px;height:72px;background:radial-gradient(circle at 35% 30%,#d85932,#701d18)}
.mini{width:50px;height:34px;border-radius:10px;border:1px solid rgba(255,211,107,.32);color:#fff;font-weight:900;font-size:10px;background:rgba(14,38,58,.9)}
.cdm{position:absolute;left:0;right:0;bottom:0;background:rgba(0,0,0,.58);height:0%}
#msg{position:absolute;left:50%;bottom:calc(108px + env(safe-area-inset-bottom));transform:translateX(-50%);padding:6px 12px;opacity:0;transition:.2s;white-space:nowrap;font-size:11px;color:#fff3d1}
#toast{position:absolute;left:calc(12px + env(safe-area-inset-left));top:calc(132px + env(safe-area-inset-top));display:flex;flex-direction:column;gap:4px}
.toastItem{padding:4px 8px;border-radius:8px;background:rgba(8,24,34,.88);border:1px solid rgba(255,211,107,.35);color:#ffe29a;font-size:10px;font-weight:800}
#breakBanner{position:fixed;left:50%;top:34%;transform:translate(-50%,-50%) scale(.7);opacity:0;pointer-events:none;z-index:800;text-align:center;transition:.35s}
#breakBanner.show{opacity:1;transform:translate(-50%,-50%) scale(1)}
.breakGlow{font-size:32px;font-weight:900;color:#ffe29a;text-shadow:0 0 22px #ff9d2e,0 0 42px #ffd36b}
.breakSub{font-size:13px;color:#8ff0ff;margin-top:4px}
.modal{position:fixed;inset:0;z-index:500;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,.62);pointer-events:auto}
.box{width:min(640px,94vw);max-height:86vh;overflow-y:auto;padding:12px}
.mhead{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px}
.mtitle{font-size:16px;font-weight:900;color:#ffe29a}
.tabs{display:flex;gap:5px;margin-bottom:8px}
.tab{padding:5px 9px;border-radius:9px;border:1px solid rgba(255,255,255,.18);background:rgba(255,255,255,.07);color:#dce8f5;font-size:11px;font-weight:800}
.tab.on{background:#1f5f75;border-color:#ffd36b;color:#fff}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:5px}
.cell{border:1px solid rgba(255,255,255,.16);background:rgba(255,255,255,.06);border-radius:9px;padding:5px;font-size:10px;color:#dce8f5;min-height:62px;cursor:pointer;text-align:center;position:relative}
.cell .ico{font-size:18px;display:block}
.cell .cnt{position:absolute;right:4px;top:2px;font-size:10px;color:#ffd36b;font-weight:900}
.cell .sub{font-size:8px;color:#9bb0c2;margin-top:2px}
.list{display:flex;flex-direction:column;gap:6px}
.item{padding:8px 9px;border-radius:10px;border:1px solid rgba(255,255,255,.14);background:rgba(255,255,255,.06);color:#eef5ff;font-size:11px;line-height:1.45}
.item b{color:#ffd36b}.item span{color:#9fc8e8;font-size:10px}
.brow{display:flex;gap:5px;margin-top:5px;flex-wrap:wrap}
.sbtn{border:1px solid rgba(255,211,107,.35);background:#183a4d;color:#fff;padding:6px 9px;border-radius:8px;font-size:10px;font-weight:800}
#death{position:fixed;inset:0;z-index:900;display:none;align-items:center;justify-content:center;flex-direction:column;background:rgba(20,0,0,.82);color:#fff;text-align:center;padding:20px}
#death h2{color:#ff5d5d;margin:0 0 8px}
#respawn{margin-top:14px;padding:11px 22px;border:1px solid rgba(255,211,107,.5);border-radius:12px;background:linear-gradient(135deg,#d66a35,#8f2d22);color:#fff;font-weight:900;font-size:15px}
#portrait{display:none;position:fixed;inset:0;z-index:2000;align-items:center;justify-content:center;background:#08111b;color:#fff;text-align:center;font-size:19px;font-weight:900}
@media(orientation:portrait){#portrait{display:flex}}
</style>
</head>
<body>
<div id="startScreen"><div class="startBox">
<div class="startTitle">斗破·苍穹方块世界 V3</div>
<div class="startSub">大型区块沙盒 × 十二境界修炼 × 魔兽山脉与黑角域</div>
<button id="startButton" type="button">⚔️ 进入苍穹大陆</button>
<div class="startTips">左下摇杆移动 · 右半屏滑动转视角 · 准星挖/放方块<br>右下攻击/斗技/跳/冲刺 · 右上背包/斗技/视角/昼夜/存档<br>斗王解锁飞行 · 佛怒火莲按住蓄力松开释放</div>
</div></div>
<canvas id="gameCanvas"></canvas>
<canvas id="fxCanvas"></canvas>
<div id="err">3D 引擎加载失败，请检查网络后刷新</div>
<div id="breakBanner"><div class="breakGlow" id="breakTitle">突破！</div><div class="breakSub" id="breakSub"></div></div>
<div id="hud">
<div id="info" class="panel">
<div class="row"><span class="name">萧炎 · 流浪者</span><span id="viewTag">第三人称</span></div>
<div class="row"><span id="realm">斗之气 3段</span><span id="flame">异火 Lv.0</span></div>
<div class="bar"><div id="hpBar" class="fill hp"></div></div>
<div class="bar"><div id="qiBar" class="fill qi"></div></div>
<div class="bar"><div id="xpBar" class="fill xp"></div></div>
<div class="small"><span>❤️<span id="hpTxt">100</span></span><span>⚡<span id="qiTxt">100</span></span><span>✦<span id="xpTxt">0</span></span></div>
<div class="small"><span>⚔️<span id="atkTxt">15</span></span><span>🛡️<span id="defTxt">4</span></span><span id="zoneTxt">青山镇</span></div>
</div>
<div id="top">
<button id="invBtn" class="btn" type="button">🎒 背包</button>
<button id="skillBtn" class="btn" type="button">📜 斗技</button>
<button id="viewBtn" class="btn" type="button">👁️ 视角</button>
<button id="timeBtn" class="btn" type="button">🌤️ 昼夜</button>
<button id="saveBtn" class="btn" type="button">💾 存档</button>
</div>
<div id="bossWrap" class="panel"><div id="bossName">Boss</div><div id="bossBarBg"><div id="bossBarFill"></div></div></div>
<div id="mapBox" class="panel"><canvas id="mapCanvas" width="208" height="208"></canvas></div>
<div id="cross"></div>
<div id="mineBar"><div id="mineFill"></div><div id="mineTxt">挖掘中 0%</div></div>
<div id="joy"><div id="knob"></div></div>
<div id="dock">
<div class="drow">
<button id="modeMine" class="tool on" type="button">⛏️ 破坏</button>
<button id="modePlace" class="tool" type="button">🧱 放置</button>
<button id="mineBtn" class="tool" type="button">⚡ 挖掘</button>
</div>
<div class="drow">
<span style="font-size:10px;color:#c5d1dd">方块:</span>
<button data-blk="grass" class="bblk on" type="button">🟩</button>
<button data-blk="dirt" class="bblk" type="button">🟫</button>
<button data-blk="stone" class="bblk" type="button">🪨</button>
<button data-blk="wood" class="bblk" type="button">🪵</button>
<button data-blk="plank" class="bblk" type="button">🟧</button>
</div>
</div>
<div id="actions">
<div class="acol">
<button id="jumpBtn" class="mini" type="button">⬆️ 跳</button>
<button id="sprintBtn" class="mini" type="button">💨 冲</button>
<button id="flyBtn" class="mini" type="button" style="display:none">🪽 飞</button>
</div>
<div class="acol">
<button id="s1" class="act" type="button"><span id="s1L">🔥<br>吹火掌</span><div id="s1M" class="cdm"></div></button>
<button id="s2" class="act" type="button"><span id="s2L">💥<br>八极崩</span><div id="s2M" class="cdm"></div></button>
</div>
<button id="atkBtn" class="act atk" type="button">⚔️<br>攻击</button>
</div>
<div id="msg" class="panel"></div>
<div id="toast"></div>
</div>
<div id="invModal" class="modal"><div class="box panel">
<div class="mhead"><div class="mtitle">🎒 背包与七部位装备</div><button id="closeInv" class="btn" type="button">关闭</button></div>
<div id="equipGrid" class="grid" style="margin-bottom:8px"></div>
<div id="invGrid" class="grid"></div>
<div id="itemBar" class="item" style="margin-top:8px"><b id="itemBarTitle">点击物品查看操作</b><div id="itemBtns" class="brow"></div></div>
</div></div>
<div id="skillModal" class="modal"><div class="box panel">
<div class="mhead"><div class="mtitle">📜 斗技与修炼</div><button id="closeSkill" class="btn" type="button">关闭</button></div>
<div class="tabs"><button id="tabSkill" class="tab on" type="button">七大斗技</button><button id="tabCult" class="tab" type="button">炼丹/异火/突破</button></div>
<div id="skillList" class="list"></div>
<div id="cultList" class="list" style="display:none"></div>
</div></div>
<div id="death"><h2>💀 你已陨落</h2><p>可在青山镇安全区复活</p><button id="respawn" type="button">🔄 复活</button></div>
<div id="portrait">📱<br>请将手机横屏游玩</div>
<script>
const $=id=>document.getElementById(id);
const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
const dist=(a,b,c,d)=>Math.hypot(a-c,b-d);
const rnd=(a,b)=>Math.random()*(b-a)+a;
const hash=(x,z,s=1337)=>{let h=(x*374761393+z*668265263+s*1442695041)|0;h=Math.imul(h^(h>>>13),1274126177);return((h^(h>>>16))>>>0)/4294967295;};
window.addEventListener("contextmenu",e=>e.preventDefault());

let THREE_OK=false,wantStart=false,running=false,last=0;
(function(){
 const urls=["https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js","https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js","https://unpkg.com/three@0.128.0/build/three.min.js"];
 let i=0;
 function next(){
  if(window.THREE){THREE_OK=true;if(wantStart)startGame();return;}
  if(i>=urls.length){$("err").style.display="flex";return;}
  const s=document.createElement("script");s.src=urls[i++];
  s.onload=()=>{if(window.THREE){THREE_OK=true;if(wantStart)startGame();}else next();};
  s.onerror=next;document.head.appendChild(s);
 }
 next();
})();

function tap(el,fn,hold){
 if(!el)return;let t=null,lk=0;
 const st=e=>{if(e.cancelable)e.preventDefault();e.stopPropagation();const n=Date.now();if(n-lk<110)return;lk=n;fn();if(hold){clearInterval(t);t=setInterval(fn,140);}};
 const ed=()=>{if(t){clearInterval(t);t=null;}};
 el.addEventListener("pointerdown",st,{passive:false});
 el.addEventListener("touchstart",st,{passive:false});
 ["pointerup","pointercancel","pointerleave","touchend","touchcancel"].forEach(k=>el.addEventListener(k,ed));
}

let AC=null;
function sfx(t){
 try{AC=AC||new (window.AudioContext||window.webkitAudioContext)();if(AC.state==="suspended")AC.resume();
 const o=AC.createOscillator(),g=AC.createGain();o.connect(g);g.connect(AC.destination);const n=AC.currentTime;
 if(t==="hit"){o.type="square";o.frequency.setValueAtTime(150,n);o.frequency.exponentialRampToValueAtTime(45,n+.12);g.gain.setValueAtTime(.07,n);g.gain.exponentialRampToValueAtTime(.001,n+.13);o.start(n);o.stop(n+.14);}
 else if(t==="skill"){o.type="sawtooth";o.frequency.setValueAtTime(220,n);o.frequency.exponentialRampToValueAtTime(80,n+.25);g.gain.setValueAtTime(.06,n);g.gain.exponentialRampToValueAtTime(.001,n+.26);o.start(n);o.stop(n+.27);}
 else if(t==="break"){o.type="triangle";o.frequency.setValueAtTime(330,n);o.frequency.setValueAtTime(440,n+.12);o.frequency.setValueAtTime(660,n+.24);g.gain.setValueAtTime(.09,n);g.gain.exponentialRampToValueAtTime(.001,n+.6);o.start(n);o.stop(n+.62);}
 else{o.type="sine";o.frequency.setValueAtTime(520,n);g.gain.setValueAtTime(.035,n);g.gain.exponentialRampToValueAtTime(.001,n+.09);o.start(n);o.stop(n+.1);}
 }catch(e){}
}

const W=256,H=256,Z=48,CS=16,VR=2,GRAV=24,JUMPV=8.4,PR=.3,PH=1.7,REACH=5.8;
const cv=$("gameCanvas"),fxCv=$("fxCanvas"),fxCtx=fxCv.getContext("2d"),mapCv=$("mapCanvas"),mctx=mapCv.getContext("2d");
let REN,CAM,SCENE,SUN,AMB,HEMI,SKY,CLOUDS,STARS,HL,matO,matL,matE,timeMode=0,RAY,NDC;

const BLOCKS=[
{id:0,k:"air",n:"空气",solid:0,hard:0,t:0,s:0,b:0},
{id:1,k:"grass",n:"草方块",solid:1,hard:1.1,t:0,s:1,b:2,drop:"grass",cnt:1},
{id:2,k:"dirt",n:"泥土",solid:1,hard:.9,t:2,s:2,b:2,drop:"dirt",cnt:1},
{id:3,k:"stone",n:"石头",solid:1,hard:2.4,t:3,s:3,b:3,drop:"stone",cnt:1},
{id:4,k:"wood",n:"原木",solid:1,hard:1.8,t:5,s:4,b:5,drop:"wood",cnt:1},
{id:5,k:"leaves",n:"树叶",solid:1,hard:.45,t:6,s:6,b:6,drop:"herb",cnt:1,trans:1},
{id:6,k:"ore",n:"青灵石矿",solid:1,hard:3.2,t:7,s:7,b:3,drop:"ore",cnt:2},
{id:7,k:"flame_ore",n:"异火矿",solid:1,hard:4.2,t:8,s:8,b:3,drop:"flame",cnt:1,emissive:1},
{id:8,k:"plank",n:"木板",solid:1,hard:1.5,t:9,s:9,b:9,drop:"plank",cnt:1},
{id:9,k:"sand",n:"沙块",solid:1,hard:.8,t:10,s:10,b:10,drop:"sand",cnt:1},
{id:10,k:"darkstone",n:"黑石",solid:1,hard:3.5,t:11,s:11,b:11,drop:"stone",cnt:1},
{id:11,k:"water",n:"水",solid:0,hard:0,t:12,s:12,b:12,trans:1},
{id:12,k:"lava",n:"岩浆",solid:0,hard:0,t:13,s:13,b:13,emissive:1},
{id:13,k:"mountain",n:"山岩",solid:1,hard:2.8,t:14,s:14,b:14,drop:"stone",cnt:1},
{id:14,k:"iron_ore",n:"玄铁矿",solid:1,hard:3,t:15,s:15,b:3,drop:"iron",cnt:1},
{id:15,k:"herb_block",n:"药草",solid:0,hard:.35,t:16,s:16,b:16,drop:"herb",cnt:1,trans:1}
];
const BD={};BLOCKS.forEach(b=>BD[b.id]=b);
const ITEMS={
grass:{ico:"🟩",n:"草方块",type:"block",bid:1},dirt:{ico:"🟫",n:"泥土",type:"block",bid:2},
stone:{ico:"🪨",n:"石头",type:"block",bid:3},wood:{ico:"🪵",n:"原木",type:"block",bid:4},
plank:{ico:"🟧",n:"木板",type:"block",bid:8},sand:{ico:"🟨",n:"沙块",type:"block",bid:9},
herb:{ico:"🌿",n:"药草",type:"mat"},ore:{ico:"💎",n:"青灵石",type:"mat"},iron:{ico:"⛓️",n:"玄铁",type:"mat"},
core:{ico:"💜",n:"魔核",type:"mat"},hide:{ico:"🟤",n:"兽皮",type:"mat"},bone:{ico:"🦴",n:"兽骨",type:"mat"},
blood:{ico:"🩸",n:"兽血",type:"mat"},meat:{ico:"🍖",n:"魔兽肉",type:"mat"},flame:{ico:"🔥",n:"异火碎片",type:"mat"},
scroll:{ico:"📜",n:"斗技残卷",type:"mat"},pill:{ico:"🧪",n:"聚气散",type:"use"},heal:{ico:"❤️",n:"回血丹",type:"use"}
};
const QUAL=[{n:"普通",c:"#b8c2cc",m:1},{n:"优秀",c:"#4cd964",m:1.25},{n:"稀有",c:"#3a9dff",m:1.55},{n:"史诗",c:"#bd6cff",m:1.95},{n:"传说",c:"#ffb020",m:2.5}];
const SLOTS=["weapon","helmet","chest","legs","boots","ring","necklace"];
const SLOT_CN={weapon:"武器",helmet:"头盔",chest:"胸甲",legs:"护腿",boots:"鞋子",ring:"戒指",necklace:"项链"};
const ENAMES={weapon:["木剑","玄铁重尺","青锋剑","焰陨尺","佛怒火莲尺"],helmet:["布帽","铁盔","青鳞盔","异火冠","帝品圣盔"],chest:["粗布衣","玄重甲","青鳞甲","地心甲","苍穹圣甲"],legs:["布裤","铁护腿","青鳞腿","焰纹腿","帝尊战腿"],boots:["草鞋","铁靴","踏云靴","火麟靴","虚空帝靴"],ring:["纳戒","青灵戒","骨灵戒","异火戒","帝品纳戒"],necklace:["兽牙项链","灵玉吊坠","魔核项链","魂殿坠","圣灵项圈"]};
function makeEquip(slot,q,tier){
 const Q=QUAL[q],names=ENAMES[slot],idx=Math.min(names.length-1,Math.floor((Math.max(1,tier)-1)/2)),sc=Q.m*(.85+tier*.26);
 const eq={uid:"e"+Date.now().toString(36)+(Math.random()*1e6|0),slot,q,tier,name:Q.n+"·"+names[idx],ico:slot==="weapon"?"⚔️":slot==="helmet"?"🪖":slot==="chest"?"🛡️":slot==="legs"?"👖":slot==="boots"?"👢":slot==="ring"?"💍":"📿",atk:0,def:0,hp:0,qi:0,crit:0,spd:0,desc:""};
 const r1=Math.random(),r2=Math.random();
 if(slot==="weapon"){eq.atk=Math.round((8+tier*6)*sc);eq.crit=+(r1*Q.m*4).toFixed(1);}
 else if(slot==="helmet"){eq.def=Math.round((3+tier*3)*sc);eq.hp=Math.round((15+tier*10)*sc);}
 else if(slot==="chest"){eq.def=Math.round((5+tier*4)*sc);eq.hp=Math.round((25+tier*18)*sc);}
 else if(slot==="legs"){eq.def=Math.round((4+tier*3)*sc);eq.hp=Math.round((18+tier*12)*sc);}
 else if(slot==="boots"){eq.def=Math.round((2+tier*2)*sc);eq.spd=+(.08*Q.m+tier*.015).toFixed(2);}
 else if(slot==="ring"){eq.qi=Math.round((18+tier*14)*sc);eq.atk=Math.round((2+tier*2)*sc);}
 else{eq.hp=Math.round((15+tier*10)*sc);eq.def=Math.round((2+tier*2)*sc);eq.atk=Math.round((3+tier*3)*sc);}
 if(r2>.55)eq.atk+=Math.round(2+tier*2*Q.m);
 if(r2<.35)eq.qi+=Math.round(10+tier*8*Q.m);
 eq.desc=`攻+${eq.atk} 防+${eq.def} 血+${eq.hp} 气+${eq.qi} 暴+${eq.crit}% 速+${eq.spd}`;return eq;
}

const REALMS=["斗之气","斗者","斗师","大斗师","斗灵","斗王","斗皇","斗宗","斗尊","半圣","斗圣","斗帝"];
const ZONES=[
{n:"青山镇",max:26,minR:0,m1:1,m2:2},
{n:"魔兽山脉",max:56,minR:1,m1:2,m2:4},
{n:"加玛帝国外围",max:86,minR:3,m1:4,m2:6},
{n:"塔戈尔沙漠",max:114,minR:5,m1:6,m2:7},
{n:"黑角域",max:999,minR:7,m1:7,m2:9}
];
function zoneAt(x,z){const d=Math.hypot(x-W/2,z-H/2);for(let i=0;i<ZONES.length;i++)if(d<=ZONES[i].max)return{idx:i,...ZONES[i]};return{idx:ZONES.length-1,...ZONES[ZONES.length-1]};}
const realmName=(i,s)=>i===0?`斗之气 ${s}段`:i===11&&s>=9?"斗帝 圆满":`${REALMS[i]} ${s}星`;
const needXp=(i,s)=>Math.round(90+i*80+s*20);
function baseStats(i,s,f){return{hp:Math.round(110+i*135+s*14+f*16),qi:Math.round(110+i*98+s*10+f*13),atk:Math.round(16+i*27+s*4+f*7),def:Math.round(4+i*12+s*2+f*3),spd:4.6+i*.08+s*.015,sm:1+i*.25+s*.035+f*.08,qcost:clamp(1-i*.035,.62,1)};}

const inv={items:[],eq:{weapon:null,helmet:null,chest:null,legs:null,boots:null,ring:null,necklace:null}};
function invAdd(k,c=1){if(!ITEMS[k]||c<=0)return true;const e=inv.items.find(it=>it.k==="s"&&it.id===k);if(e){e.c+=c;return true;}if(inv.items.length<28){inv.items.push({k:"s",id:k,c});return true;}return false;}
function invAddEq(eq){if(inv.items.length>=28)return false;inv.items.push({k:"e",eq});return true;}
function invCount(k){return inv.items.filter(it=>it.k==="s"&&it.id===k).reduce((a,b)=>a+b.c,0);}
function invRemove(k,c=1){const i=inv.items.findIndex(it=>it.k==="s"&&it.id===k);if(i<0)return false;inv.items[i].c-=c;if(inv.items[i].c<=0)inv.items.splice(i,1);return true;}
function eqBonus(){let atk=0,def=0,hp=0,qi=0,crit=0,spd=0;for(const s of SLOTS){const e=inv.eq[s];if(!e)continue;atk+=e.atk||0;def+=e.def||0;hp+=e.hp||0;qi+=e.qi||0;crit+=e.crit||0;spd+=e.spd||0;}return{atk,def,hp,qi,crit,spd};}

const chunks=new Map(),edits=new Map(),dirty=new Set();
const ckey=(cx,cz)=>cx+","+cz;
const inW=(x,y,z)=>x>=0&&x<W&&y>=0&&y<Z&&z>=0&&z<H;
function getBiome(wx,wz){
 const zn=zoneAt(wx,wz),n=Math.sin(wx*.045)*Math.cos(wz*.045)+Math.sin((wx+wz)*.025)*.7;
 let b="plains";
 if(zn.idx===0)b=n>.25?"forest":(Math.abs(n)<.15?"river":"plains");
 else if(zn.idx===1)b=n>.05?"mountain":"forest";
 else if(zn.idx===2)b=n>.35?"mountain":(n<-.2?"lake":"plains");
 else if(zn.idx===3)b=n>.45?"lava":"desert";
 else b=n>.2?"mountain":(n<-.1?"lava":"dark");
 return{zn,biome:b};
}
function calcHeight(wx,wz){
 const{biome}=getBiome(wx,wz),d=Math.hypot(wx-W/2,wz-H/2);let h=5;
 if(biome==="plains")h=5+Math.round(Math.sin(wx*.08)*Math.cos(wz*.08)*1.2);
 else if(biome==="forest")h=6+Math.round(Math.sin(wx*.1)*Math.cos(wz*.09)*1.8);
 else if(biome==="mountain")h=11+Math.round(Math.abs(Math.sin(wx*.07)+Math.cos(wz*.07))*4+hash(wx>>1,wz>>1,707)*2);
 else if(biome==="river"||biome==="lake")h=3;
 else if(biome==="desert")h=5+Math.round(Math.sin(wx*.05)*Math.cos(wz*.05)*1.3);
 else if(biome==="lava")h=6+Math.round(hash(wx>>1,wz>>1,808)*3);
 else h=8+Math.round(Math.sin(wx*.09)*Math.cos(wz*.09)*2.5);
 if(d<7)h=6;return clamp(h,2,Z-8);
}
const isCave=(wx,y,wz)=>y>=2&&Math.sin(wx*.17)*Math.cos(y*.32)*Math.sin(wz*.17)+Math.cos((wx+wz)*.11+y*.2)*.5>.42;
const cIdx=(lx,y,lz)=>(y*CS+lz)*CS+lx;
function genChunk(cx,cz){
 const arr=new Uint8Array(CS*Z*CS),bx=cx*CS,bz=cz*CS;
 for(let lz=0;lz<CS;lz++)for(let lx=0;lx<CS;lx++){
  const wx=bx+lx,wz=bz+lz;if(wx<0||wz<0||wx>=W||wz>=H)continue;
  const{biome}=getBiome(wx,wz),h=calcHeight(wx,wz),r1=hash(wx,wz,101),r2=hash(wx,wz,202),r3=hash(wx,wz,303);
  for(let y=0;y<=h;y++){
   let id=3;
   if(isCave(wx,y,wz)&&y>2&&y<h-2)id=0;
   else if(y===h){if(biome==="desert")id=9;else if(biome==="dark"||biome==="lava")id=10;else if(biome==="mountain")id=13;else if(biome==="river"||biome==="lake")id=2;else id=1;}
   else if(y>=h-2)id=biome==="desert"?9:(biome==="mountain"?13:2);
   else{if(biome==="lava"&&y<=3)id=12;else if(r2<.025&&y<h-4)id=7;else if(r2<.085&&y<h-3)id=6;else if(r2>.9&&y<h-2)id=14;else id=biome==="mountain"?13:3;}
   arr[cIdx(lx,y,lz)]=id;
  }
  if((biome==="river"||biome==="lake")&&h<5)for(let y=h+1;y<=5;y++)if(arr[cIdx(lx,y,lz)]===0)arr[cIdx(lx,y,lz)]=11;
  if((biome==="mountain"||biome==="dark")&&r3<.035&&h+1<Z)arr[cIdx(lx,h,lz)]=r3<.014?7:6;
  const d=Math.hypot(wx-W/2,wz-H/2);
  if(d>7&&(biome==="plains"||biome==="forest")&&r1>.91){
   const th=3+Math.floor(r2*2),by=h+1;
   if(by+th+2<Z){
    for(let ty=0;ty<th;ty++)arr[cIdx(lx,by+ty,lz)]=4;
    const top=by+th;
    for(let dx=-2;dx<=2;dx++)for(let dz=-2;dz<=2;dz++)for(let dy=0;dy<=2;dy++){
     if(Math.abs(dx)===2&&Math.abs(dz)===2&&dy>0)continue;
     const lx2=lx+dx,lz2=lz+dz,ly2=top+dy;
     if(lx2>=0&&lx2<CS&&lz2>=0&&lz2<CS&&ly2<Z&&arr[cIdx(lx2,ly2,lz2)]===0)arr[cIdx(lx2,ly2,lz2)]=5;
    }
   }
  }else if(d>7&&(biome==="plains"||biome==="forest")&&r1>.78&&r3>.55){
   if(h+1<Z&&arr[cIdx(lx,h+1,lz)]===0)arr[cIdx(lx,h+1,lz)]=15;
  }
 }
 for(const[k,id]of edits){const[x,y,z]=k.split(",").map(Number);if(Math.floor(x/CS)===cx&&Math.floor(z/CS)===cz&&inW(x,y,z))arr[cIdx(x-cx*CS,y,z-cz*CS)]=id;}
 return arr;
}
function getChunk(cx,cz){const k=ckey(cx,cz);let c=chunks.get(k);if(!c){c={cx,cz,data:genChunk(cx,cz),meshes:null};chunks.set(k,c);}return c;}
function getB(x,y,z){if(!inW(x,y,z))return 0;const cx=Math.floor(x/CS),cz=Math.floor(z/CS),c=getChunk(cx,cz);return c.data[cIdx(x-cx*CS,y,z-cz*CS)];}
function peekB(x,y,z){if(!inW(x,y,z))return 0;const cx=Math.floor(x/CS),cz=Math.floor(z/CS),c=chunks.get(ckey(cx,cz));return c?c.data[cIdx(x-cx*CS,y,z-cz*CS)]:0;}
const solid=(x,y,z)=>{const id=getB(x,y,z);return BD[id]?BD[id].solid!==0:false;};
function topY(x,z){if(x<0||z<0||x>=W||z>=H)return 0;const cx=Math.floor(x/CS),cz=Math.floor(z/CS),c=getChunk(cx,cz),lx=x-cx*CS,lz=z-cz*CS;for(let y=Z-1;y>=0;y--){const id=c.data[cIdx(lx,y,lz)];if(BD[id]&&BD[id].solid)return y+1;}return 0;}
function setBlock(x,y,z,id,save=true){if(!inW(x,y,z))return false;const cx=Math.floor(x/CS),cz=Math.floor(z/CS),c=getChunk(cx,cz);c.data[cIdx(x-cx*CS,y,z-cz*CS)]=id;if(save)edits.set(`${x},${y},${z}`,id);dirty.add(ckey(cx,cz));if(x%CS===0)dirty.add(ckey(cx-1,cz));if(x%CS===CS-1)dirty.add(ckey(cx+1,cz));if(z%CS===0)dirty.add(ckey(cx,cz-1));if(z%CS===CS-1)dirty.add(ckey(cx,cz+1));return true;}

const FACES=[{d:[0,1,0],c:[[0,1,1],[1,1,1],[1,1,0],[0,1,0]],tk:"t"},{d:[0,-1,0],c:[[0,0,0],[1,0,0],[1,0,1],[0,0,1]],tk:"b"},{d:[1,0,0],c:[[1,0,1],[1,0,0],[1,1,0],[1,1,1]],tk:"s"},{d:[-1,0,0],c:[[0,0,0],[0,0,1],[0,1,1],[0,1,0]],tk:"s"},{d:[0,0,1],c:[[0,0,1],[1,0,1],[1,1,1],[0,1,1]],tk:"s"},{d:[0,0,-1],c:[[1,0,0],[0,0,0],[0,1,0],[1,1,0]],tk:"s"}];
function makeAtlas(){
 const c=document.createElement("canvas");c.width=128;c.height=128;const g=c.getContext("2d");
 const dr=(i,fn)=>{g.save();g.translate((i%8)*16,Math.floor(i/8)*16);g.beginPath();g.rect(0,0,16,16);g.clip();fn(g);g.restore();};
 const nf=(b,sp)=>{g.fillStyle=b;g.fillRect(0,0,16,16);for(let i=0;i<45;i++){g.fillStyle=sp[Math.floor(Math.random()*sp.length)];g.fillRect(Math.floor(Math.random()*16),Math.floor(Math.random()*16),1+(Math.random()>.7?1:0),1);}};
 dr(0,g=>nf("#4ea64f",["#57b858","#469747","#63c464"]));
 dr(1,g=>{nf("#7d5233",["#6d462a","#8a5c3b","#604026"]);g.fillStyle="#4ea64f";g.fillRect(0,0,16,4);});
 dr(2,g=>nf("#7d5233",["#6d462a","#8a5c3b","#604026"]));
 dr(3,g=>nf("#808991",["#6f7880","#939ca5","#5f676f"]));
 dr(4,g=>{g.fillStyle="#6b4626";g.fillRect(0,0,16,16);g.fillStyle="#57381d";for(let x=1;x<16;x+=4)g.fillRect(x,0,2,16);});
 dr(5,g=>{g.fillStyle="#a87b4c";g.fillRect(0,0,16,16);g.strokeStyle="#6b4626";g.strokeRect(2.5,2.5,11,11);});
 dr(6,g=>nf("#2c7a45",["#215f35","#3b9456","#184a29"]));
 dr(7,g=>{nf("#757f88",["#636c74","#89939c"]);g.fillStyle="#5ff2d6";g.fillRect(3,3,2,2);g.fillRect(10,5,2,2);g.fillRect(6,11,2,2);});
 dr(8,g=>{nf("#3d3338",["#2d2529","#4d4046"]);g.fillStyle="#ff8a3d";g.fillRect(3,4,2,2);g.fillRect(10,3,2,2);g.fillRect(7,9,3,2);});
 dr(9,g=>{g.fillStyle="#c4925a";g.fillRect(0,0,16,16);g.fillStyle="#9c6d3e";g.fillRect(0,4,16,1);g.fillRect(0,9,16,1);g.fillRect(0,14,16,1);});
 dr(10,g=>nf("#dec57a",["#cfb467","#eed68c","#c4aa62"]));
 dr(11,g=>nf("#3c3740",["#2c2830","#4d4752","#5a4f63"]));
 dr(12,g=>nf("#2b6fb8",["#3e84cc","#1f579c","#5ca0e6"]));
 dr(13,g=>nf("#d94a1e",["#ff7b24","#ffb020","#a82c0e"]));
 dr(14,g=>nf("#68737d",["#56606a","#7c8791","#4a535c"]));
 dr(15,g=>{nf("#757f88",["#636c74","#89939c"]);g.fillStyle="#d9a066";g.fillRect(3,3,2,2);g.fillRect(10,6,2,2);g.fillRect(5,11,2,2);});
 dr(16,g=>{g.fillStyle="#285e36";g.fillRect(0,0,16,16);g.fillStyle="#7cf08b";g.fillRect(5,4,2,8);g.fillRect(9,5,2,7);g.fillStyle="#d4ff99";g.fillRect(6,2,4,3);});
 const t=new THREE.CanvasTexture(c);t.magFilter=THREE.NearestFilter;t.minFilter=THREE.NearestFilter;t.generateMipmaps=false;return t;
}
const tileUV=i=>{const col=i%8,row=Math.floor(i/8);return{u0:(col*16)/128+.001,u1:((col+1)*16)/128-.001,vT:1-(row*16)/128-.001,vB:1-((row+1)*16)/128+.001};};

const rayMeshes=[];
function buildChunk(cx,cz){
 if(!SCENE||cx<0||cz<0||cx*CS>=W||cz*CS>=H)return;
 const c=getChunk(cx,cz),bx=cx*CS,bz=cz*CS;
 const bk={o:{p:[],n:[],u:[],i:[]},l:{p:[],n:[],u:[],i:[]},e:{p:[],n:[],u:[],i:[]}};
 for(let lz=0;lz<CS;lz++)for(let lx=0;lx<CS;lx++){
  const wx=bx+lx,wz=bz+lz;if(wx>=W||wz>=H)continue;
  for(let y=0;y<Z;y++){
   const id=c.data[cIdx(lx,y,lz)];if(!id)continue;const def=BD[id];if(!def)continue;
   const bk2=def.emissive?bk.e:(def.trans?bk.l:bk.o);
   for(const f of FACES){
    const nx=wx+f.d[0],ny=y+f.d[1],nz=wz+f.d[2];
    if(f.d[1]===-1&&y===0)continue;
    const nid=peekB(nx,ny,nz),nd=BD[nid];
    if(nd&&nd.solid&&!nd.trans)continue;
    if(id===5&&nid===5)continue;if(id===11&&nid===11)continue;
    const uv=tileUV(def[f.tk]),bi=bk2.p.length/3;
    const uvs=[[uv.u0,uv.vB],[uv.u1,uv.vB],[uv.u1,uv.vT],[uv.u0,uv.vT]];
    for(let k=0;k<4;k++){bk2.p.push(wx+f.c[k][0],y+f.c[k][1],wz+f.c[k][2]);bk2.n.push(f.d[0],f.d[1],f.d[2]);bk2.u.push(uvs[k][0],uvs[k][1]);}
    bk2.i.push(bi,bi+1,bi+2,bi,bi+2,bi+3);
   }
  }
 }
 if(c.meshes)for(const m of c.meshes){SCENE.remove(m);m.geometry.dispose();}
 const ms=[];
 const add=(b,mat,sh)=>{if(!b.i.length)return;const geo=new THREE.BufferGeometry();geo.setAttribute("position",new THREE.Float32BufferAttribute(b.p,3));geo.setAttribute("normal",new THREE.Float32BufferAttribute(b.n,3));geo.setAttribute("uv",new THREE.Float32BufferAttribute(b.u,2));geo.setIndex(b.i);geo.computeBoundingSphere();const m=new THREE.Mesh(geo,mat);m.castShadow=sh;m.receiveShadow=true;SCENE.add(m);ms.push(m);};
 add(bk.o,matO,true);add(bk.e,matE,false);add(bk.l,matL,false);
 c.meshes=ms;dirty.delete(ckey(cx,cz));
 rayMeshes.length=0;for(const ch of chunks.values())if(ch.meshes)for(const m of ch.meshes)rayMeshes.push(m);
}
function updateChunks(px,pz,force=false){
 const pcx=Math.floor(px/CS),pcz=Math.floor(pz/CS);
 for(let dz=-VR;dz<=VR;dz++)for(let dx=-VR;dx<=VR;dx++){
  const cx=pcx+dx,cz=pcz+dz;if(cx<0||cz<0||cx*CS>=W||cz*CS>=H)continue;
  const k=ckey(cx,cz);if(force||!chunks.has(k)){getChunk(cx,cz);if(force)buildChunk(cx,cz);else dirty.add(k);}
 }
 for(const[k,c]of Array.from(chunks.entries())){
  if(Math.abs(c.cx-pcx)>VR+2||Math.abs(c.cz-pcz)>VR+2){if(c.meshes)for(const m of c.meshes){SCENE.remove(m);m.geometry.dispose();}chunks.delete(k);}
 }
}

const fxRings=[],nukes=[],scorches=[],floats=[],dropsList=[],mobs=[];
function addRing(x,y,z,r,color,life=.35){const m=new THREE.Mesh(new THREE.RingGeometry(Math.max(.1,r*.7),Math.max(.2,r),24),new THREE.MeshBasicMaterial({color,transparent:true,opacity:.85,side:THREE.DoubleSide}));m.rotation.x=-Math.PI/2;m.position.set(x,y,z);SCENE.add(m);fxRings.push({m,life,max:life});}
function addBurst(x,y,z,r,color,life=.45){const m=new THREE.Mesh(new THREE.SphereGeometry(r,12,10),new THREE.MeshBasicMaterial({color,transparent:true,opacity:.7}));m.position.set(x,y,z);SCENE.add(m);fxRings.push({m,life,max:life,exp:1});}
function addScorch(x,z,r){const m=new THREE.Mesh(new THREE.CircleGeometry(r,24),new THREE.MeshBasicMaterial({color:0x120c0a,transparent:true,opacity:.72,side:THREE.DoubleSide}));m.rotation.x=-Math.PI/2;m.position.set(x,topY(Math.floor(x),Math.floor(z))+.06,z);SCENE.add(m);scorches.push({m,life:12});}
function addFloat(x,y,z,text,color,crit=false){floats.push({x,y,z,text,color,crit,life:.95,vy:1.5});if(floats.length>60)floats.shift();}
function updateFX(dt){
 for(let i=fxRings.length-1;i>=0;i--){const r=fxRings[i];r.life-=dt;const t=1-r.life/r.max;r.m.material.opacity=clamp(r.life/r.max,0,1)*.85;r.m.scale.setScalar(r.exp?1+t*1.6:1+t*.35);if(r.life<=0){SCENE.remove(r.m);r.m.geometry.dispose();r.m.material.dispose();fxRings.splice(i,1);}}
 for(let i=nukes.length-1;i>=0;i--){const n=nukes[i];n.t-=dt;n.g.rotation.y+=dt*5;n.g.position.y=n.y+.8+Math.sin(performance.now()*.02)*.12;if(n.t<=0){SCENE.remove(n.g);n.g.traverse(o=>{if(o.isMesh){o.geometry.dispose();o.material.dispose();}});addBurst(n.x,n.y+.5,n.z,2.8,0xff6b2b,.5);addRing(n.x,n.y+.1,n.z,n.r,0xffd36b,.55);addScorch(n.x,n.z,n.r*.75);nukes.splice(i,1);}}
 for(let i=scorches.length-1;i>=0;i--){const s=scorches[i];s.life-=dt;s.m.material.opacity=Math.min(.72,s.life*.12);if(s.life<=0){SCENE.remove(s.m);s.m.geometry.dispose();s.m.material.dispose();scorches.splice(i,1);}}
 for(let i=floats.length-1;i>=0;i--){floats[i].life-=dt;floats[i].y+=floats[i].vy*dt;if(floats[i].life<=0)floats.splice(i,1);}
}
function spawnDrop(x,y,z,itemId,cnt=1){const m=new THREE.Mesh(new THREE.BoxGeometry(.28,.28,.28),new THREE.MeshLambertMaterial({color:0xffd36b}));m.position.set(x,y,z);SCENE.add(m);dropsList.push({k:"s",id:itemId,c:cnt,x,y,z,vy:3,m,life:50,delay:.4});if(dropsList.length>40){const o=dropsList.shift();SCENE.remove(o.m);}}
function spawnEquipDrop(x,y,z,eq){const q=QUAL[eq.q]||QUAL[0];const m=new THREE.Mesh(new THREE.OctahedronGeometry(.26,0),new THREE.MeshLambertMaterial({color:new THREE.Color(q.c)}));m.position.set(x,y,z);SCENE.add(m);dropsList.push({k:"e",eq,x,y,z,vy:3,m,life:60,delay:.4});}
function updateDrops(dt){
 for(let i=dropsList.length-1;i>=0;i--){
  const d=dropsList[i];d.life-=dt;d.delay-=dt;d.vy-=GRAV*.85*dt;d.y+=d.vy*dt;
  const gy=topY(Math.floor(d.x),Math.floor(d.z))+.25;if(d.y<gy){d.y=gy;d.vy=0;}
  d.m.position.set(d.x,d.y+Math.sin(performance.now()*.005+i)*.07,d.z);d.m.rotation.y+=dt*2;
  if(d.life<=0){SCENE.remove(d.m);dropsList.splice(i,1);continue;}
  if(!P.dead&&d.delay<=0&&dist(P.x,P.z,d.x,d.z)<1.35&&Math.abs(P.y-d.y)<2.3){
   const ok=d.k==="s"?invAdd(d.id,d.c):invAddEq(d.eq);
   if(ok){UI.msg("拾取："+(d.k==="s"?ITEMS[d.id].ico+ITEMS[d.id].n+"×"+d.c:d.eq.ico+d.eq.name));SCENE.remove(d.m);dropsList.splice(i,1);}
  }
 }
}

let jx=0,jy=0,camYaw=0,camPitch=.4;
const keys={};
const P={
 x:W/2+.5,y:7,z:H/2+.5,vy:0,onG:true,fallY:7,face:0,spd:4.6,sprint:false,sprintT:0,
 hp:110,mhp:110,qi:110,mqi:110,xp:0,ri:0,rs:3,flame:0,atk:16,def:4,crit:5,qcost:1,sm:1,
 inv:0,hurt:0,dead:false,view:0,acd:0,mesh:null,walk:0,aura:null,wingL:null,wingR:null,flying:false,charging:null,chargeT:0,
 recalc(fill=false){const b=baseStats(this.ri,this.rs,this.flame),e=eqBonus();this.mhp=b.hp+e.hp;this.mqi=b.qi+e.qi;this.atk=b.atk+e.atk;this.def=b.def+e.def;this.spd=b.spd+e.spd*.45;this.sm=b.sm;this.qcost=b.qcost;this.crit=5+e.crit;if(this.ri<5)this.flying=false;if(fill){this.hp=this.mhp;this.qi=this.mqi;}else{this.hp=Math.min(this.hp,this.mhp);this.qi=Math.min(this.qi,this.mqi);}},
 hit(raw){if(this.dead||this.inv>0)return;const d=Math.max(1,Math.round(raw*(1-this.def/(this.def+150))));this.hp=Math.max(0,this.hp-d);this.hurt=.28;this.inv=.35;addFloat(this.x,this.y+1.9,this.z,"-"+d,"#ff6b6b");sfx("hit");if(this.hp<=0){this.dead=true;this.vy=0;this.flying=false;$("death").style.display="flex";}},
 respawn(){this.dead=false;this.x=W/2+.5;this.z=H/2+.5;this.y=topY(W/2,H/2);this.vy=0;this.onG=true;this.fallY=this.y;this.hp=this.mhp;this.qi=this.mqi;this.inv=2;$("death").style.display="none";UI.msg("已在青山镇安全区复活",true);},
 jump(){if(this.dead)return;if(this.ri>=5&&this.flying){this.vy=6.2;return;}if(this.onG){this.vy=JUMPV;this.onG=false;this.fallY=this.y;}},
 sprintNow(){if(this.dead)return;if(this.flying){this.vy=-5.5;return;}this.sprint=true;this.sprintT=3.2;UI.msg("💨冲刺",true);},
 toggleFly(){if(this.dead||this.ri<5)return;this.flying=!this.flying;this.vy=0;UI.msg(this.flying?"🪽斗气化翼：飞行开启":"🪽飞行关闭",true);},
 toggleView(){this.view=1-this.view;if(this.mesh)this.mesh.visible=this.view===0;$("viewTag").textContent=this.view===0?"第三人称":"第一人称";}
};
function makePlayerMesh(){
 const g=new THREE.Group(),mc=new THREE.MeshLambertMaterial({color:0x161d2b}),mp=new THREE.MeshLambertMaterial({color:0x12141c}),ms=new THREE.MeshLambertMaterial({color:0xe5b08a}),mh=new THREE.MeshLambertMaterial({color:0x141414}),mb=new THREE.MeshLambertMaterial({color:0xb03426});
 const lg=new THREE.BoxGeometry(.24,.72,.24),lL=new THREE.Mesh(lg,mp);lL.position.set(-.14,.36,0);const lR=new THREE.Mesh(lg,mp);lR.position.set(.14,.36,0);
 const body=new THREE.Mesh(new THREE.BoxGeometry(.56,.72,.3),mc);body.position.set(0,1.08,0);
 const belt=new THREE.Mesh(new THREE.BoxGeometry(.6,.12,.34),mb);belt.position.set(0,.78,0);
 const ag=new THREE.BoxGeometry(.2,.68,.22),aL=new THREE.Mesh(ag,mc);aL.position.set(-.42,1.08,0);const aR=new THREE.Mesh(ag,mc);aR.position.set(.42,1.08,0);
 const head=new THREE.Mesh(new THREE.BoxGeometry(.46,.46,.46),ms);head.position.set(0,1.72,0);
 const hair=new THREE.Mesh(new THREE.BoxGeometry(.5,.16,.5),mh);hair.position.set(0,1.95,0);
 g.add(lL,lR,body,belt,aL,aR,head,hair);
 const au=new THREE.Mesh(new THREE.RingGeometry(.62,.84,20),new THREE.MeshBasicMaterial({color:0x66f0ff,transparent:true,opacity:.32,side:THREE.DoubleSide}));au.rotation.x=-Math.PI/2;au.position.y=.06;au.visible=false;g.add(au);P.aura=au;
 const wMat=new THREE.MeshBasicMaterial({color:0x66f0ff,transparent:true,opacity:.72,side:THREE.DoubleSide});
 const wL=new THREE.Mesh(new THREE.ConeGeometry(.38,1.5,4),wMat);wL.rotation.z=Math.PI/2.6;wL.position.set(-.7,1.35,-.15);wL.visible=false;
 const wR=new THREE.Mesh(new THREE.ConeGeometry(.38,1.5,4),wMat);wR.rotation.z=-Math.PI/2.6;wR.position.set(.7,1.35,-.15);wR.visible=false;
 g.add(wL,wR);P.wingL=wL;P.wingR=wR;g.traverse(o=>{if(o.isMesh){o.castShadow=true;o.receiveShadow=true;}});
 g.userData={lL,lR,aL,aR};SCENE.add(g);P.mesh=g;
}
function hitBox(x,y,z){const r=PR,h=PH,mx0=Math.floor(x-r),mx1=Math.floor(x+r),my0=Math.floor(y),my1=Math.floor(y+h),mz0=Math.floor(z-r),mz1=Math.floor(z+r);for(let by=my0;by<=my1;by++)for(let bz=mz0;bz<=mz1;bz++)for(let bx=mx0;bx<=mx1;bx++){if(solid(bx,by,bz)&&x+r>bx&&x-r<bx+1&&y+h>by&&y<by+1&&z+r>bz&&z-r<bz+1)return{by};}return null;}
function checkZone(x,z){const zn=zoneAt(x,z);if(P.ri<zn.minR){UI.msg(`⛔需要【${REALMS[zn.minR]}】境界才能进入${zn.n}`);return false;}return true;}
function updatePlayer(dt){
 if(P.dead)return;
 if(P.inv>0)P.inv-=dt;if(P.hurt>0)P.hurt-=dt;if(P.acd>0)P.acd-=dt;
 if(P.sprintT>0){P.sprintT-=dt;if(P.sprintT<=0)P.sprint=false;}
 let ix=jx,iy=jy;if(Math.abs(ix)<.1&&Math.abs(iy)<.1){ix=(keys.d?1:0)-(keys.a?1:0);iy=(keys.s?1:0)-(keys.w?1:0);}
 const fx=-Math.sin(camYaw),fz=-Math.cos(camYaw),rx=Math.cos(camYaw),rz=-Math.sin(camYaw);
 let mx=fx*(-iy)+rx*ix,mz=fz*(-iy)+rz*ix,ml=Math.hypot(mx,mz);
 if(ml>.05){
  mx/=ml;mz/=ml;P.face=Math.atan2(mx,mz);const sp=(P.sprint?P.spd*1.55:P.spd)*(P.flying?1.6:1);
  const nx=clamp(P.x+mx*sp*dt,1.5,W-1.5),nz=clamp(P.z+mz*sp*dt,1.5,H-1.5);
  if(checkZone(nx,P.z)&&(P.flying||!hitBox(nx,P.y,P.z)))P.x=nx;
  if(checkZone(P.x,nz)&&(P.flying||!hitBox(P.x,P.y,nz)))P.z=nz;
  P.walk+=dt*(P.sprint?14:9);
 }else P.walk=0;
 if(P.flying){P.vy*=.85;P.y=clamp(P.y+P.vy*dt,1,Z-2);P.onG=false;}
 else{
  P.vy-=GRAV*dt;let ny=P.y+P.vy*dt;if(ny<0){ny=0;P.vy=0;}
  if(P.vy<=0){
   const h=hitBox(P.x,ny,P.z);
   if(h){const top=h.by+1;if(!P.onG){const fd=P.fallY-top;if(fd>4.8){const d=Math.max(1,Math.round((fd-3.5)*4.2));addFloat(P.x,top+2,P.z,"坠落-"+d,"#ff8a3d");P.hit(d);}}ny=top;P.vy=0;P.onG=true;P.fallY=ny;}
   else P.onG=false;
  }else{const h=hitBox(P.x,ny,P.z);if(h){ny=h.by-PH-.01;P.vy=0;}P.onG=false;}
  P.y=ny;
 }
 const bx=Math.floor(P.x),bz=Math.floor(P.z),by=Math.floor(P.y);
 if(getB(bx,by,bz)===12)P.hit(18*dt*6);
 P.qi=Math.min(P.mqi,P.qi+10*dt);
 if(P.charging==="fonu"){P.chargeT=Math.min(1.4,P.chargeT+dt);const fx2=Math.sin(P.face),fz2=Math.cos(P.face);if(Math.random()<.25)addRing(P.x+fx2*1.8,P.y+1.2,P.z+fz2*1.8,.4+P.chargeT*.6,0xff7b24,.14);}
}
function updatePlayerMesh(){
 if(!P.mesh)return;
 P.mesh.position.set(P.x,P.y,P.z);P.mesh.rotation.y=P.face;
 const w=Math.abs(jx)>.1||Math.abs(jy)>.1||keys.w||keys.a||keys.s||keys.d,sw=w?Math.sin(P.walk)*.65:0,ud=P.mesh.userData;
 if(ud.lL)ud.lL.rotation.x=sw;if(ud.lR)ud.lR.rotation.x=-sw;
 if(ud.aL)ud.aL.rotation.x=-sw*.8;
 if(ud.aR){ud.aR.rotation.x=sw*.8;if(P.acd>.12)ud.aR.rotation.x=-1.4;}
 if(P.aura)P.aura.visible=P.flame>0||P.ri>=5;
 if(P.wingL&&P.wingR){P.wingL.visible=P.wingR.visible=P.ri>=5;if(P.wingL.visible){const flap=P.flying?Math.sin(performance.now()*.012)*.25:0;P.wingL.rotation.z=Math.PI/2.6+flap;P.wingR.rotation.z=-Math.PI/2.6-flap;}}
}

const TIER=["","一阶","二阶","三阶","四阶","五阶","六阶","七阶","八阶","九阶"];
const MOB_TYPES=[
{n:"魔兔",t:1,c:0xa88a7a,shape:0},{n:"青狼",t:2,c:0x4b7a8b,shape:0},
{n:"铁甲兽",t:3,c:0x757f88,shape:1},{n:"赤焰虎",t:4,c:0xc44b2a,shape:0},
{n:"风灵狐",t:5,c:0x5fb8a8,shape:0},{n:"暗影魔豹",t:6,c:0x3a2f4d,shape:0},
{n:"紫晶翼狮王",t:7,c:0x9b5de5,shape:2,boss:1},{n:"远古龙蜥",t:8,c:0x8b2e2e,shape:1},
{n:"九幽冥凤",t:9,c:0x4a2a6b,shape:2,boss:1}
];
function makeMobMesh(def,tier){
 const g=new THREE.Group(),sc=def.boss?1.45+tier*.12:(.72+tier*.11);
 const bm=new THREE.MeshLambertMaterial({color:def.c}),em=new THREE.MeshBasicMaterial({color:tier>=7?0xffd36b:0xff4d4d});
 if(def.shape===1){
  const b=new THREE.Mesh(new THREE.BoxGeometry(1.1,.85,1.3),bm);b.position.y=.7;g.add(b);
  const h=new THREE.Mesh(new THREE.BoxGeometry(.6,.5,.55),bm);h.position.set(0,.85,.8);g.add(h);
  const e1=new THREE.Mesh(new THREE.BoxGeometry(.1,.1,.08),em);e1.position.set(-.16,.92,1.08);const e2=e1.clone();e2.position.x=.16;g.add(e1,e2);
 }else{
  const b=new THREE.Mesh(new THREE.BoxGeometry(.85,.68,1.1),bm);b.position.y=.62;g.add(b);
  const h=new THREE.Mesh(new THREE.SphereGeometry(.38,8,6),bm);h.position.set(0,.92,.58);g.add(h);
  const e1=new THREE.Mesh(new THREE.BoxGeometry(.11,.09,.08),em);e1.position.set(-.14,.98,.94);const e2=e1.clone();e2.position.x=.14;g.add(e1,e2);
 }
 const hm=new THREE.MeshLambertMaterial({color:tier>=6?0x2b2233:0x4d2c27}),hg=new THREE.ConeGeometry(.12,.45,5);
 const hL=new THREE.Mesh(hg,hm);hL.position.set(-.22,1.22,.45);hL.rotation.z=.25;const hR=hL.clone();hR.position.x=.22;hR.rotation.z=-.25;g.add(hL,hR);
 const lg=new THREE.BoxGeometry(.2,.42,.2);[[-.28,.23,.32],[.28,.23,.32],[-.28,.23,-.32],[.28,.23,-.32]].forEach(p=>{const l=new THREE.Mesh(lg,bm);l.position.set(...p);g.add(l);});
 if(def.boss){const a=new THREE.Mesh(new THREE.RingGeometry(.8,1.1,20),new THREE.MeshBasicMaterial({color:0xff8a3d,transparent:true,opacity:.5,side:THREE.DoubleSide}));a.rotation.x=-Math.PI/2;a.position.y=.08;g.add(a);}
 g.scale.setScalar(sc);g.traverse(o=>{if(o.isMesh){o.castShadow=true;o.receiveShadow=true;}});return g;
}
function pickMobDef(zone,tier){
 const cands=MOB_TYPES.filter(m=>Math.abs(m.t-tier)<=1&&(zone.idx>=1||!m.boss));
 if(zone.idx>=1&&Math.random()<.12){const boss=MOB_TYPES.filter(m=>m.boss&&m.t<=Math.max(7,zone.m2));if(boss.length)return boss[Math.floor(Math.random()*boss.length)];}
 return cands.length?cands[Math.floor(Math.random()*cands.length)]:MOB_TYPES[clamp(tier-1,0,8)];
}
function createMob(tx,tz,tier,id=null){
 const x=tx+.5,z=tz+.5,y=topY(tx,tz),zone=zoneAt(tx,tz),def=pickMobDef(zone,tier),t=clamp(Math.round((tier+def.t)/2),1,9),boss=!!def.boss;
 const mhp=Math.round((70+t*68+t*t*10)*(boss?2.2:1));
 const mesh=makeMobMesh(def,t);mesh.position.set(x,y,z);SCENE.add(mesh);
 return{id:id||"m"+Math.floor(Math.random()*1e9),def,tier:t,name:TIER[t]+def.n,boss,x,y,z,homeX:x,homeZ:z,hp:mhp,mhp,atk:Math.round((7+t*6+t*t*.6)*(boss?1.3:1)),defV:Math.round(t*3.2),spd:2.2+t*.26+(boss?.35:0),aggro:11+t*1.1,ar:1.85+t*.08,acd:0,scd:2+Math.random()*3,stun:0,hurt:0,state:"patrol",stateT:0,fleeT:0,mesh,baseC:def.c};
}
function spawnMobsAround(px,pz,force=false){
 if(mobs.length>=26&&!force)return;let tries=0,spawned=0;
 while(spawned<4&&tries<30){
  tries++;const tx=Math.floor(clamp(px+rnd(-42,42),6,W-6)),tz=Math.floor(clamp(pz+rnd(-42,42),6,H-6));
  if(dist(tx,tz,px,pz)<12||solid(tx,topY(tx,tz),tz))continue;
  const zn=zoneAt(tx,tz);if(P.ri<zn.minR&&Math.random()<.5)continue;
  mobs.push(createMob(tx,tz,clamp(Math.floor(rnd(zn.m1,zn.m2+1)),1,9)));spawned++;
 }
}
function dmgMob(m,raw,sx,sz,kn=.6){
 if(!m||m.hp<=0)return false;
 const d=Math.max(1,Math.round(raw*(100/(100+m.defV)))),isCrit=Math.random()*100<P.crit,finalD=isCrit?Math.round(d*1.65):d;
 m.hp=Math.max(0,m.hp-finalD);m.hurt=.2;m.state="hurt";m.stateT=.2;
 addFloat(m.x,m.y+2.1,m.z,(isCrit?"暴击 -":"-")+finalD,isCrit?"#ffbe2e":"#ffd36b",isCrit);sfx("hit");
 const dx=m.x-sx,dz=m.z-sz,dd=Math.hypot(dx,dz)||1;
 if(kn>0&&!m.boss){const nx=clamp(m.x+dx/dd*kn,1.5,W-1.5),nz=clamp(m.z+dz/dd*kn,1.5,H-1.5);if(!solid(Math.floor(nx),Math.floor(m.y),Math.floor(nz))){m.x=nx;m.z=nz;}}
 if(m.hp<=0){killMob(m);return true;}
 if(!m.boss&&m.tier<=5&&m.hp<m.mhp*.22)m.fleeT=3.5;
 return false;
}
function killMob(m){
 const xp=Math.round(42+m.tier*42+m.tier*m.tier*4+(m.boss?260:0));
 addXp(xp);addFloat(m.x,m.y+2.6,m.z,"+"+xp+"修为","#bd6cff");
 spawnDrop(m.x,m.y+.8,m.z,"core",1+Math.floor(m.tier/2)+(m.boss?4:0));
 if(Math.random()<.7)spawnDrop(m.x+.4,m.y+.8,m.z+.2,"hide",1);
 if(Math.random()<.6)spawnDrop(m.x-.4,m.y+.8,m.z+.2,"bone",1);
 if(Math.random()<.5)spawnDrop(m.x,m.y+.8,m.z-.3,"blood",1);
 if(Math.random()<.3)spawnDrop(m.x+.2,m.y+.8,m.z-.3,"herb",1);
 if(Math.random()<.16+m.tier*.022)spawnDrop(m.x-.2,m.y+.8,m.z+.3,"scroll",1);
 if(Math.random()<.25+m.tier*.025+(m.boss?.5:0)){const sl=SLOTS[Math.floor(Math.random()*SLOTS.length)];spawnEquipDrop(m.x+.5,m.y+.8,m.z-.3,makeEquip(sl,clamp(Math.floor(Math.random()*(1+m.tier*.14)),0,4),clamp(m.tier,1,9)));}
 UI.msg("击败"+m.name+"，获得魔核与修为");SCENE.remove(m.mesh);const i=mobs.indexOf(m);if(i>=0)mobs.splice(i,1);
}
function updateMobs(dt){
 for(let i=mobs.length-1;i>=0;i--){
  const m=mobs[i];if(dist(m.x,m.z,P.x,P.z)>68){SCENE.remove(m.mesh);mobs.splice(i,1);continue;}
  if(m.hurt>0)m.hurt-=dt;if(m.stun>0){m.stun-=dt;continue;}
  if(m.acd>0)m.acd-=dt;if(m.scd>0)m.scd-=dt;if(m.stateT>0)m.stateT-=dt;if(m.fleeT>0)m.fleeT-=dt;
  const col=m.hurt>0?0xffffff:(m.fleeT>0?0x66f0ff:m.baseC);
  m.mesh.traverse(o=>{if(o.isMesh&&o.material&&o.material.color&&o.material.type==="MeshLambertMaterial"&&o.geometry.type!=="ConeGeometry")o.material.color.setHex(col);});
  const dx=P.x-m.x,dz=P.z-m.z,d=Math.hypot(dx,dz)||1,dy=Math.abs(P.y-m.y);
  if(m.fleeT>0&&!m.boss){
   m.state="flee";const nx=clamp(m.x-dx/d*m.spd*1.3*dt,1.5,W-1.5),nz=clamp(m.z-dz/d*m.spd*1.3*dt,1.5,H-1.5);
   if(!solid(Math.floor(nx),Math.floor(m.y),Math.floor(nz))){m.x=nx;m.z=nz;}
  }else if(!P.dead&&d<m.aggro&&dy<6&&checkZone(m.x,m.z)){
   m.state=d<m.ar?"attack":"chase";
   if(d>m.ar*.85){
    const nx=clamp(m.x+dx/d*m.spd*dt,1.5,W-1.5),nz=clamp(m.z+dz/d*m.spd*dt,1.5,H-1.5);
    if(!solid(Math.floor(nx),Math.floor(m.y),Math.floor(nz))){m.x=nx;m.z=nz;}
    m.y+=(topY(Math.floor(m.x),Math.floor(m.z))-m.y)*Math.min(1,dt*10);m.mesh.rotation.y=Math.atan2(dx,dz);
   }
   if(d<m.ar&&m.acd<=0){P.hit(m.atk);m.acd=m.boss?1.2:1.05;sfx("hit");}
   if(m.scd<=0&&m.tier>=3&&d<7){
    if(m.boss){P.hit(m.atk*1.35);addRing(m.x,m.y+.2,m.z,3.6,0xff6b3d,.4);m.scd=3.8;}
    else{P.hit(m.atk*1.2);addRing(m.x,m.y+.2,m.z,2.4,0xc77dff,.35);m.scd=4.5;}
   }
  }else{
   m.state="patrol";if(m.stateT<=0){m.stateT=rnd(1.5,4);m.pdx=rnd(-1,1);m.pdz=rnd(-1,1);}
   const nx=clamp(m.x+(m.pdx||0)*m.spd*.45*dt,m.homeX-6,m.homeX+6),nz=clamp(m.z+(m.pdz||0)*m.spd*.45*dt,m.homeZ-6,m.homeZ+6);
   if(!solid(Math.floor(nx),Math.floor(m.y),Math.floor(nz))){m.x=nx;m.z=nz;m.y+=(topY(Math.floor(m.x),Math.floor(m.z))-m.y)*Math.min(1,dt*8);}
   m.mesh.rotation.y+=dt*.6;
  }
  m.mesh.position.set(m.x,m.y,m.z);
 }
 let boss=null,bd=999;for(const m of mobs){if(!m.boss)continue;const d=dist(m.x,m.z,P.x,P.z);if(d<30&&d<bd){bd=d;boss=m;}}
 if(boss){$("bossWrap").style.display="block";$("bossName").textContent=boss.name;$("bossBarFill").style.width=clamp(boss.hp/boss.mhp*100,0,100)+"%";}
 else $("bossWrap").style.display="none";
}

const SKILLS=[
{id:"chuihuo",n:"吹火掌",ico:"🔥",qi:12,cd:.7,mult:1.35,r:3.4,type:"cone",rr:0},
{id:"baji",n:"八极崩",ico:"💥",qi:24,cd:1.15,mult:2.25,r:3.7,type:"aoe",rr:0},
{id:"xizhang",n:"吸掌",ico:"🌀",qi:20,cd:2.2,mult:1.15,r:5.2,type:"pull",rr:1},
{id:"fengren",n:"风刃",ico:"🌪️",qi:16,cd:.8,mult:1.55,r:5.4,type:"slash",rr:1},
{id:"shihu",n:"狮虎碎金吟",ico:"🦁",qi:34,cd:3.2,mult:2.05,r:6.2,type:"roar",rr:2},
{id:"yanfen",n:"焰分噬浪尺",ico:"🌊🔥",qi:46,cd:4,mult:3.2,r:6.8,type:"wave",rr:4},
{id:"fonu",n:"佛怒火莲",ico:"🪷🔥",qi:78,cd:8,mult:5.6,r:8.2,type:"nuke",rr:6,nf:1,charge:1}
];
const learned=new Set(["chuihuo","baji"]),eqSlots=["chuihuo","baji"],cds={},skillLv={chuihuo:1,baji:1};
function makeLotusMesh(x,y,z){
 const g=new THREE.Group();g.add(new THREE.Mesh(new THREE.SphereGeometry(.55,10,8),new THREE.MeshBasicMaterial({color:0xff5a2b,transparent:true,opacity:.9})));
 for(let i=0;i<6;i++){const p=new THREE.Mesh(new THREE.ConeGeometry(.32,1.15,6),new THREE.MeshBasicMaterial({color:0xffb020,transparent:true,opacity:.82}));const a=i/6*Math.PI*2;p.position.set(Math.cos(a)*.68,.25,Math.sin(a)*.68);p.rotation.z=Math.PI/3;p.rotation.y=-a;g.add(p);}
 const r=new THREE.Mesh(new THREE.RingGeometry(.8,1.08,24),new THREE.MeshBasicMaterial({color:0x66f0ff,transparent:true,opacity:.7,side:THREE.DoubleSide}));r.rotation.x=-Math.PI/2;g.add(r);g.position.set(x,y+.8,z);SCENE.add(g);return g;
}
function castSkill(id){
 const s=SKILLS.find(x=>x.id===id);if(!s||P.dead)return;
 const now=performance.now();if((cds[id]||0)>now){UI.msg(s.n+"冷却中");return;}
 const cost=Math.max(1,Math.round(s.qi*P.qcost));if(P.qi<cost){UI.msg("斗气不足");return;}
 P.qi-=cost;cds[id]=now+s.cd*1000;const lv=skillLv[id]||1,fx=Math.sin(P.face),fz=Math.cos(P.face),base=P.atk*s.mult*P.sm*(1+(lv-1)*.18);
 sfx("skill");
 if(s.type==="nuke"){
  const tx=P.x+fx*3.2,tz=P.z+fz*3.2;addRing(tx,P.y+.1,tz,s.r*.7,0xffd36b,.55);
  nukes.push({g:makeLotusMesh(tx,P.y+.2,tz),x:tx,y:P.y,z:tz,t:.75,r:s.r});
  setTimeout(()=>{for(const m of mobs)if(dist(m.x,m.z,tx,tz)<=s.r)dmgMob(m,base,P.x,P.z,1.2);},750);
  UI.msg("🪷佛怒火莲！爆炸！",true);return;
 }
 if(s.type==="aoe")addRing(P.x,P.y+.15,P.z,s.r,0xff9f5a,.36);
 else if(s.type==="pull")addRing(P.x,P.y+.2,P.z,s.r,0x66f0ff,.4);
 else addRing(P.x+fx*1.5,P.y+.4,P.z+fz*1.5,s.r*.75,0xffd36b,.32);
 let hit=0;
 for(const m of mobs){
  const dx=m.x-P.x,dz=m.z-P.z,d=Math.hypot(dx,dz);if(d>s.r+.6)continue;
  if(s.type==="cone"||s.type==="slash"||s.type==="wave"){
   let diff=Math.abs(Math.atan2(dx,dz)-P.face);while(diff>Math.PI)diff=Math.abs(diff-Math.PI*2);
   if(d>1.4&&diff>1.1)continue;
  }
  dmgMob(m,Math.round(base*clamp(1-d/(s.r+1)*.25,.75,1)),P.x,P.z,.8);hit++;
  if(s.type==="pull"&&d>.8){m.x=P.x+dx/d*1.4;m.z=P.z+dz/d*1.4;}
  if(s.type==="roar")m.stun=Math.max(m.stun||0,1.6+lv*.2);
 }
 UI.msg(`${s.ico}${s.n}！命中${hit}个目标`,true);
}
function normalAtk(){
 if(P.dead||P.acd>0)return;if(P.qi<4){UI.msg("斗气不足");return;}
 P.acd=.34;P.qi=Math.max(0,P.qi-4);const fx=Math.sin(P.face),fz=Math.cos(P.face);
 addRing(P.x+fx*1.1,P.y+.4,P.z+fz*1.1,1.4,0xffd36b,.2);
 let hit=false;const dmg=Math.round(P.atk*1.15);
 for(const m of mobs){
  const dx=m.x-P.x,dz=m.z-P.z,d=Math.hypot(dx,dz);if(d>2.7+m.tier*.08)continue;
  let diff=Math.abs(Math.atan2(dx,dz)-P.face);while(diff>Math.PI)diff=Math.abs(diff-Math.PI*2);
  if(d>1.3&&diff>1.1)continue;dmgMob(m,dmg,P.x,P.z,.5);hit=true;
 }
 if(!hit)UI.msg("⚔️攻击落空");
}
function addXp(amt){
 P.xp+=amt;let up=false,big=false;
 while(!(P.ri>=11&&P.rs>=9)){
  const need=needXp(P.ri,P.rs);if(P.xp<need)break;
  P.xp-=need;
  if(P.rs>=9){P.ri++;P.rs=1;big=true;addRing(P.x,P.y+.1,P.z,4.5,0xffd36b,.7);addBurst(P.x,P.y+1,P.z,1.2,0x66f0ff,.6);}
  else P.rs++;
  up=true;
 }
 if(up){
  P.recalc(true);sfx("break");
  $("breakTitle").textContent=realmName(P.ri,P.rs);
  $("breakSub").textContent=big?"大境界突破！属性大幅提升":"小境界突破！";
  $("breakBanner").classList.add("show");setTimeout(()=>$("breakBanner").classList.remove("show"),1800);
  if(P.ri>=5)$("flyBtn").style.display="block";
 }
}

let mode="mine",selBlk="grass",target=null,mineKey=null,mineP=0,miningHold=false;
function updateRay(){
 if(!CAM||!rayMeshes.length){target=null;if(HL)HL.visible=false;return;}
 RAY.setFromCamera(NDC,CAM);RAY.far=REACH+1.5;
 const hs=RAY.intersectObjects(rayMeshes,false);
 if(hs.length&&hs[0].distance<=REACH){
  const p=hs[0].point,n=hs[0].face.normal;
  target={bx:Math.floor(p.x-n.x*.5),by:Math.floor(p.y-n.y*.5),bz:Math.floor(p.z-n.z*.5),nx:Math.round(n.x),ny:Math.round(n.y),nz:Math.round(n.z)};
 }else target=null;
 if(HL){HL.visible=!!target;if(target)HL.position.set(target.bx+.5,target.by+.5,target.bz+.5);}
}
function mineOnce(){
 if(!target){UI.msg("对准5格内方块");return;}
 const{bx,by,bz}=target,id=getB(bx,by,bz),def=BD[id];
 if(!def||(def.solid===0&&id!==15)||def.hard<=0){UI.msg("没有可破坏方块");return;}
 const key=`${bx},${by},${bz}`;if(mineKey!==key){mineKey=key;mineP=0;}
 mineP+=Math.min(.5,.24+.28/def.hard);$("mineBar").style.display="block";
 const pct=Math.min(100,Math.round(mineP*100));$("mineFill").style.width=pct+"%";$("mineTxt").textContent="挖掘中 "+pct+"%";
 addRing(bx+.5,by+.15,bz+.5,.55,0xe6f0ff,.15);
 if(mineP>=1){
  setBlock(bx,by,bz,0,true);
  if(def.drop&&ITEMS[def.drop])spawnDrop(bx+.5,by+.7,bz+.5,def.drop,def.cnt||1);
  UI.msg("破坏了"+def.n);sfx("pick");mineKey=null;mineP=0;$("mineBar").style.display="none";miningHold=false;
 }
}
function placeOnce(){
 if(!target){UI.msg("对准要放置的位置");return;}
 const tx=target.bx+target.nx,ty=target.by+target.ny,tz=target.bz+target.nz;
 if(!inW(tx,ty,tz)||solid(tx,ty,tz)){UI.msg("无法放置");return;}
 const meta=ITEMS[selBlk];if(!meta||meta.type!=="block")return;
 if(invCount(selBlk)<=0){UI.msg("没有"+meta.n);return;}
 if(tx===Math.floor(P.x)&&tz===Math.floor(P.z)&&ty>=Math.floor(P.y)&&ty<=Math.floor(P.y+PH)){UI.msg("不能放自己身上");return;}
 setBlock(tx,ty,tz,meta.bid,true);invRemove(selBlk,1);addRing(tx+.5,ty+.15,tz+.5,.55,0xffd36b,.2);UI.msg("放置了"+meta.n);
}

function applyTime(){
 const pres=[
  {skyT:0x4f9be8,skyB:0xcde8ff,sun:0xfff1d0,si:1.25,amb:0xbfd8ff,ai:.72,hs:0x9fd0ff,hg:0x5a7a4a,hi:.55,sp:[42,66,28],cc:0xffffff},
  {skyT:0xb84b2c,skyB:0xffb56b,sun:0xffa64d,si:1.15,amb:0xffc8a0,ai:.6,hs:0xffa25c,hg:0x4a3528,hi:.45,sp:[58,22,-32],cc:0xffd2a6},
  {skyT:0x0b1630,skyB:0x24345c,sun:0x7fa4ff,si:.62,amb:0x5e78b8,ai:.5,hs:0x4a66a8,hg:0x1f2838,hi:.38,sp:[-28,48,22],cc:0x6f7ea8}
 ];
 const p=pres[timeMode%3];
 SCENE.background=new THREE.Color(p.skyB);SCENE.fog=new THREE.Fog(p.skyB,36,92);
 SUN.color.setHex(p.sun);SUN.intensity=p.si;SUN.position.set(...p.sp);
 AMB.color.setHex(p.amb);AMB.intensity=p.ai;HEMI.color.setHex(p.hs);HEMI.groundColor.setHex(p.hg);HEMI.intensity=p.hi;
 if(SKY)SKY.material.color.setHex(p.skyT);
 if(CLOUDS)CLOUDS.traverse(o=>{if(o.isMesh)o.material.color.setHex(p.cc);});
 if(STARS)STARS.visible=(timeMode%3===2);
}
function init3D(){
 SCENE=new THREE.Scene();CAM=new THREE.PerspectiveCamera(70,innerWidth/innerHeight,.1,220);
 REN=new THREE.WebGLRenderer({canvas:cv,antialias:false,powerPreference:"high-performance"});
 REN.setPixelRatio(Math.min(devicePixelRatio||1,1.35));REN.setSize(innerWidth,innerHeight,false);
 REN.shadowMap.enabled=true;REN.shadowMap.type=THREE.PCFSoftShadowMap;
 AMB=new THREE.AmbientLight(0xbfd8ff,.72);SCENE.add(AMB);
 HEMI=new THREE.HemisphereLight(0x9fd0ff,0x5a7a4a,.55);SCENE.add(HEMI);
 SUN=new THREE.DirectionalLight(0xfff1d0,1.25);SUN.position.set(42,66,28);SUN.castShadow=true;
 SUN.shadow.mapSize.set(1024,1024);SUN.shadow.camera.near=1;SUN.shadow.camera.far=130;const d=26;SUN.shadow.camera.left=-d;SUN.shadow.camera.right=d;SUN.shadow.camera.top=d;SUN.shadow.camera.bottom=-d;SCENE.add(SUN);
 SKY=new THREE.Mesh(new THREE.SphereGeometry(160,18,12),new THREE.MeshBasicMaterial({color:0x4f9be8,side:THREE.BackSide,fog:false}));SCENE.add(SKY);
 CLOUDS=new THREE.Group();const cm=new THREE.MeshLambertMaterial({color:0xffffff,transparent:true,opacity:.85});
 for(let i=0;i<18;i++){const g=new THREE.Group(),n=2+(Math.random()*2|0);for(let j=0;j<n;j++){const b=new THREE.Mesh(new THREE.BoxGeometry(5+Math.random()*4,1.2,3.5+Math.random()*3),cm);b.position.set((j-n/2)*3.2,0,Math.random()*2-1);g.add(b);}g.position.set(rnd(-70,70),28+Math.random()*8,rnd(-70,70));CLOUDS.add(g);}
 SCENE.add(CLOUDS);
 STARS=new THREE.Points(new THREE.BufferGeometry().setFromPoints(Array.from({length:120},()=>new THREE.Vector3(rnd(-100,100),rnd(30,100),rnd(-100,100)))),new THREE.PointsMaterial({color:0xffffff,size:.8}));STARS.visible=false;SCENE.add(STARS);
 const atlas=makeAtlas();matO=new THREE.MeshLambertMaterial({map:atlas});matL=new THREE.MeshLambertMaterial({map:atlas,transparent:true,alphaTest:.1,opacity:.95});matE=new THREE.MeshBasicMaterial({map:atlas});
 HL=new THREE.LineSegments(new THREE.EdgesGeometry(new THREE.BoxGeometry(1.005,1.005,1.005)),new THREE.LineBasicMaterial({color:0xffffff}));HL.visible=false;SCENE.add(HL);
 RAY=new THREE.Raycaster();NDC=new THREE.Vector2(0,0);
 makePlayerMesh();applyTime();
}

const UI={
 _t:null,
 msg(t){const m=$("msg");m.textContent=t;m.style.opacity="1";clearTimeout(this._t);this._t=setTimeout(()=>{m.style.opacity="0";},2200);},
 refresh(){
  $("hpBar").style.width=clamp(P.hp/P.mhp*100,0,100)+"%";$("qiBar").style.width=clamp(P.qi/P.mqi*100,0,100)+"%";
  $("xpBar").style.width=clamp(P.xp/needXp(P.ri,P.rs)*100,0,100)+"%";
  $("hpTxt").textContent=Math.round(P.hp);$("qiTxt").textContent=Math.round(P.qi);$("xpTxt").textContent=Math.round(P.xp);
  $("realm").textContent=realmName(P.ri,P.rs);$("flame").textContent="异火 Lv."+P.flame;
  $("atkTxt").textContent=P.atk;$("defTxt").textContent=P.def;$("zoneTxt").textContent=zoneAt(Math.floor(P.x),Math.floor(P.z)).n;
  $("flyBtn").style.display=P.ri>=5?"block":"none";
  const now=performance.now();[["s1",eqSlots[0]],["s2",eqSlots[1]]].forEach(([btn,id])=>{
   const s=SKILLS.find(x=>x.id===id);if(!s)return;
   $(btn+"L").innerHTML=s.ico+"<br>"+s.n;
   const left=Math.max(0,(cds[id]||0)-now),pct=left/(s.cd*1000)*100;
   $(btn+"M").style.height=clamp(pct,0,100)+"%";
  });
 },
 openInv(){$("invModal").style.display="flex";this.renderInv();},closeInv(){$("invModal").style.display="none";},
 renderInv(){
  const eg=$("equipGrid");eg.innerHTML="";
  SLOTS.forEach(sl=>{
   const e=inv.eq[sl],c=document.createElement("div");c.className="cell";
   c.innerHTML=`<span class="ico">${e?e.ico:"▫️"}</span>${e?`<div style="color:${QUAL[e.q].c}">${e.name}</div><div class="sub">${e.desc}</div>`:SLOT_CN[sl]}<div class="sub">${e?"点击卸下":""}</div>`;
   if(e)tap(c,()=>{inv.eq[sl]=null;invAddEq(e);P.recalc();UI.renderInv();});eg.appendChild(c);
  });
  const ig=$("invGrid");ig.innerHTML="";
  inv.items.forEach((it,idx)=>{
   const c=document.createElement("div");c.className="cell";
   if(it.k==="s"){const m=ITEMS[it.id];c.innerHTML=`<span class="cnt">${it.c}</span><span class="ico">${m.ico}</span>${m.n}`;}
   else{const e=it.eq;c.innerHTML=`<span class="ico">${e.ico}</span><div style="color:${QUAL[e.q].c}">${e.name}</div><div class="sub">${e.desc}</div>`;}
   tap(c,()=>selectItem(idx));ig.appendChild(c);
  });
  $("itemBtns").innerHTML="";
 },
 renderSkillTab(){
  const sl=$("skillList");sl.innerHTML="";
  SKILLS.forEach(s=>{
   const ok=!learned.has(s.id)&&P.ri>=s.rr&&(!s.nf||P.flame>=s.nf);
   const d=document.createElement("div");d.className="item";
   d.innerHTML=`<b>${s.ico}${s.n}</b><br><span>气${s.qi} 冷却${s.cd}s 范围${s.r} 倍率${s.mult}x ${learned.has(s.id)?"已学会":"需"+REALMS[s.rr]+(s.nf?"+异火Lv."+s.nf:"")}</span>`;
   const br=document.createElement("div");br.className="brow";
   if(!learned.has(s.id)){
    const b=document.createElement("button");b.className="sbtn";b.textContent=ok?"学习":"条件不足";
    tap(b,()=>{if(ok){learned.add(s.id);UI.msg("学会"+s.n,true);UI.renderSkillTab();}});br.appendChild(b);
   }else{
    [0,1].forEach(i=>{const b=document.createElement("button");b.className="sbtn";b.textContent="装到槽"+(i+1);tap(b,()=>{eqSlots[i]=s.id;UI.msg(s.n+"已装槽"+(i+1),true);UI.refresh();});br.appendChild(b);});
   }
   d.appendChild(br);sl.appendChild(d);
  });
 },
 renderCultTab(){
  const cl=$("cultList");cl.innerHTML="";
  const mk=(title,desc,fn)=>{
   const d=document.createElement("div");d.className="item";d.innerHTML=`<b>${title}</b><br><span>${desc}</span>`;
   const b=document.createElement("button");b.className="sbtn";b.textContent="执行";
   tap(b,()=>{fn();UI.renderCultTab();});const br=document.createElement("div");br.className="brow";br.appendChild(b);d.appendChild(br);cl.appendChild(d);
  };
  mk("🧪炼制聚气散",`3🌿 + 1💜（当前 ${invCount("herb")} / ${invCount("core")}）`,()=>{if(invCount("herb")>=3&&invCount("core")>=1){invRemove("herb",3);invRemove("core",1);invAdd("pill",1);UI.msg("炼制聚气散成功",true);}else UI.msg("材料不足");});
  mk("❤️炼制回血丹",`2🌿 + 1🍖（当前 ${invCount("herb")} / ${invCount("meat")}）`,()=>{if(invCount("herb")>=2&&invCount("meat")>=1){invRemove("herb",2);invRemove("meat",1);invAdd("heal",1);UI.msg("炼制回血丹成功",true);}else UI.msg("材料不足");});
  mk("🔥升级异火",`5🔥 + 2💎（当前 ${invCount("flame")} / ${invCount("ore")}）`,()=>{if(invCount("flame")>=5&&invCount("ore")>=2){invRemove("flame",5);invRemove("ore",2);P.flame++;P.recalc();UI.msg("异火提升至Lv."+P.flame,true);}else UI.msg("材料不足");});
  mk("⚡手动突破","消耗当前阶段修为直接提升",()=>{const need=needXp(P.ri,P.rs);if(P.xp>=need){P.xp-=need;if(P.rs>=9){P.ri++;P.rs=1;}else P.rs++;P.recalc(true);UI.msg("突破成功！"+realmName(P.ri,P.rs),true);}else UI.msg("修为不足");});
 }
};
function selectItem(idx){
 const it=inv.items[idx];if(!it)return;$("itemBtns").innerHTML="";
 if(it.k==="s"){
  const m=ITEMS[it.id];
  if(m.type==="use"){
   const b=document.createElement("button");b.className="sbtn";b.textContent="使用";
   tap(b,()=>{if(it.id==="pill"){invRemove("pill",1);P.qi=P.mqi;addXp(60);UI.msg("使用聚气散",true);}else{invRemove("heal",1);P.hp=Math.min(P.mhp,P.hp+70);UI.msg("使用回血丹",true);}UI.renderInv();});
   $("itemBtns").appendChild(b);
  }
  const d=document.createElement("button");d.className="sbtn";d.textContent="丢弃";
  tap(d,()=>{invRemove(it.id,it.c);spawnDrop(P.x+Math.sin(P.face),P.y+.6,P.z+Math.cos(P.face),it.id,it.c);UI.renderInv();});
  $("itemBtns").appendChild(d);
 }else{
  const b=document.createElement("button");b.className="sbtn";b.textContent="装备";
  tap(b,()=>{const eq=it.eq;inv.items.splice(idx,1);const old=inv.eq[eq.slot];inv.eq[eq.slot]=eq;if(old)invAddEq(old);P.recalc();UI.msg("装备"+eq.name,true);UI.renderInv();});
  const d=document.createElement("button");d.className="sbtn";d.textContent="丢弃";
  tap(d,()=>{inv.items.splice(idx,1);spawnEquipDrop(P.x+Math.sin(P.face),P.y+.6,P.z+Math.cos(P.face),it.eq);UI.renderInv();});
  $("itemBtns").appendChild(b,d);
 }
}

function saveGame(){
 const data={x:P.x,y:P.y,z:P.z,hp:P.hp,mhp:P.mhp,qi:P.qi,mqi:P.mqi,xp:P.xp,ri:P.ri,rs:P.rs,flame:P.flame,inv:{items:inv.items,eq:inv.eq},skills:{learned:[...learned],eq:eqSlots},edits:[...edits.entries()],timeMode};
 localStorage.setItem("doupo_v3_save",JSON.stringify(data));UI.msg("💾已保存",true);
}
function loadGame(){
 try{
  const raw=localStorage.getItem("doupo_v3_save");if(!raw)return;const d=JSON.parse(raw);
  P.x=d.x??P.x;P.y=d.y??P.y;P.z=d.z??P.z;P.xp=d.xp??0;P.ri=d.ri??0;P.rs=d.rs??3;P.flame=d.flame??0;
  if(d.inv){inv.items=d.inv.items||[];inv.eq=Object.assign({weapon:null,helmet:null,chest:null,legs:null,boots:null,ring:null,necklace:null},d.inv.eq||{});}
  if(d.skills){learned.clear();(d.skills.learned||["chuihuo","baji"]).forEach(x=>learned.add(x));if(d.skills.eq)eqSlots.splice(0,2,...d.skills.eq);}
  edits=new Map(d.edits||[]);timeMode=d.timeMode||0;P.recalc();if(d.hp)P.hp=d.hp;if(d.qi)P.qi=d.qi;
 }catch(e){console.warn(e);}
}
function drawMinimap(){
 const s=208;mctx.fillStyle="#2f6b3c";mctx.fillRect(0,0,s,s);
 for(let i=0;i<ZONES.length;i++){const z=ZONES[i],r=Math.min(z.max,W/2)/W*s;mctx.strokeStyle="rgba(255,255,255,.12)";mctx.beginPath();mctx.arc(s/2,s/2,r,0,Math.PI*2);mctx.stroke();}
 mctx.fillStyle="#e84b43";mobs.forEach(m=>mctx.fillRect(m.x/W*s-2,m.z/H*s-2,4,4));
 mctx.fillStyle="#fff";mctx.fillRect(P.x/W*s-4,P.z/H*s-4,8,8);
}
function drawFloats(){
 const dpr=Math.min(devicePixelRatio||1,2);fxCtx.setTransform(dpr,0,0,dpr,0,0);
 fxCtx.clearRect(0,0,innerWidth,innerHeight);if(!CAM)return;
 for(const f of floats){
  const v=new THREE.Vector3(f.x,f.y,f.z).project(CAM);if(v.z>1)continue;
  const sx=(v.x*.5+.5)*innerWidth,sy=(-v.y*.5+.5)*innerHeight,a=clamp(f.life/.95,0,1);
  fxCtx.globalAlpha=a;fxCtx.font=(f.crit?"bold 18px":"bold 14px")+" -apple-system,sans-serif";fxCtx.textAlign="center";
  fxCtx.lineWidth=3;fxCtx.strokeStyle="rgba(0,0,0,.85)";fxCtx.strokeText(f.text,sx,sy);
  fxCtx.fillStyle=f.color;fxCtx.fillText(f.text,sx,sy);
 }
 fxCtx.globalAlpha=1;
}

function setupControls(){
 const joy=$("joy"),knob=$("knob");let jid=null;
 function upJ(cx,cy){const r=joy.getBoundingClientRect(),dx=cx-(r.left+r.width/2),dy=cy-(r.top+r.height/2),max=36,len=Math.hypot(dx,dy),nx=len>max?dx/len*max:dx,ny=len>max?dy/len*max:dy;jx=nx/max;jy=ny/max;knob.style.transform=`translate(${nx}px,${ny}px)`;}
 joy.addEventListener("pointerdown",e=>{e.preventDefault();jid=e.pointerId;try{joy.setPointerCapture(e.pointerId);}catch(_){}upJ(e.clientX,e.clientY);});
 joy.addEventListener("pointermove",e=>{if(e.pointerId!==jid)return;e.preventDefault();upJ(e.clientX,e.clientY);});
 const rj=()=>{jid=null;jx=0;jy=0;knob.style.transform="translate(0,0)";};
 joy.addEventListener("pointerup",rj);joy.addEventListener("pointercancel",rj);joy.addEventListener("touchend",rj);

 let cid=null,lastX=0,lastY=0;
 cv.addEventListener("pointerdown",e=>{if(!running)return;e.preventDefault();if(e.clientX<innerWidth*.38)return;cid=e.pointerId;lastX=e.clientX;lastY=e.clientY;});
 cv.addEventListener("pointermove",e=>{if(e.pointerId!==cid)return;e.preventDefault();const dx=e.clientX-lastX,dy=e.clientY-lastY;lastX=e.clientX;lastY=e.clientY;camYaw-=dx*.006;camPitch=clamp(camPitch+dy*.004,.08,1.15);});
 const rc=()=>{cid=null;};cv.addEventListener("pointerup",rc);cv.addEventListener("pointercancel",rc);
 window.addEventListener("keydown",e=>{keys[e.key.toLowerCase()]=true;if(e.key===" ")P.jump();});
 window.addEventListener("keyup",e=>{keys[e.key.toLowerCase()]=false;});

 tap($("atkBtn"),normalAtk);
 tap($("s1"),()=>castSkill(eqSlots[0]));
 (function(){
  const btn=$("s2");let down=false;
  const start=e=>{
   if(e.cancelable)e.preventDefault();e.stopPropagation
