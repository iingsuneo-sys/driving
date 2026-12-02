# driving<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DRIVINGCARX — RUSH ARENA (Edisi Mandiri)</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
:root{--bg:#081120;--card:#0d1f36;--card2:#0a1628;--line:rgba(56,189,248,.25);--line2:rgba(56,189,248,.45);--tx:#e0f2fe;--tx2:rgba(186,230,253,.7);--sky:#38bdf8;--cyan:#22d3ee;--amber:#fbbf24;--rose:#fb7185;--emerald:#34d399;--violet:#a78bfa;--pink:#f472b6}
html{color-scheme:dark}
body{background:var(--bg);color:var(--tx);font-family:system-ui,-apple-system,'Segoe UI',Roboto,sans-serif;min-height:100vh}
::selection{background:rgba(56,189,248,.35)}
::-webkit-scrollbar{width:10px;height:10px}::-webkit-scrollbar-track{background:#0a1628}::-webkit-scrollbar-thumb{background:#1e3a5f;border-radius:8px;border:2px solid #0a1628}
button{font-family:inherit;cursor:pointer;border:none}
input,select{font-family:inherit}
a{color:var(--cyan)}
.wrap{min-height:100vh;display:flex;flex-direction:column;position:relative}
/* topbar */
.topbar{position:sticky;top:0;z-index:40;background:rgba(8,17,32,.92);backdrop-filter:blur(8px);border-bottom:1px solid var(--line)}
.tb-in{max-width:1100px;margin:0 auto;padding:10px 12px;display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.brand{font-weight:900;font-size:19px;letter-spacing:-.5px;cursor:pointer;user-select:none}
.brand b{color:var(--sky);text-shadow:0 0 14px rgba(56,189,248,.5)}
.brand i{color:var(--cyan);font-style:normal}
.chip{font-size:12px;font-weight:800;padding:6px 10px;border-radius:10px;border:1px solid transparent;white-space:nowrap}
.chip.c1{background:rgba(34,211,238,.12);border-color:rgba(34,211,238,.35);color:#a5f3fc}
.chip.c2{background:rgba(251,191,36,.12);border-color:rgba(251,191,36,.35);color:#fcd34d}
.chip.c3{background:rgba(167,139,250,.12);border-color:rgba(167,139,250,.35);color:#c4b5fd}
.chip.c4{background:linear-gradient(90deg,rgba(251,191,36,.3),rgba(250,204,21,.3));border-color:rgba(251,191,36,.45);color:#fde68a}
.tb-spacer{margin-left:auto;display:flex;gap:6px;align-items:center;flex-wrap:wrap}
.onln{font-size:10px;font-weight:800;color:var(--emerald)}
.ico-btn{padding:7px 11px;border-radius:10px;font-size:14px;font-weight:900;background:rgba(10,22,40,.7);border:1px solid var(--line);color:var(--sky)}
.ico-btn.on{background:rgba(56,189,248,.18);border-color:rgba(56,189,248,.45)}
.exit-btn{padding:7px 12px;border-radius:10px;font-size:11px;font-weight:800;background:rgba(251,113,133,.15);border:1px solid rgba(251,113,133,.35);color:#fda4af}
/* nav */
.nav{max-width:1100px;margin:0 auto;padding:0 12px 8px;display:flex;gap:4px;overflow-x:auto}
.nav button{white-space:nowrap;padding:8px 14px;border-radius:10px;font-size:13px;font-weight:700;background:transparent;color:rgba(125,211,252,.7)}
.nav button.act{background:var(--sky);color:#fff;box-shadow:0 4px 14px rgba(56,189,248,.4)}
.nav button.adm{color:#fda4af;border:1px solid rgba(251,113,133,.35)}
.nav button.adm.act{background:var(--rose);color:#fff}
/* content */
main{flex:1;width:100%;max-width:1100px;margin:0 auto;padding:16px 12px;position:relative;z-index:10}
.card{background:rgba(13,31,54,.85);border:1px solid var(--line);border-radius:18px;padding:18px}
.card+.card{margin-top:14px}
.h1{font-size:20px;font-weight:900}
.h2{font-size:16px;font-weight:900}
.sub{font-size:13px;color:var(--tx2);line-height:1.6;margin-top:6px}
.note{font-size:11px;color:rgba(125,211,252,.55)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;padding:12px 20px;border-radius:14px;font-weight:900;font-size:15px;transition:.15s}
.btn:active{transform:scale(.97)}
.btn.sky{background:linear-gradient(90deg,#0ea5e9,#22d3ee);color:#fff;box-shadow:0 6px 20px rgba(56,189,248,.35)}
.btn.pink{background:linear-gradient(90deg,#ec4899,#e879f9);color:#fff;box-shadow:0 6px 20px rgba(236,72,153,.35)}
.btn.green{background:linear-gradient(90deg,#10b981,#4ade80);color:#052e16;box-shadow:0 6px 20px rgba(16,185,129,.3)}
.btn.amber{background:linear-gradient(90deg,#f59e0b,#facc15);color:#451a03;box-shadow:0 6px 20px rgba(245,158,11,.35)}
.btn.rose{background:linear-gradient(90deg,#e11d48,#fb7185);color:#fff;box-shadow:0 6px 20px rgba(225,29,72,.35)}
.btn.violet{background:linear-gradient(90deg,#8b5cf6,#c084fc);color:#fff;box-shadow:0 6px 20px rgba(139,92,246,.35)}
.btn.ghost{background:rgba(56,189,248,.08);border:1px solid var(--line2);color:#bae6fd}
.btn:disabled{opacity:.45;cursor:not-allowed}
.btn.block{width:100%}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.grid3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px}
.grid4{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
@media(max-width:760px){.grid2,.grid3{grid-template-columns:1fr}.grid4{grid-template-columns:repeat(2,1fr)}}
.stat{border-radius:14px;background:rgba(10,22,40,.65);border:1px solid rgba(56,189,248,.18);padding:12px}
.stat .k{font-size:10px;font-weight:900;color:rgba(125,211,252,.7)}
.stat .v{font-size:20px;font-weight:900;margin-top:2px}
.tag{font-size:10px;font-weight:900;padding:3px 9px;border-radius:999px;display:inline-block}
.tag.noob{background:rgba(148,163,184,.2);color:#cbd5e1}
.tag.bagus{background:rgba(56,189,248,.2);color:#7dd3fc}
.tag.pro{background:rgba(167,139,250,.2);color:#c4b5fd}
.tag.emas{background:rgba(251,191,36,.2);color:#fcd34d}
.tag.hacker{background:rgba(34,211,238,.2);color:#67e8f9}
.tag.admin{background:rgba(251,113,133,.25);color:#fda4af}
.tag.online{background:rgba(52,211,153,.2);color:#6ee7b7}
.inp{width:100%;padding:12px 14px;border-radius:12px;background:rgba(10,22,40,.7);border:1px solid rgba(56,189,248,.3);color:var(--tx);outline:none;font-size:14px}
.inp:focus{border-color:var(--sky);box-shadow:0 0 0 3px rgba(56,189,248,.15)}
.lbl{font-size:11px;font-weight:900;color:rgba(125,211,252,.8);margin-bottom:4px;display:block}
.err{margin-top:8px;font-size:13px;color:#fda4af;background:rgba(251,113,133,.1);border:1px solid rgba(251,113,133,.3);border-radius:10px;padding:8px 12px}
.ok{margin-top:8px;font-size:13px;color:#6ee7b7;background:rgba(52,211,153,.1);border:1px solid rgba(52,211,153,.3);border-radius:10px;padding:8px 12px}
/* rows */
.row{display:flex;align-items:center;gap:10px;padding:10px 12px;border-radius:12px;border:1px solid rgba(56,189,248,.12);background:rgba(10,22,40,.5);margin-bottom:6px}
.row.me{border-color:rgba(34,211,238,.6);background:rgba(34,211,238,.08)}
.rank{width:30px;text-align:center;font-weight:900;font-size:16px}
/* chat */
.msgs{flex:1;overflow-y:auto;display:flex;flex-direction:column;gap:8px;padding-right:4px;margin-bottom:10px}
.msg{max-width:82%;border-radius:16px;padding:8px 14px;border:1px solid rgba(56,189,248,.25);background:rgba(10,22,40,.6);font-size:14px}
.msg.mine{align-self:flex-end;background:rgba(56,189,248,.18);border-color:rgba(56,189,248,.4);border-bottom-right-radius:4px}
.msg .who{font-size:10px;font-weight:900;color:rgba(125,211,252,.85)}
.msg .tm{font-size:9px;color:rgba(125,211,252,.45);font-weight:400}
.msg.sys{align-self:center;background:rgba(56,189,248,.08);border:1px solid rgba(56,189,248,.2);font-size:11px;color:rgba(125,211,252,.8);text-align:center;max-width:95%}
.quick{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:8px}
.quick button{font-size:11px;padding:6px 11px;border-radius:999px;background:rgba(56,189,248,.08);border:1px solid rgba(56,189,248,.25);color:#bae6fd;font-weight:700}
/* canvas games */
.cv-box{position:relative;border-radius:16px;overflow:hidden;border:2px solid rgba(56,189,248,.3);box-shadow:0 0 30px rgba(56,189,248,.12)}
.cv-box canvas{display:block;width:100%;touch-action:none}
.ovl{position:absolute;inset:0;background:rgba(10,22,40,.88);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;text-align:center;padding:16px;cursor:pointer;z-index:5}
.ovl .big{font-size:30px;font-weight:900;letter-spacing:2px;color:var(--sky);text-shadow:0 0 20px rgba(56,189,248,.6)}
.prog{height:12px;border-radius:999px;background:#0a1628;border:1px solid rgba(56,189,248,.3);overflow:hidden;flex:1}
.prog>i{display:block;height:100%;background:linear-gradient(90deg,#38bdf8,#67e8f9);width:0%}
.mob{display:none;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-top:10px}
.mob button{padding:16px;border-radius:14px;font-size:20px;font-weight:900;background:rgba(56,189,248,.15);border:1px solid rgba(56,189,248,.4);color:#bae6fd}
@media(max-width:760px){.mob{display:grid}}
/* toasts & bignotif */
.toasts{position:fixed;top:12px;right:12px;z-index:70;display:flex;flex-direction:column;gap:8px;max-width:340px}
.toast{border-radius:14px;padding:12px 16px;border:1px solid var(--line2);background:rgba(13,31,54,.95);box-shadow:0 10px 30px rgba(0,0,0,.4);animation:nin .3s ease-out}
.toast.turun{border-color:rgba(251,113,133,.5);background:rgba(43,13,24,.95)}
.toast.reward{border-color:rgba(52,211,153,.5);background:rgba(13,43,34,.95)}
.toast .t{font-weight:900;font-size:14px}
.toast .b{font-size:12px;color:var(--tx2);margin-top:2px}
.toast .x{float:right;color:rgba(125,211,252,.5);cursor:pointer;padding:0 4px}
.bignotif{position:fixed;inset:0;z-index:75;background:rgba(5,11,20,.8);display:flex;align-items:center;justify-content:center;padding:16px;animation:nin .35s ease-out}
.bn-card{max-width:420px;width:100%;border-radius:20px;border:2px solid rgba(251,113,133,.6);background:linear-gradient(180deg,#2b0d18,#0c1f38);padding:26px;text-align:center;box-shadow:0 0 60px rgba(244,63,94,.3)}
.bn-card .e{font-size:44px}
.bn-card .t{font-size:24px;font-weight:900;color:#fda4af;margin-top:6px}
.bn-card .m{margin-top:12px;font-size:15px;color:rgba(224,242,254,.85);line-height:1.6}
.conf-c{position:fixed;inset:0;z-index:90}
.conf-ui{position:absolute;inset:0;background:rgba(5,11,20,.7);display:flex;align-items:center;justify-content:center;padding:16px}
/* decorations */
.decor{position:fixed;inset:0;pointer-events:none;z-index:5;overflow:hidden}
.decor span{position:absolute;font-size:22px;opacity:.22;animation:flo 7s ease-in-out infinite}
.decor .bar{position:absolute;top:0;left:0;right:0;height:6px;background:linear-gradient(90deg,rgba(236,72,153,.6),rgba(251,191,36,.6),rgba(56,189,248,.6))}
@keyframes flo{0%,100%{transform:translateY(0) rotate(-6deg)}50%{transform:translateY(-16px) rotate(6deg)}}
@keyframes nin{from{transform:translateY(-12px) scale(.96);opacity:0}to{transform:translateY(0) scale(1);opacity:1}}
@keyframes tamatIn{0%{transform:scale(3.2);opacity:0;filter:blur(18px)}55%{transform:scale(1);opacity:1;filter:blur(0)}100%{transform:scale(1)}}
/* footer */
footer{margin-top:auto;border-top:1px solid var(--line);background:#060d18}
.ft-in{max-width:1100px;margin:0 auto;padding:20px 12px}
.july{border:1px solid rgba(251,191,36,.3);border-radius:16px;background:linear-gradient(90deg,rgba(42,35,19,.6),rgba(12,31,56,.8));padding:18px;text-align:center}
.july .k{font-size:10px;font-weight:900;letter-spacing:.3em;color:rgba(251,191,36,.8)}
.july .t{font-size:19px;font-weight:900;color:#fcd34d;margin-top:4px}
.july .s{font-size:11px;color:rgba(125,211,252,.6);margin-top:4px}
.ft-meta{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;font-size:11px;color:rgba(86,130,180,.55);margin-top:14px}
/* auth */
.auth{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:16px;position:relative;overflow:hidden}
.blob{position:absolute;border-radius:50%;filter:blur(60px)}
.auth-card{width:100%;max-width:420px;background:rgba(13,31,54,.9);border:1px solid var(--line);border-radius:20px;padding:24px;backdrop-filter:blur(8px);box-shadow:0 0 40px rgba(56,189,248,.12)}
.seg{display:grid;grid-template-columns:1fr 1fr;gap:4px;background:rgba(10,22,40,.6);border:1px solid var(--line);border-radius:12px;padding:4px;margin-bottom:18px}
.seg button{padding:9px;border-radius:9px;font-weight:800;font-size:13px;background:transparent;color:rgba(125,211,252,.7)}
.seg button.act{background:var(--sky);color:#fff}
.logo{text-align:center;margin-bottom:20px}
.logo .t1{font-size:34px;font-weight:900;letter-spacing:-1px}
.logo .t1 b{color:var(--sky);text-shadow:0 0 24px rgba(56,189,248,.55)}
.logo .t1 i{color:var(--cyan);font-style:normal;text-shadow:0 0 24px rgba(34,211,238,.55)}
.logo .t2{font-size:11px;font-weight:900;letter-spacing:.3em;color:rgba(125,211,252,.8);margin-top:2px}
.logo .t3{font-size:13px;color:rgba(186,230,253,.6);margin-top:6px}
/* season2 */
.s2{border-radius:20px;border:2px solid rgba(56,189,248,.4);background:linear-gradient(180deg,#0e2c50,#0c1f38 60%,#081420);padding:30px 20px;text-align:center;position:relative;overflow:hidden}
.s2 .glow{position:absolute;top:0;left:0;right:0;height:5px;background:linear-gradient(90deg,transparent,#67e8f9,transparent);animation:pul 2s infinite}
@keyframes pul{0%,100%{opacity:.4}50%{opacity:1}}
.s2 .k{font-size:11px;font-weight:900;letter-spacing:.35em;color:rgba(103,232,249,.8)}
.s2 .b{font-size:clamp(30px,7vw,48px);font-weight:900;color:var(--sky);text-shadow:0 0 24px rgba(56,189,248,.6);margin-top:8px}
.s2 .s{font-size:clamp(34px,9vw,58px);font-weight:900;letter-spacing:-2px;background:linear-gradient(90deg,#fcd34d,#fef08a,#fbbf24);-webkit-background-clip:text;background-clip:text;color:transparent}
.s2 .soon{margin-top:6px;font-weight:800;color:#bae6fd;font-size:16px}
.cd{display:flex;gap:10px;justify-content:center;margin-top:22px;flex-wrap:wrap}
.cd .cell{min-width:72px;padding:12px 8px;border-radius:14px;background:rgba(8,22,40,.8);border:1px solid rgba(56,189,248,.3)}
.cd .n{font-size:28px;font-weight:900;color:#7dd3fc;font-variant-numeric:tabular-nums;text-shadow:0 0 14px rgba(56,189,248,.5)}
.cd .l{font-size:9px;letter-spacing:.22em;color:rgba(125,211,252,.65);font-weight:800;margin-top:2px}
/* tamat */
.tamat-ov{position:fixed;inset:0;z-index:80;background:rgba(5,11,20,.97);overflow-y:auto}
.giant{min-height:100vh;display:flex;align-items:center;justify-content:center;text-align:center}
.giant .t{font-size:clamp(70px,22vw,240px);font-weight:900;letter-spacing:-3px;line-height:1;background:linear-gradient(180deg,#fde68a,#fbbf24,#d97706);-webkit-background-clip:text;background-clip:text;color:transparent;filter:drop-shadow(0 0 50px rgba(251,191,36,.45));animation:tamatIn 2.4s ease-out}
.giant .u{font-weight:900;letter-spacing:.4em;color:rgba(186,230,253,.8);margin-top:14px;animation:pul 1.6s infinite}
.tbl{width:100%;border-collapse:collapse;font-size:12px}
.tbl th{position:sticky;top:0;background:#0a1628;color:rgba(125,211,252,.8);text-align:left;padding:8px 10px;white-space:nowrap}
.tbl td{padding:8px 10px;border-top:1px solid rgba(56,189,248,.1);white-space:nowrap}
.log{font-size:12px;border-radius:10px;padding:8px 12px;border:1px solid rgba(56,189,248,.15);background:rgba(10,22,40,.5);display:flex;gap:8px;align-items:flex-start;margin-bottom:6px}
.log .ty{font-size:9px;font-weight:900;padding:2px 6px;border-radius:6px;white-space:nowrap}
.ty.decrease{background:rgba(251,113,133,.2);color:#fda4af}
.ty.gift{background:rgba(52,211,153,.2);color:#6ee7b7}
.ty.champion{background:rgba(251,191,36,.2);color:#fcd34d}
.ty.live{background:rgba(232,121,249,.2);color:#f0abfc}
.ty.system,.ty.score{background:rgba(56,189,248,.2);color:#7dd3fc}
.scroll-y{overflow-y:auto}
.hidden{display:none!important}
.center{text-align:center}
.mt{margin-top:14px}
.photos{display:grid;grid-template-columns:repeat(auto-fill,minmax(140px,1fr));gap:10px}
.photos img{width:100%;aspect-ratio:1;object-fit:cover;border-radius:12px;border:1px solid rgba(56,189,248,.25)}
</style>
</head>
<body>
<div id="app"></div>
<div class="toasts" id="toasts"></div>
<script>
'use strict';
/* ============================================================
   DRIVINGCARX — RUSH ARENA · EDISI MANDIRI (offline, satu file)
   (c) 2026 DrivingCarx OST & Game Content
   ============================================================ */

// ---------------- Utils ----------------
const $ = s => document.querySelector(s);
const now = () => Date.now();
const esc = s => String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const fmtC = n => {
  if (!isFinite(n)) return '∞';
  const abs = Math.abs(n);
  const f = (v, d = 1) => v.toLocaleString('id-ID', { maximumFractionDigits: d });
  if (abs >= 1e15) return f(n / 1e15) + ' Kuad';
  if (abs >= 1e12) return f(n / 1e12) + 'T';
  if (abs >= 1e9) return f(n / 1e9) + ' M';
  if (abs >= 1e6) return f(n / 1e6) + 'jt';
  return Math.floor(n).toLocaleString('id-ID');
};
const fmtF = n => Math.floor(n).toLocaleString('id-ID');
const fmtB = n => Math.floor(n).toLocaleString('id-ID') + 'B';
const YEAR = 365 * 24 * 3600 * 1000;
const ADMIN_WA = 'https://wa.me/6285137057292?text=' + encodeURIComponent('Admin tolong kasih ucapan dan penghargaan');
const SHARE2Y = 'https://wa.me/?text=' + encodeURIComponent('Ayo main DRIVINGCARX - RUSH ARENA bareng aku! Balapan, kumpulin kristal, beli mobil keren, dan rebut gelar KREATOR! 🏎️💎');
const SHARE1Y = 'https://wa.me/?text=' + encodeURIComponent('Aku baru dapat AKSES 1 TAHUN + 69T kristal di DRIVINGCARX - RUSH ARENA! Share juga ke teman kamu dan buktiin bisa jadi legenda! 🏆🔥');

// ---------------- Database lokal ----------------
const DBK = 'drivingcarx_standalone_v1';
let db;
function seedDB() {
  const mk = u => Object.assign({
    role: 'member', bot: false, crystals: 0, bCoins: 0, score: 0, bestScore: 0, round: 1, wins: 0, streak: 0,
    premiumUntil: 0, premiumPlan: 'none', cars: ['kancil'], currentCar: 'kancil', cheat14: false, cheat409: false,
    champion: false, finished: false, liveCount: 0, licenseTurun: false, lastTurunAt: 0, hackerLastAt: 0, birds: 0,
    birdMilestones: { m50: false, m200: false, m1000: false }, nextAutoChallenge: 5e6,
    shared2y: false, shared1y: false, exclusive: [], createdAt: now(), online: true,
  }, u);
  return {
    v: 1, session: null,
    users: {
      'Arka': mk({ username: 'Arka', pass: '21112011', role: 'admin', premiumPlan: 'admin', premiumUntil: Infinity, crystals: 5e6 }),
      'fadli': mk({ username: 'fadli', pass: '21112011', role: 'admin', premiumPlan: 'admin', premiumUntil: Infinity, crystals: 5e6 }),
      'RizkyGamer': mk({ username: 'RizkyGamer', pass: ':bot:', bot: true, crystals: 1.2e6, score: 480250, bestScore: 48200, wins: 64, round: 18, liveCount: 2, online: false }),
      'BlazeNinja': mk({ username: 'BlazeNinja', pass: ':bot:', bot: true, crystals: 850000, score: 355100, bestScore: 36900, wins: 41, round: 14, online: false }),
      'QueenRush': mk({ username: 'QueenRush', bot: true, pass: ':bot:', crystals: 620000, score: 280400, bestScore: 31500, wins: 33, round: 12, online: false }),
      'NitroKing': mk({ username: 'NitroKing', bot: true, pass: ':bot:', crystals: 400000, score: 190900, bestScore: 24700, wins: 22, round: 10, online: false }),
    },
    chat: [
      { id: 'c1', username: 'SYSTEM', kind: 'system', text: 'Selamat datang di DRIVINGCARX - RUSH ARENA! Round pertama menang = 200 kristal. Kumpulkan 1,2jt kristal untuk jadi JUARA DUNIA!', ts: now() },
      { id: 'c2', username: 'SYSTEM', kind: 'system', text: 'Yang memimpin top global sekarang: RizkyGamer dengan 1,2jt kristal. Bisa kamu kalahkan?', ts: now() },
    ],
    photos: [], logs: [], creator: 'RizkyGamer',
    autoChallenge: true, eventActive: true, decorations: true,
  };
}
function loadDB() {
  try { const r = localStorage.getItem(DBK); if (r) { const d = JSON.parse(r); if (d && d.v === 1) return d; } } catch (e) {}
  return null;
}
let saveT = null;
function saveDB() { clearTimeout(saveT); saveT = setTimeout(() => { try { localStorage.setItem(DBK, JSON.stringify(db)); } catch (e) { /* penuh */ } }, 300); }
db = loadDB() || seedDB();
saveDB();

const me = () => db.session ? db.users[db.session] : null;
const isPrem = u => u.role === 'admin' || u.premiumUntil > now();
function addC(u, n) { u.crystals = Math.max(0, u.crystals + n); saveDB(); }
function log(type, actor, target, amount, note) { d
