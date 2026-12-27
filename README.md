<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="theme-color" content="#0a0a10">
<title>斗破苍穹：万界人生 V0.1</title>
<style>
/* ================= 基础 ================= */
*, *::before, *::after {
  box-sizing: border-box;
  -webkit-tap-highlight-color: transparent;
  -webkit-touch-callout: none;
}
html, body {
  margin: 0; padding: 0;
  width: 100%; height: 100%;
  overflow: hidden;
  background: #0a0a10;
  color: #e8e0d0;
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Helvetica Neue", "Microsoft YaHei", sans-serif;
  font-size: 15px;
  line-height: 1.6;
  -webkit-text-size-adjust: 100%;
  text-size-adjust: 100%;
  overscroll-behavior: none;
  user-select: none;
  -webkit-user-select: none;
}
input, textarea {
  user-select: text;
  -webkit-user-select: text;
  font-family: inherit;
  font-size: 16px;
}
#app {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.screen {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.hidden { display: none !important; }

/* ================= 标题界面 ================= */
#screen-title {
  align-items: center;
  justify-content: center;
  padding: 24px;
  background: radial-gradient(ellipse at 50% 30%, #1a1626 0%, #0a0a10 70%);
  gap: 6px;
}
.title-main {
  font-size: 40px;
  font-weight: 800;
  letter-spacing: 6px;
  color: #f5d78e;
  text-shadow: 0 0 30px rgba(245, 215, 142, 0.35);
}
.title-sub {
  font-size: 16px;
  letter-spacing: 8px;
  color: #9a8f7a;
  margin-bottom: 4px;
}
.title-ver {
  font-size: 11px;
  color: #4a4458;
  letter-spacing: 2px;
  margin-bottom: 36px;
}
.title-btns {
  display: flex;
  flex-direction: column;
  gap: 12px;
  width: 100%;
  max-width: 260px;
}

