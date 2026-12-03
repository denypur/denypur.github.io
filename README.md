<!doctype html>
<html lang="zh-CN">
 <head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
  <meta name="theme-color" content="#0b1020">
  <title>PDAP 下载站</title>
  <style>
:root{
  --bg:#0b1020; --bg2:#111834; --card:#151c33; --card2:#1b2340;
  --line:rgba(255,255,255,.09); --txt:#e8edf7; --dim:#8b96b3;
  --accent:#34d399; --accent2:#22d3ee; --danger:#f87171;
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0}
body{
  font:15px/1.55 -apple-system,"PingFang SC","Noto Sans SC",system-ui,sans-serif;
  color:var(--txt); min-height:100vh; padding:0 0 60px;
  background:
	radial-gradient(900px 500px at 12% -8%,rgba(52,211,153,.16),transparent 60%),
	radial-gradient(700px 420px at 92% 4%,rgba(34,211,238,.13),transparent 60%),
	var(--bg);
}
.wrap{max-width:720px;margin:0 auto;padding:20px 16px 0}
header{display:flex;align-items:center;gap:11px;margin:6px 0 18px}
.logo{width:42px;height:42px;border-radius:13px;flex:0 0 auto;
  background:linear-gradient(135deg,var(--accent),var(--accent2));
  display:grid;place-items:center;font-size:21px;box-shadow:0 8px 22px rgba(52,211,153,.28)}
h1{font-size:19px;margin:0;letter-spacing:.2px}
.sub{color:var(--dim);font-size:12px;margin-top:1px}
.dot{display:inline-block;width:7px;height:7px;border-radius:50%;background:var(--accent);
  margin-right:5px;box-shadow:0 0 0 3px rgba(52,211,153,.16)}
.card{background:linear-gradient(180deg,var(--card2),var(--card));border:1px solid var(--line);
  border-radius:18px;padding:18px;margin-bottom:14px;box-shadow:0 10px 30px rgba(0,0,0,.28)}
.hero-name{font-size:17px;font-weight:650;word-break:break-all;display:flex;align-items:center;gap:8px}
.hero-name .tag{font-size:10.5px;font-weight:600;color:#06281d;background:var(--accent);
  padding:2px 7px;border-radius:999px;flex:0 0 auto}
.hero-meta{color:var(--dim);font-size:12.5px;margin-top:6px;display:flex;flex-wrap:wrap;gap:10px}
.btn{cursor:pointer;border:0;border-radius:13px;font:inherit;font-weight:650;
  display:inline-flex;align-items:center;justify-content:center;gap:7px;transition:.15s;text-decoration:none}
