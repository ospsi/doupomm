<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, minimum-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="theme-color" content="#0a0812">
<title>斗破苍穹：万界人生 V0.1</title>
<style>
:root {
  --bg: #0a0812;
  --panel: rgba(20, 16, 32, 0.88);
  --gold: #f5d78e;
  --gold-dim: #9a8f7a;
  --purple: #8a6fd8;
  --blue: #8ab4f8;
  --green: #6ec98a;
  --pink: #e88ab8;
  --orange: #ff9a5a;
  --border: rgba(160, 140, 200, 0.22);
  --text: #e8e0d0;
  --muted: #8a8070;
}
*, *::before, *::after {
  box-sizing: border-box;
  -webkit-tap-highlight-color: transparent;
  -webkit-touch-callout: none;
}
html, body {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: var(--bg);
  color: var(--text);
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
button {
  font-family: inherit;
}
#app {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}
.screen {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  z-index: 2;
}
.hidden { display: none !important; }

/* ============ 场景背景 ============ */
#scene-bg {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  z-index: 0;
  overflow: hidden;
  background: var(--scene-bg, radial-gradient(ellipse at 50% 25%, #1b1433 0%, #0b0814 55%, #050409 100%));
  transition: background 0.8s ease;
}
#scene-bg::before {
  content: "";
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  background:
    radial-gradient(circle at 18% 18%, rgba(245, 215, 142, 0.10), transparent 34%),
    radial-gradient(circle at 82% 12%, rgba(138, 111, 216, 0.16), transparent 38%),
    radial-gradient(circle at 50% 110%, rgba(255, 122, 24, 0.08), transparent 52%);
  pointer-events: none;
}
#scene-art {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  opacity: 0.78;
  transition: opacity 0.6s ease;
}
#scene-art svg {
  width: 100%;
  height: 100%;
  display: block;
}
body[data-scene="title"] { --scene-bg: radial-gradient(ellipse at 50% 25%, #1b1433 0%, #0b0814 55%, #050409 100%); }
body[data-scene="wutan_south"] { --scene-bg: linear-gradient(180deg, #0b1220 0%, #1a1a2b 55%, #0a0a10 100%); }
body[data-scene="wutan_market"] { --scene-bg: linear-gradient(180deg, #1a1210 0%, #2a1a12 50%, #0c0a08 100%); }
body[data-scene="wutan_xiao"] { --scene-bg: linear-gradient(180deg, #0b1520 0%, #14212e 55%, #0a0e12 100%); }
body[data-scene="wutan_hill"] { --scene-bg: linear-gradient(180deg, #081410 0%, #10231a 55%, #080c0a 100%); }
body[data-scene="wutan_gate"] { --scene-bg: linear-gradient(180deg, #0a1520 0%, #1a2735 55%, #0a0c10 100%); }
body[data-scene="qingshan"] { --scene-bg: linear-gradient(180deg, #10141a 0%, #222a2a 55%, #0b0d0c 100%); }
body[data-scene="beast_mountain"] { --scene-bg: linear-gradient(180deg, #160b0b 0%, #2a1010 55%, #080505 100%); }

/* ============ 通用按钮 ============ */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 46px;
  padding: 11px 20px;
  border-radius: 11px;
  border: 1px solid #3a3448;
  background: rgba(26, 22, 38, 0.92);
  color: var(--text);
  font-size: 15px;
  font-weight: 500;
  cursor: pointer;
  transition: transform 0.12s, background 0.12s, border-color 0.12s;
  -webkit-appearance: none;
  appearance: none;
  touch-action: manipulation;
}
.btn:active {
  transform: scale(0.97);
  background: #241e33;
}
.btn-primary {
  background: linear-gradient(135deg, #6d4d1e, #3a2a10 55%, #5c3f18);
  border-color: #c9a45a;
  color: #ffe9b0;
  font-weight: 700;
  box-shadow: 0 0 24px rgba(245, 215, 142, 0.12);
}
.btn-primary:active {
  background: linear-gradient(135deg, #805b24, #4a3514 55%, #6d4c1e);
}
.btn-block { width: 100%; }
.btn:disabled {
  opacity: 0.38;
  cursor: default;
  pointer-events: none;
}

/* ============ 标题界面 ============ */
#screen-title {
  z-index: 2;
  display: block;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  overscroll-behavior: contain;
  padding: env(safe-area-inset-top) 16px env(safe-area-inset-bottom);
}
.title-panel {
  min-height: 100%;
  max-width: 560px;
  margin: 0 auto;
  padding: 22px 0 18px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}
.title-kicker {
  font-size: 11px;
  letter-spacing: 3px;
  color: #a89a80;
  border: 1px solid rgba(245, 215, 142, 0.28);
  border-radius: 20px;
  padding: 4px 14px;
  background: rgba(18, 14, 28, 0.6);
}
.title-main {
  font-family: "Songti SC", "STSong", "Noto Serif SC", serif;
  font-size: 48px;
  line-height: 1.15;
  font-weight: 900;
  letter-spacing: 8px;
  color: var(--gold);
  text-shadow: 0 0 42px rgba(245, 215, 142, 0.38), 0 2px 0 #3a2a10;
  margin: 14px 0 2px;
  padding-left: 8px;
}
.title-sub {
  font-size: 17px;
  letter-spacing: 10px;
  color: #c9b88f;
  padding-left: 10px;
}
.title-ver {
  font-size: 11px;
  color: #5a5468;
  letter-spacing: 2px;
  margin-top: 6px;
}
.title-desc {
  max-width: 360px;
  margin: 12px auto 0;
  font-size: 12.5px;
  line-height: 1.75;
  color: #9a9080;
}
.title-btns {
  display: flex;
  flex-direction: column;
  gap: 10px;
  width: 100%;
  max-width: 280px;
  margin: 22px 0 20px;
}
.gallery-wrap {
  width: 100%;
  margin-top: 4px;
}
.gallery-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin-bottom: 8px;
  padding: 0 2px;
  font-size: 12px;
  letter-spacing: 1.5px;
  color: #9a8f7a;
}
.gallery-head span {
  display: inline-flex;
  align-items: center;
  gap: 8px;
}
.gallery-head span::before {
  content: "";
  width: 18px;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(245, 215, 142, 0.5));
}
.link-btn {
  border: none;
  background: transparent;
  color: var(--gold);
  font-size: 12px;
  padding: 6px 4px;
  cursor: pointer;
  touch-action: manipulation;
  -webkit-appearance: none;
}
.char-gallery {
  display: flex;
  gap: 10px;
  overflow-x: auto;
  width: 100%;
  padding: 4px 2px 10px;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}
.char-gallery::-webkit-scrollbar { display: none; }
.char-card {
  flex: 0 0 88px;
  display: block;
  border: 1px solid rgba(160, 140, 200, 0.25);
  border-radius: 12px;
  background: rgba(20, 16, 32, 0.78);
  padding: 5px 5px 7px;
  text-align: center;
  color: var(--text);
  cursor: pointer;
  transition: transform 0.15s, border-color 0.15s;
  touch-action: manipulation;
  -webkit-appearance: none;
  overflow: hidden;
}
.char-card:active {
  transform: scale(0.96);
  border-color: var(--gold);
}
.char-card svg {
  width: 100%;
  height: auto;
  display: block;
  border-radius: 8px;
}
.cc-name {
  font-size: 12px;
  font-weight: 700;
  color: #f5e6c0;
  margin-top: 4px;
  line-height: 1.25;
}
.cc-title {
  font-size: 9px;
  color: #9a8f7a;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  margin-top: 1px;
}
.gallery-hint {
  font-size: 10.5px;
  color: #5a5468;
  letter-spacing: 1px;
  margin-top: 2px;
}

/* ============ 角色创建 ============ */
#screen-create { background: transparent; }
.create-header {
  flex: 0 0 auto;
  padding: 12px 16px;
  padding-top: calc(12px + env(safe-area-inset-top));
  border-bottom: 1px solid rgba(160, 140, 200, 0.16);
  background: rgba(14, 11, 24, 0.9);
  -webkit-backdrop-filter: blur(12px);
  backdrop-filter: blur(12px);
  display: flex;
  align-items: center;
  gap: 10px;
  z-index: 3;
}
.create-back {
  flex: 0 0 auto;
  width: 38px;
  height: 38px;
  border-radius: 9px;
  border: 1px solid #3a3448;
  background: #1a1626;
  color: #b8b0a0;
  font-size: 17px;
  cursor: pointer;
  touch-action: manipulation;
  -webkit-appearance: none;
  display: flex;
  align-items: center;
  justify-content: center;
}
.create-back:active { background: #241e33; }
.create-title {
  flex: 1;
  font-size: 15px;
  font-weight: 700;
  color: var(--gold);
  text-align: center;
  padding-right: 38px;
  letter-spacing: 1px;
}
.create-body {
  flex: 1 1 auto;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  overscroll-behavior: contain;
  padding: 14px;
  z-index: 2;
}
.create-footer {
  flex: 0 0 auto;
  padding: 10px 14px;
  padding-bottom: calc(10px + env(safe-area-inset-bottom));
  border-top: 1px solid rgba(160, 140, 200, 0.16);
  background: rgba(14, 11, 24, 0.94);
  -webkit-backdrop-filter: blur(12px);
  backdrop-filter: blur(12px);
  z-index: 3;
}
.step-tip {
  font-size: 12px;
  color: #8a8070;
  margin-bottom: 10px;
  line-height: 1.7;
}
.race-card {
  display: flex;
  gap: 12px;
  align-items: flex-start;
  border: 1px solid #302a44;
  border-radius: 14px;
  padding: 12px;
  margin-bottom: 10px;
  background: linear-gradient(180deg, rgba(24, 20, 36, 0.95), rgba(16, 13, 26, 0.95));
  cursor: pointer;
  transition: transform 0.15s, border-color 0.15s, box-shadow 0.15s;
  touch-action: manipulation;
}
.race-card:active {
  transform: scale(0.985);
  background: rgba(32, 27, 48, 0.98);
}
.race-card.selected {
  border-color: #c9a45a;
  background: linear-gradient(180deg, rgba(44, 34, 28, 0.98), rgba(24, 18, 22, 0.98));
  box-shadow: 0 0 20px rgba(245, 215, 142, 0.16);
}
.race-badge {
  flex: 0 0 52px;
  width: 52px;
  height: 52px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Songti SC", "STSong", serif;
  font-size: 24px;
  font-weight: 900;
  color: #fff5dc;
  text-shadow: 0 1px 4px rgba(0, 0, 0, 0.6);
  border: 1px solid rgba(255, 255, 255, 0.14);
  box-shadow: inset 0 0 18px rgba(0, 0, 0, 0.35);
}
.race-info { flex: 1; min-width: 0; }
.race-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  margin-bottom: 3px;
}
.race-name {
  font-size: 16px;
  font-weight: 800;
  color: var(--gold);
  letter-spacing: 0.5px;
}
.race-tag {
  flex: 0 0 auto;
  font-size: 10px;
  color: #a89a80;
  border: 1px solid rgba(245, 215, 142, 0.22);
  border-radius: 20px;
  padding: 1px 8px;
  white-space: nowrap;
}
.race-desc {
  font-size: 12.5px;
  color: #a69d8c;
  line-height: 1.55;
  margin-bottom: 6px;
}
.race-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  font-size: 10.5px;
  color: #8aa0b0;
}
.race-meta span {
  background: rgba(20, 22, 34, 0.85);
  border: 1px solid rgba(120, 140, 160, 0.16);
  border-radius: 5px;
  padding: 2px 6px;
}
.form-row { margin-bottom: 16px; }
.form-label {
  display: block;
  font-size: 13px;
  color: #a89a80;
  margin-bottom: 7px;
  font-weight: 600;
  letter-spacing: 0.5px;
}
.form-input {
  width: 100%;
  padding: 13px 14px;
  border-radius: 11px;
  border: 1px solid #3a3448;
  background: rgba(21, 18, 31, 0.95);
  color: var(--text);
  font-size: 16px;
  outline: none;
  -webkit-appearance: none;
  appearance: none;
}
.form-input:focus { border-color: #c9a45a; }
.option-row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.option-chip {
  padding: 10px 16px;
  min-height: 44px;
  border-radius: 10px;
  border: 1px solid #302a44;
  background: rgba(21, 18, 31, 0.95);
  color: #c8c0b0;
  font-size: 14px;
  cursor: pointer;
  touch-action: manipulation;
  -webkit-appearance: none;
  transition: all 0.12s;
}
.option-chip:active { background: #1c1829; }
.option-chip.selected {
  border-color: #c9a45a;
  background: linear-gradient(135deg, #4a3518, #2a1e10);
  color: var(--gold);
  font-weight: 700;
}
.bg-card {
  display: flex;
  gap: 11px;
  align-items: flex-start;
  border: 1px solid #302a44;
  border-radius: 13px;
  padding: 12px;
  margin-bottom: 9px;
  background: rgba(21, 18, 31, 0.94);
  cursor: pointer;
  touch-action: manipulation;
  transition: all 0.12s;
}
.bg-card:active { background: #1c1829; }
.bg-card.selected {
  border-color: #c9a45a;
  background: linear-gradient(180deg, rgba(46, 36, 24, 0.96), rgba(24, 20, 16, 0.96));
}
.bg-icon {
  flex: 0 0 36px;
  width: 36px;
  height: 36px;
  border-radius: 10px;
  background: rgba(138, 111, 216, 0.12);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 19px;
}
.bg-info { flex: 1; min-width: 0; }
.bg-name {
  font-size: 14.5px;
  font-weight: 700;
  color: #e8dcc0;
}
.bg-desc {
  font-size: 12px;
  color: #9a9080;
  margin-top: 2px;
  line-height: 1.55;
}
.bg-bonus {
  font-size: 11px;
  color: var(--green);
  margin-top: 4px;
}
.confirm-block {
  background: rgba(21, 18, 31, 0.94);
  border: 1px solid #302a44;
  border-radius: 14px;
  padding: 14px;
  margin-bottom: 12px;
}
.confirm-title {
  font-size: 12px;
  color: #a89a80;
  margin-bottom: 8px;
  font-weight: 700;
  letter-spacing: 1px;
}
.confirm-line {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  font-size: 13.5px;
  padding: 5px 0;
  border-bottom: 1px dashed rgba(160, 140, 200, 0.16);
}
.confirm-line:last-child { border-bottom: none; }
.confirm-key { color