/* ================= 通用按钮 ================= */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 20px;
  border-radius: 10px;
  border: 1px solid #3a3448;
  background: #1a1626;
  color: #e8e0d0;
  font-size: 15px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.12s;
  -webkit-appearance: none;
  appearance: none;
  touch-action: manipulation;
  font-family: inherit;
}
.btn:active { transform: scale(0.97); background: #241e33; }
.btn-primary {
  background: linear-gradient(135deg, #3a2d5c, #2a2140);
  border-color: #6b5a9e;
  color: #f5d78e;
  font-weight: 600;
}
.btn-primary:active { background: #4a3a75; }
.btn-block { width: 100%; }

/* ================= 角色创建 ================= */
#screen-create {
  background: #0a0a10;
}
.create-header {
  flex: 0 0 auto;
  padding: 12px 16px;
  padding-top: calc(12px + env(safe-area-inset-top));
  border-bottom: 1px solid #221e33;
  background: #100e18;
  display: flex;
  align-items: center;
  gap: 10px;
}
.create-back {
  flex: 0 0 auto;
  width: 34px; height: 34px;
  border-radius: 8px;
  border: 1px solid #3a3448;
  background: #1a1626;
  color: #b8b0a0;
  font-size: 16px;
  cursor: pointer;
  touch-action: manipulation;
  -webkit-appearance: none;
  display: flex; align-items: center; justify-content: center;
}
.create-back:active { background: #241e33; }
.create-title {
  flex: 1;
  font-size: 15px;
  font-weight: 600;
  color: #f5d78e;
  text-align: center;
  padding-right: 34px;
}
.create-body {
  flex: 1 1 auto;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  overscroll-behavior: contain;
  padding: 16px;
}
.create-footer {
  flex: 0 0 auto;
  padding: 12px 16px;
  padding-bottom: calc(12px + env(safe-area-inset-bottom));
  border-top: 1px solid #221e33;
  background: #100e18;
}

/* 种族卡片 */
.race-card {
  border: 1px solid #302a44;
  border-radius: 12px;
  padding: 12px 14px;
  margin-bottom: 10px;
  background: linear-gradient(180deg, #16131f, #12101a);
  cursor: pointer;
  transition: all 0.15s;
  touch-action: manipulation;
}
.race-card:active { transform: scale(0.985); background: #1c1829; }
.race-card.selected {
  border-color: #8a6fd8;
  background: linear-gradient(180deg, #241d3a, #1a1626);
  box-shadow: 0 0 16px rgba(138, 111, 216, 0.25);
}
.race-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 4px;
}
.race-name {
  font-size: 16px;
  font-weight: 700;
  color: #f5d78e;
}
.race-tag {
  font-size: 11px;
  color: #8a8070;
  border: 1px solid #3a3448;
  border-radius: 20px;
  padding: 1px 8px;
}
.race-desc {
  font-size: 12.5px;
  color: #9a9080;
  line-height: 1.55;
  margin-bottom: 6px;
}
.race-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  font-size: 11px;
  color: #7a8a9a;
}
.race-meta span {
  background: #1a1a26;
  border-radius: 5px;
  padding: 2px 7px;
}

/* 表单 */
.form-row {
  margin-bottom: 16px;
}
.form-label {
  display: block;
  font-size: 13px;
  color: #8a8070;
  margin-bottom: 6px;
  font-weight: 500;
}
.form-input {
  width: 100%;
  padding: 12px 14px;
  border-radius: 10px;
  border: 1px solid #3a3448;
  background: #15121f;
  color: #e8e0d0;
  font-size: 16px;
  outline: none;
  -webkit-appearance: none;
  appearance: none;
}
.form-input:focus { border-color: #8a6fd8; }
.option-row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.option-chip {
  padding: 9px 16px;
  border-radius: 9px;
  border: 1px solid #302a44;
  background: #15121f;
  color: #b8b0a0;
  font-size: 14px;
  cursor: pointer;
  touch-action: manipulation;
  -webkit-appearance: none;
  font-family: inherit;
}
.option-chip:active { background: #1c1829; }
.option-chip.selected {
  border-color: #8a6fd8;
  background: #2a2140;
  color: #f5d78e;
  font-weight: 600;
}
.bg-card {
  border: 1px solid #302a44;
  border-radius: 10px;
  padding: 10px 12px;
  margin-bottom: 8px;
  background: #15121f;
  cursor: pointer;
  touch-action: manipulation;
}
.bg-card:active { background: #1c1829; }
.bg-card.selected {
  border-color: #8a6fd8;
  background: #241d3a;
}
.bg-name { font-size: 14px; font-weight: 600; color: #d8d0c0; }
.bg-desc { font-size: 12px; color: #8a8070; margin-top: 2px; }
.bg-bonus { font-size: 11px; color: #6ec98a; margin-top: 3px; }

/* 确认页 */
.confirm-block {
  background: #15121f;
  border: 1px solid #302a44;
  border-radius: 12px;
  padding: 14px;
  margin-bottom: 12px;
}
.confirm-title {
  font-size: 13px;
  color: #8a8070;
  margin-bottom: 8px;
  font-weight: 600;
}
.confirm-line {
  display: flex;
  justify-content: space-between;
  font-size: 13.5px;
  padding: 4px 0;
  border-bottom: 1px dashed #221e33;
}
.confirm-line:last-child { border-bottom: none; }
.confirm-key { color: #8a8070; }
.confirm-val { color: #e8e0d0; font-weight: 500; }
.confirm-val.gold { color: #f5d78e; }
.confirm-val.blue { color: #8ab4f8; }
.confirm-val.green { color: #6ec98a; }

/* ================= 游戏主界面 ================= */
#screen-game {
  background: #0a0a10;
}

#hud {
  flex: 0 0 auto;
  padding: 8px 12px;
  padding-top: calc(8px + env(safe-area-inset-top));
  background: linear-gradient(180deg, #15121f, #100e18);
  border-bottom: 1px solid #221e33;
}
.hud-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
}
.hud-name {
  color: #f5d78e;
  font-weight: 700;
  font-size: 14px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.hud-realm {
  color: #8ab4f8;
  font-weight: 600;
  font-size: 13px;
  white-space: nowrap;
}
.hud-bars {
  display: flex;
  gap: 8px;
  margin: 6px 0 5px;
}
.bar {
  flex: 1;
  height: 14px;
  background: #1a1626;
  border-radius: 7px;
  overflow: hidden;
  position: relative;
  border: 1px solid #2a2438;
}
.bar-fill {
  height: 100%;
  border-radius: 7px;
  transition: width 0.25s ease;
}
.bar-hp .bar-fill { background: linear-gradient(90deg, #7a2a2a, #c94a4a); }
.bar-mp .bar-fill { background: linear-gradient(90deg, #2a4a7a, #4a8ac9); }
.bar-text {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 10px;
  color: #fff;
  text-shadow: 0 1px 2px rgba(0,0,0,0.9);
  letter-spacing: 0.5px;
}
.hud-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 11.5px;
  color: #8a8070;
  gap: 8px;
}
.hud-time { color: #a89a80; }
.hud-loc { color: #8ab4f8; font-weight: 500; }
.hud-gold { color: #f5d78e; }

/* 日志 */
#log {
  flex: 1 1 auto;
  overflow-y: auto;
  overflow-x: hidden;
  padding: 12px;
  -webkit-overflow-scrolling: touch;
  overscroll-behavior: contain;
  font-size: 14px;
  line-height: 1.75;
}
#log::-webkit-scrollbar { width: 4px; }
#log::-webkit-scrollbar-thumb { background: #2a2438; border-radius: 2px; }

.log-line {
  margin-bottom: 7px;
  word-wrap: break-word;
  overflow-wrap: break-word;
  animation: logIn 0.2s ease;
}
@keyframes logIn {
  from { opacity: 0; transform: translateY(4px); }
  to { opacity: 1; transform: translateY(0); }
}
.log-narr { color: #b8b0a0; }
.log-act { color: #8ab4f8; }
.log-gain { color: #6ec98a; font-size: 13px; }
.log-break {
  color: #f5d78e;
  font-weight: 700;
  text-shadow: 0 0 10px rgba(245, 215, 142, 0.45);
  font-size: 15px;
}
.log-event { color: #c98ad8; }
.log-warn { color: #d88a5a; }
.log-sys { color: #5a5468; font-size: 12px; font-style: italic; }
.log-blood { color: #e88ab8; font-weight: 600; }

/* 行动区 */
#actions {
  flex: 0 0 auto;
  padding: 8px 10px;
  padding-bottom: calc(8px + env(safe-area-inset-bottom));
  background: #100e18;
  border-top: 1px solid #221e33;
}
.action-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 6px;
}
.act-btn {
  padding: 11px 4px;
  border-radius: 9px;
  border: 1px solid #302a44;
  background: linear-gradient(180deg, #1c1829, #15121f);
  color: #d8d0c0;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  touch-action: manipulation;
  -webkit-appearance: none;
  appearance: none;
  font-family: inherit;
  transition: all 0.12s;
  white-space: nowrap;
}
.act-btn:active {
  background: #2a2440;
  transform: scale(0.96);
}
.act-btn.primary {
  border-color: #6b5a9e;
  color: #f5d78e;
  background: linear-gradient(180deg, #241d3a, #1a1626);
}

#input-row {
  display: flex;
  gap: 6px;
  margin-top: 6px;
}
#cmd-input {
  flex: 1;
  min-width: 0;
  padding: 10px 12px;
  border-radius: 9px;
  border: 1px solid #302a44;
  background: #15121f;
  color: #e8e0d0;
  outline: none;
  -webkit-appearance: none;
  appearance: none;
}
#cmd-input:focus { border-color: #6b5a9e; }
#cmd-input::placeholder { color: #4a4458; }
#btn-send {
  flex: 0 0 auto;
  padding: 10px 18px;
  border-radius: 9px;
  border: 1px solid #6b5a9e;
  background: #3a2d5c;
  color: #f5d78e;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  touch-action: manipulation;
  -webkit-appearance: none;
  appearance: none;
  font-family: inherit;
}
#btn-send:active { background: #4a3a75; transform: scale(0.96); }

/* ================= 弹窗 ================= */
#modal {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0, 0, 0, 0.75);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  padding: 16px;
  animation: fadeIn 0.15s ease;
}
@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
.modal-box {
  width: 100%;
  max-width: 420px;
  max-height: 82vh;
  background: #15121f;
  border: 1px solid #3a3448;
  border-radius: 14px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.7);
}
.modal-head {
  padding: 14px 16px;
  border-bottom: 1px solid #221e33;
  font-size: 16px;
  font-weight: 700;
  color: #f5d78e;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex: 0 0 auto;
}
.modal-close {
  width: 28px; height: 28px;
  border-radius: 7px;
  border: 1px solid #3a3448;
  background: #1a1626;
  color: #b8b0a0;
  font-size: 15px;
  cursor: pointer;
  touch-action: manipulation;
  -webkit-appearance: none;
  display: flex; align-items: center; justify-content: center;
}
.modal-close:active { background: #241e33; }
.modal-body {
  padding: 12px 16px;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  overscroll-behavior: contain;
  flex: 1 1 auto;
  font-size: 13.5px;
}
.modal-foot {
  padding: 10px 16px;
  padding-bottom: calc(10px + env(safe-area-inset-bottom));
  border-top: 1px solid #221e33;
  display: flex;
  gap: 8px;
  justify-content: flex-end;
  flex: 0 0 auto;
}

/* 弹窗内元素 */
.stat-row {
  display: flex;
  justify-content: space-between;
  padding: 6px 0;
  border-bottom: 1px dashed #221e33;
  font-size: 13.5px;
}
.stat-row:last-child { border-bottom: none; }
.stat-key { color: #8a8070; }
.stat-val { color: #e8e0d0; font-weight: 500; }
.stat-val.gold { color: #f5d78e; }
.stat-val.blue { color: #8ab4f8; }
.stat-val.green { color: #6ec98a; }
.stat-val.pink { color: #e88ab8; }

.loc-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 14px;
  border: 1px solid #302a44;
  border-radius: 10px;
  margin-bottom: 8px;
  background: #1a1626;
  cursor: pointer;
  touch-action: manipulation;
}
.loc-item:active { background: #241e33; }
.loc-name { font-size: 14px; font-weight: 600; color: #d8d0c0; }
.loc-desc { font-size: 11.5px; color: #8a8070; margin-top: 2px; }
.loc-danger { font-size: 11px; color: #d88a5a; margin-top: 3px; }
.loc-arrow { color: #6b5a9e; font-size: 16px; }

.slot-item {
  border: 1px solid #302a44;
  border-radius: 10px;
  padding: 12px 14px;
  margin-bottom: 8px;
  background: #1a1626;
}
.slot-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
}
.slot-title { font-size: 14px; font-weight: 600; color: #f5d78e; }
.slot-info { font-size: 12px; color: #8a8070; line-height: 1.5; }
.slot-btns {
  display: flex;
  gap: 6px;
  margin-top: 8px;
}
.slot-btns .btn {
  flex: 1;
  padding: 7px 10px;
  font-size: 12.5px;
  border-radius: 7px;
}

.inv-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 12px;
  border: 1px solid #302a44;
  border-radius: 9px;
  margin-bottom: 6px;
  background: #1a1626;
}
.inv-name { font-size: 13.5px; color: #d8d0c0; }
.inv-qty { font-size: 12px; color: #f5d78e; font-weight: 600; }
.inv-empty {
  text-align: center;
  color: #5a5468;
  padding: 30px 0;
  font-size: 13px;
}

.help-text {
  font-size: 13px;
  line-height: 1.8;
  color: #b8b0a0;
}
.help-text h4 {
  color: #f5d78e;
  font-size: 14px;
  margin: 14px 0 6px;
}
.help-text h4:first-child { margin-top: 0; }
.help-text code {
  background: #1a1626;
  border: 1px solid #302a44;
  border-radius: 4px;
  padding: 1px 6px;
  color: #8ab4f8;
  font-size: 12px;
}

/* 横屏适配 */
@media (orientation: landscape) and (max-height: 500px) {
  #hud { padding-top: calc(4px + env(safe-area-inset-top)); padding-bottom: 4px; }
  .hud-bars { margin: 3px 0; }
  .act-btn { padding: 7px 4px; font-size: 12px; }
  #actions { padding: 5px 8px; padding-bottom: calc(5px + env(safe-area-inset-bottom)); }
  .action-grid { gap: 4px; }
  #log { padding: 8px; font-size: 13px; }
}
</style>
</head>
<body>
<div id="app">

  <!-- ============ 标题界面 ============ -->
  <div id="screen-title" class="screen">
    <div class="title-main">斗破苍穹</div>
    <div class="title-sub">万界人生</div>
    <div class="title-ver">V0.1 · 最小可玩版本</div>
    <div class="title-btns">
      <button class="btn btn-primary btn-block" id="btn-new-game">新的开始</button>
      <button class="btn btn-block" id="btn-load-game">读取存档</button>
    </div>
  </div>

  <!-- ============ 角色创建 ============ -->
  <div id="screen-create" class="screen hidden">
    <div class="create-header">
      <button class="create-back" id="create-back">←</button>
      <div class="create-title" id="create-title">选择种族</div>
    </div>
    <div class="create-body" id="create-body"></div>
    <div class="create-footer" id="create-footer"></div>
  </div>

  <!-- ============ 游戏主界面 ============ -->
  <div id="screen-game" class="screen hidden">
    <header id="hud">
      <div class="hud-top">
        <span class="hud-name" id="hud-name">—</span>
        <span class="hud-realm" id="hud-realm">—</span>
      </div>
      <div class="hud-bars">
        <div class="bar bar-hp">
          <div class="bar-fill" id="bar-hp-fill"></div>
          <span class="bar-text" id="hud-hp-text">0/0</span>
        </div>
        <div class="bar bar-mp">
          <div class="bar-fill" id="bar-mp-fill"></div>
          <span class="bar-text" id="hud-mp-text">0/0</span>
        </div>
      </div>
      <div class="hud-bottom">
        <span class="hud-time" id="hud-time">—</span>
        <span class="hud-loc" id="hud-loc">—</span>
        <span class="hud-gold" id="hud-gold">—</span>
      </div>
    </header>

    <main id="log"></main>

    <footer id="actions">
      <div class="action-grid">
        <button class="act-btn primary" id="btn-cultivate">修炼</button>
        <button class="act-btn" id="btn-explore">探索</button>
        <button class="act-btn" id="btn-move">移动</button>
        <button class="act-btn" id="btn-rest">休息</button>
        <button class="act-btn" id="btn-char">人物</button>
        <button class="act-btn" id="btn-bag">背包</button>
        <button class="act-btn" id="btn-save">存档</button>
        <button class="act-btn" id="btn-help">帮助</button>
        <button class="act-btn" id="btn-title">标题</button>
      </div>
      <div id="input-row">
        <input type="text" id="cmd-input" placeholder="输入行动，如：修炼 / 去坊市 / 探索" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false">
        <button id="btn-send">执行</button>
      </div>
    </footer>
  </div>

  <!-- ============ 弹窗 ============ -->
  <div id="modal" class="hidden">
    <div class="modal-box">
      <div class="modal-head">
        <span id="modal-title">标题</span>
        <button class="modal-close" id="modal-close">×</button>
      </div>
      <div class="modal-body" id="modal-body"></div>
      <div class="modal-foot" id="modal-foot"></div>
    </div>
  </div>

</div>

<script>
(function () {
'use strict';

/* ============================================================
 * 1. 工具函数
 * ============================================================ */
const $  = (sel) => document.querySelector(sel);
const $$ = (sel) => Array.from(document.querySelectorAll(sel));
const rand    = (a, b) => Math.random() * (b - a) + a;
const randInt = (a, b) => Math.floor(Math.random() * (b - a + 1)) + a;
const pick    = (arr) => arr[Math.floor(Math.random() * arr.length)];
const clamp   = (v, a, b) => Math.max(a, Math.min(b, v));
const fmtNum  = (n) => Math.floor(n).toString().replace(/\B(?=(\d{3})+(?!\d))/g, ',');

/* ============================================================
 * 2. 数据表
 * ============================================================ */
const CFG = {
  VERSION: '0.1.0',
  SAVE_PREFIX: 'dpq_v01_slot_',
  MAX_SLOTS: 3,
  LOG_LIMIT: 300,
};

const CN_NUM = ['一','二','三','四','五','六','七','八','九'];

/* ---- 境界表 ---- */
const REALMS = (function () {
  const arr = [];
  // 斗之气 1~9 段
  for (let i = 0; i < 9; i++) {
    arr.push({
      name: '斗之气' + CN_NUM[i] + '段',
      tier: 0,
      lifespan: 70,
    });
  }
  // 大境界
  const majors = [
    ['斗者',   90,  45],
    ['斗师',   110, 100],
    ['大斗师', 130, 200],
    ['斗灵',   150, 400],
    ['斗王',   180, 800],
    ['斗皇',   220, 1600],
    ['斗宗',   280, 3200],
    ['斗尊',   350, 6400],
    ['半圣',   450, 11000],
    ['斗圣',   700, 20000],
    ['斗帝',   3000, 60000],
  ];
  const stages = ['初期', '中期', '后期', '巅峰'];
  majors.forEach((m, mi) => {
    const [name, lifespan, power] = m;
    if (name === '斗帝') {
      arr.push({ name: '斗帝', tier: mi + 1, lifespan, power });
    } else {
      stages.forEach((s, si) => {
        arr.push({
          name: name + s,
          tier: mi + 1,
          lifespan,
          power: Math.floor(power * (1 + si * 0.3)),
        });
      });
    }
  });
  return arr;
})();

/* ---- 远古八族 + 普通人族 ---- */
const RACES = {
  gu: {
    id: 'gu', name: '古族', tag: '远古八族',
    desc: '远古八族之首。血脉中流淌着空间之力，古界之内天骄如云。族人对血脉纯度和家族荣誉极为看重。',
    bloodline: { name: '古族帝血', purity: 55, awakening: 0 },
    startRealm: 4,   // 斗之气五段
    gold: 400,
    attrs: { 悟性: 7, 灵魂: 8, 肉身: 7, 气运: 6 },
    traits: ['空间亲和', '家族庇护'],
  },
  hun: {
    id: 'hun', name: '魂族', tag: '远古八族',
    desc: '魂族以灵魂之力闻名，魂殿遍布大陆，擅长吞噬与暗杀。与其他远古种族多有宿怨。',
    bloodline: { name: '魂族血脉', purity: 52, awakening: 0 },
    startRealm: 3,
    gold: 300,
    attrs: { 悟性: 7, 灵魂: 10, 肉身: 5, 气运: 5 },
    traits: ['灵魂亲和', '魂殿关系'],
  },
  yan: {
    id: 'yan', name: '炎族', tag: '远古八族',
    desc: '炎族血脉炽热如火，天生亲近火焰，战斗爆发力极强，亦是炼药的好苗子。',
    bloodline: { name: '炎族血脉', purity: 50, awakening: 0 },
    startRealm: 3,
    gold: 300,
    attrs: { 悟性: 6, 灵魂: 7, 肉身: 8, 气运: 6 },
    traits: ['火属性亲和', '炼药潜力'],
  },
  yao: {
    id: 'yao', name: '药族', tag: '远古八族',
    desc: '药族世代炼药，灵魂力量雄浑，药材资源丰富，是大陆炼药师体系的源头之一。',
    bloodline: { name: '药族血脉', purity: 48, awakening: 0 },
    startRealm: 2,
    gold: 500,
    attrs: { 悟性: 7, 灵魂: 9, 肉身: 5, 气运: 6 },
    traits: ['炼药天赋', '药材资源'],
  },
  shi: {
    id: 'shi', name: '石族', tag: '远古八族',
    desc: '石族以肉身强横著称，防御惊人，近身搏杀时宛如一座山岳。',
    bloodline: { name: '石族血脉', purity: 50, awakening: 0 },
    startRealm: 3,
    gold: 250,
    attrs: { 悟性: 5, 灵魂: 5, 肉身: 10, 气运: 5 },
    traits: ['肉身强横'],
  },
  ling: {
    id: 'ling', name: '灵族', tag: '远古八族',
    desc: '灵族神秘莫测，族人擅长灵魂与精神秘法，行事低调，鲜少现世。',
    bloodline: { name: '灵族血脉', purity: 48, awakening: 0 },
    startRealm: 2,
    gold: 300,
    attrs: { 悟性: 8, 灵魂: 9, 肉身: 5, 气运: 7 },
    traits: ['灵魂秘法'],
  },
  lei: {
    id: 'lei', name: '雷族', tag: '远古八族',
    desc: '雷族血脉中蕴含着狂暴的雷霆之力，速度与爆发力冠绝八族。',
    bloodline: { name: '雷族血脉', purity: 50, awakening: 0 },
    startRealm: 3,
    gold: 250,
    attrs: { 悟性: 6, 灵魂: 6, 肉身: 9, 气运: 5 },
    traits: ['雷属性亲和', '速度'],
  },
  xiao: {
    id: 'xiao', name: '萧族', tag: '远古八族·没落',
    desc: '曾经的斗帝家族。如今血脉沉寂，族中已无斗帝。你生来带着稀薄的帝族血脉——它几乎不起作用，但并非永远沉睡。',
    bloodline: { name: '衰弱的帝族血脉', purity: 4, awakening: 0 },
    startRealm: 1,   // 斗之气二段
    gold: 50,
    attrs: { 悟性: 6, 灵魂: 6, 肉身: 6, 气运: 8 },
    traits: ['帝族血脉（沉寂）', '血脉可觉醒'],
  },
  human: {
    id: 'human', name: '普通人族', tag: '凡俗',
    desc: '没有远古血脉，没有家族庇护。但你拥有最大的自由——功法、异火、奇遇、师承，一切都要靠自己争取。',
    bloodline: { name: '凡人之血', purity: 0, awakening: 0 },
    startRealm: 0,   // 斗之气一段
    gold: 30,
    attrs: { 悟性: 6, 灵魂: 6, 肉身: 6, 气运: 9 },
    traits: ['高自由度', '无血脉束缚'],
  },
};

/* ---- 出生地 ---- */
const BIRTHPLACES = [
  { id: 'wutan_south',  name: '乌坦城·城南', desc: '贫民聚集之地，鱼龙混杂，巷子窄得只能过一个人。', gold: 0,   loc: 'wutan_south'  },
  { id: 'wutan_market', name: '乌坦城·坊市', desc: '商贾云集，消息灵通，空气中飘着药香和铁锈味。',   gold: 40,  loc: 'wutan_market' },
  { id: 'wutan_xiao',   name: '乌坦城·萧家坊', desc: '萧家势力范围，青石铺路，弟子往来不绝。',       gold: 20,  loc: 'wutan_xiao'   },
  { id: 'qingshan',     name: '青山镇',       desc: '乌坦城外的边境小镇，靠近魔兽山脉，佣兵众多。',   gold: 10,  loc: 'qingshan'     },
];

/* ---- 家庭背景 ---- */
const BACKGROUNDS = [
  { id: 'poor',     name: '平民家庭',     desc: '父母是普通百姓，家中清贫。',           goldMul: 0.5, attr: {} },
  { id: 'merchant', name: '商贾之家',     desc: '家中做些小生意，见过些世面。',         goldMul: 2.0, attr: { 悟性: 1 } },
  { id: 'mercenary',name: '佣兵之子',     desc: '父辈在刀口上讨生活，从小摸过兵器。',   goldMul: 1.0, attr: { 肉身: 1 } },
  { id: 'herb',     name: '药铺学徒',     desc: '从小在药铺打杂，认得不少药材。',       goldMul: 1.0, attr: { 灵魂: 1 } },
  { id: 'decline',  name: '没落家族旁系', desc: '家族曾经辉煌过，如今只剩空架子。',     goldMul: 1.5, attr: { 气运: 1 } },
  { id: 'orphan',   name: '流浪孤儿',     desc: '无父无母，靠自己活下来。',             goldMul: 0.2, attr: { 气运: 2, 肉身: 1 } },
];

/* ---- 性格 ---- */
const PERSONALITIES = [
  { id: 'calm',    name: '沉稳', desc: '遇事不慌，心思缜密。' },
  { id: 'bold',    name: '张扬', desc: '锋芒毕露，喜欢引人注目。' },
  { id: 'kind',    name: '温和', desc: '待人友善，不喜争斗。' },
  { id: 'cold',    name: '冷酷', desc: '利益至上，不留情面。' },
  { id: 'cunning', name: '狡黠', desc: '善于周旋，喜欢取巧。' },
];

/* ---- 地点表 ---- */
const LOCATIONS = {
  wutan_south: {
    id: 'wutan_south', name: '乌坦城·城南', region: '乌坦城',
    desc: '低矮的房屋挤在一起，空气中弥漫着潮湿的霉味。偶尔有小孩在巷子里追逐打闹，看见生人便一哄而散。',
    danger: 0, cultMul: 0.9,
    connections: ['wutan_market', 'wutan_xiao'],
    flavor: [
      '巷子里传来孩童的嬉闹声。',
      '一个乞丐缩在墙角，抬眼看了你一下，又低下头去。',
      '几只麻雀在屋檐下扑腾。',
      '远处传来铁匠铺叮叮当当的敲打声。',
    ],
  },
  wutan_market: {
    id: 'wutan_market', name: '乌坦城·坊市', region: '乌坦城',
    desc: '街道两旁摆满摊位，丹药、药材、魔核、兵器琳琅满目。叫卖声此起彼伏，偶尔有佣兵背着魔兽尸体匆匆走过。',
    danger: 0, cultMul: 0.8,
    connections: ['wutan_south', 'wutan_xiao', 'wutan_gate'],
    flavor: [
      '一个摊主正起劲地吆喝着："三品丹药，便宜卖了！"',
      '两个佣兵在街角争执着什么。',
      '药铺门口挂着一串风干的草药。',
      '一个穿着华服的少年带着随从走过，路人纷纷让开。',
    ],
  },
  wutan_xiao: {
    id: 'wutan_xiao', name: '萧家宅院', region: '乌坦城',
    desc: '青石铺就的宽阔庭院，萧家弟子正在晨练。远处的练武场传来整齐的喝声，气势不小。',
    danger: 0, cultMul: 1.0,
    connections: ['wutan_south', 'wutan_market', 'wutan_hill'],
    flavor: [
      '几名萧家弟子在练拳，拳风呼啸。',
      '一位老者背着手从回廊走过，目光扫了你一眼。',
      '练武场那边传来一声闷响，似乎有人突破了。',
      '几个少年聚在树下窃窃私语，看见你便住了口。',
    ],
  },
  wutan_hill: {
    id: 'wutan_hill', name: '乌坦城·后山', region: '乌坦城',
    desc: '城北的荒山，草木茂密，人迹罕至。据说有人在深处发现过年份不浅的药材，也有人说见过魔兽的踪迹。',
    danger: 1, cultMul: 1.3,
    connections: ['wutan_xiao'],
    flavor: [
      '风吹过树林，发出沙沙的响声。',
      '草丛里有什么东西窸窣动了一下。',
      '一块青石上留着明显的打坐痕迹。',
      '远处的鸟鸣忽然停了。',
    ],
  },
  wutan_gate: {
    id: 'wutan_gate', name: '乌坦城·城门', region: '乌坦城',
    desc: '高大的城门下，守卫懒散地倚着墙。出城便是通往青山镇的官道，来往的车马扬起阵阵尘土。',
    danger: 0, cultMul: 0.9,
    connections: ['wutan_market', 'qingshan'],
    flavor: [
      '守卫打了个哈欠，随手翻了翻你的通行牌。',
      '一支商队正在出城，车夫吆喝着鞭子。',
      '城墙上贴着几张告示，多是悬赏魔兽的。',
      '一个风尘仆仆的行商牵着骆驼走进城来。',
    ],
  },
  qingshan: {
    id: 'qingshan', name: '青山镇', region: '青山镇',
    desc: '边境小镇，来往的多是佣兵和采药人。镇口挂着几块褪色的招牌，酒馆里传出粗犷的笑骂声。',
    danger: 1, cultMul: 1.0,
    connections: ['wutan_gate', 'beast_mountain'],
    flavor: [
      '几个佣兵在酒馆门口大声说笑。',
      '一个采药人背着竹篓从山路下来。',
      '路边的告示牌上贴着新出的悬赏。',
      '一辆满载魔兽材料的板车吱呀驶过。',
    ],
  },
  beast_mountain: {
    id: 'beast_mountain', name: '魔兽山脉', region: '魔兽山脉',
    desc: '连绵的山脉中栖息着大量魔兽。深处据说有高阶魔兽出没，是佣兵的猎场，也是坟场。',
    danger: 3, cultMul: 1.5,
    connections: ['qingshan'],
    flavor: [
      '林间有大型动物留下的爪印。',
      '远处传来一声低沉的兽吼。',
      '地上散落着几根被折断的树枝。',
      '空气中有一股淡淡的血腥味。',
    ],
  },
};

/* ---- 物品表 ---- */
const ITEMS = {
  zhiye_lan:  { id: 'zhiye_lan',  name: '紫叶兰',   type: 'herb',   value: 20, desc: '常见药材，可入药。' },
  huiqi_cao:  { id: 'huiqi_cao',  name: '回气草',   type: 'herb',   value: 12, desc: '晒干后可煎服，恢复少量斗气。' },
  mohe:       { id: 'mohe',       name: '魔核·一阶', type: 'core',   value: 35, desc: '一阶魔兽体内凝结的魔核，蕴含微弱能量。' },
  jingbi:     { id: 'jingbi',     name: '精铁碎片', type: 'material', value: 25, desc: '锻造兵器的常用材料。' },
  yao_yi:     { id: 'yao_yi',     name: '止血药粉', type: 'pill',   value: 15, desc: '外敷可止血，江湖常备。' },
};

/* ---- 随机事件表 ---- */
const EVENTS = [
  {
    id: 'find_herb',
    weight: 12,
    cond: (s) => ['wutan_hill', 'qingshan', 'beast_mountain'].includes(s.player.location),
    run: (s) => {
      const loc = s.player.location;
      const itemId = loc === 'beast_mountain' ? pick(['huiqi_cao', 'zhiye_lan', 'mohe']) : pick(['zhiye_lan', 'huiqi_cao']);
      const item = ITEMS[itemId];
      addLog('你在草丛深处发现了一株【' + item.name + '】。', 'event');
      addItem(item, 1);
      addLog('获得：' + item.name + ' ×1', 'gain');
    },
  },
  {
    id: 'find_coin',
    weight: 10,
    cond: () => true,
    run: (s) => {
      const g = randInt(5, 30);
      s.player.gold += g;
      addLog('你在路边的石缝里捡到了几枚金币。', 'event');
      addLog('金币 +' + g, 'gain');
    },
  },
  {
    id: 'street_bra';
    weight: 6,
    cond: (s) => ['wutan_south', 'wutan_market', 'qingshan'].includes(s.player.location),
    run: (s) => {
      addLog('几个地痞模样的人拦住了你的去路，嘴里骂骂咧咧。', 'event');
      addLog('你没有理会，绕道而行。', 'narr');
    },
  },
  {
    id: 'insight',
    weight: 8,
    cond: () => true,
    run: (s) => {
      const gain = randInt(5, 15);
      s.player.exp += gain;
      addLog('你忽然对斗气的运转有了一丝新的明悟。', 'event');
      addLog('修炼进度 +' + gain, 'gain');
      checkLevelUp();
    },
  },
  {
    id: 'old_tip',
    weight: 5,
    cond: (s) => ['wutan_xiao', 'wutan_market', 'qingshan'].includes(s.player.location),
    run: (s) => {
      addLog('一位路过的老者看了你一眼，随口提点了两句修炼的要诀。', 'event');
      addLog('老者说道："年轻人，斗气之道，贵在持之以恒。"', 'narr');
      const gain = randInt(8, 20);
      s.player.exp += gain;
      addLog('修炼进度 +' + gain, 'gain');
      checkLevelUp();
    },
  },
  {
    id: 'weather',
    weight: 7,
    cond: () => true,
    run: (s) => {
      const w = pick(['天色忽然转阴，空气中弥漫着潮湿的气息。', '一阵大风刮过，卷起满地落叶。', '远处传来隐隐的雷声。', '阳光透过云层洒下来，暖洋洋的。']);
      addLog(w, 'narr');
    },
  },
  {
    id: 'beast_trace',
    weight: 5,
    cond: (s) => s.player.location === 'beast_mountain',
    run: (s) => {
      addLog('你在山道上发现了一串新鲜的魔兽脚印，比你的手掌还大。', 'event');
      addLog('你决定不往那个方向走。', 'narr');
    },
  },
  {
    id: 'merchant',
    weight: 6,
    cond: (s) => s.player.location === 'wutan_market',
    run: (s) => {
      addLog('一个行商凑上来，神神秘秘地说："兄弟，我这儿有件好东西……"', 'event');
      addLog('你摆摆手，没有理会。', 'narr');
    },
  },
];

/* ---- 探索奖励表 ---- */
const EXPLORE_LOOT = [
  { id: 'huiqi_cao', weight: 30 },
  { id: 'zhiye_lan', weight: 22 },
  { id: 'jingbi',    weight: 15 },
  { id: 'yao_yi',    weight: 12 },
  { id: 'mohe',      weight: 6 },
];

/* ============================================================
 * 3. 游戏状态
 * ============================================================ */
let G = null; // 全局状态对象

function createEmptyState() {
  return {
    version: CFG.VERSION,
    createdAt: Date.now(),
    savedAt: 0,
    player: null,
    world: {
      year: 1,
      season: 0,   // 0春 1夏 2秋 3冬
      day: 1,
      hour: 0,     // 0晨 1午 2暮 3夜
    },
    stats: {
      actions: 0,
      cultivations: 0,
      events: 0,
    },
    log: [],
  };
}

/* ============================================================
 * 4. 境界 / 修炼 工具
 * ============================================================ */
function expNeed(idx) {
  return Math.floor(70 * Math.pow(1.16, idx));
}

function currentRealm() {
  return REALMS[G.player.realmIndex];
}

function bloodMul(p) {
  return 1 + (p.bloodline.purity / 100) * 0.6 + (p.bloodline.awakening / 100) * 0.8;
}

/* ============================================================
 * 5. 时间系统
 * ============================================================ */
const SEASONS = ['春', '夏', '秋', '冬'];
const HOURS   = ['晨', '午', '暮', '夜'];

function advanceTime(hours) {
  const w = G.world;
  w.hour += hours;
  while (w.hour >= 4) {
    w.hour -= 4;
    w.day += 1;
    if (w.day > 15) {
      w.day = 1;
      w.season += 1;
      if (w.season > 3) {
        w.season = 0;
        w.year += 1;
        onNewYear();
      }
    }
  }
}

function timeString() {
  const w = G.world;
  return '第' + w.year + '年·' + SEASONS[w.season] + '·' + w.day + '日·' + HOURS[w.hour];
}

function onNewYear() {
  const p = G.player;
  p.age += 1;
  addLog('—— 又是一年春天，你今年 ' + p.age + ' 岁了。——', 'sys');
  // 年龄增长带来的轻微属性波动（V0.1 只做提示）
  if (p.age >= 30) {
    // 未来会接入寿命系统
  }
}

/* ============================================================
 * 6. 日志系统
 * ============================================================ */
function addLog(text, type) {
  type = type || 'narr';
  G.log.push({ text: text, type: type });
  if (G.log.length > CFG.LOG_LIMIT) G.log.shift();
  appendLogDOM(text, type);
}

let logEl = null;

function appendLogDOM(text, type) {
  if (!logEl) logEl = document.getElementById('log');
  if (!logEl) return;
  const div = document.createElement('div');
  div.className = 'log-line log-' + type;
  div.textContent = text;
  logEl.appendChild(div);
  // 清理多余节点
  while (logEl.children.length > CFG.LOG_LIMIT) {
    logEl.removeChild(logEl.firstChild);
  }
  // 滚动到底
  logEl.scrollTop = logEl.scrollHeight;
}

function rebuildLogDOM() {
  if (!logEl) logEl = document.getElementById('log');
  if (!logEl) return;
  logEl.innerHTML = '';
  if (!G || !G.log) return;
  G.log.forEach(function (entry) {
    const div = document.createElement('div');
    div.className = 'log-line log-' + (entry.type || 'narr');
    div.textContent = entry.text;
    logEl.appendChild(div);
  });
  logEl.scrollTop = logEl.scrollHeight;
}

/* ============================================================
 * 7. 物品系统（最小）
 * ============================================================ */
function addItem(item, qty) {
  qty = qty || 1;
  const inv = G.player.inventory;
  const existing = inv.find(function (i) { return i.id === item.id; });
  if (existing) {
    existing.qty += qty;
  } else {
    inv.push({
      id: item.id,
      name: item.name,
      type: item.type,
      value: item.value,
      desc: item.desc,
      qty: qty,
    });
  }
}

/* ============================================================
 * 8. 角色创建
 * ============================================================ */
const createState = {
  step: 0,
  raceId: null,
  name: '',
  gender: '男',
  age: 16,
  bpId: null,
  bgId: null,
  personalityId: null,
};

const CREATE_STEPS = [
  { key: 'race',      title: '选择种族' },
  { key: 'basic',     title: '基本信息' },
  { key: 'birthplace',title: '出生地' },
  { key: 'background',title: '家庭背景' },
  { key: 'personality',title: '性格' },
  { key: 'confirm',   title: '确认角色' },
];

function resetCreateState() {
  createState.step = 0;
  createState.raceId = null;
  createState.name = '';
  createState.gender = '男';
  createState.age = 16;
  createState.bpId = null;
  createState.bgId = null;
  createState.personalityId = null;
}

function renderCreateStep() {
  const step = CREATE_STEPS[createState.step];
  const body = $('#create-body');
  const footer = $('#create-footer');
  $('#create-title').textContent = step.title;

  body.innerHTML = '';
  footer.innerHTML = '';

  if (step.key === 'race')      renderRaceStep(body, footer);
  if (step.key === 'basic')     renderBasicStep(body, footer);
  if (step.key === 'birthplace')renderBirthplaceStep(body, footer);
  if (step.key === 'background')renderBackgroundStep(body, footer);
  if (step.key === 'personality')renderPersonalityStep(body, footer);
  if (step.key === 'confirm')   renderConfirmStep(body, footer);

  // 滚动回顶部
  body.scrollTop = 0;
}

function renderRaceStep(body, footer) {
  const order = ['gu', 'hun', 'yan', 'yao', 'shi', 'ling', 'lei', 'xiao', 'human'];
  order.forEach(function (id) {
    const r = RACES[id];
    const card = document.createElement('div');
    card.className = 'race-card' + (createState.raceId === id ? ' selected' : '');
    card.innerHTML =
      '<div class="race-head">' +
        '<span class="race-name">' + r.name + '</span>' +
        '<span class="race-tag">' + r.tag + '</span>' +
      '</div>' +
      '<div class="race-desc">' + r.desc + '</div>' +
      '<div class="race-meta">' +
        '<span>初始：' + REALMS[r.startRealm].name + '</span>' +
        '<span>血脉纯度 ' + r.bloodline.purity + '%</span>' +
        '<span>金币 ' + r.gold + '</span>' +
      '</div>';
    card.addEventListener('click', function () {
      createState.raceId = id;
      // 立即重绘选中态
      Array.from(body.querySelectorAll('.race-card')).forEach(function (el) {
        el.classList.remove('selected');
      });
      card.classList.add('selected');
      updateCreateNextBtn();
    });
    body.appendChild(card);
  });

  const nextBtn = document.createElement('button');
  nextBtn.className = 'btn btn-primary btn-block';
  nextBtn.id = 'create-next-btn';
  nextBtn.textContent = '下一步';
  nextBtn.addEventListener('click', function () {
    if (!createState.raceId) return;
    createState.step++;
    renderCreateStep();
  });
  footer.appendChild(nextBtn);
  updateCreateNextBtn();
}

function updateCreateNextBtn() {
  const btn = $('#create-next-btn');
  if (!btn) return;
  let ready = false;
  const step = CREATE_STEPS[createState.step];
  if (step.key === 'race')       ready = !!createState.raceId;
  if (step.key === 'basic')      ready = createState.name.trim().length > 0;
  if (step.key === 'birthplace') ready = !!createState.bpId;
  if (step.key === 'background') ready = !!createState.bgId;
  if (step.key === 'personality')ready = !!createState.personalityId;
  if (step.key === 'confirm')    ready = true;
  btn.disabled = !ready;
  btn.style.opacity = ready ? '1' : '0.4';
}

function renderBasicStep(body, footer) {
  const nameWrap = document.createElement('div');
  nameWrap.className = 'form-row';
  nameWrap.innerHTML =
    '<label class="form-label">姓名</label>' +
    '<input type="text" class="form-input" id="input-name" maxlength="12" placeholder="请输入你的名字" value="' + escapeHtml(createState.name) + '">';
  body.appendChild(nameWrap);

  const genderWrap = document.createElement('div');
  genderWrap.className = 'form-row';
  genderWrap.innerHTML = '<label class="form-label">性别</label>';
  const genderRow = document.createElement('div');
  genderRow.className = 'option-row';
  ['男', '女'].forEach(function (g) {
    const chip = document.createElement('button');
    chip.className = 'option-chip' + (createState.gender === g ? ' selected' : '');
    chip.textContent = g;
    chip.addEventListener('click', function () {
      createState.gender = g;
      Array.from(genderRow.children).forEach(function (c) { c.classList.remove('selected'); });
      chip.classList.add('selected');
    });
    genderRow.appendChild(chip);
  });
  genderWrap.appendChild(genderRow);
  body.appendChild(genderWrap);

  const ageWrap = document.createElement('div');
  ageWrap.className = 'form-row';
  ageWrap.innerHTML = '<label class="form-label">年龄</label>';
  const ageRow = document.createElement('div');
  ageRow.className = 'option-row';
  [14, 16, 18, 20].forEach(function (a) {
    const chip = document.createElement('button');
    chip.className = 'option-chip' + (createState.age === a ? ' selected' : '');
    chip.textContent = a + ' 岁';
    chip.addEventListener('click', function () {
      createState.age = a;
      Array.from(ageRow.children).forEach(function (c) { c.classList.remove('selected'); });
      chip.classList.add('selected');
    });
    ageRow.appendChild(chip);
  });
  ageWrap.appendChild(ageRow);
  body.appendChild(ageWrap);

  const nameInput = body.querySelector('#input-name');
  nameInput.addEventListener('input', function () {
    createState.name = nameInput.value;
    updateCreateNextBtn();
  });

  const nextBtn = document.createElement('button');
  nextBtn.className = 'btn btn-primary btn-block';
  nextBtn.id = 'create-next-btn';
  nextBtn.textContent = '下一步';
  nextBtn.addEventListener('click', function () {
    if (!createState.name.trim()) return;
    createState.step++;
    renderCreateStep();
  });
  footer.appendChild(nextBtn);
  updateCreateNextBtn();
}

function renderBirthplaceStep(body, footer) {
  BIRTHPLACES.forEach(function (bp) {
    const card = document.createElement('div');
    card.className = 'bg-card' + (createState.bpId === bp.id ? ' selected' : '');
    card.innerHTML =
      '<div class="bg-name">' + bp.name + '</div>' +
      '<div class="bg-desc">' + bp.desc + '</div>' +
      (bp.gold > 0 ? '<div class="bg-bonus">额外金币 +' + bp.gold + '</div>' : '');
    card.addEventListener('click', function () {
      createState.bpId = bp.id;
      Array.from(body.querySelectorAll('.bg-card')).forEach(function (el) { el.classList.remove('selected'); });
      card.classList.add('selected');
      updateCreateNextBtn();
    });
    body.appendChild(card);
  });

  const nextBtn = document.createElement('button');
  nextBtn.className = 'btn btn-primary btn-block';
  nextBtn.id = 'create-next-btn';
  nextBtn.textContent = '下一步';
  nextBtn.addEventListener('click', function () {
    if (!createState.bpId) return;
    createState.step++;
    renderCreateStep();
  });
  footer.appendChild(nextBtn);
  updateCreateNextBtn();
}

function renderBackgroundStep(body, footer) {
  BACKGROUNDS.forEach(function (bg) {
    const card = document.createElement('div');
    card.className = 'bg-card' + (createState.bgId === bg.id ? ' selected' : '');
    let bonusText = '';
    const keys = Object.keys(bg.attr);
    if (keys.length) {
      bonusText = keys.map(function (k) { return k + ' +' + bg.attr[k]; }).join('，');
    }
    card.innerHTML =
      '<div class="bg-name">' + bg.name + '</div>' +
      '<div class="bg-desc">' + bg.desc + '</div>' +
      (bonusText ? '<div class="bg-bonus">' + bonusText + '</div>' : '');
    card.addEventListener('click', function () {
      createState.bgId = bg.id;
      Array.from(body.querySelectorAll('.bg-card')).forEach(function (el) { el.classList.remove('selected'); });
      card.classList.add('selected');
      updateCreateNextBtn();
    });
    body.appendChild(card);
  });

  const nextBtn = document.createElement('button');
  nextBtn.className = 'btn btn-primary btn-block';
  nextBtn.id = 'create-next-btn';
  nextBtn.textContent = '下一步';
  nextBtn.addEventListener('click', function () {
    if (!createState.bgId) return;
    createState.step++;
    renderCreateStep();
  });
  footer.appendChild(nextBtn);
  updateCreateNextBtn();
}

function renderPersonalityStep(body, footer) {
  PERSONALITIES.forEach(function (p) {
    const card = document.createElement('div');
    card.className = 'bg-card' + (createState.personalityId === p.id ? ' selected' : '');
    card.innerHTML =
      '<div class="bg-name">' + p.name + '</div>' +
      '<div class="bg-desc">' + p.desc + '</div>';
    card.addEventListener('click', function () {
      createState.personalityId = p.id;
      Array.from(body.querySelectorAll('.bg-card')).forEach(function (el) { el.classList.remove('selected'); });
      card.classList.add('selected');
      updateCreateNextBtn();
    });
    body.appendChild(card);
  });

  const nextBtn = document.createElement('button');
  nextBtn.className = 'btn btn-primary btn-block';
  nextBtn.id = 'create-next-btn';
  nextBtn.textContent = '下一步';
  nextBtn.addEventListener('click', function () {
    if (!createState.personalityId) return;
    createState.step++;
    renderCreateStep();
  });
  footer.appendChild(nextBtn);
  updateCreateNextBtn();
}

function renderConfirmStep(body, footer) {
  const race = RACES[createState.raceId];
  const bp = BIRTHPLACES.find(function (b) { return b.id === createState.bpId; });
  const bg = BACKGROUNDS.find(function (b) { return b.id === createState.bgId; });
  const pers = PERSONALITIES.find(function (p) { return p.id === createState.personalityId; });

  // 预览属性
  const attrs = {};
  ['悟性', '灵魂', '肉身', '气运'].forEach(function (k) {
    attrs[k] = clamp(race.attrs[k] + (bg.attr[k] || 0), 1, 15);
  });

  const block = document.createElement('div');
  block.className = 'confirm-block';
  block.innerHTML =
    '<div class="confirm-title">角色信息</div>' +
    '<div class="confirm-line"><span class="confirm-key">姓名</span><span class="confirm-val">' + escapeHtml(createState.name) + '</span></div>' +
    '<div class="confirm-line"><span class="confirm-key">性别 / 年龄</span><span class="confirm-val">' + createState.gender + ' / ' + createState.age + ' 岁</span></div>' +
    '<div class="confirm-line"><span class="confirm-key">种族</span><span class="confirm-val gold">' + race.name + '</span></div>' +
    '<div class="confirm-line"><span class="confirm-key">出生地</span><span class="confirm-val">' + bp.name + '</span></div>' +
    '<div class="confirm-line"><span class="confirm-key">家庭背景</span><span class="confirm-val">' + bg.name + '</span></div>' +
    '<div class="confirm-line"><span class="confirm-key">性格</span><span class="confirm-val">' + pers.name + '</span></div>';
  body.appendChild(block);

  const block2 = document.createElement('div');
  block2.className = 'confirm-block';
  block2.innerHTML =
    '<div class="confirm-title">初始状态（预览）</div>' +
    '<div class="confirm-line"><span class="confirm-key">境界</span><span class="confirm-val blue">' + REALMS[race.startRealm].name + '</span></div>' +
    '<div class="confirm-line"><span class="confirm-key">血脉</span><span class="confirm-val pink">' + race.bloodline.name + '（纯度 ' + race.bloodline.purity + '%）</span></div>' +
    '<div class="confirm-line"><span class="confirm-key">悟性</span><span class="confirm-val green">' + attrs['悟性'] + '</span></div>' +
    '<div class="confirm-line"><span class="confirm-key">灵魂</span><span class="confirm-val green">' + attrs['灵魂'] + '</span></div>' +
    '<div class="confirm-line"><span class="confirm-key">肉身</span><span class="confirm-val green">' + attrs['肉身'] + '</span></div>' +
    '<div class="confirm-line"><span class="confirm-key">气运</span><span class="confirm-val green">' + attrs['气运'] + '</span></div>' +
    '<div class="confirm-line"><span class="confirm-key">初始金币</span><span class="confirm-val gold">' + Math.floor((race.gold + bp.gold) * bg.goldMul) + '</span></div>';
  body.appendChild(block2);

  const tips = document.createElement('div');
  tips.style.cssText = 'font-size:12px;color:#5a5468;line-height:1.7;padding:0 2px;';
  tips.textContent = '提示：属性会在创建时小幅随机浮动（±1）。';
  body.appendChild(tips);

  const startBtn = document.createElement('button');
  startBtn.className = 'btn btn-primary btn-block';
  startBtn.id = 'create-next-btn';
  startBtn.textContent = '进入斗气大陆';
  startBtn.addEventListener('click', function () {
    startNewGame();
  });
  footer.appendChild(startBtn);
  updateCreateNextBtn();
}

function escapeHtml(s) {
  return String(s).replace(/[&<>"']/g, function (c) {
    return ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' })[c];
  });
}

/* ============================================================
 * 9. 创建玩家
 * ============================================================ */
function createPlayer(opts) {
  const race = RACES[opts.raceId];
  const bg = BACKGROUNDS.find(function (b) { return b.id === opts.bgId; });
  const bp = BIRTHPLACES.find(function (b) { return b.id === opts.bpId; });
  const pers = PERSONALITIES.find(function (p) { return p.id === opts.personalityId; });

  const attrs = {};
  ['悟性', '灵魂', '肉身', '气运'].forEach(function (k) {
    attrs[k] = clamp(race.attrs[k] + (bg.attr[k] || 0) + randInt(-1, 1), 1, 15);
  });

  const realmIndex = race.startRealm;
  const maxHp = 60 + attrs['肉身'] * 8 + realmIndex * 5;
  const maxMp = 40 + attrs['灵魂'] * 6 + realmIndex * 7;

  return {
    name: opts.name,
    gender: opts.gender,
    age: opts.age,
    raceId: race.id,
    raceName: race.name,
    raceTag: race.tag,
    bgId: bg.id,
    bgName: bg.name,
    bpId: bp.id,
    bpName: bp.name,
    personalityId: pers.id,
    personalityName: pers.name,

    realmIndex: realmIndex,
    exp: 0,
    hp: maxHp,
    maxHp: maxHp,
    mp: maxMp,
    maxMp: maxMp,

    attrs: attrs,
    bloodline: {
      name: race.bloodline.name,
      purity: race.bloodline.purity,
      awakening: race.bloodline.awakening,
    },

    gold: Math.floor((race.gold + bp.gold) * bg.goldMul),

    location: bp.loc,

    traits: race.traits.slice(),
    inventory: [],
    achievements: [],
  };
}

/* ============================================================
 * 10. 开始游戏
 * ============================================================ */
function startNewGame() {
  G = createEmptyState();
  G.player = createPlayer({
    raceId: createState.raceId,
    name: createState.name.trim(),
    gender: createState.gender,
    age: createState.age,
    bpId: createState.bpId,
    bgId: createState.bgId,
    personalityId: createState.personalityId,
  });

  // 出生地点已由 bp 决定
  // 初始世界时间
  G.world.year = 1;
  G.world.season = 0;
  G.world.day = 1;
  G.world.hour = 0;

  // 初始日志
  const p = G.player;
  const realm = REALMS[p.realmIndex];
  const loc = LOCATIONS[p.location];

  addLog('【' + timeString() + ' · ' + loc.name + '】', 'sys');
  addLog('清晨。', 'narr');
  addLog('你叫' + p.name + '，今年 ' + p.age + ' 岁。', 'narr');
  addLog('你是' + p.raceName + '，出生在' + p.bpName + '，家中' + p.bgName + '。', 'narr');
  addLog('你的血脉：' + p.bloodline.name + '（纯度 ' + p.bloodline.purity + '%）', 'blood');
  addLog('你目前的境界：' + realm.name + '。', 'narr');
  addLog(loc.desc, 'narr');
  addLog('今天，你准备做什么？', 'narr');

  // 切换界面
  $('#screen-title').classList.add('hidden');
  $('#screen-create').classList.add('hidden');
  $('#screen-game').classList.remove('hidden');

  logEl = document.getElementById('log');
  rebuildLogDOM();
  renderHUD();

  // 首次自动存档
  autoSave();
}

/* ============================================================
 * 11. 修炼 / 突破
 * ============================================================ */
function doCultivate() {
  const p = G.player;
  const loc = LOCATIONS[p.location];

  advanceTime(1);
  G.stats.actions++;
  G.stats.cultivations++;

  // 收益计算
  const base = 12 + p.realmIndex * 1.2;
  const attrMul = 0.6 + p.attrs['悟性'] * 0.08;
  const locMul = loc.cultMul;
  const gain = Math.max(1, Math.floor(base * bloodMul(p) * attrMul * locMul * rand(0.85, 1.2)));

  p.exp += gain;

  addLog('你在' + loc.name + '盘膝而坐，运转体内斗气。', 'act');
  addLog(pick([
    '斗气在经脉中缓缓流转，一丝丝精纯的能量融入丹田。',
    '你屏息凝神，感受着天地间稀薄的斗气涌入体内。',
    '汗水从额角滑落，但你没有停下。',
    '丹田中的斗气气旋旋转得更快了一些。',
  ]), 'narr');
  addLog('修炼进度 +' + gain, 'gain');

  checkLevelUp();
  renderHUD();

  // 随机事件
  maybeEvent('cultivate');

  autoSave();
}

function checkLevelUp() {
  const p = G.player;
  let leveled = false;
  while (p.realmIndex < REALMS.length - 1 && p.exp >= expNeed(p.realmIndex)) {
    p.exp -= expNeed(p.realmIndex);
    p.realmIndex++;
    leveled = true;

    const realm = REALMS[p.realmIndex];
    const hpGain = 8 + p.attrs['肉身'] * 2;
    const mpGain = 6 + p.attrs['灵魂'] * 2;
    p.maxHp += hpGain;
    p.maxMp += mpGain;
    p.hp = p.maxHp;
    p.mp = p.maxMp;

    addLog('【突破】你成功突破至 ' + realm.name + '！', 'break');
    addLog('气血上限 +' + hpGain + '，斗气上限 +' + mpGain, 'gain');

    maybeAwakenBloodline();

    if (p.realmIndex === REALMS.length - 1) {
      addLog('你踏入了传说中的斗帝之境。', 'break');
    }
  }
  return leveled;
}

function maybeAwakenBloodline() {
  const p = G.player;
  const bl = p.bloodline;
  if (bl.purity <= 0) return; // 凡人之血，不触发

  // 突破时有一定概率提升觉醒度
  if (Math.random() < 0.18) {
    const inc = randInt(1, 5);
    bl.awakening = Math.min(100, bl.awakening + inc);
    addLog('【血脉悸动】你的' + bl.name + '似乎苏醒了一丝（觉醒度 ' + bl.awakening + '%）', 'blood');
  }
}

/* ============================================================
 * 12. 探索
 * ============================================================ */
function doExplore() {
  const p = G.player;
  const loc = LOCATIONS[p.location];

  advanceTime(2);
  G.stats.actions++;

  addLog('你在' + loc.name + '四处探查。', 'act');

  // 区域风味描述
  if (loc.flavor && loc.flavor.length) {
    addLog(pick(loc.flavor), 'narr');
  }

  // 掉落判定
  const luck = p.attrs['气运'] * 0.01;
  const dangerBonus = loc.danger * 0.05;
  const roll = Math.random();

  if (roll < 0.38 + luck + dangerBonus) {
    // 获得物品
    const loot = weightedPick(EXPLORE_LOOT);
    const item = ITEMS[loot.id];
    addLog('你发现了一些东西。', 'event');
    addItem(item, 1);
    addLog('获得：' + item.name + ' ×1', 'gain');
  } else if (roll < 0.58 + luck) {
    // 金币
    const g = randInt(5, 15 + loc.danger * 10);
    p.gold += g;
    addLog('你在角落里捡到了几枚金币。', 'event');
    addLog('金币 +' + g, 'gain');
  } else {
    addLog('你转了一圈，没有发现什么值得注意的东西。', 'narr');
  }

  renderHUD();
  maybeEvent('explore');
  autoSave();
}

function weightedPick(list) {
  let total = 0;
  list.forEach(function (i) { total += i.weight; });
  let r = Math.random() * total;
  for (let i = 0; i < list.length; i++) {
    r -= list[i].weight;
    if (r <= 0) return list[i];
  }
  return list[list.length - 1];
}

/* ============================================================
 * 13. 休息
 * ============================================================ */
function doRest() {
  const p = G.player;
  advanceTime(4); // 休息一天
  G.stats.actions++;

  // 恢复
  p.hp = p.maxHp;
  p.mp = p.maxMp;

  addLog('你找了个地方歇息，不知不觉一天过去了。', 'act');
  addLog(pick([
    '这一觉睡得并不安稳，梦里全是刀光剑影。',
    '你做了个奇怪的梦，梦见自己站在云端。',
    '醒来时精神好了不少。',
    '窗外传来夜市的喧闹声，你翻了个身继续睡。',
  ]), 'narr');
  addLog('气血与斗气已完全恢复。', 'gain');

  renderHUD();
  autoSave();
}

/* ============================================================
 * 14. 移动
 * ============================================================ */
function doMove(targetId) {
  const p = G.player;
  const from = LOCATIONS[p.location];
  const to = LOCATIONS[targetId];

  if (!from.connections.includes(targetId)) {
    addLog('无法直接从' + from.name + '前往' + to.name + '。', 'warn');
    return false;
  }

  advanceTime(1);
  G.stats.actions++;

  p.location = targetId;

  addLog('你从' + from.name + '来到了' + to.name + '。', 'act');
  addLog(to.desc, 'narr');

  renderHUD();
  maybeEvent('move');
  autoSave();
  return true;
}

/* ============================================================
 * 15. 随机事件
 * ============================================================ */
function maybeEvent(context) {
  let chance = 0.25;
  if (context === 'cultivate') chance = 0.15;
  if (context === 'explore')   chance = 0.50;
  chance += G.player.attrs['气运'] * 0.01;

  if (Math.random() > chance) return;

  // 过滤可用事件
  const pool = EVENTS.filter(function (e) {
    return !e.cond || e.cond(G);
  });
  if (!pool.length) return;

  // 按权重抽取
  let total = 0;
  pool.forEach(function (e) { total += e.weight; });
  let r = Math.random() * total;
  let chosen = pool[0];
  for (let i = 0; i < pool.length; i++) {
    r -= pool[i].weight;
    if (r <= 0) { chosen = pool[i]; break; }
  }

  G.stats.events++;
  chosen.run(G);
  renderHUD();
}

/* ============================================================
 * 16. 存档系统
 * ============================================================ */
function getSlotKey(slot) {
  return CFG.SAVE_PREFIX + slot;
}

function autoSave() {
  if (!G) return;
  try {
    G.savedAt = Date.now();
    localStorage.setItem(getSlotKey('auto'), JSON.stringify(G));
  } catch (e) {
    console.warn('自动存档失败', e);
  }
}

function saveToSlot(slot) {
  if (!G) return false;
  try {
    G.savedAt = Date.now();
    localStorage.setItem(getSlotKey(slot), JSON.stringify(G));
    return true;
  } catch (e) {
    console.warn('存档失败', e);
    return false;
  }
}

function loadFromSlot(slot) {
  const raw = localStorage.getItem(getSlotKey(slot));
  if (!raw) return null;
  try {
    return JSON.parse(raw);
  } catch (e) {
    return null;
  }
}

function getSlotInfo(slot) {
  const raw = localStorage.getItem(getSlotKey(slot));
  if (!raw) return null;
  try {
    const d = JSON.parse(raw);
    if (!d || !d.player || !d.world) return null;
    return {
      name: d.player.name,
      realm: REALMS[d.player.realmIndex] ? REALMS[d.player.realmIndex].name : '???',
      race: d.player.raceName || '',
      time: '第' + d.world.year + '年·' + SEASONS[d.world.season] + '·' + d.world.day + '日',
      savedAt: d.savedAt || 0,
    };
  } catch (e) {
    return null;
  }
}

function deleteSlot(slot) {
  localStorage.removeItem(getSlotKey(slot));
}

function loadGameFromData(data) {
  if (!data || !data.player || !data.world) return false;
  G = data;
  // 兼容性修补
  if (!G.log) G.log = [];
  if (!G.stats) G.stats = { actions: 0, cultivations: 0, events: 0 };

  $('#screen-title').classList.add('hidden');
  $('#screen-create').classList.add('hidden');
  $('#screen-game').classList.remove('hidden');

  logEl = document.getElementById('log');
  rebuildLogDOM();
  renderHUD();
  addLog('—— 读取存档成功 ——', 'sys');
  return true;
}

/* ============================================================
 * 17. HUD 渲染
 * ============================================================ */
function renderHUD() {
  if (!G || !G.player) return;
  const p = G.player;

  $('#hud-name').textContent  = p.name;
  $('#hud-realm').textContent = REALMS[p.realmIndex].name;

  const hpPct = clamp((p.hp / p.maxHp) * 100, 0, 100);
  const mpPct = clamp((p.mp / p.maxMp) * 100, 0, 100);

  $('#bar-hp-fill').style.width = hpPct + '%';
  $('#bar-mp-fill').style.width = mpPct + '%';
  $('#hud-hp-text').textContent = Math.floor(p.hp) + '/' + p.maxHp;
  $('#hud-mp-text').textContent = Math.floor(p.mp) + '/' + p.maxMp;

  $('#hud-time').textContent = timeString();
  $('#hud-loc').textContent  = LOCATIONS[p.location].name;
  $('#hud-gold').textContent = '金币 ' + fmtNum(p.gold);
}

/* ============================================================
 * 18. 弹窗系统
 * ============================================================ */
let modalOpen = false;

function openModal(title, bodyHtml, footButtons) {
  $('#modal-title').textContent = title;
  $('#modal-body').innerHTML = bodyHtml;
  const foot = $('#modal-foot');
  foot.innerHTML = '';
  (footButtons || []).forEach(function (b) {
    const btn = document.createElement('button');
    btn.className = 'btn ' + (b.primary ? 'btn-primary' : '');
    btn.textContent = b.text;
    btn.addEventListener('click', function () {
      if (b.onClick) b.onClick();
      if (b.close !== false) closeModal();
    });
    foot.appendChild(btn);
  });
  $('#modal').classList.remove('hidden');
  modalOpen = true;
}

function closeModal() {
  $('#modal').classList.add('hidden');
  modalOpen = false;
}

/* ---- 人物面板 ---- */
function openCharPanel() {
  const p = G.player;
  const realm = REALMS[p.realmIndex];
  const need = expNeed(p.realmIndex);

  let html = '';
  html += '<div class="stat-row"><span class="stat-key">姓名</span><span class="stat-val">' + escapeHtml(p.name) + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">性别 / 年龄</span><span class="stat-val">' + p.gender + ' / ' + p.age + ' 岁</span></div>';
  html += '<div class="stat-row"><span class="stat-key">种族</span><span class="stat-val gold">' + p.raceName + '（' + p.raceTag + '）</span></div>';
  html += '<div class="stat-row"><span class="stat-key">出生地</span><span class="stat-val">' + p.bpName + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">家庭背景</span><span class="stat-val">' + p.bgName + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">性格</span><span class="stat-val">' + p.personalityName + '</span></div>';
  html += '<div style="height:6px"></div>';
  html += '<div class="stat-row"><span class="stat-key">境界</span><span class="stat-val blue">' + realm.name + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">修炼进度</span><span class="stat-val">' + p.exp + ' / ' + need + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">气血</span><span class="stat-val">' + Math.floor(p.hp) + ' / ' + p.maxHp + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">斗气</span><span class="stat-val blue">' + Math.floor(p.mp) + ' / ' + p.maxMp + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">金币</span><span class="stat-val gold">' + fmtNum(p.gold) + '</span></div>';
  html += '<div style="height:6px"></div>';
  html += '<div class="stat-row"><span class="stat-key">血脉</span><span class="stat-val pink">' + p.bloodline.name + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">血脉纯度</span><span class="stat-val pink">' + p.bloodline.purity + '%</span></div>';
  html += '<div class="stat-row"><span class="stat-key">觉醒度</span><span class="stat-val pink">' + p.bloodline.awakening + '%</span></div>';
  html += '<div style="height:6px"></div>';
  html += '<div class="stat-row"><span class="stat-key">悟性</span><span class="stat-val green">' + p.attrs['悟性'] + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">灵魂</span><span class="stat-val green">' + p.attrs['灵魂'] + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">肉身</span><span class="stat-val green">' + p.attrs['肉身'] + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">气运</span><span class="stat-val green">' + p.attrs['气运'] + '</span></div>';
  html += '<div style="height:6px"></div>';
  html += '<div class="stat-row"><span class="stat-key">特质</span><span class="stat-val">' + p.traits.join('、') + '</span></div>';
  html += '<div class="stat-row"><span class="stat-key">当前位置</span><span class="stat-val blue">' + LOCATIONS[p.location].name + '</span></div>';

  openModal('人物', html, [{ text: '关闭', primary: true }]);
}

/* ---- 背包面板 ---- */
function openBagPanel() {
  const p = G.player;
  let html = '';
  if (!p.inventory.length) {
    html = '<div class="inv-empty">背包空空如也。</div>';
  } else {
    p.inventory.forEach(function (item) {
      html +=
        '<div class="inv-item">' +
          '<div>' +
            '<div class="inv-name">' + item.name + '</div>' +
            '<div style="font-size:11px;color:#6a6478;">' + (item.desc || '') + ' · 价值 ' + item.value + '</div>' +
          '</div>' +
          '<div class="inv-qty">×' + item.qty + '</div>' +
        '</div>';
    });
  }
  html += '<div style="margin-top:12px;font-size:12px;color:#5a5468;">金币：' + fmtNum(p.gold) + '</div>';
  openModal('背包', html, [{ text: '关闭', primary: true }]);
}

/* ---- 移动面板 ---- */
function openMovePanel() {
  const p = G.player;
  const cur = LOCATIONS[p.location];
  let html = '';
  cur.connections.forEach(function (id) {
    const loc = LOCATIONS[id];
    const dangerText = loc.danger > 0 ? ' · 危险度 ' + '★'.repeat(loc.danger) : '';
    html +=
      '<div class="loc-item" data-loc="' + id + '">' +
        '<div>' +
          '<div class="loc-name">' + loc.name + '</div>' +
          '<div class="loc-desc">' + loc.region + dangerText + '</div>' +
        '</div>' +
        '<div class="loc-arrow">→</div>' +
      '</div>';
  });

  openModal('前往何处', html, [{ text: '取消' }]);

  // 绑定点击（在 innerHTML 注入后）
  Array.from($('#modal-body').querySelectorAll('.loc-item')).forEach(function (el) {
    el.addEventListener('click', function () {
      const target = el.getAttribute('data-loc');
      closeModal();
      doMove(target);
    });
  });
}

/* ---- 存档面板 ---- */
function openSavePanel() {
  let html = '';
  const slots = ['auto', 1, 2, 3];
  const slotNames = { auto: '自动存档', 1: '存档槽 1', 2: '存档槽 2', 3: '存档槽 3' };

  slots.forEach(function (slot) {
    const info = getSlotInfo(slot);
    html += '<div class="slot-item">';
    html += '<div class="slot-head"><span class="slot-title">' + slotNames[slot] + '</span>';
    if (info) {
      const d = new Date(info.savedAt);
      const dateStr = d.getFullYear() + '-' + pad2(d.getMonth() + 1) + '-' + pad2(d.getDate()) + ' ' + pad2(d.getHours()) + ':' + pad2(d.getMinutes());
      html += '<span style="font-size:11px;color:#5a5468;">' + dateStr + '</span>';
    }
    html += '</div>';

    if (info) {
      html += '<div class="slot-info">' + escapeHtml(info.name) + ' · ' + info.race + ' · ' + info.realm + '<br>' + info.time + '</div>';
      html += '<div class="slot-btns">';
      if (slot !== 'auto') {
        html += '<button class="btn" data-save="' + slot + '">覆盖保存</button>';
      }
      html += '<button class="btn btn-primary" data-load="' + slot + '">读取</button>';
      if (slot !== 'auto') {
        html += '<button class="btn" data-del="' + slot + '">删除</button>';
      }
      html += '</div>';
    } else {
      html += '<div class="slot-info">空</div>';
      if (slot !== 'auto') {
        html += '<div class="slot-btns"><button class="btn btn-primary" data-save="' + slot + '">保存到这里</button></div>';
      }
    }
    html += '</div>';
  });

  openModal('存档', html, [{ text: '关闭' }]);

  // 绑定按钮
  const body = $('#modal-body');
  Array.from(body.querySelectorAll('[data-save]')).forEach(function (btn) {
    btn.addEventListener('click', function () {
      const slot = btn.getAttribute('data-save');
      if (saveToSlot(slot)) {
        closeModal();
        addLog('—— 已保存到存档槽 ' + slot + ' ——', 'sys');
        openSavePanel();
      } else {
        addLog('保存失败。', 'warn');
      }
    });
  });
  Array.from(body.querySelectorAll('[data-load]')).forEach(function (btn) {
    btn.addEventListener('click', function () {
      const slot = btn.getAttribute('data-load');
      const data = loadFromSlot(slot);
      if (data) {
        closeModal();
        loadGameFromData(data);
      } else {
        addLog('读取失败。', 'warn');
      }
    });
  });
  Array.from(body.querySelectorAll('[data-del]')).forEach(function (btn) {
    btn.addEventListener('click', function () {
      const slot = btn.getAttribute('data-del');
      deleteSlot(slot);
      closeModal();
      openSavePanel();
    });
  });
}

function pad2(n) { return n < 10 ? '0' + n : '' + n; }

/* ---- 标题界面读档面板 ---- */
function openLoadPanelFromTitle() {
  let html = '';
  const slots = ['auto', 1, 2, 3];
  const slotNames = { auto: '自动存档', 1: '存档槽 1', 2: '存档槽 2', 3: '存档槽 3' };

  let hasAny = false;
  slots.forEach(function (slot) {
    const info = getSlotInfo(slot);
    if (info) hasAny = true;
    html += '<div class="slot-item">';
    html += '<div class="slot-head"><span class="slot-title">' + slotNames[slot] + '</span></div>';
    if (info) {
      html += '<div class="slot-info">' + escapeHtml(info.name) + ' · ' + info.race + ' · ' + info.realm + '<br>' + info.time + '</div>';
      html += '<div class="slot-btns"><button class="btn btn-primary" data-load="' + slot + '">读取</button></div>';
    } else {
      html += '<div class="slot-info">空</div>';
    }
    html += '</div>';
  });

  if (!hasAny) {
    html = '<div class="inv-empty">还没有任何存档。</div>';
  }

  openModal('读取存档', html, [{ text: '关闭' }]);

  Array.from($('#modal-body').querySelectorAll('[data-load]')).forEach(function (btn) {
    btn.addEventListener('click', function () {
      const slot = btn.getAttribute('data-load');
      const data = loadFromSlot(slot);
      if (data) {
        closeModal();
        loadGameFromData(data);
      } else {
        addLog('读取失败。', 'warn');
      }
    });
  });
}

/* ---- 帮助面板 ---- */
function openHelpPanel() {
  const html =
    '<div class="help-text">' +
    '<h4>基础操作</h4>' +
    '<p>点击下方按钮可以 <code>修炼</code>、<code>探索</code>、<code>移动</code> 或 <code>休息</code>。也可以在最下方的输入框里输入行动指令，按回车或点击"执行"。</p>' +
    '<h4>可用指令</h4>' +
    '<p><code>修炼</code> / <code>打坐</code> — 消耗 1 个时辰修炼。<br>' +
    '<code>探索</code> — 消耗 2 个时辰探查当前地点。<br>' +
    '<code>休息</code> / <code>睡觉</code> — 消耗 4 个时辰，恢复气血与斗气。<br>' +
    '<code>去XX</code> / <code>前往XX</code> — 移动（如"去坊市"）。<br>' +
    '<code>人物</code> — 查看角色面板。<br>' +
    '<code>背包</code> — 查看物品。<br>' +
    '<code>存档</code> — 打开存档面板。</p>' +
    '<h4>时间</h4>' +
    '<p>游戏中一天分为晨、午、暮、夜四个时辰。每季 15 天，四季一年。修炼、探索、移动都会消耗时间。</p>' +
    '<h4>境界</h4>' +
    '<p>从斗之气一~九段，到斗者、斗师、大斗师、斗灵、斗王、斗皇、斗宗、斗尊、半圣、斗圣，直到斗帝。每提升一个境界，气血与斗气上限都会提升。</p>' +
    '<h4>血脉</h4>' +
    '<p>远古八族拥有不同血脉，血脉纯度影响修炼速度。突破时有概率提升"觉醒度"，觉醒度越高，修炼加成越高。</p>' +
    '<h4>存档</h4>' +
    '<p>每次行动后会自动存档。也可以手动保存到 1~3 号槽位。存档保存在浏览器的 localStorage 中，清除浏览器数据会丢失存档。</p>' +
    '<h4>版本</h4>' +
    '<p>当前版本：V0.1 MVP。仅实现基础修炼、探索、移动、时间、事件、存档。</p>' +
    '</div>';
  openModal('帮助', html, [{ text: '知道了', primary: true }]);
}

/* ============================================================
 * 19. 自由输入解析
 * ============================================================ */
function handleCommand(cmd) {
  if (!G || !G.player) return;
  const raw = cmd.trim();
  if (!raw) return;

  const text = raw.replace(/\s+/g, '');

  // 修炼类
  if (/^(修炼|打坐|练功|冥想|修炼一下)$/.test(text)) {
    doCultivate();
    return;
  }
  // 探索类
  if (/^(探索|探查|四处看看|搜索)$/.test(text)) {
    doExplore();
    return;
  }
  // 休息类
  if (/^(休息|睡觉|睡一觉|歇息)$/.test(text)) {
    doRest();
    return;
  }
  // 人物
  if (/^(人物|属性|状态|查看人物)$/.test(text)) {
    openCharPanel();
    return;
  }
  // 背包
  if (/^(背包|物品|查看背包)$/.test(text)) {
    openBagPanel();
    return;
  }
  // 存档
  if (/^(存档|保存)$/.test(text)) {
    openSavePanel();
    return;
  }
  // 帮助
  if (/^(帮助|说明)$/.test(text)) {
    openHelpPanel();
    return;
  }
  // 移动类
  const moveMatch = text.match(/^(?:去|前往|走到|移动到)(.+)$/);
  if (moveMatch) {
    const targetName = moveMatch[1];
    // 在当前地点的连接中查找
    const cur = LOCATIONS[G.player.location];
    let found = null;
    cur.connections.forEach(function (id) {
      const loc = LOCATIONS[id];
      if (loc.name.indexOf(targetName) !== -1 || loc.name.replace(/^.*·/, '') === targetName || loc.region === targetName) {
        found = id;
      }
    });
    if (found) {
      doMove(found);
    } else {
      addLog('从这里无法直接前往"' + targetName + '"。', 'warn');
      // 提示可去地点
      const names = cur.connections.map(function (id) { return LOCATIONS[id].name; }).join('、');
      addLog('可前往：' + names, 'sys');
    }
    return;
  }

  // 未识别
  addLog('你尝试"' + raw + '"，但不知道该怎么做。', 'sys');
  addLog('试试：修炼 / 探索 / 休息 / 去坊市', 'sys');
}

/* ============================================================
 * 20. 事件绑定
 * ============================================================ */
function bindEvents() {
  // 标题界面
  $('#btn-new-game').addEventListener('click', function () {
    resetCreateState();
    $('#screen-title').classList.add('hidden');
    $('#screen-create').classList.remove('hidden');
    renderCreateStep();
  });

  $('#btn-load-game').addEventListener('click', function () {
    openLoadPanelFromTitle();
  });

  // 创建界面返回
  $('#create-back').addEventListener('click', function () {
    if (createState.step > 0) {
      createState.step--;
      renderCreateStep();
    } else {
      $('#screen-create').classList.add('hidden');
      $('#screen-title').classList.remove('hidden');
    }
  });

  // 游戏按钮
  $('#btn-cultivate').addEventListener('click', doCultivate);
  $('#btn-explore').addEventListener('click', doExplore);
  $('#btn-rest').addEventListener('click', doRest);
  $('#btn-move').addEventListener('click', openMovePanel);
  $('#btn-char').addEventListener('click', openCharPanel);
  $('#btn-bag').addEventListener('click', openBagPanel);
  $('#btn-save').addEventListener('click', openSavePanel);
  $('#btn-help').addEventListener('click', openHelpPanel);
  $('#btn-title').addEventListener('click', function () {
    if (confirm('返回标题界面？未保存的进度会丢失（自动存档仍保留）。')) {
      autoSave();
      $('#screen-game').classList.add('hidden');
      $('#screen-title').classList.remove('hidden');
    }
  });

  // 输入框
  $('#btn-send').addEventListener('click', function () {
    const input = $('#cmd-input');
    const cmd = input.value;
    input.value = '';
    handleCommand(cmd);
  });
  $('#cmd-input').addEventListener('keydown', function (e) {
    if (e.key === 'Enter') {
      e.preventDefault();
      $('#btn-send').click();
    }
  });

  // 弹窗关闭
  $('#modal-close').addEventListener('click', closeModal);
  $('#modal').addEventListener('click', function (e) {
    if (e.target === $('#modal')) closeModal();
  });

  // 阻止双击缩放
  let lastTouch = 0;
  document.addEventListener('touchend', function (e) {
    const now = Date.now();
    if (now - lastTouch < 300) {
      e.preventDefault();
    }
    lastTouch = now;
  }, { passive: false });
}

/* ============================================================
 * 21. 初始化
 * ============================================================ */
function init() {
  bindEvents();
  logEl = document.getElementById('log');

  // 启动时检查是否有自动存档——不自动加载，由玩家选择
}

init();

})();
</script>
</body>
</html>
