<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>CHARACTER COUNTER V8</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Outfit:ital,wght@0,400;0,500;0,700;0,800;1,400&family=Zen+Kaku+Gothic+New:wght@400;500;700&family=Noto+Serif+JP:wght@300;400;700&family=Shippori+Mincho+B1:wght@400;500;700;800&family=BIZ+UDGothic:wght@400;700&display=swap" rel="stylesheet"/>
<style>
:root {
  --surface2: rgba(255,255,255,0.22);
  --radius: 18px;
  --accent: #00D2B4;
  --font-family: 'Zen Kaku Gothic New', sans-serif;
  --font-size: 17px;
  --text: #18243a;
  --text2: #4a5570;
  --text3: #8090aa;
  --g-bg: rgba(255,255,255,0.22);
  --g-panel: rgba(255,255,255,0.35);
  --g-inset: rgba(255,255,255,0.14);
  --g-border: rgba(255,255,255,0.68);
  --g-border2: rgba(255,255,255,0.30);
  --g-shadow: 0 8px 32px rgba(0,0,0,0.10), 0 2px 8px rgba(0,0,0,0.06);
  --g-shadow-sm: 0 4px 16px rgba(0,0,0,0.08), 0 1px 4px rgba(0,0,0,0.05);
  --g-blur: blur(28px) saturate(200%);
  --g-blur-sm: blur(15px) saturate(170%);
  --g-blur-strong: blur(40px) saturate(240%);
  --g-spec: rgba(255,255,255,0.8);
  --editor-bg: rgba(255,255,255,0.75);
  --editor-text: #081020;
  --editor-shadow: rgba(0,0,0,0.04);
}
[data-theme="dark"] {
  --surface2: rgba(0,0,0,0.55);
  --text: #dde4f0;
  --text2: #7888a8;
  --text3: #3a4860;
  --g-spec: rgba(255,255,255,0.18);
  --editor-bg: rgba(2,5,10,0.82);
  --editor-text: #f0f4ff;
  --editor-shadow: rgba(0,0,0,0.7);
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
[data-theme] *{transition:background-color .3s ease,color .2s ease,border-color .2s ease,box-shadow .2s ease}
html,body{height:100%;overflow:hidden;background:transparent;color:var(--text);-webkit-font-smoothing:antialiased}
#root{height:100%}
::selection{background:rgba(0,210,180,.28)}
::-webkit-scrollbar{width:6px;height:6px}
::-webkit-scrollbar-track{background:transparent}
::-webkit-scrollbar-thumb{background:var(--g-border2);border-radius:3px;border:1px solid rgba(255,255,255,0.1)}
::-webkit-scrollbar-thumb:hover{background:var(--g-border)}
.flex{display:flex}.flex-col{display:flex;flex-direction:column}.items-center{align-items:center}.justify-between{justify-content:space-between}.justify-center{justify-content:center}.gap-2{gap:8px}.gap-3{gap:12px}.w-full{width:100%}.h-full{height:100%}.flex-1{flex:1;min-width:0}.relative{position:relative}.ellipsis{white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.font-outfit{font-family:'Outfit',sans-serif!important}
.panel-title{font-family:'Outfit',sans-serif;font-size:11px;color:var(--text3);letter-spacing:.1em;text-transform:uppercase;font-weight:800;margin-bottom:12px}
.font-bold{font-weight:700}
.neu-r{background:var(--g-bg);backdrop-filter:var(--g-blur);-webkit-backdrop-filter:var(--g-blur);border-radius:var(--radius);border:1px solid var(--g-border);border-top-color:var(--g-spec);box-shadow:var(--g-shadow),inset 0 1px 1px var(--g-spec),inset 1px 0 0 rgba(255,255,255,0.15)}
.neu-i{background:var(--g-inset);backdrop-filter:var(--g-blur-sm);-webkit-backdrop-filter:var(--g-blur-sm);border-radius:12px;border:1px solid var(--g-border2);box-shadow:inset 0 2px 8px rgba(0,0,0,0.08)}
.neu-p{background:var(--g-panel);backdrop-filter:var(--g-blur);-webkit-backdrop-filter:var(--g-blur);box-shadow:0 4px 32px rgba(0,0,0,0.12),inset 0 1px 0 var(--g-spec)}
.ew{position:relative;width:100%;height:100%;border-radius:18px;background:var(--editor-bg)!important;backdrop-filter:var(--g-blur-strong)!important;-webkit-backdrop-filter:var(--g-blur-strong)!important;border:1px solid var(--g-border)!important;box-shadow:inset 0 2px 16px var(--editor-shadow),0 8px 32px rgba(0,0,0,0.06),inset 0 1px 0 var(--g-spec)!important}
textarea{position:absolute;inset:0;resize:none;background:transparent;color:var(--editor-text)!important;font-weight:500;border:none;padding:26px 32px;font-size:var(--font-size);line-height:1.9;font-family:var(--font-family);z-index:1;outline:none;tab-size:2}
textarea::placeholder{color:var(--text3);opacity:0.6;font-family:'Outfit',sans-serif;font-style:italic;font-weight:400;letter-spacing:0.04em}
.glass-num{font-family:'Outfit',sans-serif!important;font-weight:800;color:var(--num-color,var(--text));line-height:1.1;letter-spacing:-0.02em}
.blob{position:absolute;filter:blur(80px);border-radius:50%;animation:blob-float 25s infinite alternate cubic-bezier(0.4,0,0.2,1);will-change:transform}
.b1{width:65vw;height:65vw;top:-15%;left:-10%;animation-delay:0s}
.b2{width:55vw;height:55vw;bottom:-15%;right:-10%;animation-delay:-5s;animation-direction:alternate-reverse}
.b3{width:45vw;height:45vw;top:15%;right:15%;animation-delay:-10s}
.b4{width:40vw;height:40vw;bottom:5%;left:5%;animation-delay:-15s;animation-direction:alternate-reverse}
.b5{width:35vw;height:35vw;top:35%;left:35%;animation-delay:-7s}
@keyframes blob-float{0%{transform:translate(0,0) scale(1) rotate(0deg)}33%{transform:translate(4%,8%) scale(1.05) rotate(10deg)}66%{transform:translate(-3%,5%) scale(0.95) rotate(-5deg)}100%{transform:translate(5%,-5%) scale(1.1) rotate(5deg)}}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;border:none;cursor:pointer;font-family:var(--font-family);user-select:none;transition:transform .1s cubic-bezier(.34,1.56,.64,1),box-shadow .1s ease,color .15s ease,background .15s ease}
.bi{width:30px;height:30px;border-radius:50%;background:var(--g-bg);backdrop-filter:var(--g-blur-sm);-webkit-backdrop-filter:var(--g-blur-sm);color:var(--text2);border:1px solid var(--g-border);box-shadow:var(--g-shadow-sm),inset 0 1px 0 var(--g-spec)}
.bi:hover{color:var(--accent);transform:scale(1.08)}
.bi:active{box-shadow:inset 0 2px 8px rgba(0,0,0,0.16);transform:scale(.95)}
.bs{padding:5px 13px;border-radius:10px;font-size:11px;font-weight:500;color:var(--text2);background:var(--g-bg);backdrop-filter:var(--g-blur-sm);-webkit-backdrop-filter:var(--g-blur-sm);border:1px solid var(--g-border);box-shadow:var(--g-shadow-sm),inset 0 1px 0 var(--g-spec)}
.bs:hover{color:var(--text);transform:translateY(-1px)}
.bs:active{box-shadow:inset 0 2px 6px rgba(0,0,0,0.12);transform:translateY(0)}
.ba{background:linear-gradient(135deg,rgba(0,210,180,0.88),rgba(0,185,160,0.84));backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);color:#0a1f1c;border:1px solid rgba(0,235,205,0.65);border-radius:11px;padding:8px 18px;font-size:11px;font-weight:700;letter-spacing:.06em;font-family:'Outfit',sans-serif;box-shadow:0 4px 22px rgba(0,210,180,0.38),inset 0 1px 0 rgba(255,255,255,0.42)}
.ba:hover{transform:translateY(-2px);box-shadow:0 8px 30px rgba(0,210,180,0.58);filter:brightness(1.06)}
.ba:active{transform:translateY(1px)}
.bd{background:rgba(255,77,79,0.12);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);color:#FF4D4F;border:1px solid rgba(255,77,79,0.38);border-radius:11px;padding:8px 18px;font-size:11px;font-weight:700;letter-spacing:.06em;font-family:'Outfit',sans-serif;box-shadow:var(--g-shadow-sm)}
.bd:hover{background:rgba(255,77,79,0.22);transform:translateY(-2px)}
.bd:active{transform:translateY(1px)}
.tt{width:36px;height:19px;border-radius:10px;cursor:pointer;position:relative;border:none;padding:0;transition:background .2s;box-shadow:inset 0 2px 6px rgba(0,0,0,0.16),0 1px 0 rgba(255,255,255,0.5)}
.tk{width:13px;height:13px;border-radius:50%;background:#fff;position:absolute;top:3px;transition:left .15s cubic-bezier(.34,1.56,.64,1);box-shadow:0 2px 6px rgba(0,0,0,0.25)}
kbd{background:var(--g-bg);backdrop-filter:var(--g-blur-sm);-webkit-backdrop-filter:var(--g-blur-sm);border-radius:6px;padding:2px 6px;font-family:'Outfit',sans-serif;font-size:11px;color:var(--text2);font-weight:500;border:1px solid var(--g-border);box-shadow:var(--g-shadow-sm)}
input[type=number],input[type=text]{background:transparent;border:none;color:var(--text);font-family:var(--font-family);font-size:14px;padding:6px 10px;outline:none;width:100%;-moz-appearance:textfield;font-weight:700}
input[type=number]::-webkit-outer-spin-button,input[type=number]::-webkit-inner-spin-button{-webkit-appearance:none}
input[type=range]{appearance:none;width:100%;height:5px;border-radius:3px;background:var(--g-inset);border:1px solid var(--g-border2);outline:none;cursor:pointer}
input[type=range]::-webkit-slider-thumb{appearance:none;width:15px;height:15px;border-radius:50%;background:var(--accent);cursor:pointer;box-shadow:0 0 10px rgba(0,210,180,0.65),0 2px 6px rgba(0,0,0,0.2);transition:transform .08s cubic-bezier(.34,1.56,.64,1)}
input[type=range]::-webkit-slider-thumb:hover{transform:scale(1.28)}
.toast-msg{position:fixed;bottom:32px;left:50%;transform:translateX(-50%);background:linear-gradient(135deg,rgba(0,210,180,0.92),rgba(0,185,160,0.88));backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px);border-radius:12px;padding:10px 24px;font-size:14px;font-weight:700;color:#0a1f1c;z-index:300;animation:toastIn .35s ease;pointer-events:none;box-shadow:0 8px 28px rgba(0,210,180,0.45),inset 0 1px 0 rgba(255,255,255,0.45);border:1px solid rgba(0,230,205,0.55)}
@keyframes toastIn{from{opacity:0;transform:translateX(-50%) translateY(14px) scale(.92)}to{opacity:1;transform:translateX(-50%) translateY(0) scale(1)}}
@keyframes numPop{0%{transform:translateY(4px);opacity:0}100%{transform:translateY(0);opacity:1}}
.np{display:inline-block;animation:numPop .18s cubic-bezier(.34,1.56,.64,1)}
[data-zen="true"] .zh{display:none!important}
[data-zen="true"] .ew{box-shadow:none!important;background:transparent!important;border:none!important}
</style>
</head>
<body>
<div id="root"></div>
<script src="https://unpkg.com/react@18/umd/react.production.min.js" crossorigin></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js" crossorigin></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<script type="text/babel">
const { useState, useRef, useMemo, useEffect, useCallback } = React;
 
const PREF_KEY = k => `cc-v8-${k}`;
const LS = {
  get: (k, fb) => { try { const v = localStorage.getItem(PREF_KEY(k)); return v !== null ? JSON.parse(v) : fb; } catch { return fb; } },
  set: (k, v) => { try { localStorage.setItem(PREF_KEY(k), JSON.stringify(v)); } catch {} }
};
 
const GL_TABLE = [
  [ 6,130,[0.46,0.58,0.32,0.44,0.22,0.6],[0.07,0.10,0.50,0.10,0.05,0.14]],
  [16,165,[0.32,0.44,0.20,0.58,0.28,0.7],[0.05,0.07,0.42,0.10,0.04,0.16]],
  [28,200,[0.22,0.35,0.14,0.68,0.30,0.8],[0.04,0.05,0.34,0.10,0.04,0.18]],
  [46,230,[0.12,0.22,0.07,0.80,0.40,0.9],[0.03,0.04,0.26,0.12,0.05,0.20]],
  [72,270,[0.04,0.10,0.02,0.92,0.52,1.0],[0.02,0.02,0.08,0.14,0.06,0.22]],
];
const GL_LABELS = ['Subtle','Light','Medium','Strong','MAX'];
const FONTS = [
  {id:'zen',    lbl:'ゴシック', css:"'Zen Kaku Gothic New',sans-serif"},
  {id:'mincho', lbl:'明朝',     css:"'Noto Serif JP',serif"},
  {id:'ship',   lbl:'白峰',     css:"'Shippori Mincho B1',serif"},
  {id:'biz',    lbl:'UD',       css:"'BIZ UDGothic',sans-serif"},
  {id:'mono',   lbl:'Mono',     css:"'DM Mono',monospace"},
];
const PRESETS = [140, 800, 2000];
 
function applyGlass(lv, dark) {
  const [blur,sat,light,dk] = GL_TABLE[lv-1];
  const m = dark ? dk : light;
  const w = a => `rgba(255,255,255,${a})`;
  const el = document.documentElement;
  el.style.setProperty('--g-bg',          w(m[0]));
  el.style.setProperty('--g-panel',       w(m[1]));
  el.style.setProperty('--g-inset',       dark?`rgba(0,0,0,${m[2]})`:w(m[2]));
  el.style.setProperty('--g-border',      w(m[3]));
  el.style.setProperty('--g-border2',     w(m[4]));
  el.style.setProperty('--g-spec',        w(m[5]));
  el.style.setProperty('--g-blur',        `blur(${blur}px) saturate(${sat}%)`);
  el.style.setProperty('--g-blur-sm',     `blur(${Math.round(blur*0.52)}px) saturate(${Math.round(sat*0.85)}%)`);
  el.style.setProperty('--g-blur-strong', `blur(${blur+12}px) saturate(${sat+40}%)`);
}
 
const I = {
  X:      ({s=11}) => <svg width={s} height={s} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="3" strokeLinecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>,
  Save:   () => <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round"><path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/><polyline points="17 21 17 13 7 13 7 21"/><polyline points="7 3 7 8 15 8"/></svg>,
  Dl:     () => <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round"><path d="M21 15v4a2 2 0 0 1-2-2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>,
  Copy:   () => <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 01-2-2V4a2 2 0 012-2h9a2 2 0 012 2v1"/></svg>,
  Trash:  () => <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round"><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/></svg>,
  Zen:    () => <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round"><path d="M8 3H5a2 2 0 0 0-2 2v3m18 0V5a2 2 0 0 0-2-2h-3m0 18h3a2 2 0 0 0 2-2v-3M3 16v3a2 2 0 0 0 2 2h3"/></svg>,
  Sun:    () => <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round"><circle cx="12" cy="12" r="5"/><path d="M12 1v2M12 21v2M4.22 4.22l1.42 1.42M18.36 18.36l1.42 1.42M1 12h2M21 12h2M4.22 19.78l1.42-1.42M18.36 5.64l1.42-1.42"/></svg>,
  Moon:   () => <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round"><path d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z"/></svg>,
  Alert:  () => <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="#FF4D4F" strokeWidth="2.5" strokeLinecap="round"><path d="M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>,
  Target: () => <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round"><circle cx="12" cy="12" r="10"/><circle cx="12" cy="12" r="6"/><circle cx="12" cy="12" r="2"/></svg>,
};
 
function useToast() {
  const [msg, setMsg] = useState("");
  const timer = useRef(null);
  const flash = useCallback(text => {
    clearTimeout(timer.current);
    setMsg(text);
    timer.current = setTimeout(() => setMsg(""), 1800);
  }, []);
  useEffect(() => () => clearTimeout(timer.current), []);
  return { msg, flash };
}
 
function useSettings(flash) {
  const [dark, setDark]         = useState(() => LS.get('dark', window.matchMedia('(prefers-color-scheme: dark)').matches));
  const [fontSize, setFZ]       = useState(() => LS.get('fontSize', 17));
  const [fontId, setFontId]     = useState(() => LS.get('fontId', 'mono'));
  const [autoConv, setAutoConv] = useState(() => LS.get('autoConv', true));
  const [glassLevel, setGlassLevelRaw] = useState(() => LS.get('glassLevel', 4));
 
  const setGlassLevel = useCallback(lv => {
    setGlassLevelRaw(lv); LS.set('glassLevel', lv); applyGlass(lv, dark);
  }, [dark]);
 
  useEffect(() => {
    document.documentElement.setAttribute('data-theme', dark ? 'dark' : 'light');
    applyGlass(glassLevel, dark);
  }, [dark, glassLevel]);
 
  useEffect(() => { LS.set('dark',     dark);     }, [dark]);
  useEffect(() => { LS.set('fontSize', fontSize); }, [fontSize]);
  useEffect(() => { LS.set('fontId',   fontId);   }, [fontId]);
  useEffect(() => { LS.set('autoConv', autoConv); }, [autoConv]);
 
  const saveSettings = useCallback(() => flash('設定を保存しました'), [flash]);
  const curFont = useMemo(() => FONTS.find(f => f.id === fontId)?.css || FONTS[0].css, [fontId]);
  return { dark, setDark, fontSize, setFZ, fontId, setFontId, autoConv, setAutoConv, glassLevel, setGlassLevel, saveSettings, curFont };
}
 
function useEditor() {
  const [text, setText]         = useState(() => LS.get('text', ""));
  const [limitStr, setLimitStr] = useState(() => LS.get('limit', ""));
  const [isTyping, setIsTyping] = useState(false);
  const [pulseKey, setPulseKey] = useState(0);
  const txRef   = useRef(null);
  const svTimer = useRef(null);
  const tpTimer = useRef(null);
 
  useEffect(() => {
    clearTimeout(svTimer.current);
    svTimer.current = setTimeout(() => LS.set('text', text), 800);
    return () => clearTimeout(svTimer.current);
  }, [text]);
  useEffect(() => () => clearTimeout(tpTimer.current), []);
  useEffect(() => { LS.set('limit', limitStr); }, [limitStr]);
 
  const handleTextChange = useCallback(e => {
    setText(e.target.value);
    setIsTyping(true);
    setPulseKey(k => k+1);
    clearTimeout(tpTimer.current);
    tpTimer.current = setTimeout(() => setIsTyping(false), 500);
  }, []);
 
  const handlePaste = useCallback((e, autoConv) => {
    if (!autoConv) return;
    e.preventDefault();
    const p = e.clipboardData.getData('text').replace(/\u3000/g, ' ');
    const ta = txRef.current;
    if (!ta) return;
    const s = ta.selectionStart, en = ta.selectionEnd;
    setText(prev => prev.slice(0,s) + p + prev.slice(en));
    requestAnimationFrame(() => { ta.selectionStart = ta.selectionEnd = s + p.length; });
  }, []);
 
  const stats = useMemo(() => {
    if (!text) return {ch:0,noBreak:0,noSpace:0,ln:0,genkou:'0.0'};
    const chars = Array.from(text);
    let noBreak=0,noSpace=0,genkouLines=0,curLineLen=0,ln=1;
    for (const c of chars) {
      if (c==='\n') { genkouLines+=Math.ceil(curLineLen/20); curLineLen=0; ln++; }
      else { noBreak++; curLineLen++; if (!/[\s　]/.test(c)) noSpace++; }
    }
    genkouLines += Math.ceil(curLineLen/20);
    return {ch:chars.length,noBreak,noSpace,ln,genkou:(genkouLines/20).toFixed(1)};
  }, [text]);
 
  const lim = Math.max(0, parseInt(limitStr)||0);
  return {text,setText,txRef,limitStr,setLimitStr,isTyping,pulseKey,handleTextChange,handlePaste,stats,lim};
}
 
function useSnapshots(text, flash) {
  const [snapshots, setSnapshots] = useState(() => LS.get('snaps', []));
 
  const saveSnap = useCallback(() => {
    if (!text.trim()) return flash('テキストが空です');
    const snap = {id:Date.now(),time:new Date().toLocaleTimeString([],{hour:'2-digit',minute:'2-digit',second:'2-digit'}),text,ch:Array.from(text).length};
    const next = [snap,...snapshots].slice(0,10);
    setSnapshots(next); LS.set('snaps',next); flash('履歴を保存しました');
  }, [text,snapshots,flash]);
 
  const restSnap = useCallback(snap => {
    if (text && text!==snap.text && !window.confirm('エディタの内容を上書きします。よろしいですか？')) return false;
    flash(`復元しました: ${snap.time}`); return true;
  }, [text,flash]);
 
  const delSnap = useCallback(id => {
    const next = snapshots.filter(s => s.id!==id);
    setSnapshots(next); LS.set('snaps',next);
  }, [snapshots]);
 
  const exportTxt = useCallback(() => {
    if (!text) return flash('テキストがありません');
    const b = new Blob([text],{type:'text/plain;charset=utf-8'});
    const u = URL.createObjectURL(b), a = document.createElement('a');
    a.href=u; a.download=`cc_export_${new Date().toISOString().slice(0,10)}.txt`;
    a.click(); URL.revokeObjectURL(u); flash('.txt を出力しました');
  }, [text,flash]);
 
  return {snapshots,saveSnap,restSnap,delSnap,exportTxt};
}
 
const LiquidBg = ({dark}) => (
  <div style={{position:'fixed',inset:0,zIndex:-1,overflow:'hidden',pointerEvents:'none',background:dark?'#010407':'#cce0ee',transition:'background 0.3s ease'}}>
    <div className="blob b1" style={{background:dark?'rgba(0,210,180,0.08)':'rgba(0,210,180,0.50)'}}/>
    <div className="blob b2" style={{background:dark?'rgba(125,105,255,0.08)':'rgba(125,105,255,0.48)'}}/>
    <div className="blob b3" style={{background:dark?'rgba(50,170,255,0.06)':'rgba(50,170,255,0.45)'}}/>
    <div className="blob b4" style={{background:dark?'rgba(255,130,195,0.05)':'rgba(255,130,195,0.40)'}}/>
    <div className="blob b5" style={{background:dark?'rgba(255,200,70,0.03)':'rgba(255,200,70,0.30)'}}/>
  </div>
);
 
const Sep = () => <div style={{width:1,height:20,background:'var(--g-border2)',borderRadius:1}}/>;
 
function App() {
  const {msg,flash}  = useToast();
  const settings     = useSettings(flash);
  const editor       = useEditor();
  const snaps        = useSnapshots(editor.text, flash);
  const [zenMode, setZenMode] = useState(false);
  const [copied,  setCopied]  = useState(false);
 
  const [editorHeight, setEditorHeight] = useState(() => LS.get('editorHeight', Math.floor((window.innerHeight-60)*0.52)));
  const containerRef = useRef(null);
  const dragRef = useRef({isDragging:false,startY:0,startH:0});
 
  useEffect(() => {
    const t = setTimeout(() => LS.set('editorHeight',editorHeight), 300);
    return () => clearTimeout(t);
  }, [editorHeight]);
 
  const startDrag = useCallback(e => {
    e.preventDefault();
    dragRef.current = {isDragging:true,startY:e.clientY,startH:editorHeight};
    document.body.style.cursor='row-resize';
    document.body.style.userSelect='none';
  }, [editorHeight]);
 
  useEffect(() => {
    const onMove = e => {
      if (!dragRef.current.isDragging) return;
      const delta = e.clientY - dragRef.current.startY;
      const avail = containerRef.current ? containerRef.current.clientHeight : window.innerHeight-60;
      setEditorHeight(Math.max(140, Math.min(avail-18-140, dragRef.current.startH+delta)));
    };
    const onUp = () => { dragRef.current.isDragging=false; document.body.style.cursor=''; document.body.style.userSelect=''; };
    window.addEventListener('mousemove',onMove);
    window.addEventListener('mouseup',onUp);
    return () => { window.removeEventListener('mousemove',onMove); window.removeEventListener('mouseup',onUp); };
  }, []);
 
  useEffect(() => {
    const h = e => {
      const c = e.ctrlKey||e.metaKey;
      if      (c&&e.shiftKey&&e.key==='S') { e.preventDefault(); snaps.saveSnap(); }
      else if (c&&e.shiftKey&&e.key==='Z') { e.preventDefault(); setZenMode(v=>!v); }
      else if (c&&e.code==='KeyL')         { e.preventDefault(); editor.setText(''); flash('クリアしました'); }
      else if (e.key==='Escape')           { setZenMode(false); }
    };
    window.addEventListener('keydown',h);
    return () => window.removeEventListener('keydown',h);
  }, [snaps,editor,flash]);
 
  const hasL     = editor.lim > 0;
  const over     = hasL && editor.stats.ch > editor.lim;
  const near     = hasL && editor.stats.ch >= editor.lim*.9 && !over;
  const ratio    = hasL ? Math.min(editor.stats.ch/editor.lim,1) : 0;
  const accColor = over ? "#FF4D4F" : near ? "#FAAD14" : "#00D2B4";
 
  return (
    <div data-zen={zenMode?"true":"false"}
      style={{'--accent':accColor,'--font-family':settings.curFont,'--font-size':`${settings.fontSize}px`}}
      className="flex-col h-full"
    >
      <LiquidBg dark={settings.dark}/>
      {msg && <div className="toast-msg">{msg}</div>}
 
      <header className="zh neu-p flex items-center justify-between"
        style={{height:60,padding:'0 24px',flexShrink:0,gap:12,zIndex:10,borderBottom:'1px solid var(--g-border2)'}}>
 
        <div className="flex-col gap-2" style={{lineHeight:1,flexShrink:0}}>
          <div className="font-outfit" style={{fontSize:10,letterSpacing:'.45em',textTransform:'uppercase',fontWeight:800,color:'var(--text3)'}}>CHARACTER</div>
          <div className="flex items-center gap-2">
            <div style={{width:6,height:6,borderRadius:'50%',background:'var(--accent)',boxShadow:'0 0 10px var(--accent)',transition:'transform .3s',transform:editor.isTyping?'scale(2)':'scale(1)'}}/>
            <span className="font-outfit" style={{fontSize:18,fontWeight:800,color:'var(--accent)',letterSpacing:'.02em'}}>COUNTER</span>
          </div>
        </div>
 
        <div className="neu-i flex" style={{padding:4}}>
          {FONTS.map(f => {
            const on = settings.fontId===f.id;
            return (
              <button key={f.id} onClick={() => settings.setFontId(f.id)}
                style={{background:on?'var(--g-bg)':'transparent',backdropFilter:on?'var(--g-blur-sm)':'none',WebkitBackdropFilter:on?'var(--g-blur-sm)':'none',borderRadius:8,padding:'5px 14px',fontSize:12,fontWeight:on?600:400,color:on?'var(--accent)':'var(--text2)',cursor:'pointer',border:on?'1px solid var(--g-border)':'1px solid transparent',fontFamily:f.css,boxShadow:on?'0 2px 8px rgba(0,0,0,0.08),inset 0 1px 0 var(--g-spec)':'none',transition:'all .15s ease'}}>
                {f.lbl}
              </button>
            );
          })}
        </div>
 
        <div className="flex items-center gap-3" style={{flexShrink:0}}>
          <div className="flex items-center gap-2" style={{width:110}}>
            <span onClick={() => settings.setFZ(v=>Math.max(13,v-1))} style={{fontSize:12,color:settings.fontSize<=13?'var(--text3)':'var(--accent)',fontWeight:700,cursor:settings.fontSize<=13?'default':'pointer',userSelect:'none'}}>A</span>
            <input type="range" min="13" max="28" step="1" value={settings.fontSize} onChange={e=>settings.setFZ(Number(e.target.value))} style={{flex:1}}/>
            <span onClick={() => settings.setFZ(v=>Math.min(28,v+1))} style={{fontSize:18,color:settings.fontSize>=28?'var(--text3)':'var(--accent)',fontWeight:700,cursor:settings.fontSize>=28?'default':'pointer',userSelect:'none'}}>A</span>
          </div>
          <button className="btn bs" onClick={settings.saveSettings}><I.Save/>設定保存</button>
          <Sep/>
          <div className="flex items-center gap-2">
            <span className="font-outfit" style={{fontSize:10,letterSpacing:'.2em',fontWeight:800,userSelect:'none',textTransform:'uppercase',color:'var(--text3)'}}>Glass</span>
            <div className="neu-i flex" style={{padding:3,borderRadius:9,gap:4}}>
              {[1,2,3,4,5].map(n => {
                const on = settings.glassLevel===n;
                return (
                  <button key={n} onClick={() => settings.setGlassLevel(n)} title={GL_LABELS[n-1]}
                    className="flex items-center justify-center font-outfit"
                    style={{width:24,height:24,borderRadius:6,border:on?'1px solid var(--g-border)':'1px solid transparent',cursor:'pointer',fontSize:11,fontWeight:on?800:500,color:on?'var(--accent)':'var(--text3)',background:on?'var(--g-bg)':'transparent',backdropFilter:on?'var(--g-blur-sm)':'none',WebkitBackdropFilter:on?'var(--g-blur-sm)':'none',boxShadow:on?'0 2px 8px rgba(0,0,0,0.09),inset 0 1px 0 var(--g-spec)':'none',transition:'all .14s ease'}}>
                    {n}
                  </button>
                );
              })}
            </div>
          </div>
          <Sep/>
          <div className="flex items-center gap-2" style={{cursor:'pointer'}} onClick={() => settings.setAutoConv(v=>!v)}>
            <button className="tt btn" style={{background:settings.autoConv?'var(--accent)':'var(--surface2)',pointerEvents:'none'}} tabIndex={-1}>
              <div className="tk" style={{left:settings.autoConv?20:3}}/>
            </button>
            <span style={{fontSize:12,color:'var(--text2)',fontWeight:600,userSelect:'none'}}>全角→半角</span>
          </div>
          <Sep/>
          <button className="btn bi" title="Zen Mode (⌘⇧Z)" onClick={() => setZenMode(true)}><I.Zen/></button>
          <button className="btn bi" onClick={() => settings.setDark(v=>!v)} title="テーマ切替">{settings.dark?<I.Sun/>:<I.Moon/>}</button>
          <Sep/>
          <button className="btn ba" onClick={() => { navigator.clipboard.writeText(editor.text); setCopied(true); setTimeout(()=>setCopied(false),1200); }}>
            <I.Copy/>{copied?'COPIED!':'COPY'}
          </button>
          <button className="btn bd" onClick={() => window.confirm('すべてのテキストをクリアしますか？')&&editor.setText('')}>
            <I.Trash/>CLEAR
          </button>
        </div>
      </header>
 
      <div ref={containerRef} className="flex-col flex-1 items-center" style={{overflow:'hidden',padding:'12px 20px'}}>
        <div className="flex-col flex-1 w-full" style={{maxWidth:1280,minHeight:0}}>
 
          <main className="flex-col w-full" style={{height:zenMode?undefined:editorHeight,flex:zenMode?1:undefined,flexShrink:0}}>
            {over && !zenMode && (
              <div className="zh neu-r flex items-center gap-3" style={{padding:'8px 16px',marginBottom:16,borderLeft:'4px solid #FF4D4F',flexShrink:0}}>
                <I.Alert/><span style={{fontSize:13,color:'var(--text)',fontWeight:600}}>目標上限を <strong className="font-outfit" style={{color:'#FF4D4F',fontSize:15}}>{(editor.stats.ch-editor.lim).toLocaleString()}</strong> 文字超過しています</span>
              </div>
            )}
            <div className="relative flex-1">
              <div className="ew">
                <textarea ref={editor.txRef} value={editor.text}
                  onChange={editor.handleTextChange}
                  onPaste={e=>editor.handlePaste(e,settings.autoConv)}
                  placeholder="What's on your mind?" aria-label="テキスト入力エリア"/>
              </div>
            </div>
            <div className="zh flex items-center justify-end gap-4" style={{paddingBottom:4,marginTop:8,flexShrink:0,flexWrap:'wrap'}}>
              {[['⌘⇧Z','Zen Mode'],['⌘⇧S','履歴保存'],['⌘L','全クリア'],['Esc','Zen解除']].map(([k,v]) => (
                <div key={k} className="flex items-center gap-2" style={{color:'var(--text3)'}}><kbd>{k}</kbd><span style={{fontSize:11,fontWeight:600}}>{v}</span></div>
              ))}
            </div>
          </main>
 
          {!zenMode && (
            <div className="zh flex items-center justify-center" style={{height:18,cursor:'row-resize',userSelect:'none',flexShrink:0}} onMouseDown={startDrag}>
              <div style={{width:36,height:4,borderRadius:2,background:'var(--g-border)',transition:'all .18s ease'}}
                onMouseEnter={e=>{e.target.style.width='52px';e.target.style.background='var(--accent)';e.target.style.boxShadow='0 0 10px var(--accent)'}}
                onMouseLeave={e=>{e.target.style.width='36px';e.target.style.background='var(--g-border)';e.target.style.boxShadow='none'}}/>
            </div>
          )}
 
          <aside className="zh flex gap-3 flex-1" style={{minHeight:0,overflow:'hidden'}}>
 
            <div className="neu-r flex-col items-center justify-center flex-1" style={{padding:16}}>
              <div className="panel-title">Total</div>
              <div key={editor.pulseKey} className="np ellipsis glass-num" style={{fontSize:84,maxWidth:'100%','--num-color':'var(--text)'}}>
                {editor.stats.ch.toLocaleString()}
              </div>
              <div style={{fontSize:13,color:'var(--text3)',fontWeight:600,marginTop:14}}>総文字数</div>
            </div>
 
            <div className="neu-r flex-col flex-1" style={{padding:16}}>
              <div className="panel-title flex items-center gap-1" style={{marginBottom:12}}><I.Target/> Limit</div>
              <div className="flex-col gap-2" style={{marginBottom:12}}>
                <div className="flex items-center gap-1">
                  <button className="btn bs font-outfit font-bold" onClick={() => editor.setLimitStr(prev=>String(Math.max(0,(parseInt(prev)||0)-100)))}>-100</button>
                  <div className="neu-i flex items-center gap-1 flex-1" style={{padding:6,borderRadius:8}}>
                    <input type="number" min="0" placeholder="上限..." value={editor.limitStr} onChange={e=>editor.setLimitStr(e.target.value)} className="font-outfit flex-1" style={{fontSize:14,padding:0,textAlign:'center'}}/>
                    <span style={{fontSize:10,color:'var(--text3)',fontWeight:600,userSelect:'none'}}>字</span>
                  </div>
                  <button className="btn bs font-outfit font-bold" onClick={() => editor.setLimitStr(prev=>String(Math.max(0,(parseInt(prev)||0)+100)))}>+100</button>
                </div>
                <input type="range" min="0" max={Math.max(5000,Math.ceil((editor.lim||0)/1000)*1000)} step="10" value={editor.lim} onChange={e=>editor.setLimitStr(e.target.value)} style={{marginTop:2}}/>
                <div className="flex gap-1">
                  {PRESETS.map(v => (<button key={v} className="btn bs font-outfit font-bold flex-1" style={{padding:'4px 0',fontSize:11}} onClick={() => editor.setLimitStr(String(v))}>{v}</button>))}
                </div>
              </div>
              <div className="flex-col justify-center flex-1" style={{borderTop:'1px solid var(--g-border2)',paddingTop:10}}>
                {hasL ? (
                  <div>
                    <div className="font-outfit font-bold" style={{fontSize:32,color:accColor,letterSpacing:'0.01em',marginBottom:8,textAlign:'center',lineHeight:1.2}}>
                      {Math.min(Math.round(ratio*100),999)}%　{over?`超${editor.stats.ch-editor.lim}`:`残${editor.lim-editor.stats.ch}`}
                    </div>
                    <div style={{height:6,borderRadius:3,background:'var(--g-inset)',overflow:'hidden',border:'1px solid var(--g-border2)',marginBottom:6}}>
                      <div style={{width:`${ratio*100}%`,height:'100%',borderRadius:3,background:`linear-gradient(90deg,#00D2B4,${accColor})`,transition:'width .3s cubic-bezier(0.4,0,0.2,1)',boxShadow:`0 0 8px ${accColor}`}}/>
                    </div>
                    <div><span className="font-outfit" style={{fontSize:11,fontWeight:500,color:'var(--text3)'}}>{editor.stats.ch.toLocaleString()} / {editor.lim.toLocaleString()}</span></div>
                  </div>
                ) : (
                  <div style={{fontSize:11,color:'var(--text3)',textAlign:'center',padding:'8px 0'}}>上限未設定</div>
                )}
              </div>
            </div>
 
            <div className="neu-r flex-col flex-1" style={{padding:16}}>
              <div className="panel-title">Details</div>
              <div className="flex-1" style={{display:'grid',gridTemplateColumns:'1fr 1fr',gap:8}}>
                {[[editor.stats.noBreak,'#8B7BFF','改行除く'],[editor.stats.noSpace,'#45B2FF','空白除く'],[editor.stats.ln,'#FFC245','行数'],[editor.stats.genkou,null,'原稿用紙(枚)']].map(([val,color,label]) => (
                  <div key={label} className="neu-i relative flex items-center justify-center" style={{padding:'12px 4px 24px',borderRadius:10}}>
                    <span className="ellipsis glass-num" style={{fontSize:36,maxWidth:'100%','--num-color':color||'var(--text)'}}>{typeof val==='number'?val.toLocaleString():val}</span>
                    <span className="ellipsis" style={{position:'absolute',bottom:7,left:0,right:0,textAlign:'center',fontSize:10,fontWeight:600,color:'var(--text3)'}}>{label}</span>
                  </div>
                ))}
              </div>
            </div>
 
            <div className="neu-r flex-col flex-1" style={{padding:16}}>
              <div className="panel-title">Snapshots</div>
              <div className="flex gap-2" style={{marginBottom:12}}>
                <button onClick={snaps.saveSnap} className="btn ba flex-1" style={{padding:'6px 0',fontSize:10,borderRadius:8}}><I.Save/>保存</button>
                <button onClick={snaps.exportTxt} className="btn bs flex-1" style={{fontSize:10}}><I.Dl/>出力</button>
              </div>
              <div className="neu-i flex-col flex-1" style={{borderRadius:10,overflowY:'auto',padding:4}}>
                {snaps.snapshots.length===0 ? (
                  <div style={{fontSize:10,color:'var(--text3)',textAlign:'center',padding:'20px 0'}}>履歴なし</div>
                ) : snaps.snapshots.map((snap,i) => (
                  <div key={snap.id} className="flex items-center justify-between gap-2" style={{padding:8,borderBottom:i<snaps.snapshots.length-1?'1px solid var(--g-border2)':'none'}}>
                    <div className="flex-1">
                      <div className="ellipsis font-outfit" style={{fontSize:12,fontWeight:600,color:'var(--text)'}}>{snap.time}</div>
                      <div className="ellipsis" style={{fontSize:9,color:'var(--text3)'}}>{(snap.ch??Array.from(snap.text).length).toLocaleString()}字</div>
                    </div>
                    <div className="flex gap-1" style={{flexShrink:0}}>
                      <button onClick={() => { if(snaps.restSnap(snap)) editor.setText(snap.text); }} className="btn bs" style={{padding:'4px 6px',fontSize:9}}>復元</button>
                      <button onClick={() => snaps.delSnap(snap.id)} className="btn" style={{background:'transparent',color:'#FF4D4F',padding:2}}><I.X s={10}/></button>
                    </div>
                  </div>
                ))}
              </div>
            </div>
 
          </aside>
        </div>
      </div>
 
      {zenMode && (
        <button onClick={() => setZenMode(false)}
          style={{position:'fixed',top:24,right:24,background:'var(--g-panel)',backdropFilter:'var(--g-blur)',WebkitBackdropFilter:'var(--g-blur)',border:'1px solid var(--g-border)',borderRadius:12,padding:'10px 20px',fontSize:13,fontWeight:700,color:'var(--text2)',cursor:'pointer',boxShadow:'var(--g-shadow),inset 0 1px 0 var(--g-spec)',zIndex:200,fontFamily:'var(--font-family)'}}>
          Zen Mode を終了 (Esc)
        </button>
      )}
    </div>
  );
}
 
ReactDOM.createRoot(document.getElementById('root')).render(<App/>);
</script>
</body>
</html>
 
