<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>斗破·苍穹方块世界 V3</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{width:100%;height:100%;margin:0;overflow:hidden;background:#0b1420;touch-action:none;user-select:none;-webkit-user-select:none;font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif}
canvas#gameCanvas{position:fixed;inset:0;width:100%;height:100%;display:block;touch-action:none;z-index:0}
#startScreen{position:fixed;inset:0;z-index:1000;display:flex;align-items:center;justify-content:center;background:linear-gradient(rgba(10,30,50,.3),rgba(5,10,20,.88)),linear-gradient(#6db7df,#173047)}
.startBox{width:min(520px,88vw);padding:24px;text-align:center;background:rgba(7,14,23,.92);border:1px solid rgba(255,255,255,.2);border-radius:22px;box-shadow:0 20px 70px rgba(0,0,0,.55)}
.startTitle{font-size:28px;font-weight:900;color:#fff}
.startSub{margin-top:8px;color:#ffd36b;font-size:13px}
#startButton{margin-top:20px;width:100%;height:56px;border:0;border-radius:14px;color:#fff;font-size:19px;font-weight:900;background:linear-gradient(135deg,#d66a35,#8f2d22)}
#startButton:active{transform:scale(.96)}
.startTips{margin-top:12px;color:#9eabb7;font-size:11px;line-height:1.6}
#err{display:none;position:fixed;inset:0;z-index:3000;background:#140c12;color:#ff9b9b;align-items:center;justify-content:center;text-align:center;font-size:16px;font-weight:900;padding:24px}
#hud{position:fixed;inset:0;pointer-events:none;z-index:10}
.panel{background:rgba(7,15,24,.72);border:1px solid rgba(255,255,255,.16);border-radius:12px;backdrop-filter:blur(8px);-webkit-backdrop-filter:blur(8px)}
#info{position:absolute;left:calc(8px + env(safe-area-inset-left));top:calc(8px + env(safe-area-inset-top));width:235px;padding:7px 9px}
.row{display:flex;justify-content:space-between;align-items:center;font-size:11px;color:#ffd36b}
.name{font-size:13px;font-weight:900;color:#fff}
.bar{width:100%;height:6px;margin-top:4px;overflow:hidden;background:#18222e;border-radius:8px}
.fill{width:100%;height:100%;border-radius:8px}
.hp{background:#e84c4c}.qi{background:#48a4ff}.xp{background:#bd6cff}
.small{margin-top:4px;display:flex;justify-content:space-between;font-size:10px;color:#c5d1dd}
#top{position:absolute;right:calc(8px + env(safe-area-inset-right));top:calc(8px + env(safe-area-inset-top));display:flex;gap:5px;pointer-events:auto;flex-wrap:wrap;justify-content:flex-end;max-width:64vw}
.btn{border:1px solid rgba(255,255,255,.2);background:rgba(8,15,24,.84);color:#fff;padding:6px 8px;border-radius:10px;font-weight:800;font-size:11px;touch-action:none}
.btn:active{transform:scale(.92)}
#mapBox{position:absolute;right:calc(8px + env(safe-area-inset-right));top:calc(46px + env(safe-area-inset-top));width:104px;height:104px;padding:3px;pointer-events:none}
#mapCanvas{width:100%;height:100%;border-radius:7px;display:block;background:#1b2a1e}
#cross{position:absolute;left:50%;top:50%;width:18px;height:18px;margin:-9px 0 0 -9px;pointer-events:none}
#cross::before,#cross::after{content:"";position:absolute;background:rgba(255,255,255,.85);box-shadow:0 0 3px #000}
#cross::before{left:8px;top:1px;width:2px;height:16px}
#cross::after{left:1px;top:8px;width:16px;height:2px}
#mineBar{position:absolute;left:50%;top:calc(50% + 20px);transform:translateX(-50%);width:118px;height:16px;border-radius:8px;background:rgba(0,0,0,.6);border:1px solid rgba(255,255,255,.25);overflow:hidden;display:none}
#mineFill{height:100%;width:0%;background:linear-gradient(90deg,#ffd36b,#ff7b3d)}
#mineTxt{position:absolute;inset:0;text-align:center;font-size:10px;line-height:16px;color:#fff;font-weight:900}
#joy{position:absolute;left:calc(16px + env(safe-area-inset-left));bottom:calc(16px + env(safe-area-inset-bottom));width:116px;height:116px;border-radius:50%;background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.22);pointer-events:auto;touch-action:none}
#knob{position:absolute;left:35px;top:35px;width:46px;height:46px;border-radius:50%;background:rgba(220,235,255,.45);border:1px solid rgba(255,255,255,.45);pointer-events:none}
#dock{position:absolute;left:calc(142px + env(safe-area-inset-left));bottom:calc(16px + env(safe-area-inset-bottom));display:flex;flex-direction:column;gap:4px;pointer-events:auto}
.drow{display:flex;gap:4px;align-items:center}
.tool{border:1px solid rgba(255,255,255,.24);background:rgba(8,18,28,.86);color:#eef5ff;padding:6px 8px;border-radius:10px;font-size:11px;font-weight:800;touch-action:none}
.tool.on{background:linear-gradient(135deg,#2b7a4b,#1b4d32);border-color:#7cf0a8}
.bblk{width:31px;height:29px;padding:0;border-radius:8px;border:1px solid rgba(255,255,255,.22);background:rgba(8,18,28,.86);color:#fff;font-size:14px;touch-action:none}
.bblk.on{border-color:#ffd36b;background:rgba(120,84,20,.78)}
#actions{position:absolute;right:calc(10px + env(safe-area-inset-right));bottom:calc(12px + env(safe-area-inset-bottom));display:flex;align-items:flex-end;gap:6px;pointer-events:auto}
.acol{display:flex;flex-direction:column;gap:6px}
.act{width:54px;height:54px;border-radius:50%;border:1px solid rgba(255,255,255,.25);color:#fff;font-weight:900;font-size:10px;line-height:1.15;background:rgba(30,70,120,.86);touch-action:none}
.act:active{transform:scale(.9)}
.atk{width:72px;height:72px;background:linear-gradient(135deg,#c44c2a,#76251f)}
.mini{width:50px;height:34px;border-radius:10px;border:1px solid rgba(255,255,255,.25);color:#fff;font-weight:900;font-size:10px;background:rgba(20,48,70,.86);touch-action:none}
#msg{position:absolute;left:50%;bottom:calc(108px + env(safe-area-inset-bottom));transform:translateX(-50%);padding:6px 12px;opacity:0;transition:.2s;white-space:nowrap;font-size:11px;color:#fff;pointer-events:none;max-width:90vw;overflow:hidden;text-overflow:ellipsis}
.modal{position:fixed;inset:0;z-index:500;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,.58);pointer-events:auto}
.box{width:min(620px,92vw);max-height:86vh;overflow-y:auto;padding:12px}
.mhead{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px}
.mtitle{font-size:16px;font-weight:900;color:#fff}
.tabs{display:flex;gap:5px;margin-bottom:8px;flex-wrap:wrap}
.tab{padding:5px 9px;border-radius:9px;border:1px solid rgba(255,255,255,.18);background:rgba(255,255,255,.07);color:#dce8f5;font-size:11px;font-weight:800}
.tab.on{background:#2b5c88;border-color:#7cc4ff;color:#fff}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:5px}
.cell{border:1px solid rgba(255,255,255,.16);background:rgba(255,255,255,.06);border-radius:9px;padding:6px;font-size:11px;color:#dce8f5;min-height:64px;cursor:pointer;position:relative;text-align:center}
.cell.on{border-color:#ffd36b;background:rgba(255,211,107,.14)}
.cell .ico{font-size:19px;display:block}
.cell .cnt{position:absolute;right:4px;top:2px;font-size:10px;color:#ffd36b;font-weight:900}
.cell .sub{font-size:9px;color:#9bb0c2;margin-top:2px}
.list{display:flex;flex-direction:column;gap:6px}
.item{padding:8px 9px;border-radius:10px;border:1px solid rgba(255,255,255,.14);background:rgba(255,255,255,.06);color:#eef5ff;font-size:11px;line-height:1.45}
.item b{color:#ffd36b}
.item span{color:#9fc8e8;font-size:10px}
.brow{display:flex;gap:5px;margin-top:5px;flex-wrap:wrap}
.sbtn{border:1px solid rgba(255,255,255,.22);background:#213b52;color:#fff;padding:6px 9px;border-radius:8px;font-size:10px;font-weight:800}
#death{position:fixed;inset:0;z-index:900;display:none;align-items:center;justify-content:center;flex-direction:column;background:rgba(20,0,0,.8);color:#fff;text-align:center;pointer-events:auto;padding:20px}
#death h2{color:#ff5d5d;margin:0 0 8px}
#respawn{margin-top:14px;padding:11px 22px;border:0;border-radius:12px;background:linear-gradient(135deg,#d66a35,#8f2d22);color:#fff;font-weight:900;font-size:15px}
#portrait{display:none;position:fixed;inset:0;z-index:2000;align-items:center;justify-content:center;background:#08111b;color:#fff;text-align:center;font-size:19px;font-weight:900}
@media(orientation:portrait){#portrait{display:flex}}
</style>
</head>
<body>
<div id="startScreen">
  <div class="startBox">
    <div class="startTitle">斗破·苍穹方块世界 V3</div>
    <div class="startSub">Three.js 真 3D 方块沙盒 × 斗破修炼</div>
    <button id="startButton">⚔️ 进入苍穹大陆</button>
    <div class="startTips">左下摇杆移动 · 右半屏滑动转视角 · 准星挖掘/放置<br>右下跳跃/冲刺/攻击/斗技 · 右上背包/斗技/视角/昼夜/存档</div>
  </div>
</div>
<canvas id="gameCanvas"></canvas>
<div id="err">3D 引擎加载失败，请检查网络后刷新</div>
<div id="hud">
  <div id="info" class="panel">
    <div class="row"><span class="name">萧炎 · 流浪者</span><span id="viewTag">第三人称</span></div>
    <div class="row"><span id="realm">斗之气 3段</span><span id="flame">异火 Lv.0</span></div>
    <div class="bar"><div id="hpBar" class="fill hp"></div></div>
    <div class="bar"><div id="qiBar" class="fill qi"></div></div>
    <div class="bar"><div id="xpBar" class="fill xp"></div></div>
    <div class="small"><span>❤️<span id="hpTxt">100</span></span><span>⚡<span id="qiTxt">100</span></span><span>✦<span id="xpTxt">0</span></span></div>
    <div class="small"><span>⚔️<span id="atkTxt">15</span></span><span>🛡️<span id="defTxt">4</span></span><span id="zoneTxt">乌坦城外围</span></div>
  </div>
  <div id="top">
    <button id="invBtn" class="btn">🎒 背包</button>
    <button id="skillBtn" class="btn">📜 斗技</button>
    <button id="viewBtn" class="btn">👁️ 视角</button>
    <button id="timeBtn" class="btn">🌤️ 昼夜</button>
    <button id="saveBtn" class="btn">💾 存档</button>
  </div>
  <div id="mapBox" class="panel"><canvas id="mapCanvas" width="208" height="208"></canvas></div>
  <div id="cross"></div>
  <div id="mineBar"><div id="mineFill"></div><div id="mineTxt">挖掘中 0%</div></div>
  <div id="joy"><div id="knob"></div></div>
  <div id="dock">
    <div class="drow">
      <button id="modeMine" class="tool on">⛏️ 破坏</button>
      <button id="modePlace" class="tool">🧱 放置</button>
      <button id="mineBtn" class="tool">⚡ 挖掘</button>
    </div>
    <div class="drow">
      <span style="font-size:10px;color:#c5d1dd">方块:</span>
      <button data-blk="grass" class="bblk on">🟩</button>
      <button data-blk="dirt" class="bblk">🟫</button>
      <button data-blk="stone" class="bblk">🪨</button>
      <button data-blk="wood" class="bblk">🪵</button>
      <button data-blk="plank" class="bblk">🟧</button>
    </div>
  </div>
  <div id="actions">
    <div class="acol"><button id="jumpBtn" class="mini">⬆️ 跳</button><button id="sprintBtn" class="mini">💨 冲</button></div>
    <div class="acol"><button id="s1" class="act">🔥<br>吹火掌</button><button id="s2" class="act">💥<br>八极崩</button></div>
    <button id="atkBtn" class="act atk">⚔️<br>攻击</button>
  </div>
  <div id="msg" class="panel"></div>
</div>
<div id="invModal" class="modal">
  <div class="box panel">
    <div class="mhead"><div class="mtitle">🎒 背包与装备</div><button id="closeInv" class="btn">关闭</button></div>
    <div id="equipGrid" class="grid" style="margin-bottom:8px"></div>
    <div id="invGrid" class="grid"></div>
    <div id="itemBar" class="item" style="margin-top:8px"><b>点击物品查看操作</b><div id="itemBtns" class="brow"></div></div>
  </div>
</div>
<div id="skillModal" class="modal">
  <div class="box panel">
    <div class="mhead"><div class="mtitle">📜 斗技与修炼</div><button id="closeSkill" class="btn">关闭</button></div>
    <div class="tabs">
      <button id="tabSkill" class="tab on">斗技</button>
      <button id="tabCult" class="tab">炼丹/异火/突破</button>
    </div>
    <div id="skillList" class="list"></div>
    <div id="cultList" class="list" style="display:none"></div>
  </div>
</div>
<div id="death"><h2>💀 你已陨落</h2><p>可在乌坦城安全区复活</p><button id="respawn">🔄 复活</button></div>
<div id="portrait">📱<br>请将手机横屏游玩</div>

<script>
if(typeof THREE==="undefined"){document.getElementById("err").style.display="flex";throw new Error("no three");}

const W=128,H=128,Z=32,CS=16,VR=2,TILE=1,GRAV=24,JUMPV=8.2,PR=0.3,PH=1.7,REACH=5.5;
const cv=document.getElementById("gameCanvas"),mapCv=document.getElementById("mapCanvas"),mctx=mapCv.getContext("2d");
const $=id=>document.getElementById(id);
const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
const dist=(x1,z1,x2,z2)=>Math.hypot(x1-x2,z1-z2);
const rnd=(a,b)=>Math.random()*(b-a)+a;
const hash=(x,z,s=1337)=>{let h=(x*374761393+z*668265263+s*1442695041)|0;h=Math.imul(h^(h>>>13),1274126177);return((h^(h>>>16))>>>0)/4294967295;};
window.addEventListener("contextmenu",e=>e.preventDefault());

const BLOCKS=[
{id:0,k:"air",n:"空气",solid:0,hard:0,t:0,s:0,b:0},
{id:1,k:"grass",n:"草方块",solid:1,hard:1.1,t:0,s:1,b:2,drop:"grass",cnt:1},
{id:2,k:"dirt",n:"泥土",solid:1,hard:0.9,t:2,s:2,b:2,drop:"dirt",cnt:1},
{id:3,k:"stone",n:"石头",solid:1,hard:2.4,t:3,s:3,b:3,drop:"stone",cnt:1},
{id:4,k:"wood",n:"原木",solid:1,hard:1.8,t:5,s:4,b:5,drop:"wood",cnt:1},
{id:5,k:"leaves",n:"树叶",solid:1,hard:0.45,t:6,s:6,b:6,drop:"herb",cnt:1,trans:1},
{id:6,k:"ore",n:"青灵石矿",solid:1,hard:3.2,t:7,s:7,b:3,drop:"ore",cnt:2},
{id:7,k:"flame_ore",n:"异火矿",solid:1,hard:4.2,t:8,s:8,b:3,drop:"flame",cnt:1,emissive:1},
{id:8,k:"plank",n:"木板",solid:1,hard:1.5,t:9,s:9,b:9,drop:"plank",cnt:1},
{id:9,k:"sand",n:"沙块",solid:1,hard:0.8,t:10,s:10,b:10,drop:"sand",cnt:1},
{id:10,k:"darkstone",n:"黑石",solid:1,hard:3.5,t:11,s:11,b:11,drop:"stone",cnt:1}
];
const BD={},BK={};BLOCKS.forEach(b=>{BD[b.id]=b;BK[b.k]=b;});

const ITEMS={
grass:{ico:"🟩",n:"草方块",type:"block",bid:1},dirt:{ico:"🟫",n:"泥土",type:"block",bid:2},
stone:{ico:"🪨",n:"石头",type:"block",bid:3},wood:{ico:"🪵",n:"原木",type:"block",bid:4},
plank:{ico:"🟧",n:"木板",type:"block",bid:8},sand:{ico:"🟨",n:"沙块",type:"block",bid:9},
herb:{ico:"🌿",n:"药草",type:"mat"},ore:{ico:"💎",n:"青灵石",type:"mat"},
core:{ico:"💜",n:"魔核",type:"mat"},meat:{ico:"🍖",n:"魔兽肉",type:"mat"},
flame:{ico:"🔥",n:"异火碎片",type:"mat"},pill:{ico:"🧪",n:"聚气散",type:"use"},
heal:{ico:"❤️",n:"回血丹",type:"use"}
};
const QUAL=[{n:"普通",c:"#b8c2cc",m:1},{n:"优秀",c:"#4cd964",m:1.25},{n:"稀有",c:"#3a9dff",m:1.55},{n:"史诗",c:"#bd6cff",m:1.95},{n:"传说",c:"#ffb020",m:2.5}];
const ENAMES={weapon:["木剑","玄铁重尺","青锋剑","焰陨尺","佛怒火莲尺"],armor:["粗布衣","玄重甲","青鳞甲","地心甲","苍穹圣甲"],ring:["纳戒","青灵戒","骨灵戒","异火戒","帝品纳戒"],necklace:["兽牙项链","灵玉吊坠","魔核项链","魂殿坠","圣灵项圈"]};
function makeEquip(slot,q,tier){
 const Q=QUAL[q],names=ENAMES[slot],idx=Math.min(names.length-1,Math.floor((tier-1)/2)),sc=Q.m*(0.85+tier*0.26);
 const eq={uid:"e"+Date.now().toString(36)+Math.floor(Math.random()*1e6),slot,q,tier,name:Q.n+"·"+names[idx],ico:slot==="weapon"?"⚔️":slot==="armor"?"🛡️":slot==="ring"?"💍":"📿",atk:0,def:0,hp:0,qi:0,sb:0,desc:""};
 if(slot==="weapon"){eq.atk=Math.round((8+tier*6)*sc);eq.sb=+(0.05*Q.m).toFixed(2);eq.desc=`攻+${eq.atk} 斗技+${Math.round(eq.sb*100)}%`;}
 else if(slot==="armor"){eq.def=Math.round((5+tier*4)*sc);eq.hp=Math.round((25+tier*18)*sc);eq.desc=`防+${eq.def} 血+${eq.hp}`;}
 else if(slot==="ring"){eq.qi=Math.round((18+tier*14)*sc);eq.sb=+(0.04*Q.m).toFixed(2);eq.desc=`气+${eq.qi} 斗技+${Math.round(eq.sb*100)}%`;}
 else{eq.hp=Math.round((15+tier*10)*sc);eq.def=Math.round((2+tier*2)*sc);eq.atk=Math.round((3+tier*3)*sc);eq.desc=`血+${eq.hp} 攻+${eq.atk} 防+${eq.def}`;}
 return eq;
}

const REALMS=["斗之气","斗者","斗师","大斗师","斗灵","斗王","斗皇","斗宗","斗尊","半圣","斗圣","斗帝"];
const ZONES=[
{n:"乌坦城外围",max:24,minR:0,m1:1,m2:2,ter:"grass"},
{n:"魔兽山脉外围",max:44,minR:1,m1:2,m2:3,ter:"forest"},
{n:"魔兽山脉深处",max:64,minR:2,m1:4,m2:5,ter:"mountain"},
{n:"塔戈尔沙漠",max:82,minR:4,m1:6,m2:7,ter:"desert"},
{n:"黑角域",max:96,minR:6,m1:7,m2:8,ter:"dark"},
{n:"中州外围",max:999,minR:8,m1:8,m2:9,ter:"dark"}
];
function zoneAt(x,z){const d=Math.hypot(x-W/2,z-H/2);for(let i=0;i<ZONES.length;i++)if(d<=ZONES[i].max)return{idx:i,...ZONES[i]};return{idx:ZONES.length-1,...ZONES[ZONES.length-1]};}
function realmName(i,s){return i===0?`斗之气 ${s}段`:i===11&&s>=9?"斗帝 圆满":`${REALMS[i]} ${s}星`;}
function needXp(i,s){return Math.round(100+i*85+s*22);}
function baseStats(i,s,f){return{hp:Math.round(100+i*130+s*14+f*15),qi:Math.round(100+i*95+s*10+f*12),atk:Math.round(15+i*26+s*4+f*7),def:Math.round(4+i*12+s*2+f*3),sm:1+i*0.24+s*0.035+f*0.08};}

const inv={items:[],eq:{weapon:null,armor:null,ring:null,necklace:null}};
function invAdd(k,c=1){if(!ITEMS[k])return true;const e=inv.items.find(it=>it.k==="s"&&it.id===k);if(e){e.c+=c;return true;}if(inv.items.length<24){inv.items.push({k:"s",id:k,c});return true;}return false;}
function invAddEq(eq){if(inv.items.length>=24)return false;inv.items.push({k:"e",eq});return true;}
function invCount(k){return inv.items.filter(it=>it.k==="s"&&it.id===k).reduce((a,b)=>a+b.c,0);}
function invRemove(k,c=1){const i=inv.items.findIndex(it=>it.k==="s"&&it.id===k);if(i<0)return false;inv.items[i].c-=c;if(inv.items[i].c<=0)inv.items.splice(i,1);return true;}
function eqBonus(){let atk=0,def=0,hp=0,qi=0,sb=0;for(const s in inv.eq){const e=inv.eq[s];if(!e)continue;atk+=e.atk||0;def+=e.def||0;hp+=e.hp||0;qi+=e.qi||0;sb+=e.sb||0;}return{atk,def,hp,qi,sb};}

let wdata=null,edits=new Map();
const idx=(x,y,z)=>(y*H+z)*W+x;
const inW=(x,y,z)=>x>=0&&x<W&&y>=0&&y<Z&&z>=0&&z<H;
const getB=(x,y,z)=>inW(x,y,z)?wdata[idx(x,y,z)]:0;
const solid=(x,y,z)=>inW(x,y,z)&&BD[wdata[idx(x,y,z)]].solid;
function topY(x,z){for(let y=Z-1;y>=0;y--)if(solid(x,y,z))return y+1;return 0;}

function terrainH(x,z){
 const d=Math.hypot(x-W/2,z-H/2),zn=zoneAt(x,z);
 let b=zn.ter==="mountain"?8:zn.ter==="forest"?6:5;
 const n1=Math.sin(x*0.09)*Math.cos(z*0.08)*2.2,n2=Math.sin((x+z)*0.15)*1.3,n3=hash(x>>1,z>>1,909)*2-1;
 let h=Math.round(b+n1+n2+n3*(zn.ter==="mountain"?2.4:1.1));
 if(d<7)h=6;
 return clamp(h,2,Z-8);
}
function genWorld(){
 wdata=new Uint8Array(W*Z*H);
 for(let z=0;z<H;z++)for(let x=0;x<W;x++){
  const h=terrainH(x,z),zn=zoneAt(x,z),r1=hash(x,z,101),r2=hash(x,z,202);
  for(let y=0;y<=h;y++){
   let id=3;
   if(y===h)id=zn.ter==="desert"?9:zn.ter==="dark"?10:1;
   else if(y>=h-2)id=zn.ter==="desert"?9:2;
   else id=r2<0.025&&y<h-4?7:r2<0.09&&y<h-2?6:3;
   wdata[idx(x,y,z)]=id;
  }
  if(zn.ter!=="grass"&&r2<0.03&&h+1<Z)wdata[idx(x,h,z)]=r2<0.012?7:6;
  const dc=Math.hypot(x-W/2,z-H/2);
  if(dc>6&&(zn.ter==="grass"||zn.ter==="forest")&&r1>0.93){
   const th=3+Math.floor(r2*2),by=h+1;
   if(by+th+2<Z){
    for(let ty=0;ty<th;ty++)wdata[idx(x,by+ty,z)]=4;
    const top=by+th;
    for(let dx=-2;dx<=2;dx++)for(let dz=-2;dz<=2;dz++)for(let dy=0;dy<=2;dy++){
     if(Math.abs(dx)===2&&Math.abs(dz)===2&&dy>0)continue;
     const lx=x+dx,ly=top+dy,lz=z+dz;
     if(inW(lx,ly,lz)&&wdata[idx(lx,ly,lz)]===0)wdata[idx(lx,ly,lz)]=5;
    }
   }
  }
 }
 for(const[k,id]of edits){const[x,y,z]=k.split(",").map(Number);if(inW(x,y,z))wdata[idx(x,y,z)]=id;}
}

let scene,cam,ren,sun,amb,hemi,sky,cloudGrp,starPts,hlBox;
let matOpaque,matLeaves,matEmissive,timeMode=0;
const chunks=new Map(),dirty=new Set(),rayMeshes=[];
const FACES=[
{d:[0,1,0],c:[[0,1,1],[1,1,1],[1,1,0],[0,1,0]],tk:"t"},
{d:[0,-1,0],c:[[0,0,0],[1,0,0],[1,0,1],[0,0,1]],tk:"b"},
{d:[1,0,0],c:[[1,0,1],[1,0,0],[1,1,0],[1,1,1]],tk:"s"},
{d:[-1,0,0],c:[[0,0,0],[0,0,1],[0,1,1],[0,1,0]],tk:"s"},
{d:[0,0,1],c:[[0,0,1],[1,0,1],[1,1,1],[0,1,1]],tk:"s"},
{d:[0,0,-1],c:[[1,0,0],[0,0,0],[0,1,0],[1,1,0]],tk:"s"}
];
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
 const t=new THREE.CanvasTexture(c);t.magFilter=THREE.NearestFilter;t.minFilter=THREE.NearestFilter;t.generateMipmaps=false;return t;
}
function tileUV(i){const col=i%8,row=Math.floor(i/8);return{u0:(col*16)/128+0.001,u1:((col+1)*16)/128-0.001,vT:1-(row*16)/128-0.001,vB:1-((row+1)*16)/128+0.001};}

function buildChunk(cx,cz){
 if(!scene||!wdata)return;
 const sx=cx*CS,sz=cz*CS;if(sx<0||sz<0||sx>=W||sz>=H)return;
 const bk={o:{p:[],n:[],u:[],i:[]},l:{p:[],n:[],u:[],i:[]},e:{p:[],n:[],u:[],i:[]}};
 for(let z=sz;z<Math.min(sz+CS,H);z++)for(let x=sx;x<Math.min(sx+CS,W);x++)for(let y=0;y<Z;y++){
  const id=wdata[idx(x,y,z)];if(!id)continue;const def=BD[id];
  const b=def.emissive?bk.e:id===5?bk.l:bk.o;
  for(const f of FACES){
   const nx=x+f.d[0],ny=y+f.d[1],nz=z+f.d[2];
   if(f.d[1]===-1&&y===0)continue;
   if(inW(nx,ny,nz)){const nd=BD[wdata[idx(nx,ny,nz)]];if(nd.solid&&!nd.trans)continue;if(id===5&&wdata[idx(nx,ny,nz)]===5)continue;}
   const uv=tileUV(def[f.tk]),bi=b.p.length/3;
   const uvs=[[uv.u0,uv.vB],[uv.u1,uv.vB],[uv.u1,uv.vT],[uv.u0,uv.vT]];
   for(let k=0;k<4;k++){b.p.push(x+f.c[k][0],y+f.c[k][1],z+f.c[k][2]);b.n.push(f.d[0],f.d[1],f.d[2]);b.u.push(uvs[k][0],uvs[k][1]);}
   b.i.push(bi,bi+1,bi+2,bi,bi+2,bi+3);
  }
 }
 const key=cx+","+cz,old=chunks.get(key);
 if(old)for(const m of old){scene.remove(m);m.geometry.dispose();}
 const ms=[];
 const add=(b,mat,sh)=>{if(!b.i.length)return;const g=new THREE.BufferGeometry();g.setAttribute("position",new THREE.Float32BufferAttribute(b.p,3));g.setAttribute("normal",new THREE.Float32BufferAttribute(b.n,3));g.setAttribute("uv",new THREE.Float32BufferAttribute(b.u,2));g.setIndex(b.i);g.computeBoundingSphere();const m=new THREE.Mesh(g,mat);m.castShadow=sh;m.receiveShadow=true;scene.add(m);ms.push(m);};
 add(bk.o,matOpaque,true);add(bk.e,matEmissive,false);add(bk.l,matLeaves,false);
 chunks.set(key,ms);refreshRay();
}
function refreshRay(){rayMeshes.length=0;for(const ms of chunks.values())for(const m of ms)rayMeshes.push(m);}
function markDirty(x,z){if(!inW(x,0,z))return;dirty.add(Math.floor(x/CS)+","+Math.floor(z/CS));}
function setBlock(x,y,z,id,save=true){
 if(!inW(x,y,z))return false;wdata[idx(x,y,z)]=id;if(save)edits.set(`${x},${y},${z}`,id);
 markDirty(x,z);if(x%CS===0)markDirty(x-1,z);if(x%CS===CS-1)markDirty(x+1,z);if(z%CS===0)markDirty(x,z-1);if(z%CS===CS-1)markDirty(x,z+1);
 return true;
}
function updateChunks(px,pz,force=false){
 const pcx=Math.floor(px/CS),pcz=Math.floor(pz/CS);
 for(let dz=-VR;dz<=VR;dz++)for(let dx=-VR;dx<=VR;dx++){
  const cx=pcx+dx,cz=pcz+dz,sx=cx*CS,sz=cz*CS;
  if(sx<0||sz<0||sx>=W||sz>=H)continue;
  if(force||!chunks.has(cx+","+cz))buildChunk(cx,cz);
 }
 for(const[key,ms]of Array.from(chunks.entries())){
  const[cx,cz]=key.split(",").map(Number);
  if(Math.abs(cx-pcx)>VR+1||Math.abs(cz-pcz)>VR+1){for(const m of ms){scene.remove(m);m.geometry.dispose();}chunks.delete(key);}
 }
 refreshRay();
}

const fxRings=[],nukes=[];
function addRing(x,y,z,r,color,life=.35){
 const m=new THREE.Mesh(new THREE.RingGeometry(Math.max(.1,r*.7),Math.max(.2,r),24),new THREE.MeshBasicMaterial({color,transparent:true,opacity:.85,side:THREE.DoubleSide}));
 m.rotation.x=-Math.PI/2;m.position.set(x,y,z);scene.add(m);fxRings.push({m,life,max:life});
}
function addBurst(x,y,z,r,color,life=.4){
 const m=new THREE.Mesh(new THREE.SphereGeometry(r,14,10),new THREE.MeshBasicMaterial({color,transparent:true,opacity:.65}));
 m.position.set(x,y,z);scene.add(m);fxRings.push({m,life,max:life,exp:1});
}
function addLotus(x,y,z){
 const g=new THREE.Group();
 g.add(new THREE.Mesh(new THREE.SphereGeometry(.5,10,8),new THREE.MeshBasicMaterial({color:0xff5a2b,transparent:true,opacity:.9})));
 for(let i=0;i<6;i++){const p=new THREE.Mesh(new THREE.ConeGeometry(.3,1,6),new THREE.MeshBasicMaterial({color:0xffb020,transparent:true,opacity:.8}));const a=i/6*Math.PI*2;p.position.set(Math.cos(a)*.65,.25,Math.sin(a)*.65);p.rotation.z=Math.PI/3;p.rotation.y=-a;g.add(p);}
 g.position.set(x,y+.8,z);scene.add(g);nukes.push({g,x,y,z,t:.8});
}
function updateFX(dt){
 for(let i=fxRings.length-1;i>=0;i--){const r=fxRings[i];r.life-=dt;const t=1-r.life/r.max;r.m.material.opacity=clamp(r.life/r.max,0,1)*.85;r.m.scale.setScalar(r.exp?1+t*1.6:1+t*.35);if(r.life<=0){scene.remove(r.m);r.m.geometry.dispose();r.m.material.dispose();fxRings.splice(i,1);}}
 for(let i=nukes.length-1;i>=0;i--){const n=nukes[i];n.t-=dt;n.g.rotation.y+=dt*5;if(n.t<=0){scene.remove(n.g);addBurst(n.x,n.y+.5,n.z,2.8,0xff6b2b,.5);addRing(n.x,n.y+.1,n.z,7.5,0xffd36b,.55);nukes.splice(i,1);}}
}

const dropsList=[];
function spawnDrop(x,y,z,itemId,cnt=1){
 const m=new THREE.Mesh(new THREE.BoxGeometry(.28,.28,.28),new THREE.MeshLambertMaterial({color:0xffd36b}));
 m.position.set(x,y,z);scene.add(m);dropsList.push({k:"s",id:itemId,c:cnt,x,y,z,vy:3,m,life:50,delay:.4});
}
function spawnEquipDrop(x,y,z,eq){
 const q=QUAL[eq.q]||QUAL[0];
 const m=new THREE.Mesh(new THREE.OctahedronGeometry(.26,0),new THREE.MeshLambertMaterial({color:new THREE.Color(q.c)}));
 m.position.set(x,y,z);scene.add(m);dropsList.push({k:"e",eq,x,y,z,vy:3,m,life:60,delay:.4});
}
function updateDrops(dt){
 for(let i=dropsList.length-1;i>=0;i--){
  const d=dropsList[i];d.life-=dt;d.delay-=dt;d.vy-=GRAV*0.85*dt;d.y+=d.vy*dt;
  const gy=topY(Math.floor(d.x),Math.floor(d.z))+.25;if(d.y<gy){d.y=gy;d.vy=0;}
  d.m.position.set(d.x,d.y+Math.sin(performance.now()*.005+i)*.07,d.z);d.m.rotation.y+=dt*2;
  if(d.life<=0){scene.remove(d.m);dropsList.splice(i,1);continue;}
  if(!P.dead&&d.delay<=0&&dist(P.x,P.z,d.x,d.z)<1.3&&Math.abs(P.y-d.y)<2.2){
   const ok=d.k==="s"?invAdd(d.id,d.c):invAddEq(d.eq);
   if(ok){UI.msg("拾取："+(d.k==="s"?ITEMS[d.id].ico+ITEMS[d.id].n+"×"+d.c:d.eq.ico+d.eq.name));scene.remove(d.m);dropsList.splice(i,1);}
  }
 }
}

let jx=0,jy=0,camYaw=0,camPitch=.4;
const keys={};
const P={
 x:64.5,y:7,z:64.5,vy:0,onG:true,fallY:7,face:0,spd:4.8,sprint:false,sprintT:0,
 hp:100,mhp:100,qi:100,mqi:100,xp:0,ri:0,rs:3,flame:0,atk:15,def:4,sm:1,
 inv:0,hurt:0,dead:false,view:0,acd:0,mesh:null,walk:0,aura:null,
 recalc(fill=false){
  const b=baseStats(this.ri,this.rs,this.flame),e=eqBonus();
  this.mhp=b.hp+e.hp;this.mqi=b.qi+e.qi;this.atk=b.atk+e.atk;this.def=b.def+e.def;this.sm=b.sm+e.sb;
  if(fill){this.hp=this.mhp;this.qi=this.mqi;}else{this.hp=Math.min(this.hp,this.mhp);this.qi=Math.min(this.qi,this.mqi);}
 },
 hit(raw){
  if(this.dead||this.inv>0)return;
  const d=Math.max(1,Math.round(raw*(1-this.def/(this.def+140))));
  this.hp=Math.max(0,this.hp-d);this.hurt=.28;this.inv=.35;
  UI.float(this.x,this.y+1.8,this.z,"-"+d,"#ff6b6b");
  if(this.hp<=0){this.dead=true;this.vy=0;$("death").style.display="flex";}
 },
 respawn(){
  this.dead=false;this.x=64.5;this.z=64.5;this.y=topY(64,64);this.vy=0;this.onG=true;this.fallY=this.y;
  this.hp=this.mhp;this.qi=this.mqi;this.inv=2;$("death").style.display="none";UI.msg("已在安全区复活",true);
 },
 jump(){if(!this.dead&&this.onG){this.vy=JUMPV;this.onG=false;this.fallY=this.y;}},
 sprintNow(){if(!this.dead){this.sprint=true;this.sprintT=3;UI.msg("💨冲刺",true);}},
 toggleView(){this.view=1-this.view;if(this.mesh)this.mesh.visible=this.view===0;$("viewTag").textContent=this.view===0?"第三人称":"第一人称";UI.msg("视角："+(this.view===0?"第三人称":"第一人称"),true);}
};
function addXp(amt){
 P.xp+=amt;let up=false;
 while(!(P.ri>=11&&P.rs>=9)){
  const need=needXp(P.ri,P.rs);if(P.xp<need)break;
  P.xp-=need;if(P.rs>=9){P.ri++;P.rs=1;}else P.rs++;
  up=true;
 }
 if(up){P.recalc(true);UI.msg("✨境界提升！"+realmName(P.ri,P.rs),true);addRing(P.x,P.y+.1,P.z,3.2,0xffd36b,.6);}
}

function makePlayerMesh(){
 const g=new THREE.Group();
 const mc=new THREE.MeshLambertMaterial({color:0x161d2b}),mp=new THREE.MeshLambertMaterial({color:0x12141c}),ms=new THREE.MeshLambertMaterial({color:0xe5b08a}),mh=new THREE.MeshLambertMaterial({color:0x141414}),mb=new THREE.MeshLambertMaterial({color:0xb03426});
 const lg=new THREE.BoxGeometry(.24,.72,.24);
 const lL=new THREE.Mesh(lg,mp);lL.position.set(-.14,.36,0);
 const lR=new THREE.Mesh(lg,mp);lR.position.set(.14,.36,0);
 const body=new THREE.Mesh(new THREE.BoxGeometry(.56,.72,.3),mc);body.position.set(0,1.08,0);
 const belt=new THREE.Mesh(new THREE.BoxGeometry(.6,.12,.34),mb);belt.position.set(0,.78,0);
 const ag=new THREE.BoxGeometry(.2,.68,.22);
 const aL=new THREE.Mesh(ag,mc);aL.position.set(-.42,1.08,0);
 const aR=new THREE.Mesh(ag,mc);aR.position.set(.42,1.08,0);
 const head=new THREE.Mesh(new THREE.BoxGeometry(.46,.46,.46),ms);head.position.set(0,1.72,0);
 const hair=new THREE.Mesh(new THREE.BoxGeometry(.5,.16,.5),mh);hair.position.set(0,1.95,0);
 g.add(lL,lR,body,belt,aL,aR,head,hair);
 const au=new THREE.Mesh(new THREE.RingGeometry(.62,.84,20),new THREE.MeshBasicMaterial({color:0x66f0ff,transparent:true,opacity:.32,side:THREE.DoubleSide}));
 au.rotation.x=-Math.PI/2;au.position.y=.06;au.visible=false;g.add(au);P.aura=au;
 g.traverse(o=>{if(o.isMesh){o.castShadow=true;o.receiveShadow=true;}});
 g.userData={lL,lR,aL,aR};
 scene.add(g);P.mesh=g;
}

function hitBox(x,y,z){
 const r=PR,h=PH,mx0=Math.floor(x-r),mx1=Math.floor(x+r),my0=Math.floor(y),my1=Math.floor(y+h),mz0=Math.floor(z-r),mz1=Math.floor(z+r);
 for(let by=my0;by<=my1;by++)for(let bz=mz0;bz<=mz1;bz++)for(let bx=mx0;bx<=mx1;bx++){
  if(solid(bx,by,bz)&&x+r>bx&&x-r<bx+1&&y+h>by&&y<by+1&&z+r>bz&&z-r<bz+1)return{by};
 }
 return null;
}
function checkZone(x,z){
 const zn=zoneAt(x,z);
 if(P.ri<zn.minR){UI.msg(`⛔需要【${REALMS[zn.minR]}】进入${zn.n}`);return false;}
 return true;
}
function updatePlayer(dt){
 if(P.dead)return;
 if(P.inv>0)P.inv-=dt;if(P.hurt>0)P.hurt-=dt;if(P.acd>0)P.acd-=dt;
 if(P.sprintT>0){P.sprintT-=dt;if(P.sprintT<=0)P.sprint=false;}
 let ix=jx,iy=jy;
 if(Math.abs(ix)<.1&&Math.abs(iy)<.1){ix=(keys.d?1:0)-(keys.a?1:0);iy=(keys.s?1:0)-(keys.w?1:0);}
 const fx=-Math.sin(camYaw),fz=-Math.cos(camYaw),rx=Math.cos(camYaw),rz=-Math.sin(camYaw);
 let mx=fx*(-iy)+rx*ix,mz=fz*(-iy)+rz*ix,ml=Math.hypot(mx,mz);
 if(ml>.05){
  mx/=ml;mz/=ml;P.face=Math.atan2(mx,mz);
  const sp=P.sprint?P.spd*1.55:P.spd;
  const nx=P.x+mx*sp*dt,nz=P.z+mz*sp*dt;
  if(nx>1.2&&nx<W-1.2&&checkZone(nx,P.z)&&!hitBox(nx,P.y,P.z))P.x=nx;
  if(nz>1.2&&nz<H-1.2&&checkZone(P.x,nz)&&!hitBox(P.x,P.y,nz))P.z=nz;
  P.walk+=dt*(P.sprint?14:9);
 }else P.walk=0;
 P.vy-=GRAV*dt;let ny=P.y+P.vy*dt;if(ny<0){ny=0;P.vy=0;}
 if(P.vy<=0){
  const h=hitBox(P.x,ny,P.z);
  if(h){
   const top=h.by+1;
   if(!P.onG){const fd=P.fallY-top;if(fd>4.5){const d=Math.max(1,Math.round((fd-3.5)*4.2));UI.float(P.x,top+2,P.z,"坠落-"+d,"#ff8a3d");P.hit(d);}}
   ny=top;P.vy=0;P.onG=true;P.fallY=ny;
  }else P.onG=false;
 }else{const h=hitBox(P.x,ny,P.z);if(h){ny=h.by-PH-.01;P.vy=0;}P.onG=false;}
 P.y=ny;P.qi=Math.min(P.mqi,P.qi+9*dt);
}
function updatePlayerMesh(){
 if(!P.mesh)return;
 P.mesh.position.set(P.x,P.y,P.z);P.mesh.rotation.y=P.face;
 const w=Math.abs(jx)>.1||Math.abs(jy)>.1||keys.w||keys.a||keys.s||keys.d;
 const sw=w?Math.sin(P.walk)*.65:0,ud=P.mesh.userData;
 if(ud.lL)ud.lL.rotation.x=sw;if(ud.lR)ud.lR.rotation.x=-sw;
 if(ud.aL)ud.aL.rotation.x=-sw*.8;
 if(ud.aR){ud.aR.rotation.x=sw*.8;if(P.acd>.12)ud.aR.rotation.x=-1.4;}
 if(P.aura)P.aura.visible=P.flame>0;
}

const TIER=["","一阶","二阶","三阶","四阶","五阶","六阶","七阶","八阶","九阶"];
function makeMobMesh(tier){
 const g=new THREE.Group(),cols=[0x8b4a42,0xa8423c,0x7e468b,0x3a6f8b,0x4b8b3a,0x8b7b2e,0x8b542e,0xb03a3a,0xc77dff];
 const col=cols[clamp(tier-1,0,8)],sc=.75+tier*.13;
 const bm=new THREE.MeshLambertMaterial({color:col}),em=new THREE.MeshBasicMaterial({color:tier>=7?0xffd36b:0xff4d4d});
 const body=new THREE.Mesh(new THREE.BoxGeometry(.95,.75,1.15),bm);body.position.y=.65;
 const head=new THREE.Mesh(new THREE.SphereGeometry(.42,8,6),bm);head.position.set(0,.95,.6);
 const eL=new THREE.Mesh(new THREE.BoxGeometry(.12,.1,.08),em);eL.position.set(-.16,1.02,.98);
 const eR=eL.clone();eR.position.x=.16;
 g.add(body,head,eL,eR);
 const hm=new THREE.MeshLambertMaterial({color:tier>=6?0x2b2233:0x4d2c27}),hg=new THREE.ConeGeometry(.12,.45,5);
 const hL=new THREE.Mesh(hg,hm);hL.position.set(-.24,1.28,.55);hL.rotation.z=.25;
 const hR=hL.clone();hR.position.x=.24;hR.rotation.z=-.25;g.add(hL,hR);
 const lg=new THREE.BoxGeometry(.2,.45,.2);
 [[-.3,.25,.35],[.3,.25,.35],[-.3,.25,-.35],[.3,.25,-.35]].forEach(p=>{const l=new THREE.Mesh(lg,bm);l.position.set(...p);g.add(l);});
 if(tier>=5){const sm=new THREE.MeshLambertMaterial({color:tier>=8?0xff5a2b:0x59357a});for(let i=-1;i<=1;i++){const s=new THREE.Mesh(new THREE.ConeGeometry(.16,.55+tier*.03,5),sm);s.position.set(0,1.15,i*.3-.1);g.add(s);}}
 g.scale.setScalar(sc);g.traverse(o=>{if(o.isMesh){o.castShadow=true;o.receiveShadow=true;}});return g;
}
const mobs=[];
function makeMob(tx,tz,tier,id){
 const x=tx+.5,z=tz+.5,y=topY(tx,tz),mhp=Math.round(70+tier*65+tier*tier*8);
 const mesh=makeMobMesh(tier);mesh.position.set(x,y,z);scene.add(mesh);
 return{id:id||"m"+(Math.random()*1e9|0),tier,name:TIER[tier]+"魔兽",x,y,z,hp:mhp,mhp,atk:Math.round(7+tier*6+tier*tier*.55),def:Math.round(tier*3.2),spd:2.2+tier*.25,aggro:11+tier*1.1,ar:1.8+tier*.08,acd:0,scd:2+Math.random()*3,stun:0,hurt:0,mesh};
}
function spawnMobsInit(){
 mobs.forEach(m=>scene.remove(m.mesh));mobs.length=0;
 let c=0,t=0;
 while(c<24&&t<300){
  t++;const tx=Math.floor(rnd(8,W-8)),tz=Math.floor(rnd(8,H-8));
  if(dist(tx,tz,64,64)<10||solid(tx,topY(tx,tz),tz))continue;
  const zn=zoneAt(tx,tz),tier=clamp(Math.floor(rnd(zn.m1,zn.m2+1)),1,9);
  mobs.push(makeMob(tx,tz,tier));c++;
 }
}
function dmgMob(m,raw,sx,sz,kn=.6){
 if(!m||m.hp<=0)return false;
 const d=Math.max(1,Math.round(raw*(100/(100+(m.def||0)))));
 m.hp=Math.max(0,m.hp-d);m.hurt=.2;UI.float(m.x,m.y+2.1,m.z,"-"+d,"#ffd36b");
 const dx=m.x-sx,dz=m.z-sz,dd=Math.hypot(dx,dz)||1;
 if(kn>0){const nx=clamp(m.x+dx/dd*kn,1.5,W-1.5),nz=clamp(m.z+dz/dd*kn,1.5,H-1.5);if(!solid(Math.floor(nx),Math.floor(m.y),Math.floor(nz))){m.x=nx;m.z=nz;}}
 if(m.hp<=0){killMob(m);return true;}
 return false;
}
function killMob(m){
 const xp=Math.round(45+m.tier*38+m.tier*m.tier*4);addXp(xp);UI.float(m.x,m.y+2.5,m.z,"+"+xp+"修为","#bd6cff");
 spawnDrop(m.x,m.y+.8,m.z,"core",1+Math.floor(m.tier/3));
 if(Math.random()<.55)spawnDrop(m.x+.4,m.y+.8,m.z+.2,"meat",1);
 if(Math.random()<.2+m.tier*.03)spawnDrop(m.x-.4,m.y+.8,m.z+.3,"flame",1);
 if(m.tier>=4&&Math.random()<.35)spawnDrop(m.x,m.y+.8,m.z-.3,"ore",1);
 if(Math.random()<.22+m.tier*.025){const sl=["weapon","armor","ring","necklace"][Math.floor(Math.random()*4)];spawnEquipDrop(m.x+.5,m.y+.8,m.z-.3,makeEquip(sl,clamp(Math.floor(Math.random()*(1+m.tier*.12)),0,4),clamp(m.tier,1,9)));}
 UI.msg("击败"+m.name+"，掉落魔核与修为");
 let tx,tz,t=0;do{tx=Math.floor(rnd(8,W-8));tz=Math.floor(rnd(8,H-8));t++;}while(t<20&&dist(tx,tz,P.x,P.z)<16);
 const zn=zoneAt(tx,tz),nt=clamp(Math.floor(rnd(zn.m1,zn.m2+1)),1,9);
 scene.remove(m.mesh);Object.assign(m,makeMob(tx,tz,nt,m.id));
}
function updateMobs(dt){
 for(const m of mobs){
  if(m.hurt>0)m.hurt-=dt;if(m.stun>0){m.stun-=dt;continue;}
  if(m.acd>0)m.acd-=dt;if(m.scd>0)m.scd-=dt;
  const dx=P.x-m.x,dz=P.z-m.z,d=Math.hypot(dx,dz)||1,dy=Math.abs(P.y-m.y);
  if(!P.dead&&d<m.aggro&&dy<6){
   if(d>m.ar*.85){
    const nx=clamp(m.x+dx/d*m.spd*dt,1.5,W-1.5),nz=clamp(m.z+dz/d*m.spd*dt,1.5,H-1.5);
    if(!solid(Math.floor(nx),Math.floor(m.y),Math.floor(nz))){m.x=nx;m.z=nz;}
    m.y+=(topY(Math.floor(m.x),Math.floor(m.z))-m.y)*Math.min(1,dt*10);
    m.mesh.rotation.y=Math.atan2(dx,dz);
   }
   if(d<m.ar&&m.acd<=0){P.hit(m.atk);m.acd=1.05;}
   if(m.scd<=0&&m.tier>=2&&d<6.5){P.hit(m.atk*1.25);addRing(m.x,m.y+.2,m.z,2.2,0xc77dff,.35);m.scd=4.2;}
  }
  m.mesh.position.set(m.x,m.y,m.z);
 }
}

let mode="mine",selBlk="grass",target=null,mineKey=null,mineP=0,miningHold=false;
const ray=new THREE.Raycaster(),ndc=new THREE.Vector2(0,0);
function updateRay(){
 if(!cam||!rayMeshes.length){target=null;if(hlBox)hlBox.visible=false;return;}
 ray.setFromCamera(ndc,cam);ray.far=REACH+1.5;
 const hs=ray.intersectObjects(rayMeshes,false);
 if(hs.length&&hs[0].distance<=REACH){
  const p=hs[0].point,n=hs[0].face.normal;
  const bx=Math.floor(p.x-n.x*.5),by=Math.floor(p.y-n.y*.5),bz=Math.floor(p.z-n.z*.5);
  target={bx,by,bz,nx:Math.round(n.x),ny:Math.round(n.y),nz:Math.round(n.z)};
 }else target=null;
 if(hlBox){hlBox.visible=!!target;if(target)hlBox.position.set(target.bx+.5,target.by+.5,target.bz+.5);}
}
function mineOnce(){
 if(!target){UI.msg("对准5格内方块");return;}
 const{bx,by,bz}=target,id=getB(bx,by,bz),def=BD[id];
 if(!def||!def.solid||def.hard<=0){UI.msg("没有可破坏方块");return;}
 const key=`${bx},${by},${bz}`;if(mineKey!==key){mineKey=key;mineP=0;}
 mineP+=.26;$("mineBar").style.display="block";
 const pct=Math.min(100,Math.round(mineP*100));$("mineFill").style.width=pct+"%";$("mineTxt").textContent="挖掘中 "+pct+"%";
 addRing(bx+.5,by+.15,bz+.5,.55,0xe6f0ff,.15);
 if(mineP>=1){
  setBlock(bx,by,bz,0,true);
  if(def.drop&&ITEMS[def.drop])spawnDrop(bx+.5,by+.7,bz+.5,def.drop,def.cnt||1);
  UI.msg("破坏了"+def.n);mineKey=null;mineP=0;$("mineBar").style.display="none";miningHold=false;
 }
}
function placeOnce(){
 if(!target){UI.msg("对准要放置的位置");return;}
 const tx=target.bx+target.nx,ty=target.by+target.ny,tz=target.bz+target.nz;
 if(!inW(tx,ty,tz)){UI.msg("超出世界");return;}
 if(solid(tx,ty,tz)){UI.msg("这里已有方块");return;}
 const meta=ITEMS[selBlk];if(!meta||meta.type!=="block")return;
 if(invCount(selBlk)<=0){UI.msg("没有"+meta.n);return;}
 if(tx===Math.floor(P.x)&&tz===Math.floor(P.z)&&ty>=Math.floor(P.y)&&ty<=Math.floor(P.y+PH)){UI.msg("不能放自己身上");return;}
 setBlock(tx,ty,tz,meta.bid,true);invRemove(selBlk,1);
 addRing(tx+.5,ty+.15,tz+.5,.55,0xffd36b,.2);UI.msg("放置了"+meta.n);
}

function normalAtk(){
 if(P.dead||P.acd>0)return;if(P.qi<4){UI.msg("斗气不足");return;}
 P.acd=.34;P.qi=Math.max(0,P.qi-4);
 const fx=Math.sin(P.face),fz=Math.cos(P.face);
 addRing(P.x+fx*1.1,P.y+.4,P.z+fz*1.1,1.35,0xffd36b,.2);
 let hit=false;const dmg=Math.round(P.atk*1.15);
 for(const m of mobs){
  const dx=m.x-P.x,dz=m.z-P.z,d=Math.hypot(dx,dz);if(d>2.6+m.tier*.08)continue;
  let diff=Math.abs(Math.atan2(dx,dz)-P.face);while(diff>Math.PI)diff=Math.abs(diff-Math.PI*2);
  if(d>1.3&&diff>1.1)continue;dmgMob(m,dmg,P.x,P.z,.5);hit=true;
 }
 if(!hit)UI.msg("⚔️攻击落空");
}

const SKILLS=[
{id:"chuihuo",n:"吹火掌",ico:"🔥",qi:12,cd:.7,mult:1.35,r:3.2,type:"cone",rr:0},
{id:"baji",n:"八极崩",ico:"💥",qi:24,cd:1.15,mult:2.25,r:3.5,type:"aoe",rr:0},
{id:"xizhang",n:"吸掌",ico:"🌀",qi:20,cd:2.2,mult:1.15,r:5,type:"pull",rr:1},
{id:"fengren",n:"风刃",ico:"🌪️",qi:16,cd:.8,mult:1.55,r:5.2,type:"slash",rr:1},
{id:"shihu",n:"狮虎碎金吟",ico:"🦁",qi:34,cd:3.2,mult:2.05,r:6,type:"roar",rr:2},
{id:"yanfen",n:"焰分噬浪尺",ico:"🌊🔥",qi:46,cd:4,mult:3.2,r:6.5,type:"wave",rr:4},
{id:"fonu",n:"佛怒火莲",ico:"🪷🔥",qi:78,cd:8,mult:5.5,r:7.8,type:"nuke",rr:6,nf:1}
];
const learned=new Set(["chuihuo","baji"]),eqSlots=["chuihuo","baji"],cds={};
function castSkill(id){
 const s=SKILLS.find(x=>x.id===id);if(!s||P.dead)return;
 const now=performance.now();if((cds[id]||0)>now){UI.msg(s.n+"冷却中");return;}
 if(P.qi<s.qi){UI.msg("斗气不足");return;}
 P.qi-=s.qi;cds[id]=now+s.cd*1000;
 const fx=Math.sin(P.face),fz=Math.cos(P.face),base=P.atk*s.mult*P.sm;
 if(s.type==="nuke"){
  addLotus(P.x+fx*2.5,P.y+.2,P.z+fz*2.5);
  setTimeout(()=>{for(const m of mobs)if(dist(m.x,m.z,P.x+fx*2.5,P.z+fz*2.5)<=s.r)dmgMob(m,base,P.x,P.z,1.4);},800);
  UI.msg("🪷佛怒火莲！",true);return;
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
  if(s.type==="roar")m.stun=Math.max(m.stun||0,1.4);
 }
 UI.msg(`${s.ico}${s.n}！命中${hit}个目标`,true);
}

function applyTime(){
 const pres=[
  {skyT:0x4f9be8,skyB:0xcde8ff,sun:0xfff1d0,si:1.25,amb:0xbfd8ff,ai:.72,hs:0x9fd0ff,hg:0x5a7a4a,hi:.55,sp:[38,62,26],cc:0xffffff},
  {skyT:0xb84b2c,skyB:0xffb56b,sun:0xffa64d,si:1.15,amb:0xffc8a0,ai:.58,hs:0xffa25c,hg:0x4a3528,hi:.45,sp:[55,20,-30],cc:0xffd2a6},
  {skyT:0x0b1630,skyB:0x24345c,sun:0x7fa4ff,si:.55,amb:0x5e78b8,ai:.48,hs:0x4a66a8,hg:0x1f2838,hi:.35,sp:[-28,45,20],cc:0x6f7ea8}
 ];
 const p=pres[timeMode%3];
 scene.background=new THREE.Color(p.skyB);scene.fog=new THREE.Fog(p.skyB,38,92);
 sun.color.setHex(p.sun);sun.intensity=p.si;sun.position.set(...p.sp);
 amb.color.setHex(p.amb);amb.intensity=p.ai;
 hemi.color.setHex(p.hs);hemi.groundColor.setHex(p.hg);hemi.intensity=p.hi;
 if(sky)sky.material.color.setHex(p.skyT);
 if(cloudGrp)cloudGrp.traverse(o=>{if(o.isMesh)o.material.color.setHex(p.cc);});
 if(starPts)starPts.visible=(timeMode%3===2);
}

function init3D(){
 scene=new THREE.Scene();
 cam=new THREE.PerspectiveCamera(70,innerWidth/innerHeight,.1,220);
 ren=new THREE.WebGLRenderer({canvas:cv,antialias:false,powerPreference:"high-performance"});
 ren.setPixelRatio(Math.min(devicePixelRatio||1,1.4));
 ren.setSize(innerWidth,innerHeight,false);
 ren.shadowMap.enabled=true;ren.shadowMap.type=THREE.PCFSoftShadowMap;

 amb=new THREE.AmbientLight(0xbfd8ff,.72);scene.add(amb);
 hemi=new THREE.HemisphereLight(0x9fd0ff,0x5a7a4a,.55);scene.add(hemi);
 sun=new THREE.DirectionalLight(0xfff1d0,1.25);sun.position.set(38,62,26);sun.castShadow=true;
 sun.shadow.mapSize.set(1024,1024);sun.shadow.camera.near=1;sun.shadow.camera.far=130;
 const d=26;sun.shadow.camera.left=-d;sun.shadow.camera.right=d;sun.shadow.camera.top=d;sun.shadow.camera.bottom=-d;
 scene.add(sun);

 sky=new THREE.Mesh(new THREE.SphereGeometry(160,18,12),new THREE.MeshBasicMaterial({color:0x4f9be8,side:THREE.BackSide,fog:false}));
 scene.add(sky);

 cloudGrp=new THREE.Group();
 const cm=new THREE.MeshLambertMaterial({color:0xffffff,transparent:true,opacity:.88});
 for(let i=0;i<20;i++){
  const g=new THREE.Group(),n=2+(Math.random()*2|0);
  for(let j=0;j<n;j++){const b=new THREE.Mesh(new THREE.BoxGeometry(5+Math.random()*4,1.2,3.5+Math.random()*3),cm);b.position.set((j-n/2)*3.2,0,Math.random()*2-1);g.add(b);}
  g.position.set(rnd(-70,70),28+Math.random()*8,rnd(-70,70));cloudGrp.add(g);
 }
 scene.add(cloudGrp);

 starPts=new THREE.Points(new THREE.BufferGeometry().setFromPoints(Array.from({length:120},()=>new THREE.Vector3(rnd(-100,100),rnd(30,100),rnd(-100,100)))),new THREE.PointsMaterial({color:0xffffff,size:.8}));
 starPts.visible=false;scene.add(starPts);

 const atlas=makeAtlas();
 matOpaque=new THREE.MeshLambertMaterial({map:atlas});
 matLeaves=new THREE.MeshLambertMaterial({map:atlas,transparent:true,alphaTest:.1,opacity:.95});
 matEmissive=new THREE.MeshBasicMaterial({map:atlas});

 hlBox=new THREE.LineSegments(new THREE.EdgesGeometry(new THREE.BoxGeometry(1.005,1.005,1.005)),new THREE.LineBasicMaterial({color:0xffffff}));
 hlBox.visible=false;scene.add(hlBox);

 makePlayerMesh();
 applyTime();
 resize3D();
}

function resize3D(){
 if(!ren||!cam)return;
 const w=innerWidth,h=innerHeight;
 ren.setPixelRatio(Math.min(devicePixelRatio||1,1.4));
 ren.setSize(w,h,false);
 cam.aspect=w/h;cam.updateProjectionMatrix();
}
window.addEventListener("resize",resize3D);

const floats=[];
const UI={
 msg(t,force=false){$("msg").textContent=t;$("msg").style.opacity="1";clearTimeout(UI._t);UI._t=setTimeout(()=>{$("msg").style.opacity="0";},2200);},
 float(x,y,z,text,color){
  const cv2=document.createElement("div");
  floats.push({x,y,z,text,color,life:.9,el:document.createElement("div")});
 },
 addDamageFloat(x,y,z,text,color){this.float(x,y,z,text,color);},
 refresh(){
  $("hpBar").style.width=clamp(P.hp/P.mhp*100,0,100)+"%";
  $("qiBar").style.width=clamp(P.qi/P.mqi*100,0,100)+"%";
  const nx=needXp(P.ri,P.rs);$("xpBar").style.width=clamp(P.xp/nx*100,0,100)+"%";
  $("hpTxt").textContent=Math.round(P.hp);$("qiTxt").textContent=Math.round(P.qi);$("xpTxt").textContent=Math.round(P.xp);
  $("realm").textContent=realmName(P.ri,P.rs);$("flame").textContent="异火 Lv."+P.flame;
  $("atkTxt").textContent=P.atk;$("defTxt").textContent=P.def;
  $("zoneTxt").textContent=zoneAt(Math.floor(P.x),Math.floor(P.z)).n;
 },
 renderInv(){
  const eg=$("equipGrid");eg.innerHTML="";
  ["weapon","armor","ring","necklace"].forEach(sl=>{
   const e=inv.eq[sl],c=document.createElement("div");c.className="cell";
   c.innerHTML=`<span class="ico">${e?e.ico:"▫️"}</span>${e?`<div style="color:${QUAL[e.q].c}">${e.name}</div><div class="sub">${e.desc}</div>`:sl}<div class="sub">${e?"点击卸下":""}</div>`;
   if(e)c.onpointerdown=ev=>{ev.preventDefault();inv.eq[sl]=null;invAddEq(e);P.recalc();UI.renderInv();};
   eg.appendChild(c);
  });
  const ig=$("invGrid");ig.innerHTML="";
  inv.items.forEach((it,idx)=>{
   const c=document.createElement("div");c.className="cell";
   if(it.k==="s"){
    const m=ITEMS[it.id];c.innerHTML=`<span class="cnt">${it.c}</span><span class="ico">${m.ico}</span>${m.n}`;
    c.onpointerdown=ev=>{ev.preventDefault();selectItem(idx);};
   }else{
    const e=it.eq;c.innerHTML=`<span class="ico">${e.ico}</span><div style="color:${QUAL[e.q].c}">${e.name}</div><div class="sub">${e.desc}</div>`;
    c.onpointerdown=ev=>{ev.preventDefault();selectItem(idx);};
   }
   ig.appendChild(c);
  });
  $("itemBtns").innerHTML="";
 },
 openInv(){$("invModal").style.display="flex";this.renderInv();},
 closeInv(){$("invModal").style.display="none";},
 renderSkillTab(){
  const sl=$("skillList");sl.innerHTML="";
  SKILLS.forEach(s=>{
   const ok=!learned.has(s.id)&&P.ri>=s.rr&&(!s.nf||P.flame>=s.nf);
   const d=document.createElement("div");d.className="item";
   d.innerHTML=`<b>${s.ico}${s.n}</b><br><span>气${s.qi} 冷却${s.cd}s 范围${s.r} 倍率${s.mult}x ${learned.has(s.id)?"已学会":"需"+REALMS[s.rr]+(s.nf?"+异火Lv."+s.nf:"")}</span>`;
   const br=document.createElement("div");br.className="brow";
   if(!learned.has(s.id)){
    const b=document.createElement("button");b.className="sbtn";b.textContent=ok?"学习":"条件不足";
    b.onpointerdown=e=>{e.preventDefault();if(ok){learned.add(s.id);UI.msg("学会"+s.n,true);UI.renderSkillTab();}};
    br.appendChild(b);
   }else{
    [0,1].forEach(i=>{const b=document.createElement("button");b.className="sbtn";b.textContent="装到槽"+(i+1);b.onpointerdown=e=>{e.preventDefault();eqSlots[i]=s.id;UI.msg(s.n+"已装槽"+(i+1),true);};br.appendChild(b);});
   }
   d.appendChild(br);sl.appendChild(d);
  });
 },
 renderCultTab(){
  const cl=$("cultList");cl.innerHTML="";
  const mk=(title,desc,fn)=>{
   const d=document.createElement("div");d.className="item";d.innerHTML=`<b>${title}</b><br><span>${desc}</span>`;
   const b=document.createElement("button");b.className="sbtn";b.textContent="执行";b.onpointerdown=e=>{e.preventDefault();fn();UI.renderCultTab();};
   const br=document.createElement("div");br.className="brow";br.appendChild(b);d.appendChild(br);cl.appendChild(d);
  };
  mk("🧪炼制聚气散","3🌿 + 1💜（当前 "+invCount("herb")+" / "+invCount("core")+"）",()=>{
   if(invCount("herb")>=3&&invCount("core")>=1){invRemove("herb",3);invRemove("core",1);invAdd("pill",1);UI.msg("炼制聚气散成功",true);}else UI.msg("材料不足");
  });
  mk("❤️炼制回血丹","2🌿 + 1🍖（当前 "+invCount("herb")+" / "+invCount("meat")+"）",()=>{
   if(invCount("herb")>=2&&invCount("meat")>=1){invRemove("herb",2);invRemove("meat",1);invAdd("heal",1);UI.msg("炼制回血丹成功",true);}else UI.msg("材料不足");
  });
  mk("🔥升级异火","5🔥 + 2💎（当前 "+invCount("flame")+" / "+invCount("ore")+"）",()=>{
   if(invCount("flame")>=5&&invCount("ore")>=2){invRemove("flame",5);invRemove("ore",2);P.flame++;P.recalc();UI.msg("异火提升至Lv."+P.flame,true);}else UI.msg("材料不足");
  });
  mk("⚡手动突破","消耗当前阶段修为直接提升",()=>{
   const need=needXp(P.ri,P.rs);
   if(P.xp>=need){P.xp-=need;if(P.rs>=9){P.ri++;P.rs=1;}else P.rs++;P.recalc(true);UI.msg("突破成功！"+realmName(P.ri,P.rs),true);}else UI.msg("修为不足");
  });
 }
};

function selectItem(idx){
 const it=inv.items[idx];if(!it)return;
 $("itemBtns").innerHTML="";
 if(it.k==="s"){
  const m=ITEMS[it.id];
  if(m.type==="use"){
   const b=document.createElement("button");b.className="sbtn";b.textContent="使用";
   b.onpointerdown=e=>{e.preventDefault();if(it.id==="pill"){invRemove("pill",1);P.qi=P.mqi;addXp(60);UI.msg("使用聚气散",true);}else{invRemove("heal",1);P.hp=Math.min(P.mhp,P.hp+70);UI.msg("使用回血丹",true);}UI.renderInv();};
   $("itemBtns").appendChild(b);
  }
  const d=document.createElement("button");d.className="sbtn";d.textContent="丢弃";
  d.onpointerdown=e=>{e.preventDefault();invRemove(it.id,it.c);spawnDrop(P.x+Math.sin(P.face),P.y+.6,P.z+Math.cos(P.face),it.id,it.c);UI.renderInv();};
  $("itemBtns").appendChild(d);
 }else{
  const b=document.createElement("button");b.className="sbtn";b.textContent="装备";
  b.onpointerdown=e=>{e.preventDefault();const eq=it.eq;inv.items.splice(idx,1);const old=inv.eq[eq.slot];inv.eq[eq.slot]=eq;if(old)invAddEq(old);P.recalc();UI.msg("装备"+eq.name,true);UI.renderInv();};
  const d=document.createElement("button");d.className="sbtn";d.textContent="丢弃";
  d.onpointerdown=e=>{e.preventDefault();inv.items.splice(idx,1);spawnEquipDrop(P.x+Math.sin(P.face),P.y+.6,P.z+Math.cos(P.face),it.eq);UI.renderInv();};
  $("itemBtns").appendChild(b,d);
 }
}

function saveGame(){
 const data={
  x:P.x,y:P.y,z:P.z,hp:P.hp,mhp:P.mhp,qi:P.qi,mqi:P.mqi,xp:P.xp,ri:P.ri,rs:P.rs,flame:P.flame,
  inv:{items:inv.items,eq:inv.eq},skills:{learned:[...learned],eq:eqSlots},
  edits:[...edits.entries()],mobs:mobs.map(m=>({id:m.id,tier:m.tier,x:m.x,y:m.y,z:m.z,hp:m.hp,mhp:m.mhp}))
 };
 localStorage.setItem("doupo_v3_save",JSON.stringify(data));UI.msg("💾已保存",true);
}
function loadGame(){
 try{
  const raw=localStorage.getItem("doupo_v3_save");if(!raw)return;
  const d=JSON.parse(raw);
  P.x=d.x??P.x;P.y=d.y??P.y;P.z=d.z??P.z;P.xp=d.xp??0;P.ri=d.ri??0;P.rs=d.rs??3;P.flame=d.flame??0;
  if(d.inv){inv.items=d.inv.items||[];inv.eq=Object.assign({weapon:null,armor:null,ring:null,necklace:null},d.inv.eq||{});}
  if(d.skills){learned.clear();(d.skills.learned||["chuihuo","baji"]).forEach(x=>learned.add(x));if(d.skills.eq)eqSlots.splice(0,2,...d.skills.eq);}
  edits=new Map(d.edits||[]);
  P.recalc();if(d.hp)P.hp=d.hp;if(d.qi)P.qi=d.qi;
  if(d.mobs&&d.mobs.length){mobs.length=0;d.mobs.forEach(m=>{const mo=makeMob(Math.floor(m.x),Math.floor(m.z),m.tier,m.id);mo.x=m.x;mo.y=m.y;mo.z=m.z;mo.hp=m.hp;mo.mhp=m.mhp;mo.mesh.position.set(m.x,m.y,m.z);mobs.push(mo);});}
 }catch(e){console.warn(e);}
}

function drawMinimap(){
 const s=208;mctx.fillStyle="#2f6b3c";mctx.fillRect(0,0,s,s);
 for(let i=0;i<ZONES.length;i++){
  const z=ZONES[i],r=Math.min(z.max,W/2)/W*s;
  mctx.strokeStyle="rgba(255,255,255,.12)";mctx.beginPath();mctx.arc(s/2,s/2,r,0,Math.PI*2);mctx.stroke();
 }
 mctx.fillStyle="#e84b43";mobs.forEach(m=>mctx.fillRect(m.x/W*s-2,m.z/H*s-2,4,4));
 mctx.fillStyle="#fff";mctx.fillRect(P.x/W*s-4,P.z/H*s-4,8,8);
}

function bindPress(id,fn,hold=false){
 const e=$(id);if(!e)return;let t=null;
 e.addEventListener("pointerdown",ev=>{ev.preventDefault();ev.stopPropagation();fn();if(hold)t=setInterval(fn,130);});
 const cl=()=>{if(t){clearInterval(t);t=null;}};
 e.addEventListener("pointerup",cl);e.addEventListener("pointercancel",cl);e.addEventListener("pointerleave",cl);
}

function setupControls(){
 const joy=$("joy"),knob=$("knob");let jid=null;
 function upJ(cx,cy){
  const r=joy.getBoundingClientRect(),dx=cx-(r.left+r.width/2),dy=cy-(r.top+r.height/2),max=36,len=Math.hypot(dx,dy);
  const nx=len>max?dx/len*max:dx,ny=len>max?dy/len*max:dy;
  jx=nx/max;jy=ny/max;knob.style.transform=`translate(${nx}px,${ny}px)`;
 }
 joy.addEventListener("pointerdown",e=>{e.preventDefault();jid=e.pointerId;try{joy.setPointerCapture(e.pointerId);}catch(_){}upJ(e.clientX,e.clientY);});
 joy.addEventListener("pointermove",e=>{if(e.pointerId!==jid)return;e.preventDefault();upJ(e.clientX,e.clientY);});
 const rj=()=>{jid=null;jx=0;jy=0;knob.style.transform="translate(0,0)";};
 joy.addEventListener("pointerup",rj);joy.addEventListener("pointercancel",rj);

 // 右半屏滑动转视角
 let cid=null,lastX=0,lastY=0;
 cv.addEventListener("pointerdown",e=>{
  if(!running)return;e.preventDefault();
  if(e.clientX<innerWidth*0.38)return;
  cid=e.pointerId;lastX=e.clientX;lastY=e.clientY;
 });
 cv.addEventListener("pointermove",e=>{
  if(e.pointerId!==cid)return;e.preventDefault();
  const dx=e.clientX-lastX,dy=e.clientY-lastY;lastX=e.clientX;lastY=e.clientY;
  camYaw-=dx*.006;camPitch=clamp(camPitch+dy*.004,.08,1.15);
 });
 const rc=()=>{cid=null;};
 cv.addEventListener("pointerup",rc);cv.addEventListener("pointercancel",rc);
 window.addEventListener("keydown",e=>{keys[e.key.toLowerCase()]=true;if(e.key===" ")P.jump();});
 window.addEventListener("keyup",e=>{keys[e.key.toLowerCase()]=false;});

 bindPress("atkBtn",normalAtk);bindPress("s1",()=>castSkill(eqSlots[0]));bindPress("s2",()=>castSkill(eqSlots[1]));
 bindPress("jumpBtn",()=>P.jump());bindPress("sprintBtn",()=>P.sprintNow());
 bindPress("mineBtn",()=>{mode="mine";mineOnce();},true);
 bindPress("modeMine",()=>{mode="mine";$("modeMine").classList.add("on");$("modePlace").classList.remove("on");mineOnce();},true);
 bindPress("modePlace",()=>{mode="place";$("modePlace").classList.add("on");$("modeMine").classList.remove("on");placeOnce();},true);
 document.querySelectorAll(".bblk").forEach(b=>b.addEventListener("pointerdown",e=>{
  e.preventDefault();selBlk=b.dataset.blk;document.querySelectorAll(".bblk").forEach(x=>x.classList.remove("on"));b.classList.add("on");
  mode="place";$("modePlace").classList.add("on");$("modeMine").classList.remove("on");
 }));
 bindPress("invBtn",()=>UI.openInv());bindPress("closeInv",()=>UI.closeInv());
 bindPress("skillBtn",()=>{$("skillModal").style.display="flex";UI.renderSkillTab();});
 bindPress("closeSkill",()=>{$("skillModal").style.display="none";});
 bindPress("tabSkill",()=>{$("tabSkill").classList.add("on");$("tabCult").classList.remove("on");$("skillList").style.display="flex";$("cultList").style.display="none";UI.renderSkillTab();});
 bindPress("tabCult",()=>{$("tabCult").classList.add("on");$("tabSkill").classList.remove("on");$("skillList").style.display="none";$("cultList").style.display="flex";UI.renderCultTab();});
 bindPress("viewBtn",()=>P.toggleView());
 bindPress("timeBtn",()=>{timeMode=(timeMode+1)%3;applyTime();UI.msg("切换天气/时间",true);});
 bindPress("saveBtn",()=>saveGame());
 bindPress("respawn",()=>P.respawn());
}

let running=false,last=0;
function loop(t){
 requestAnimationFrame(loop);
 if(!last)last=t;const dt=Math.min((t-last)/1000,.033);last=t;
 if(!running)return;

 updatePlayer(dt);updateMobs(dt);updateDrops(dt);updateFX(dt);
 updateChunks(P.x,P.z,false);
 if(dirty.size){let n=0;for(const k of Array.from(dirty)){const[cx,cz]=k.split(",").map(Number);buildChunk(cx,cz);dirty.delete(k);if(++n>=2)break;}}
 updatePlayerMesh();
 if(miningHold&&mode==="mine"&&target)mineOnce();

 // 相机
 const tx=P.x,tz=P.z,ty=P.y+1.45;
 if(P.view===0){
  const cd=5.2,ox=Math.sin(camYaw)*Math.cos(camPitch)*cd,oy=Math.sin(camPitch)*cd+1.2,oz=Math.cos(camYaw)*Math.cos(camPitch)*cd;
  cam.position.set(tx+ox,ty+oy,tz+oz);
 }else{
  cam.position.set(tx,ty+.15,tz);
 }
 cam.lookAt(tx,ty,tz);
 updateRay();

 // 天空跟随
 if(cloudGrp)cloudGrp.position.x=Math.sin(t*.00002)*4;
 UI.refresh();drawMinimap();
 ren.render(scene,cam);
}

document.getElementById("startButton").addEventListener("pointerdown",e=>{
 e.preventDefault();
 $("startScreen").style.display="none";
 init3D();
 genWorld();
 loadGame();
 inv.initStarter?inv.initStarter():null;
 if(inv.items.length===0){invAdd("grass",12);invAdd("dirt",16);invAdd("stone",12);invAdd("wood",10);invAdd("plank",10);invAdd("herb",4);invAdd("pill",2);invAdd("heal",2);invAddEq(makeEquip("weapon",0,1));invAddEq(makeEquip("armor",0,1));}
 if(mobs.length===0)spawnMobsInit();
 P.y=topY(Math.floor(P.x),Math.floor(P.z));
 P.recalc();P.hp=P.mhp;P.qi=P.mqi;
 updateChunks(P.x,P.z,true);
 setupControls();
 running=true;
 UI.msg("欢迎来到苍穹大陆 V3！",true);
 requestAnimationFrame(loop);
});
</script>
</body>
</html>