.btn:active{transform:scale(.98)}
.btn-main{width:100%;margin-top:14px;padding:15px;font-size:16px;color:#06281d;
  background:linear-gradient(135deg,var(--accent),#4ade80);box-shadow:0 10px 24px rgba(52,211,153,.24)}
.btn-ghost{padding:10px 12px;font-size:13px;color:var(--txt);background:rgba(255,255,255,.06);
  border:1px solid var(--line)}
.btn-ghost:hover{background:rgba(255,255,255,.1)}
.btn-danger{color:#ffd7d7;background:rgba(248,113,113,.12);border:1px solid rgba(248,113,113,.28)}
.sha{font:11.5px/1.5 ui-monospace,SFMono-Regular,Menlo,monospace;color:var(--dim);
  word-break:break-all;margin-top:10px;background:rgba(0,0,0,.28);padding:9px 10px;border-radius:10px;cursor:pointer}
.sha b{color:#a7f3d0;font-weight:600}
.row{display:flex;gap:9px;flex-wrap:wrap;margin-top:12px}
h2{font-size:13.5px;margin:0 0 12px;color:var(--dim);font-weight:600;letter-spacing:.4px}
#drop{border:1.5px dashed rgba(255,255,255,.2);border-radius:15px;padding:22px 14px;text-align:center;
  color:var(--dim);cursor:pointer;transition:.2s;font-size:13.5px}
#drop:hover,#drop.over{border-color:var(--accent);color:var(--txt);background:rgba(52,211,153,.07)}
#drop .big{font-size:26px;display:block;margin-bottom:6px}
#drop b{color:var(--txt)}
.progress{margin-top:12px;height:7px;border-radius:99px;background:rgba(255,255,255,.1);overflow:hidden;display:none}
.progress.on{display:block}
.progress i{display:block;height:100%;width:0;border-radius:99px;
  background:linear-gradient(90deg,var(--accent),var(--accent2));transition:width .2s}
.file{display:flex;align-items:center;gap:12px;padding:12px 0;border-bottom:1px solid var(--line)}
.file:last-child{border-bottom:0;padding-bottom:2px}
.file:first-of-type{padding-top:2px}
.ico{width:38px;height:38px;border-radius:11px;flex:0 0 auto;display:grid;place-items:center;font-size:17px;
  background:rgba(255,255,255,.06);border:1px solid var(--line)}
.ico.on{background:rgba(52,211,153,.16);border-color:rgba(52,211,153,.35)}
.f-main{min-width:0;flex:1}
.f-name{font-size:13.8px;font-weight:600;word-break:break-all}
.f-name .tag{font-size:9.5px;color:#06281d;background:var(--accent);border-radius:99px;padding:1px 6px;margin-left:6px;vertical-align:1px}
.f-meta{color:var(--dim);font-size:11.5px;margin-top:2px}
.f-act{display:flex;gap:6px;flex:0 0 auto}
.icon-btn{width:34px;height:34px;border-radius:10px;display:grid;place-items:center;font-size:15px;
  background:rgba(255,255,255,.06);border:1px solid var(--line);color:var(--txt);cursor:pointer}
.icon-btn:active{transform:scale(.94)}
.icon-btn.del{color:#ffb4b4}
.empty{color:var(--dim);font-size:13px;text-align:center;padding:12px 0}
footer{text-align:center;color:#5c6784;font-size:11.5px;margin-top:22px;line-height:1.8}
footer code{color:#9fb0d6;background:rgba(255,255,255,.05);padding:1px 5px;border-radius:5px;
  font-size:11px;word-break:break-all}
#toast{position:fixed;left:50%;bottom:26px;transform:translate(-50%,26px);opacity:0;pointer-events:none;
  background:#0f172a;border:1px solid var(--line);color:var(--txt);padding:10px 16px;border-radius:12px;
  font-size:13px;transition:.25s;box-shadow:0 12px 34px rgba(0,0,0,.45);max-width:88vw;z-index:50;text-align:center}
#toast.on{opacity:1;transform:translate(-50%,0)}
#toast.err{border-color:rgba(248,113,113,.5);color:#ffc9c9}
a.dl{color:inherit}
</style>
 </head>
 <body>
  <div class="wrap">
   <header>
    <div class="logo">⬇</div>
    <div>
     <h1>PDAP 下载站</h1>
     <div class="sub">
      <span class="dot"></span>在线 · <span id="count">—</span> 个文件 · 随时切换
     </div>
    </div>
   </header>
   <div class="card" id="hero">
    <div class="hero-name">
     <span id="heroName" style="word-break:break-all">加载中…</span> <span class="tag" id="heroTag" style="display:none">主下载</span>
    </div>
    <div class="hero-meta">
     <span id="heroSize">—</span><span id="heroTime">—</span><span id="heroDl">—</span>
    </div>
    <a class="btn btn-main" id="heroBtn" href="#" download>⬇&nbsp; 下载文件</a>
    <div class="row">
     <button class="btn btn-ghost" id="copyLink">🔗 复制直链</button>
     <button class="btn btn-ghost" id="copySha"># 复制校验值</button>
     <button class="btn btn-ghost" id="refresh">⟳ 刷新</button>
    </div>
    <div class="sha" id="heroSha" title="点击复制">
     SHA256：<b>—</b>
    </div>
   </div>
   <div class="card">
    <h2>切换 / 添加下载文件</h2>
    <div id="drop">
     <span class="big">⬆</span> 点此选择文件，或把文件拖进来
     <br>
     <b>上传后可在下方「设为主下载」随时切换</b>
    </div>
    <div class="progress" id="prog">
     <i></i>
    </div>
    <input type="file" id="picker" multiple hidden>
   </div>
   <div class="card">
    <h2>全部文件 <span id="nfiles" style="color:#5c6784"></span></h2>
    <div id="list">
     <div class="empty">加载中…</div>
    </div>
   </div>
   <footer>
    直链格式：<code id="baseUrl">/f/文件名</code>
    <br>
    支持 IDM / aria2 / 迅雷 等工具的断点续传
   </footer>
  </div>
  <div id="toast"></div>
  <script>
const $ = s => document.querySelector(s);
let FILES = [], PRIMARY = null, BUSY = false;

const fmt = n => n < 1024 ? n + ' B' : (n/1024 < 1024 ? (n/1024).toFixed(1)+' KB'
  : n/1048576 < 1024 ? (n/1048576).toFixed(1)+' MB' : (n/1073741824).toFixed(2)+' GB');

function toast(msg, err) {
  const t = $('#toast');
  t.textContent = msg;
  t.className = 'on' + (err ? ' err' : '');
  clearTimeout(t._h);
  t._h = setTimeout(() => t.className = '', 2400);
}

async function api(url, opt) {
  const r = await fetch(url, opt);
  const j = await r.json().catch(() => ({}));
  if (!r.ok || j.ok === false) throw new Error(j.error || ('HTTP ' + r.status));
  return j;
}

function link(name) {
  return '/f/' + encodeURIComponent(name);
}

function render() {
  const hero = FILES.find(f => f.name === PRIMARY) || FILES[0];
  $('#count').textContent = FILES.length;
  $('#nfiles').textContent = FILES.length ? '(' + FILES.length + ')' : '';

  if (hero) {
	$('#heroName').textContent = hero.name;
	$('#heroTag').style.display = 'inline-block';
	$('#heroSize').textContent = hero.size_text;
	$('#heroTime').textContent = '更新于 ' + hero.mtime_text;
	$('#heroDl').textContent = '已下载 ' + hero.downloads + ' 次';
	$('#heroBtn').href = link(hero.name);
	$('#heroBtn').setAttribute('download', hero.name);
	$('#heroSha').innerHTML = 'SHA256：<b>' + (hero.sha256 || '（文件较大未计算）') + '</b>';
	$('#heroSha').dataset.sha = hero.sha256 || '';
  } else {
	$('#heroName').textContent = '还没有文件，先上传一个吧';
	$('#heroTag').style.display = 'none';
	$('#heroSize').textContent = ''; $('#heroTime').textContent = ''; $('#heroDl').textContent = '';
	$('#heroBtn').href = '#'; $('#heroSha').innerHTML = 'SHA256：<b>—</b>'; $('#heroSha').dataset.sha = '';
  }

  $('#list').innerHTML = FILES.length ? FILES.map(f => `
	<div class="file">
	  <div class="ico ${f.primary ? 'on' : ''}">${f.primary ? '★' : '📦'}</div>
	  <div class="f-main">
		<div class="f-name">${esc(f.name)}${f.primary ? '<span class="tag">主下载</span>' : ''}</div>
		<div class="f-meta">${f.size_text} · ${f.mtime_text} · 下载 ${f.downloads} 次</div>
	  </div>
	  <div class="f-act">
		<a class="icon-btn" href="${link(f.name)}" download title="下载">⬇</a>
		${f.primary ? '' : `<button class="icon-btn" data-primary="${esc(f.name)}" title="设为主下载">☆</button>`}
		<button class="icon-btn del" data-del="${esc(f.name)}" title="删除">✕</button>
	  </div>
	</div>`).join('') : '<div class="empty">暂无文件</div>';

  $('#list').querySelectorAll('[data-primary]').forEach(b =>
	b.onclick = () => setPrimary(b.dataset.primary));
  $('#list').querySelectorAll('[data-del]').forEach(b =>
	b.onclick = () => del(b.dataset.del));
}

const esc = s => s.replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

async function load(quiet) {
  try {
	const j = await api('/api/files');
	FILES = j.files; PRIMARY = j.primary;
	render();
  } ca</script>
 </body>
</html>
