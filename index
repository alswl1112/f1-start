<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>F1 반응속도 테스트</title>
<meta name="claude:search" content="F1 스타트 신호처럼 다섯 개의 빨간불이 한 줄로 차례로 켜졌다가 무작위 순간에 모두 꺼지면 최대한 빨리 클릭하거나 스페이스바를 누르는 반응속도 게임입니다. 학번과 이름을 넣고 시작하며, 5라운드 평균 기록을 재고 부정출발은 1초 페널티가 붙습니다. 모든 판이 순위표에 남고, 관리자 모드에서 기록을 지울 수 있습니다. 어두운 레이싱 화면에 가로형 신호등이 놓인 모습입니다.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Titillium+Web:wght@600;700;900&family=Noto+Sans+KR:wght@400;500;700;900&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#111317;--panel:#181b21;--line:#2a2e36;--ink:#f3f4f6;--mute:#9aa0aa;--red:#ff1e1e;--accent:#ffd23f}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 "Noto Sans KR",system-ui,sans-serif;overflow-x:clip}
h1,h2,.num{font-family:"Titillium Web","Noto Sans KR",sans-serif}
button{font:inherit;cursor:pointer}
button:focus-visible,input:focus-visible{outline:3px solid var(--accent);outline-offset:3px}
[hidden]{display:none!important}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<style>
header{max-width:1100px;margin:0 auto;padding:20px 16px 0;display:flex;align-items:center;gap:12px;flex-wrap:wrap}
header h1{margin:0;font-size:clamp(24px,4vw,34px);line-height:1.05;font-weight:900;flex:1}
.tools{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.tools button,.pill{min-height:44px;padding:0 14px;border-radius:999px;border:1px solid var(--line);background:var(--panel);color:var(--ink);font-weight:700;font-size:14px}
.tools button[aria-pressed=false]{color:var(--mute)}
.pill{display:inline-flex;align-items:center;gap:6px;color:var(--mute)}
.pill b{color:var(--ink)}
.pill.admin{border-color:var(--accent);color:var(--accent)}
</style>
<header>
  <h1>F1 반응속도 테스트</h1>
  <div class="tools">
    <span class="pill" id="who" hidden></span>
    <button id="sound" type="button" aria-pressed="true">소리 켜짐</button>
    <button id="logout" type="button" hidden>로그아웃</button>
  </div>
</header>

<style>
main{max-width:1100px;margin:0 auto;padding:16px}
#stage{position:relative;user-select:none;-webkit-user-select:none;touch-action:manipulation;cursor:pointer;background:radial-gradient(120% 90% at 50% 30%,#1d2027,#0b0c0f 70%);border-radius:16px;min-height:min(70vh,520px);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:26px;padding:40px 16px 56px;overflow:hidden;border:1px solid var(--line)}
#stage::after{content:"";position:absolute;left:0;right:0;bottom:0;height:16px;background:conic-gradient(#2b2e35 25%,#15171b 0 50%,#2b2e35 0 75%,#15171b 0) 0 0/16px 16px}
#stage.flash{animation:flash .35s ease-out}
@keyframes flash{from{box-shadow:inset 0 0 0 4px var(--accent)}to{box-shadow:inset 0 0 0 0 transparent}}
.pole{width:12px;height:30px;background:linear-gradient(90deg,#2a2d33,#4a4e57,#2a2d33);margin-bottom:-26px}
.light{display:flex;gap:clamp(8px,2vw,18px);padding:clamp(12px,2.4vw,20px) clamp(14px,3vw,26px);background:linear-gradient(#202227,#0d0e11);border-radius:22px;border:2px solid #34373e;box-shadow:0 20px 50px #000a,inset 0 2px 0 #ffffff10}
.cell{position:relative;width:clamp(44px,12vw,92px);aspect-ratio:1;border-radius:50%;background:#050505;padding:clamp(4px,.9vw,8px);box-shadow:inset 0 3px 8px #000}
.cell::before{content:"";position:absolute;left:-8%;right:-8%;top:-14%;height:52%;border-radius:50% 50% 8% 8%/90% 90% 8% 8%;background:linear-gradient(#26282e,#0f1013);z-index:2;box-shadow:0 4px 6px #0008}
.lamp{width:100%;height:100%;border-radius:50%;background:radial-gradient(circle at 40% 35%,#4a1414,#240707 60%,#140404);transition:background .06s,box-shadow .06s}
.cell.on .lamp{background:radial-gradient(circle at 40% 35%,#ffb0a0,#ff2a1a 35%,#c40000 75%,#7a0000);box-shadow:0 0 18px 4px #ff1e1ecc,0 0 60px 10px #ff1e1e55}
#msg{margin:0;font-size:clamp(20px,3.6vw,30px);font-weight:900;text-align:center;line-height:1.25}
#msg .num{font-size:1.9em;display:block}
#msg.bad{color:#ff6a5a}
#sub{margin:-14px 0 0;color:var(--mute);font-size:15px;text-align:center}
.dots{display:flex;gap:10px;flex-wrap:wrap;justify-content:center}
.dot{min-width:76px;padding:6px 10px;border-radius:10px;background:#ffffff0d;border:1px solid var(--line);text-align:center;font-size:13px;color:var(--mute)}
.dot b{display:block;font-family:"Titillium Web",sans-serif;font-size:18px;color:var(--ink)}
.dot.pen b{color:#ff6a5a}
.dot.cur{border-color:var(--accent)}
#login{display:grid;gap:12px;width:min(380px,100%);cursor:default}
#login h2{margin:0 0 4px;text-align:center;font-size:clamp(22px,3.6vw,28px);font-weight:900}
#login label{display:grid;gap:4px;font-size:14px;color:var(--mute);font-weight:700}
#login input{min-height:52px;padding:0 16px;border-radius:12px;border:2px solid var(--line);background:#0b0c0f;color:var(--ink);font:700 18px "Noto Sans KR",sans-serif}
#login input:focus{outline:none;border-color:var(--accent)}
.btn{min-height:52px;padding:0 22px;border-radius:12px;border:0;background:var(--red);color:#fff;font-weight:900;font-size:17px}
.btn.ghost{background:transparent;border:2px solid var(--line);color:var(--ink)}
#loginErr{margin:0;min-height:1.4em;color:#ff6a5a;font-size:14px;text-align:center}
#endBtns{display:flex;gap:10px;flex-wrap:wrap;justify-content:center}
</style>
<main id="gameArea">
  <section id="stage" tabindex="0" aria-label="게임 화면. 누르거나 스페이스바로 반응">
    <div class="pole" aria-hidden="true"></div>
    <div class="light" aria-hidden="true">
      <div class="cell"><div class="lamp"></div></div>
      <div class="cell"><div class="lamp"></div></div>
      <div class="cell"><div class="lamp"></div></div>
      <div class="cell"><div class="lamp"></div></div>
      <div class="cell"><div class="lamp"></div></div>
    </div>
    <form id="login" autocomplete="off" novalidate>
      <h2>드라이버 로그인</h2>
      <label>학번<input id="sid" inputmode="numeric" maxlength="5" placeholder="예: 30201"></label>
      <label id="nameWrap">이름<input id="nm" maxlength="12" placeholder="예: 강인성" enterkeyhint="go"></label>
      <button class="btn" type="submit">입장</button>
      <p id="loginErr" aria-live="polite"></p>
    </form>
    <p id="msg" aria-live="polite" hidden></p>
    <p id="sub" hidden></p>
    <div class="dots" id="dots" hidden></div>
    <div id="endBtns" hidden>
      <button class="btn" id="again" type="button">다시 하기</button>
      <button class="btn ghost" id="relogin" type="button">다른 사람으로 하기</button>
    </div>
  </section>
</main>

<style>
#board{max-width:1100px;margin:0 auto;padding:8px 16px 48px;display:grid;grid-template-columns:minmax(0,1.4fr) minmax(0,1fr);gap:16px}
@media(max-width:760px){#board{grid-template-columns:minmax(0,1fr)}}
.card{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:20px}
.card h2{margin:0 0 4px;font-size:22px;line-height:1.1}
.card p.note{margin:0 0 14px;color:var(--mute);font-size:14px}
ol.rank{list-style:none;margin:0;padding:0}
.rank li{display:grid;grid-template-columns:36px minmax(0,1fr) auto;gap:10px;align-items:center;padding:10px 6px;border-top:1px solid var(--line)}
.rank li.me{background:#ffd23f14;border-radius:10px}
.rank .r{font-family:"Titillium Web",sans-serif;font-weight:900;font-size:18px;color:var(--mute);text-align:center}
.rank li:nth-child(1) .r{color:var(--accent)}
.rank .n{overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-weight:700}
.rank .n small{color:var(--mute);font-weight:500;margin-left:6px}
.rank .t{font-family:"Titillium Web",sans-serif;font-weight:700;font-size:18px}
.empty{color:var(--mute);font-size:14px;padding:12px 0}
.scale div{display:grid;grid-template-columns:96px minmax(0,1fr);gap:10px;align-items:center;margin:8px 0;font-size:14px}
.scale i{display:block;height:10px;border-radius:5px;background:var(--red)}
.mine{display:flex;gap:24px;flex-wrap:wrap;margin-bottom:16px}
.mine div{font-size:13px;color:var(--mute)}
.mine b{display:block;font-family:"Titillium Web",sans-serif;font-size:30px;color:var(--ink);line-height:1.1}
</style>
<section id="board">
  <div class="card">
    <h2>순위표</h2>
    <p class="note">모든 판의 5라운드 평균 기록 순이에요. 위에서 5등까지 보여요.</p>
    <ol class="rank" id="rank"></ol>
  </div>
  <div class="card">
    <h2 id="mineTitle">내 기록</h2>
    <div class="mine">
      <div>최고 평균<b id="myBest">–</b></div>
      <div>플레이<b id="myPlays">0</b></div>
    </div>
    <p class="note">기준표 (평균 반응속도)</p>
    <div class="scale">
      <div><span>F1 드라이버급</span><i style="width:40%"></i></div>
      <div><span>매우 빠름</span><i style="width:55%;opacity:.8"></i></div>
      <div><span>빠름</span><i style="width:70%;opacity:.6"></i></div>
      <div><span>평균</span><i style="width:85%;opacity:.45"></i></div>
    </div>
    <p class="note">200ms 미만 · 200–250 · 250–300 · 300ms 이상. 부정출발한 라운드는 1초(1.000)로 기록돼요.</p>
  </div>
</section>

<style>
#admin{max-width:1100px;margin:0 auto;padding:16px 16px 48px}
#admin .card{border-color:var(--accent)}
.atop{display:flex;gap:10px;flex-wrap:wrap;align-items:center;margin-bottom:14px}
.atop h2{flex:1;margin:0}
.atop input{min-height:44px;padding:0 14px;border-radius:10px;border:1px solid var(--line);background:#0b0c0f;color:var(--ink);font-size:16px;width:220px}
.sbtn{min-height:44px;padding:0 14px;border-radius:10px;border:1px solid var(--line);background:#0b0c0f;color:var(--ink);font-weight:700;font-size:14px}
.sbtn.danger{border-color:#ff6a5a;color:#ff6a5a}
.sbtn.armed{background:#ff1e1e;border-color:#ff1e1e;color:#fff}
.stats{display:flex;gap:24px;flex-wrap:wrap;margin-bottom:12px;color:var(--mute);font-size:14px}
.stats b{color:var(--ink);font-family:"Titillium Web",sans-serif;font-size:22px;margin-left:4px}
.scroll{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:15px}
th,td{padding:10px 8px;border-top:1px solid var(--line);text-align:left;white-space:nowrap}
th{color:var(--mute);font-weight:700;font-size:13px;border-top:0}
td.num{font-family:"Titillium Web",sans-serif;font-weight:700;font-size:17px}
td .pen{color:#ff6a5a;font-size:13px}
td:last-child{text-align:right}
</style>
<section id="admin" hidden>
  <div class="card">
    <div class="atop">
      <h2>관리자 모드 · 전체 기록</h2>
      <input id="q" type="search" placeholder="학번이나 이름 검색" aria-label="학번이나 이름 검색">
      <button class="sbtn" id="csv" type="button">CSV 저장</button>
      <button class="sbtn danger" id="wipe" type="button">전체 삭제</button>
    </div>
    <div class="stats"><span>전체 판수<b id="sGames">0</b></span><span>참가 학생<b id="sStudents">0</b></span><span>1등 평균<b id="sTop">–</b></span></div>
    <div class="scroll">
      <table>
        <thead><tr><th>순위</th><th>학번</th><th>이름</th><th>평균</th><th>라운드 기록</th><th>일시</th><th></th></tr></thead>
        <tbody id="arows"></tbody>
      </table>
    </div>
    <p class="empty" id="aempty" hidden>기록이 없어요.</p>
  </div>
</section>

<script>
{
const ROUNDS=5, PENALTY=1000, ADMIN='1112', KEY='f1rt-records';
const $=id=>document.getElementById(id);
const stage=$('stage'),msg=$('msg'),sub=$('sub'),dots=$('dots'),cells=[...document.querySelectorAll('.cell')];
const form=$('login'),sidIn=$('sid'),nmIn=$('nm');
let state='login',results=[],timers=[],outAt=0,soundOn=true,ac=null,me=null,admin=false;

const fmt=ms=>(ms/1000).toFixed(3);
const grade=ms=>ms<200?'F1 드라이버급':ms<250?'매우 빠름':ms<300?'빠름':'평균';
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const pad=n=>String(n).padStart(2,'0');
const when=t=>{const d=new Date(t);return `${d.getMonth()+1}/${d.getDate()} ${pad(d.getHours())}:${pad(d.getMinutes())}`};

/* storage: every game is one record, kept in this browser */
let records=[];
function load(){try{const v=JSON.parse(localStorage.getItem(KEY));records=Array.isArray(v)?v.filter(r=>r&&r.id&&Number(r.avg)>0):[]}catch(e){records=[]}}
function store(){try{localStorage.setItem(KEY,JSON.stringify(records))}catch(e){}}
load();
addEventListener('storage',e=>{if(e.key===KEY){load();renderAll()}});
const sorted=()=>[...records].sort((a,b)=>a.avg-b.avg||a.at-b.at);

function beep(f,d){
  if(!soundOn)return;
  try{ac=ac||new AudioContext();const o=ac.createOscillator(),g=ac.createGain();o.type='square';o.frequency.value=f;g.gain.value=.05;o.connect(g).connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}
}
function setLights(n){cells.forEach((c,i)=>c.classList.toggle('on',i<n))}
function clearT(){timers.forEach(clearTimeout);timers=[]}
function say(t,s,bad){msg.className=bad?'bad':'';msg.innerHTML=t;sub.textContent=s||''}
function view(){
  const l=state==='login';
  form.hidden=!l;msg.hidden=l;sub.hidden=l;dots.hidden=l;
  $('endBtns').hidden=state!=='done';
  $('gameArea').hidden=admin;$('board').hidden=admin;$('admin').hidden=!admin;
  const who=$('who');
  who.hidden=!(me||admin);$('logout').hidden=!(me||admin);
  who.className='pill'+(admin?' admin':'');
  if(admin)who.textContent='관리자 모드';
  else if(me)who.innerHTML=`${esc(me.sid)} <b>${esc(me.name)}</b>`;
  $('logout').textContent=admin?'관리자 모드 나가기':'로그아웃';
}
function drawDots(){
  dots.innerHTML=Array.from({length:ROUNDS},(_,i)=>{
    const r=results[i];const cur=i===results.length&&state!=='done';
    return `<div class="dot${r&&r.pen?' pen':''}${cur?' cur':''}">${i+1}R<b>${r?fmt(r.ms):'–'}</b></div>`}).join('');
}

/* login */
function toLogin(){
  clearT();state='login';me=null;admin=false;results=[];setLights(0);save();view();renderAll();
  form.reset();$('loginErr').textContent='';$('nameWrap').hidden=false;
  setTimeout(()=>sidIn.focus(),50);
}
sidIn.addEventListener('input',()=>{
  sidIn.value=sidIn.value.replace(/\D/g,'').slice(0,5);
  $('nameWrap').hidden=sidIn.value===ADMIN;$('loginErr').textContent='';
});
form.addEventListener('submit',e=>{
  e.preventDefault();
  const sid=sidIn.value.trim(),name=nmIn.value.trim().replace(/\s+/g,' ');
  const err=t=>{$('loginErr').textContent=t};
  if(sid===ADMIN){admin=true;state='admin';sidIn.blur();view();renderAdmin();return}
  if(!/^\d{5}$/.test(sid)){err('학번은 숫자 5자리로 적어주세요');sidIn.focus();return}
  if(!name){err('이름을 적어주세요');nmIn.focus();return}
  me={sid,name:name.slice(0,12)};nmIn.blur();toIdle();
});
function toIdle(){
  clearT();state='idle';results=[];setLights(0);save();view();drawDots();renderAll();
  say(`${esc(me.name)}님, 준비되면 화면을 누르거나 스페이스바`,'불이 하나씩 켜지고, 모두 꺼지는 순간 누르세요');
  stage.focus({preventScroll:true});
}

/* game */
function startRound(){
  clearT();state='lighting';setLights(0);view();drawDots();
  say(`${results.length+1} / ${ROUNDS} 라운드`,'불이 모두 꺼지는 순간 누르세요');
  for(let i=1;i<=5;i++)timers.push(setTimeout(()=>{setLights(i);beep(440,.08)},i*1000));
  const hold=200+Math.random()*2800;
  timers.push(setTimeout(()=>{state='holding'},5000));
  timers.push(setTimeout(()=>{requestAnimationFrame(()=>{setLights(0);outAt=performance.now();state='go'})},5000+hold));
}
function finishRound(r){
  results.push(r);save();
  if(results.length>=ROUNDS){endGame();return}
  state='result';drawDots();
  if(r.pen)say(`부정출발! <span class="num">+${fmt(PENALTY)}</span>`,'눌러서 다음 라운드',true);
  else say(`<span class="num">${fmt(r.ms)}초</span>${grade(r.ms)}`,'눌러서 다음 라운드');
}
function endGame(){
  state='done';view();drawDots();
  const avg=Math.round(results.reduce((a,b)=>a+b.ms,0)/results.length);
  const pens=results.filter(r=>r.pen).length;
  const rec={id:Date.now().toString(36)+Math.random().toString(36).slice(2,6),sid:me.sid,name:me.name,avg,pens,rounds:results.map(r=>r.ms),at:Date.now()};
  load();records.push(rec);store();
  const place=sorted().findIndex(r=>r.id===rec.id)+1;
  say(`${esc(me.name)}님 평균 <span class="num">${fmt(avg)}초</span>${grade(avg)} · 전체 ${place}등`,pens?`부정출발 ${pens}회 포함`:'부정출발 없이 완주!');
  renderAll(rec.id);save();
  setTimeout(()=>$('again').focus({preventScroll:true}),50);
}
function press(){
  if(ac&&ac.state==='suspended')ac.resume();
  if(state==='idle'||state==='result'){startRound();return}
  if(state==='lighting'||state==='holding'){clearT();setLights(0);beep(140,.3);finishRound({ms:PENALTY,pen:true});return}
  if(state==='go'){
    const ms=Math.max(1,Math.round(performance.now()-outAt));
    state='wait';beep(880,.06);stage.classList.remove('flash');void stage.offsetWidth;stage.classList.add('flash');
    finishRound({ms,pen:false});
  }
}
stage.addEventListener('pointerdown',e=>{
  if(e.target.closest('form,button'))return;
  if(e.button===0||e.pointerType!=='mouse'){e.preventDefault();press()}
});
addEventListener('keydown',e=>{
  if(e.code!=='Space'||admin||e.target instanceof HTMLInputElement||e.target instanceof HTMLButtonElement)return;
  e.preventDefault();if(e.repeat)return;
  if(state==='done')toIdle();else if(state!=='login')press();
});
$('again').onclick=toIdle;
$('relogin').onclick=toLogin;
$('logout').onclick=toLogin;
$('sound').onclick=e=>{soundOn=!soundOn;e.currentTarget.setAttribute('aria-pressed',soundOn);e.currentTarget.textContent=soundOn?'소리 켜짐':'소리 꺼짐'};

/* public board + my record */
let lastId=null;
function renderAll(newId){
  if(newId)lastId=newId;
  const list=sorted();
  const rank=$('rank');
  rank.innerHTML=list.length?list.slice(0,5).map((r,i)=>`<li class="${me&&r.sid===me.sid?'me':''}"><span class="r">${i+1}</span><span class="n">${esc(r.name)}<small>${esc(r.sid)}${r.id===lastId?' · 방금':''}</small></span><span class="t">${fmt(r.avg)}</span></li>`).join(''):'<li class="empty">아직 기록이 없어요. 첫 기록을 세워보세요!</li>';
  const mine=me?records.filter(r=>r.sid===me.sid):[];
  $('mineTitle').textContent=me?`${me.name}의 기록`:'내 기록';
  $('myBest').textContent=mine.length?fmt(Math.min(...mine.map(r=>r.avg))):'–';
  $('myPlays').textContent=mine.length;
  if(admin)renderAdmin();
}

/* admin */
let armed=null,armTimer=0;
function arm(key,btn,label){
  if(armed===key){armed=null;clearTimeout(armTimer);return true}
  disarm();armed=key;btn.classList.add('armed');btn.textContent=label;
  armTimer=setTimeout(()=>{disarm();renderAdmin()},4000);return false;
}
function disarm(){armed=null;clearTimeout(armTimer);document.querySelectorAll('.armed').forEach(b=>{b.classList.remove('armed');b.textContent=b.dataset.label})}
function renderAdmin(){
  const q=$('q').value.trim().toLowerCase();
  const all=sorted();
  const list=all.map((r,i)=>({r,i})).filter(({r})=>!q||r.sid.includes(q)||r.name.toLowerCase().includes(q));
  $('arows').innerHTML=list.map(({r,i})=>`<tr><td>${i+1}</td><td>${esc(r.sid)}</td><td>${esc(r.name)}</td><td class="num">${fmt(r.avg)}</td><td>${(r.rounds||[]).map(fmt).join(' · ')}${r.pens?` <span class="pen">부정출발 ${r.pens}</span>`:''}</td><td>${when(r.at)}</td><td><button class="sbtn danger" type="button" data-del="${esc(r.id)}" data-label="삭제">삭제</button></td></tr>`).join('');
  $('aempty').hidden=list.length>0;
  $('sGames').textContent=records.length;
  $('sStudents').textContent=new Set(records.map(r=>r.sid)).size;
  $('sTop').textContent=all.length?fmt(all[0].avg):'–';
}
$('q').addEventListener('input',renderAdmin);
$('arows').addEventListener('click',e=>{
  const b=e.target.closest('[data-del]');if(!b)return;
  if(!arm('del:'+b.dataset.del,b,'정말 삭제?'))return;
  load();records=records.filter(r=>r.id!==b.dataset.del);store();renderAll();
});
const wipe=$('wipe');wipe.dataset.label='전체 삭제';
wipe.onclick=()=>{
  if(!arm('wipe',wipe,'모든 기록 삭제?'))return;
  records=[];store();disarm();renderAll();
};
$('csv').onclick=()=>{
  const rows=[['순위','학번','이름','평균(초)','1R','2R','3R','4R','5R','부정출발','일시']].concat(sorted().map((r,i)=>[i+1,r.sid,r.name,fmt(r.avg),...[0,1,2,3,4].map(k=>r.rounds&&r.rounds[k]!=null?fmt(r.rounds[k]):''),r.pens||0,new Date(r.at).toLocaleString('ko-KR')]));
  const csv='\ufeff'+rows.map(r=>r.map(v=>`"${String(v).replace(/"/g,'""')}"`).join(',')).join('\r\n');
  try{const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'}));const d=new Date();a.download=`반응속도기록_${d.getFullYear()}${pad(d.getMonth()+1)}${pad(d.getDate())}.csv`;document.body.append(a);a.click();a.remove()}catch(e){}
};

/* keep the current player across a page update */
function save(){window.claude?.hot?.snapshot?.(()=>({me,results:state==='done'?[]:results}))}
function boot(d){
  if(d&&d.me&&/^\d{5}$/.test(d.me.sid)&&d.me.name){
    me={sid:d.me.sid,name:String(d.me.name)};
    if(Array.isArray(d.results)&&d.results.length&&d.results.length<ROUNDS){results=d.results;state='result';view();drawDots();renderAll();say(`${results.length} / ${ROUNDS} 라운드 완료`,'눌러서 다음 라운드');return}
    toIdle();return;
  }
  toLogin();
}
window.claude?.hot?.ready?window.claude.hot.ready(boot):boot(window.claude?.hot?.data??{});
}
</script>
</body>
</html>
