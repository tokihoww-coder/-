<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>スケジュール</title>

  <!-- PWA Meta -->
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="スケジュール" />
  <meta name="theme-color" content="#0d0d1a" />
  <meta name="description" content="タスク・期間・優先度管理スケジュールアプリ" />

  <!-- Inline Manifest via data URI -->
  <link rel="manifest" href="data:application/manifest+json,{
    %22name%22:%22スケジュール管理%22,
    %22short_name%22:%22スケジュール%22,
    %22description%22:%22タスク・期間・優先度管理%22,
    %22start_url%22:%22.%22,
    %22display%22:%22standalone%22,
    %22background_color%22:%22%230d0d1a%22,
    %22theme_color%22:%22%230d0d1a%22,
    %22orientation%22:%22portrait%22,
    %22icons%22:[{%22src%22:%22data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 192 192'%3E%3Crect width='192' height='192' rx='40' fill='%230d0d1a'/%3E%3Ctext x='96' y='130' font-size='110' text-anchor='middle' fill='%234488FF'%3E◈%3C/text%3E%3C/svg%3E%22,%22sizes%22:%22192x192%22,%22type%22:%22image/svg+xml%22}]
  }" />

  <!-- Apple Touch Icon (inline SVG → data URI) -->
  <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'><rect width='180' height='180' rx='40' fill='%230d0d1a'/><text x='90' y='125' font-size='105' text-anchor='middle' fill='%234488FF'>◈</text></svg>" />

  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap" />

  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --bg: #0d0d1a;
      --bg2: #12122a;
      --bg3: #1a1a2e;
      --border: #1e1e3a;
      --text: #e0e0ff;
      --muted: #888;
      --dim: #444;
      --blue: #4488FF;
      --green: #4CAF50;
      --red: #FF4444;
      --orange: #FF8C00;
      --safe-top: env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
    }
    html, body { height: 100%; background: var(--bg); color: var(--text); font-family: 'Noto Sans JP', 'Hiragino Sans', sans-serif; overscroll-behavior: none; }
    #app { display: flex; flex-direction: column; height: 100%; }
    button { font-family: inherit; cursor: pointer; }
    input, textarea { font-family: inherit; }
    ::-webkit-scrollbar { display: none; }

    /* ── HEADER ── */
    #header {
      background: var(--bg);
      border-bottom: 1px solid var(--border);
      padding: calc(12px + var(--safe-top)) 16px 10px;
      display: flex; align-items: center; justify-content: space-between;
      position: sticky; top: 0; z-index: 50; flex-shrink: 0;
    }
    .logo-area { display: flex; align-items: center; gap: 8px; }
    .logo { font-size: 22px; color: var(--blue); }
    .app-name { font-size: 17px; font-weight: 700; letter-spacing: 2px; }
    .nav { display: flex; gap: 4px; }
    .nav-btn {
      padding: 5px 11px; border-radius: 8px; border: 1px solid var(--border);
      background: transparent; color: var(--muted); font-size: 12px; transition: all .15s;
    }
    .nav-btn.active { background: #4488FF22; border-color: var(--blue); color: var(--blue); }

    /* ── VIEWS ── */
    .view { flex: 1; overflow-y: auto; padding-bottom: calc(24px + var(--safe-bottom)); }

    /* DATE STRIP */
    .date-strip { display: flex; gap: 6px; padding: 14px 14px 6px; overflow-x: auto; scroll-snap-type: x mandatory; }
    .date-chip {
      display: flex; flex-direction: column; align-items: center; gap: 2px;
      padding: 8px 13px; border-radius: 12px; border: 1px solid var(--border);
      background: var(--bg); color: var(--muted); min-width: 50px;
      scroll-snap-align: center; flex-shrink: 0; transition: all .15s;
    }
    .date-chip.selected { background: #4488FF22; border-color: var(--blue); color: #fff; }
    .date-chip.is-today:not(.selected) { border-color: #ffffff33; color: #ddd; }
    .chip-dow { font-size: 10px; }
    .chip-num { font-size: 18px; font-weight: 700; }
    .chip-dot { width: 6px; height: 6px; border-radius: 50%; margin-top: 1px; }

    /* DAY HEADER */
    .day-header { display: flex; justify-content: space-between; align-items: center; padding: 10px 16px; flex-wrap: wrap; gap: 8px; }
    .day-title { font-size: 14px; font-weight: 600; color: #ccc; }
    .today-badge { display: inline-block; font-size: 9px; padding: 2px 7px; background: #4488FF22; border: 1px solid var(--blue); border-radius: 20px; color: var(--blue); margin-top: 4px; letter-spacing: 2px; }
    .add-btns { display: flex; gap: 7px; }
    .add-btn { padding: 7px 13px; border-radius: 8px; border: 1px solid var(--blue); background: #4488FF22; color: var(--blue); font-size: 13px; font-weight: 700; }
    .add-btn.span { border-color: var(--green); background: #4CAF5022; color: var(--green); }

    /* SECTION */
    .section { padding: 6px 14px; }
    .section-label { font-size: 11px; color: var(--muted); letter-spacing: 1px; margin-bottom: 8px; display: flex; align-items: center; gap: 8px; }
    .task-count { background: var(--bg3); padding: 1px 8px; border-radius: 10px; font-size: 10px; color: var(--muted); }
    .empty { color: var(--dim); font-size: 13px; padding: 20px 0; text-align: center; }

    /* TODO CARD */
    .todo-card { display: flex; align-items: flex-start; gap: 10px; padding: 11px 13px; border-radius: 10px; margin-bottom: 7px; border-left: 4px solid; transition: opacity .2s; }
    .todo-card.done { opacity: .45; border-left-color: #333 !important; background: var(--bg3) !important; }
    .check-btn { background: none; border: none; font-size: 20px; flex-shrink: 0; margin-top: 1px; line-height: 1; }
    .todo-info { flex: 1; min-width: 0; }
    .todo-top { display: flex; align-items: center; gap: 7px; flex-wrap: wrap; }
    .todo-title { font-size: 15px; font-weight: 500; word-break: break-word; }
    .todo-card.done .todo-title { text-decoration: line-through; color: var(--muted); }
    .pri-badge { font-size: 10px; padding: 2px 7px; border-radius: 10px; font-weight: 700; white-space: nowrap; }
    .todo-note { font-size: 12px; color: var(--muted); margin-top: 3px; word-break: break-word; }
    .carried-badge { font-size: 11px; color: var(--orange); margin-top: 3px; }

    /* SPAN CARD */
    .span-card { display: flex; align-items: center; gap: 10px; padding: 11px 13px; border-radius: 10px; background: var(--bg3); margin-bottom: 7px; border-left: 4px solid; }
    .span-info { flex: 1; display: flex; flex-direction: column; gap: 2px; }
    .span-title { font-size: 14px; font-weight: 700; }
    .span-date { font-size: 11px; color: var(--muted); }
    .span-note { font-size: 12px; color: var(--muted); }

    /* CARD ACTIONS */
    .card-actions { display: flex; gap: 4px; flex-shrink: 0; }
    .edit-btn { padding: 3px 9px; border-radius: 6px; border: 1px solid #333; background: transparent; color: var(--muted); font-size: 11px; }
    .del-btn { padding: 3px 8px; border-radius: 6px; border: 1px solid #FF444433; background: transparent; color: var(--red); font-size: 11px; }

    /* CALENDAR */
    .cal-header { display: flex; align-items: center; justify-content: space-between; padding: 14px 16px 10px; }
    .cal-title { font-size: 17px; font-weight: 700; }
    .cal-nav { background: var(--bg3); border: none; color: #fff; font-size: 22px; border-radius: 8px; padding: 3px 14px; }
    .cal-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 2px; padding: 0 14px; }
    .cal-dow { text-align: center; font-size: 10px; color: #555; padding: 2px 0 6px; font-weight: 700; }
    .cal-cell {
      min-height: 58px; border-radius: 8px; display: flex; flex-direction: column; align-items: center;
      padding: 5px 2px; background: transparent; border: 1px solid transparent; transition: all .1s;
    }
    .cal-cell.has-date { cursor: pointer; }
    .cal-cell.selected { background: #4488FF22; border-color: var(--blue); }
    .cal-cell.is-today:not(.selected) { border-color: #ffffff22; }
    .cal-d { font-size: 13px; font-weight: 700; color: #bbb; }
    .cal-cell.is-today .cal-d { color: var(--blue); }
    .cal-cell.selected .cal-d { color: #fff; }
    .cal-dots { display: flex; gap: 2px; margin-top: 2px; }
    .cal-dot { width: 5px; height: 5px; border-radius: 50%; }
    .cal-cnt { font-size: 9px; color: var(--muted); margin-top: 1px; }

    /* SETTINGS */
    .settings-wrap { padding: 18px 16px; }
    .settings-card { background: var(--bg3); border-radius: 14px; padding: 20px; border: 1px solid var(--border); margin-bottom: 14px; }
    .settings-title { font-size: 16px; font-weight: 700; margin-bottom: 16px; }
    .settings-label { font-size: 12px; color: #aaa; margin-bottom: 10px; }
    .workday-grid { display: flex; gap: 7px; flex-wrap: wrap; }
    .wd-btn { width: 42px; height: 42px; border-radius: 10px; font-size: 13px; font-weight: 700; transition: all .15s; }
    .settings-hint { font-size: 11px; color: #555; margin-top: 10px; line-height: 1.7; }

    /* INSTALL HINT */
    .install-hint { background: #4488FF11; border: 1px solid #4488FF44; border-radius: 12px; padding: 14px 16px; font-size: 12px; color: #aaa; line-height: 1.8; }
    .install-hint strong { color: var(--blue); }

    /* MODAL */
    .overlay { position: fixed; inset: 0; background: #000000bb; display: flex; align-items: flex-end; justify-content: center; z-index: 200; }
    .modal {
      background: var(--bg2); border: 1px solid var(--border); border-radius: 20px 20px 0 0;
      padding: 24px 20px calc(20px + var(--safe-bottom)); width: 100%; max-height: 90vh; overflow-y: auto;
    }
    .modal-title { font-size: 17px; font-weight: 700; margin-bottom: 18px; }
    .modal-handle { width: 36px; height: 4px; background: #333; border-radius: 4px; margin: 0 auto 18px; }
    label.lbl { display: block; font-size: 11px; color: var(--muted); margin-bottom: 5px; letter-spacing: .5px; }
    .inp {
      width: 100%; padding: 10px 13px; border-radius: 9px; border: 1px solid var(--border);
      background: var(--bg); color: var(--text); font-size: 15px; margin-bottom: 14px; outline: none;
    }
    .inp:focus { border-color: var(--blue); }
    .pri-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 7px; margin-bottom: 14px; }
    .pri-btn { padding: 9px 6px; border-radius: 8px; font-size: 13px; font-weight: 700; transition: all .15s; }
    .color-row { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 14px; }
    .color-swatch { width: 32px; height: 32px; border-radius: 50%; border: 3px solid transparent; cursor: pointer; }
    .modal-actions { display: flex; gap: 9px; justify-content: flex-end; margin-top: 6px; }
    .cancel-btn { padding: 10px 18px; border-radius: 9px; border: 1px solid #333; background: transparent; color: var(--muted); font-size: 14px; }
    .save-btn { padding: 10px 24px; border-radius: 9px; border: none; background: var(--blue); color: #fff; font-size: 14px; font-weight: 700; }
    .save-btn:disabled { opacity: .4; cursor: not-allowed; }
  </style>
</head>
<body>
<div id="app"></div>

<script>
// ─── UTILS ───────────────────────────────────────────────
const toKey = d => {
  const y = d.getFullYear(), m = String(d.getMonth()+1).padStart(2,'0'), day = String(d.getDate()).padStart(2,'0');
  return `${y}-${m}-${day}`;
};
const parseKey = k => { const [y,m,d] = k.split('-').map(Number); return new Date(y,m-1,d); };
const addDays = (d,n) => { const r = new Date(d); r.setDate(r.getDate()+n); return r; };
const todayD = () => new Date();
let _id = Date.now();
const uid = () => String(++_id);

const PRIORITY = {
  urgent: { label:'🔴 緊急', color:'#FF4444', bg:'#FF444422' },
  high:   { label:'🟠 高',   color:'#FF8C00', bg:'#FF8C0022' },
  normal: { label:'🔵 通常', color:'#4488FF', bg:'#4488FF22' },
  low:    { label:'⚪ 低',   color:'#888',    bg:'#88888822' },
};
const COLORS = ['#4488FF','#FF4444','#FF8C00','#4CAF50','#9C27B0','#00BCD4','#FF69B4'];
const MONTHS = ['1月','2月','3月','4月','5月','6月','7月','8月','9月','10月','11月','12月'];
const DOWS = ['日','月','火','水','木','金','土'];
const DOWFULL = ['日曜日','月曜日','火曜日','水曜日','木曜日','金曜日','土曜日'];

// ─── STORAGE (3重フォールバック: localStorage → sessionStorage → メモリ) ──
const SK = 'schedule_pwa_v1';
let _memStore = null; // メモリフォールバック

const getStorage = () => {
  // localStorage テスト
  try { localStorage.setItem('_t','1'); localStorage.removeItem('_t'); return localStorage; } catch(_){}
  // sessionStorage テスト
  try { sessionStorage.setItem('_t','1'); sessionStorage.removeItem('_t'); return sessionStorage; } catch(_){}
  return null;
};

const load = () => {
  // メモリにキャッシュがあればそれを使う
  if(_memStore) return JSON.parse(JSON.stringify(_memStore));
  try {
    const st = getStorage();
    if(st){ const r=st.getItem(SK); if(r){ _memStore=JSON.parse(r); return JSON.parse(r); } }
  } catch(_){}
  const def = {todos:[],spans:[],workDays:[1,2,3,4,5]};
  _memStore = def;
  return def;
};

const save = s => {
  // 常にメモリに保存（最優先）
  _memStore = JSON.parse(JSON.stringify(s));
  // ストレージにも保存を試みる
  try {
    const st = getStorage();
    if(st){ st.setItem(SK, JSON.stringify(s)); }
  } catch(e){
    console.warn('Storage save failed, using memory only:', e);
  }
};

// ─── CARRYOVER ───────────────────────────────────────────
const nextWorkDay = (from, wds) => {
  let d = addDays(from,1);
  for(let i=0;i<14;i++){ if(wds.includes(d.getDay())) return d; d = addDays(d,1); }
  return addDays(from,1);
};
const applyCarryover = (todos, wds) => {
  const tk = toKey(todayD());
  return todos.map(t => {
    if(t.done || t.type!=='todo') return t;
    if(t.date < tk){
      const next = nextWorkDay(parseKey(t.date), wds);
      return {...t, date:toKey(next), carriedFrom: t.carriedFrom||t.date};
    }
    return t;
  });
};

// ─── STATE ───────────────────────────────────────────────
const raw = load();
let STATE = {...raw, todos: applyCarryover(raw.todos, raw.workDays)};
let VIEW = 'day';
let SELECTED = toKey(todayD());
let CAL_YEAR = todayD().getFullYear();
let CAL_MONTH = todayD().getMonth();
let MODAL = null;   // null | 'todo' | 'span'
let EDIT_ITEM = null;

const persist = () => { save(STATE); };
const setState = updater => {
  STATE = updater(STATE);
  STATE = {...STATE, todos: applyCarryover(STATE.todos, STATE.workDays)};
  persist();
  render();
};

// ─── HELPERS ─────────────────────────────────────────────
const todosFor = dk => STATE.todos.filter(t => t.type==='todo' && t.date===dk);
const spansFor = dk => STATE.spans.filter(s => s.start<=dk && s.end>=dk);
const hasTasks = dk => todosFor(dk).length>0 || spansFor(dk).length>0;
const hasUrgent = dk => todosFor(dk).some(t=>t.priority==='urgent'&&!t.done);

const sortedTodos = dk => [...todosFor(dk)].sort((a,b) => {
  const p={urgent:0,high:1,normal:2,low:3};
  return (p[a.priority]??2)-(p[b.priority]??2);
});

// ─── ACTIONS ─────────────────────────────────────────────
const toggleDone = id => setState(s => ({...s, todos: s.todos.map(t=>t.id===id?{...t,done:!t.done}:t)}));
const deleteTodo = id => setState(s => ({...s, todos: s.todos.filter(t=>t.id!==id)}));
const deleteSpan = id => setState(s => ({...s, spans: s.spans.filter(sp=>sp.id!==id)}));
const saveTodo = item => {
  setState(s => {
    const ex = s.todos.find(t=>t.id===item.id);
    if(ex) return {...s, todos: s.todos.map(t=>t.id===item.id?item:t)};
    return {...s, todos:[...s.todos,{...item,type:'todo'}]};
  });
  closeModal();
};
const saveSpan = item => {
  setState(s => {
    const ex = s.spans.find(sp=>sp.id===item.id);
    if(ex) return {...s, spans: s.spans.map(sp=>sp.id===item.id?item:sp)};
    return {...s, spans:[...s.spans,item]};
  });
  closeModal();
};
const openTodoModal = (date) => {
  EDIT_ITEM = {id:uid(),type:'todo',date,priority:'normal',done:false,title:'',note:''};
  MODAL='todo'; render();
};
const openSpanModal = (date) => {
  EDIT_ITEM = {id:uid(),start:date,end:date,color:'#4488FF',title:'',note:''};
  MODAL='span'; render();
};
const editTodo = item => { EDIT_ITEM={...item}; MODAL='todo'; render(); };
const editSpan = item => { EDIT_ITEM={...item}; MODAL='span'; render(); };
const closeModal = () => { MODAL=null; EDIT_ITEM=null; render(); };

// ─── DOM HELPERS ──────────────────────────────────────────
const el = (tag, cls, html='') => {
  const e = document.createElement(tag);
  if(cls) e.className = cls;
  if(html) e.innerHTML = html;
  return e;
};
const btn = (cls, text, onClick) => {
  const b = el('button', cls, text);
  b.onclick = onClick;
  return b;
};

// ─── RENDER FUNCTIONS ────────────────────────────────────
function renderHeader() {
  const h = el('div','','');
  h.id = 'header';
  const left = el('div','logo-area');
  left.innerHTML = '<span class="logo">◈</span><span class="app-name">スケジュール</span>';
  const nav = el('div','nav');
  [['day','デイリー'],['month','カレンダー'],['settings','設定']].forEach(([v,label])=>{
    const b = btn(`nav-btn${VIEW===v?' active':''}`, label, ()=>{ VIEW=v; render(); });
    nav.appendChild(b);
  });
  h.appendChild(left); h.appendChild(nav);
  return h;
}

function renderDayView() {
  const wrap = el('div','view');
  const todayKey = toKey(todayD());

  // Date strip
  const strip = el('div','date-strip');
  for(let off=-3;off<=3;off++){
    const d = addDays(todayD(),off);
    const k = toKey(d);
    const isSel = k===SELECTED, isToday = k===todayKey;
    let cls = 'date-chip';
    if(isSel) cls+=' selected';
    else if(isToday) cls+=' is-today';
    const chip = el('div',cls);
    chip.innerHTML = `<span class="chip-dow">${DOWS[d.getDay()]}</span><span class="chip-num">${d.getDate()}</span>`;
    if(hasTasks(k)){
      const dot = el('span','chip-dot');
      dot.style.background = hasUrgent(k)?'#FF4444':'#4488FF';
      chip.appendChild(dot);
    }
    chip.onclick = ()=>{ SELECTED=k; render(); };
    strip.appendChild(chip);
  }
  wrap.appendChild(strip);

  // Day header
  const sd = parseKey(SELECTED);
  const dh = el('div','day-header');
  const dtitle = el('div','');
  dtitle.innerHTML = `<div class="day-title">${sd.getFullYear()}年 ${MONTHS[sd.getMonth()]} ${sd.getDate()}日 ${DOWFULL[sd.getDay()]}</div>`;
  if(SELECTED===todayKey) dtitle.innerHTML += `<span class="today-badge">TODAY</span>`;
  const addBtns = el('div','add-btns');
  addBtns.appendChild(btn('add-btn','＋ タスク', ()=>openTodoModal(SELECTED)));
  addBtns.appendChild(btn('add-btn span','＋ 期間', ()=>openSpanModal(SELECTED)));
  dh.appendChild(dtitle); dh.appendChild(addBtns);
  wrap.appendChild(dh);

  // Span tasks
  const spans = spansFor(SELECTED);
  if(spans.length){
    const sec = el('div','section');
    sec.appendChild(Object.assign(el('div','section-label'),''));
    sec.firstChild.textContent = '📅 期間タスク';
    spans.forEach(s=>{
      const card = el('div','span-card');
      card.style.borderLeftColor = s.color;
      const info = el('div','span-info');
      info.innerHTML = `<span class="span-title">${s.title}</span><span class="span-date">${s.start} 〜 ${s.end}</span>${s.note?`<span class="span-note">${s.note}</span>`:''}`;
      const acts = el('div','card-actions');
      acts.appendChild(btn('edit-btn','編集',()=>editSpan(s)));
      acts.appendChild(btn('del-btn','✕',()=>deleteSpan(s.id)));
      card.appendChild(info); card.appendChild(acts);
      sec.appendChild(card);
    });
    wrap.appendChild(sec);
  }

  // Todos
  const todos = sortedTodos(SELECTED);
  const allTodos = todosFor(SELECTED);
  const doneCnt = allTodos.filter(t=>t.done).length;
  const sec = el('div','section');
  const sl = el('div','section-label');
  sl.innerHTML = `✅ タスク <span class="task-count">${doneCnt}/${allTodos.length}</span>`;
  sec.appendChild(sl);
  if(!todos.length) sec.appendChild(Object.assign(el('div','empty'),''));
  else {
    const emp = sec.querySelector('.empty');
    if(emp) emp.textContent = 'この日のタスクはありません';
    else {
      const e2 = el('div','empty'); e2.textContent='この日のタスクはありません'; // will not show
    }
  }
  if(!todos.length){ const e=el('div','empty'); e.textContent='この日のタスクはありません'; sec.appendChild(e); }
  todos.forEach(t=>{
    const p = PRIORITY[t.priority]||PRIORITY.normal;
    const card = el('div',`todo-card${t.done?' done':''}`);
    card.style.borderLeftColor = t.done?'#333':p.color;
    card.style.background = t.done?'var(--bg3)':p.bg;
    const cb = btn('check-btn', t.done?'✓':'○', ()=>toggleDone(t.id));
    cb.style.color = t.done?'#4CAF50':'#555';
    const info = el('div','todo-info');
    const top = el('div','todo-top');
    const title = el('span','todo-title',t.title);
    const badge = el('span','pri-badge',p.label);
    badge.style.background = p.color+'33'; badge.style.color = p.color;
    top.appendChild(title); top.appendChild(badge);
    info.appendChild(top);
    if(t.note){ const n=el('div','todo-note',t.note); info.appendChild(n); }
    if(t.carriedFrom){ const c=el('div','carried-badge',`↩ ${t.carriedFrom} から繰り越し`); info.appendChild(c); }
    const acts = el('div','card-actions');
    acts.appendChild(btn('edit-btn','編集',()=>editTodo(t)));
    acts.appendChild(btn('del-btn','✕',()=>deleteTodo(t.id)));
    card.appendChild(cb); card.appendChild(info); card.appendChild(acts);
    sec.appendChild(card);
  });
  wrap.appendChild(sec);
  return wrap;
}

function renderMonthView() {
  const wrap = el('div','view');
  const todayKey = toKey(todayD());

  // Cal header
  const ch = el('div','cal-header');
  const prev = btn('cal-nav','‹', ()=>{ if(CAL_MONTH===0){CAL_MONTH=11;CAL_YEAR--;}else CAL_MONTH--; render(); });
  const next = btn('cal-nav','›', ()=>{ if(CAL_MONTH===11){CAL_MONTH=0;CAL_YEAR++;}else CAL_MONTH++; render(); });
  const title = el('span','cal-title',`${CAL_YEAR}年 ${CAL_MONTH+1}月`);
  ch.appendChild(prev); ch.appendChild(title); ch.appendChild(next);
  wrap.appendChild(ch);

  // Grid
  const grid = el('div','cal-grid');
  DOWS.forEach(d=>{ const dw=el('div','cal-dow',d); grid.appendChild(dw); });
  const first = new Date(CAL_YEAR,CAL_MONTH,1).getDay();
  const total = new Date(CAL_YEAR,CAL_MONTH+1,0).getDate();
  for(let i=0;i<first;i++){ grid.appendChild(el('div','cal-cell')); }
  for(let d=1;d<=total;d++){
    const k = toKey(new Date(CAL_YEAR,CAL_MONTH,d));
    const isSel=k===SELECTED, isToday=k===todayKey;
    let cls='cal-cell has-date';
    if(isSel) cls+=' selected';
    else if(isToday) cls+=' is-today';
    const cell = el('div',cls);
    cell.innerHTML=`<span class="cal-d">${d}</span>`;
    const dots = el('div','cal-dots');
    const tdos = todosFor(k), sps = spansFor(k);
    const urg = tdos.some(t=>t.priority==='urgent'&&!t.done);
    const inc = tdos.some(t=>!t.done);
    if(urg){ const dot=el('span','cal-dot'); dot.style.background='#FF4444'; dots.appendChild(dot); }
    else if(inc){ const dot=el('span','cal-dot'); dot.style.background='#4488FF'; dots.appendChild(dot); }
    if(sps.length){ const dot=el('span','cal-dot'); dot.style.background=sps[0].color; dots.appendChild(dot); }
    cell.appendChild(dots);
    const inc2 = tdos.filter(t=>!t.done).length;
    if(tdos.length){ const cnt=el('div','cal-cnt',inc2>0?`${inc2}件`:'✓'); cell.appendChild(cnt); }
    cell.onclick=()=>{ SELECTED=k; VIEW='day'; render(); };
    grid.appendChild(cell);
  }
  wrap.appendChild(grid);

  // Span list
  const sec = el('div','section');
  sec.style.marginTop='16px';
  const sl = el('div','section-label','📅 期間タスク一覧');
  sec.appendChild(sl);
  if(!STATE.spans.length){ const e=el('div','empty'); e.textContent='期間タスクはありません'; sec.appendChild(e); }
  STATE.spans.forEach(s=>{
    const card = el('div','span-card');
    card.style.borderLeftColor=s.color;
    const info=el('div','span-info');
    info.innerHTML=`<span class="span-title">${s.title}</span><span class="span-date">${s.start} 〜 ${s.end}</span>`;
    const acts=el('div','card-actions');
    acts.appendChild(btn('edit-btn','編集',()=>editSpan(s)));
    acts.appendChild(btn('del-btn','✕',()=>deleteSpan(s.id)));
    card.appendChild(info); card.appendChild(acts);
    sec.appendChild(card);
  });
  // Add span button
  const addSpanBtn = btn('add-btn span', '＋ 期間タスクを追加', ()=>openSpanModal(SELECTED));
  addSpanBtn.style.margin='8px 0 0';
  sec.appendChild(addSpanBtn);
  wrap.appendChild(sec);
  return wrap;
}

function renderSettingsView() {
  const wrap = el('div','view');
  const sw = el('div','settings-wrap');

  // Workdays
  const card = el('div','settings-card');
  card.innerHTML='<div class="settings-title">⚙ 設定</div><div class="settings-label">稼働曜日（未完了タスクの繰り越し先）</div>';
  const wg = el('div','workday-grid');
  DOWS.forEach((d,i)=>{
    const active = STATE.workDays.includes(i);
    const b = btn('wd-btn',d, ()=>{
      setState(s=>({...s, workDays: s.workDays.includes(i)?s.workDays.filter(x=>x!==i):[...s.workDays,i]}));
    });
    b.style.background = active?'#4488FF':'var(--bg2)';
    b.style.color = active?'#fff':'#555';
    b.style.border = active?'1px solid #4488FF':'1px solid var(--border)';
    wg.appendChild(b);
  });
  card.appendChild(wg);
  const hint = el('div','settings-hint','オフの日に未完了タスクが残った場合、次の稼働日に自動繰り越しします。');
  card.appendChild(hint);
  sw.appendChild(card);

  // Storage status card
  const stCard = el('div','settings-card');
  const stType = (() => {
    try { localStorage.setItem('_t','1'); localStorage.removeItem('_t'); return 'localStorage ✅'; } catch(_){}
    try { sessionStorage.setItem('_t','1'); sessionStorage.removeItem('_t'); return 'sessionStorage ⚠️（アプリ再起動で消える可能性あり）'; } catch(_){}
    return 'メモリのみ ❌（アプリを閉じると消える）';
  })();
  const todoCount = STATE.todos.length;
  const spanCount = STATE.spans.length;
  stCard.innerHTML = `
    <div class="settings-title">💾 データ保存状態</div>
    <div class="settings-label">ストレージ: <strong style="color:#e0e0ff">${stType}</strong></div>
    <div class="settings-label">保存中のタスク: ${todoCount}件 ／ 期間タスク: ${spanCount}件</div>
  `;
  // Export button
  const expBtn = btn('add-btn', '📤 データをエクスポート（バックアップ）', () => {
    const json = JSON.stringify(STATE, null, 2);
    const blob = new Blob([json], {type:'application/json'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = `schedule_backup_${toKey(todayD())}.json`; a.click();
    URL.revokeObjectURL(url);
  });
  expBtn.style.width = '100%'; expBtn.style.marginBottom = '8px';
  stCard.appendChild(expBtn);
  // Import button
  const impLabel = document.createElement('label');
  impLabel.style.cssText = 'display:block;width:100%;';
  const impBtn = el('div','add-btn');
  impBtn.style.cssText = 'width:100%;text-align:center;cursor:pointer;padding:7px 13px;border-radius:8px;border:1px solid #4488FF;background:#4488FF22;color:#4488FF;font-size:13px;font-weight:700;';
  impBtn.textContent = '📥 データをインポート（復元）';
  const fileInp = document.createElement('input');
  fileInp.type='file'; fileInp.accept='.json'; fileInp.style.display='none';
  fileInp.onchange = e => {
    const f = e.target.files[0]; if(!f) return;
    const reader = new FileReader();
    reader.onload = ev => {
      try {
        const data = JSON.parse(ev.target.result);
        if(data.todos !== undefined){
          setState(() => data);
          alert('インポート完了しました！');
        } else { alert('ファイル形式が正しくありません'); }
      } catch(_){ alert('読み込みに失敗しました'); }
    };
    reader.readAsText(f);
  };
  impLabel.appendChild(impBtn); impLabel.appendChild(fileInp);
  stCard.appendChild(impLabel);
  sw.appendChild(stCard);

  // Install guide
  const install = el('div','settings-card');
  install.innerHTML = `
    <div class="settings-title">📱 ホーム画面への追加方法</div>
    <div class="install-hint">
      <strong>iPhone (Safari)</strong><br>
      ① Safariでこのページを開く<br>
      ② 下部の「共有」ボタン（□↑）をタップ<br>
      ③「ホーム画面に追加」を選択<br><br>
      <strong>Android (Chrome)</strong><br>
      ① Chromeでこのページを開く<br>
      ② 右上のメニュー（⋮）をタップ<br>
      ③「ホーム画面に追加」を選択<br><br>
      ⚠️ <strong>iOSの注意：</strong>必ずSafariで開いてください。<br>
      ChromeやLINEブラウザからは追加できません。
    </div>
  `;
  sw.appendChild(install);
  wrap.appendChild(sw);
  return wrap;
}

function renderModal() {
  if(!MODAL||!EDIT_ITEM) return null;
  const overlay = el('div','overlay');
  overlay.onclick = e=>{ if(e.target===overlay) closeModal(); };
  const modal = el('div','modal');
  modal.innerHTML = '<div class="modal-handle"></div>';

  if(MODAL==='todo'){
    modal.innerHTML += `<div class="modal-title">タスク${EDIT_ITEM.carriedFrom?'編集':'追加'}</div>`;

    // Title
    modal.innerHTML += `<label class="lbl">タイトル</label>`;
    const titleInp = el('input','inp'); titleInp.placeholder='タスク名を入力...'; titleInp.value=EDIT_ITEM.title;
    titleInp.oninput = e=>{ EDIT_ITEM.title=e.target.value; };
    modal.appendChild(titleInp);

    // Date
    modal.innerHTML += `<label class="lbl">日付</label>`;
    const dateInp = el('input','inp'); dateInp.type='date'; dateInp.value=EDIT_ITEM.date;
    dateInp.oninput = e=>{ EDIT_ITEM.date=e.target.value; };
    modal.appendChild(dateInp);

    // Priority
    modal.innerHTML += `<label class="lbl">優先度</label>`;
    const pg = el('div','pri-grid');
    Object.entries(PRIORITY).forEach(([k,v])=>{
      const b = btn('pri-btn',v.label, ()=>{
        EDIT_ITEM.priority=k;
        modal.querySelectorAll('.pri-btn').forEach(pb=>{
          const pk=pb.dataset.pkey;
          const pv=PRIORITY[pk];
          pb.style.background=EDIT_ITEM.priority===pk?pv.bg:'transparent';
          pb.style.border=`1px solid ${EDIT_ITEM.priority===pk?pv.color:'#333'}`;
          pb.style.color=EDIT_ITEM.priority===pk?pv.color:'#666';
        });
      });
      b.dataset.pkey=k;
      b.style.background=EDIT_ITEM.priority===k?v.bg:'transparent';
      b.style.border=`1px solid ${EDIT_ITEM.priority===k?v.color:'#333'}`;
      b.style.color=EDIT_ITEM.priority===k?v.color:'#666';
      pg.appendChild(b);
    });
    modal.appendChild(pg);

    // Note
    modal.innerHTML += `<label class="lbl">メモ</label>`;
    const note = el('textarea','inp'); note.style.height='70px'; note.style.resize='vertical';
    note.placeholder='メモ（任意）'; note.value=EDIT_ITEM.note||'';
    note.oninput=e=>{EDIT_ITEM.note=e.target.value;};
    modal.appendChild(note);

  } else {
    // SPAN
    modal.innerHTML += `<div class="modal-title">期間タスク</div>`;
    modal.innerHTML += `<label class="lbl">タイトル</label>`;
    const titleInp=el('input','inp'); titleInp.placeholder='工事名・プロジェクト名など...'; titleInp.value=EDIT_ITEM.title;
    titleInp.oninput=e=>{EDIT_ITEM.title=e.target.value;};
    modal.appendChild(titleInp);

    modal.innerHTML+=`<label class="lbl">開始日</label>`;
    const si=el('input','inp'); si.type='date'; si.value=EDIT_ITEM.start;
    si.oninput=e=>{EDIT_ITEM.start=e.target.value;};
    modal.appendChild(si);

    modal.innerHTML+=`<label class="lbl">終了日</label>`;
    const ei=el('input','inp'); ei.type='date'; ei.value=EDIT_ITEM.end;
    ei.oninput=e=>{EDIT_ITEM.end=e.target.value;};
    modal.appendChild(ei);

    modal.innerHTML+=`<label class="lbl">カラー</label>`;
    const cr=el('div','color-row');
    COLORS.forEach(c=>{
      const sw=el('button','color-swatch');
      sw.style.background=c;
      sw.style.borderColor=EDIT_ITEM.color===c?'#fff':'transparent';
      sw.onclick=()=>{ EDIT_ITEM.color=c; cr.querySelectorAll('.color-swatch').forEach((s,i)=>s.style.borderColor=COLORS[i]===c?'#fff':'transparent'); };
      cr.appendChild(sw);
    });
    modal.appendChild(cr);

    modal.innerHTML+=`<label class="lbl">メモ</label>`;
    const note=el('textarea','inp'); note.style.height='70px'; note.placeholder='備考（任意）'; note.value=EDIT_ITEM.note||'';
    note.oninput=e=>{EDIT_ITEM.note=e.target.value;};
    modal.appendChild(note);
  }

  // Actions
  const acts=el('div','modal-actions');
  acts.appendChild(btn('cancel-btn','キャンセル',closeModal));
  const saveB=btn('save-btn','保存',()=>{
    if(!EDIT_ITEM.title.trim()) return;
    MODAL==='todo'?saveTodo(EDIT_ITEM):saveSpan(EDIT_ITEM);
  });
  acts.appendChild(saveB);
  modal.appendChild(acts);

  // Auto-focus title after render
  setTimeout(()=>{ const inp=modal.querySelector('input.inp'); if(inp) inp.focus(); },100);

  overlay.appendChild(modal);
  return overlay;
}

// ─── MAIN RENDER ─────────────────────────────────────────
function render() {
  const app = document.getElementById('app');
  app.innerHTML='';
  app.appendChild(renderHeader());

  if(VIEW==='day') app.appendChild(renderDayView());
  else if(VIEW==='month') app.appendChild(renderMonthView());
  else app.appendChild(renderSettingsView());

  const modal = renderModal();
  if(modal) app.appendChild(modal);
}

render();

// ─── 保存テスト（起動時に確認） ───────────────────────────
(function checkStorageOnBoot(){
  try {
    const testKey = '_boot_test';
    const st = getStorage();
    if(st){
      st.setItem(testKey, 'ok');
      const v = st.getItem(testKey);
      st.removeItem(testKey);
      if(v !== 'ok') console.warn('Storage read/write mismatch');
    } else {
      console.warn('No storage available, using memory only');
    }
  } catch(e){ console.warn('Storage check error:', e); }
})();
</script>
</body>
</html>
