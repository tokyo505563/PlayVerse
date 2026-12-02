<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#7c5cff">
<title>PlayVerse - ألعاب مجانية</title>
<meta name="description" content="ألعاب متصفح مجانية تعمل على الجوال والكمبيوتر بدون تحميل.">
<style>
:root{--bg:#0d0e17;--side:#13141f;--card:#1a1c2b;--card2:#232640;--text:#f2f3fb;--muted:#8d92b0;--main:#7c5cff;--main2:#ff5c93;--line:#262944;--glow:rgba(124,92,255,.35);--r:16px}
:root[data-theme=light]{--bg:#f3f4fb;--side:#fff;--card:#fff;--card2:#eceefa;--text:#161828;--muted:#6a6f8c;--line:#e0e3f2;--glow:rgba(124,92,255,.25)}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html{scroll-behavior:smooth}
body{font-family:"Segoe UI",Tahoma,Arial,sans-serif;background:var(--bg);color:var(--text);line-height:1.6;min-height:100vh;overflow-x:hidden}
a{color:inherit;text-decoration:none}button{font:inherit;color:inherit;cursor:pointer;border:0;background:none}
::-webkit-scrollbar{width:8px;height:8px}::-webkit-scrollbar-thumb{background:var(--line);border-radius:8px}
header{position:fixed;top:0;inset-inline:0;height:calc(60px + env(safe-area-inset-top,0px));padding:0 12px;padding-top:env(safe-area-inset-top,0px);z-index:30;display:flex;align-items:center;gap:8px;background:color-mix(in srgb,var(--side) 85%,transparent);backdrop-filter:blur(14px);border-bottom:1px solid var(--line)}
.logo{font-size:1.3rem;font-weight:900;background:linear-gradient(90deg,var(--main),var(--main2));-webkit-background-clip:text;background-clip:text;color:transparent;white-space:nowrap}
.ib{width:40px;height:40px;border-radius:12px;display:grid;place-items:center;font-size:1.1rem;background:var(--card);border:1px solid var(--line);transition:.2s;flex:none}
.ib:hover{border-color:var(--main);box-shadow:0 0 0 4px var(--glow)}
#menu{display:none}
.sbox{position:relative;flex:1;max-width:520px;margin-inline:auto}
#q{width:100%;height:42px;border-radius:14px;border:1px solid var(--line);background:var(--card);color:var(--text);padding:0 40px 0 14px;font-size:.9rem;outline:0;transition:.2s}
#q:focus{border-color:var(--main);box-shadow:0 0 0 4px var(--glow)}
.sbox i{position:absolute;right:12px;top:11px;font-style:normal;opacity:.6}
#sug{position:absolute;top:48px;inset-inline:0;background:var(--card);border:1px solid var(--line);border-radius:14px;overflow:hidden;display:none;box-shadow:0 20px 50px rgba(0,0,0,.4);z-index:5}
#sug a{display:flex;align-items:center;gap:10px;padding:10px 12px}#sug a:hover{background:var(--card2)}
#sug .mini{width:36px;height:36px;border-radius:10px;display:grid;place-items:center;font-size:1.2rem;flex:none;background-size:cover}
aside{position:fixed;top:calc(60px + env(safe-area-inset-top,0px));bottom:0;right:0;width:220px;background:var(--side);border-left:1px solid var(--line);padding:14px 10px;overflow-y:auto;z-index:20;transition:transform .25s}
aside h4{font-size:.75rem;color:var(--muted);margin:14px 10px 6px}
.nv{display:flex;align-items:center;gap:10px;padding:9px 12px;border-radius:12px;color:var(--muted);font-size:.9rem;transition:.15s}
.nv:hover{background:var(--card2);color:var(--text)}
.nv.on{background:linear-gradient(90deg,var(--main),var(--main2));color:#fff;box-shadow:0 8px 24px var(--glow)}
.nv span{font-size:1.1rem;width:22px;text-align:center}
main{margin-right:220px;padding:calc(78px + env(safe-area-inset-top,0px)) 20px calc(40px + env(safe-area-inset-bottom,0px));max-width:1500px}
.hero{position:relative;border-radius:22px;overflow:hidden;min-height:280px;display:flex;align-items:flex-end;padding:28px;margin-bottom:24px;isolation:isolate;box-shadow:0 24px 60px var(--glow)}
.hero .bg{position:absolute;inset:0;z-index:-2;background-size:cover;background-position:center}
.hero:after{content:"";position:absolute;inset:0;z-index:-1;background:linear-gradient(0deg,rgba(8,8,18,.92),rgba(8,8,18,.1) 75%)}
.hero .big{position:absolute;left:6%;top:50%;transform:translateY(-50%);font-size:8rem;filter:drop-shadow(0 20px 30px rgba(0,0,0,.4));animation:fl 4s ease-in-out infinite;z-index:-1}
@keyframes fl{50%{transform:translateY(-60%) rotate(6deg)}}
.hero h1{font-size:2rem;font-weight:900;color:#fff}
.hero p{color:#d6d8ee;max-width:520px;margin:6px 0 14px;font-size:.95rem}
.tag{display:inline-block;padding:3px 12px;border-radius:20px;background:rgba(255,255,255,.18);backdrop-filter:blur(8px);font-size:.75rem;color:#fff;margin-bottom:8px}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:10px 22px;border-radius:14px;font-weight:700;background:linear-gradient(90deg,var(--main),var(--main2));color:#fff;box-shadow:0 10px 28px var(--glow);transition:.2s;border:0}
.btn:hover{transform:translateY(-2px) scale(1.03)}.btn:disabled{opacity:.6;pointer-events:none}
.btn.g{background:var(--card);color:var(--text);box-shadow:none;border:1px solid var(--line)}
.btn.g.on{border-color:var(--main2);color:var(--main2)}.btn.d:hover{border-color:#ff4d4d;color:#ff4d4d}
.rh{display:flex;align-items:center;justify-content:space-between;margin:22px 0 12px}
.rh h2{font-size:1.1rem;font-weight:800}.rh a{color:var(--main);font-size:.85rem}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:14px}
.row{display:flex;gap:14px;overflow-x:auto;padding:6px 2px 14px;scroll-snap-type:x proximity}
.row .tile{flex:0 0 180px;scroll-snap-align:start}
.tile{position:relative;border-radius:var(--r);overflow:hidden;background:var(--card);border:1px solid var(--line);transition:transform .25s,box-shadow .25s;display:block}
.tile:hover{transform:translateY(-6px) scale(1.04);box-shadow:0 20px 40px var(--glow);z-index:2;border-color:var(--main)}
.th{aspect-ratio:1/1;display:grid;place-items:center;font-size:3.8rem;position:relative;overflow:hidden}
.th img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
.th em{font-style:normal;transition:.3s;filter:drop-shadow(0 8px 12px rgba(0,0,0,.3))}
.tile:hover .th em{transform:scale(1.25) rotate(-8deg)}
.th:after{content:"▶";position:absolute;inset:0;display:grid;place-items:center;font-size:2.2rem;color:#fff;background:rgba(0,0,0,.45);opacity:0;transition:.25s}
.tile:hover .th:after{opacity:1}
.nm{position:absolute;bottom:0;inset-inline:0;padding:24px 10px 8px;background:linear-gradient(0deg,rgba(0,0,0,.85),transparent);color:#fff;font-weight:700;font-size:.9rem}
.nm small{display:block;font-weight:400;opacity:.75;font-size:.7rem}
.badge{position:absolute;top:8px;left:8px;z-index:1;background:var(--main2);color:#fff;font-size:.65rem;font-weight:800;padding:2px 9px;border-radius:20px}
.chips{display:flex;gap:8px;overflow-x:auto;margin-bottom:6px;flex-wrap:wrap}
.chip{padding:6px 14px;border-radius:30px;background:var(--card);border:1px solid var(--line);white-space:nowrap;font-size:.82rem;color:var(--muted)}
a.chip:hover{color:var(--text);border-color:var(--main)}
.dzb{display:flex;align-items:center;gap:14px;padding:14px 18px;border:2px dashed var(--main);border-radius:var(--r);background:var(--card);margin-bottom:6px;cursor:pointer;transition:.2s}
.dzb:hover{background:var(--card2);box-shadow:0 0 0 4px var(--glow)}.dzb>span:first-child{font-size:1.8rem}.dzb div{flex:1}.dzb small{display:block;color:var(--muted)}
.gp{display:grid;grid-template-columns:1fr 280px;gap:18px;align-items:start}
.pl{position:relative;border-radius:18px;overflow:hidden;background:#000;aspect-ratio:16/9;max-height:76vh;width:100%;box-shadow:0 24px 60px var(--glow);border:1px solid var(--line)}
.pl.pt{aspect-ratio:9/16;height:min(78vh,720px);width:auto;margin-inline:auto}
.pl iframe{width:100%;height:100%;border:0;display:block;background:#000}
.cover{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;z-index:3;text-align:center;padding:16px;transition:opacity .4s}
.cover .ic{font-size:5rem;animation:fl2 3s ease-in-out infinite}
@keyframes fl2{50%{transform:translateY(-12px)}}
.cover h2{color:#fff;font-size:1.6rem;text-shadow:0 4px 20px rgba(0,0,0,.6)}
.cover .btn{font-size:1.05rem;padding:12px 32px}
.bar{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}.bar .btn{padding:8px 14px;font-size:.85rem}
.box{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:16px;margin-bottom:14px}
.box h3{margin-bottom:8px;font-size:1rem}.box p,.box li{color:var(--muted);font-size:.9rem}.box ul{padding-right:20px}
.box p.pre{white-space:pre-line;margin-top:8px}
.stats{display:flex;gap:16px;color:var(--muted);font-size:.82rem;flex-wrap:wrap;margin-top:8px}.stats b{color:var(--text)}
.shots{display:flex;gap:10px;overflow-x:auto}.shots img{height:120px;border-radius:10px;cursor:zoom-in;border:1px solid var(--line);flex:none}
.ad{display:grid;place-items:center;min-height:240px;border:2px dashed var(--line);border-radius:var(--r);color:var(--muted);font-size:.8rem;margin-bottom:14px}
.side .grid{grid-template-columns:1fr 1fr;gap:10px}.side .th{font-size:2.2rem}
.empty{text-align:center;color:var(--muted);padding:50px 10px}.empty b{display:block;font-size:2.8rem}.empty .btn{margin-top:14px}
footer{margin-top:40px;padding-top:20px;border-top:1px solid var(--line);color:var(--muted);font-size:.82rem;text-align:center}footer a{margin:0 8px;color:var(--main)}
#toast{position:fixed;bottom:calc(20px + env(safe-area-inset-bottom,0px));left:50%;transform:translate(-50%,100px);background:var(--card2);border:1px solid var(--main);padding:10px 20px;border-radius:30px;z-index:9999;transition:.3s;font-size:.88rem;max-width:92vw;text-align:center;pointer-events:none}
#toast.s{transform:translate(-50%,0)}
.fade{animation:fi .4s ease}@keyframes fi{from{opacity:0;transform:translateY(10px)}}
.md{position:fixed;inset:0;z-index:60;background:rgba(5,6,14,.78);backdrop-filter:blur(6px);display:none;align-items:center;justify-content:center;padding:12px}.md.on{display:flex}
.mb{position:relative;background:var(--side);border:1px solid var(--line);border-radius:20px;padding:22px;width:100%;max-width:900px;max-height:94vh;overflow-y:auto;box-shadow:0 30px 80px rgba(0,0,0,.5)}
.mb h2{margin-bottom:4px;font-size:1.2rem}.mb .sub{color:var(--muted);font-size:.85rem;margin-bottom:14px}
.x{position:absolute;top:14px;left:14px;width:34px;height:34px;border-radius:10px;background:var(--card);display:grid;place-items:center;z-index:1}
.fg{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.dz{border:2px dashed var(--main);border-radius:14px;padding:18px 10px;text-align:center;display:flex;flex-direction:column;align-items:center;gap:6px;transition:.2s;background:var(--card);cursor:pointer;position:relative}
.dz.ov{background:var(--card2);box-shadow:0 0 0 5px var(--glow)}.dz small{color:var(--muted);font-size:.75rem}
.dz.ok{border-style:solid;border-color:#27c281}
.dz .badge-step{position:absolute;top:-10px;right:12px;background:var(--main);color:#fff;font-size:.7rem;padding:2px 10px;border-radius:12px;font-weight:800}
.cvd{position:relative;aspect-ratio:16/9;border:2px dashed var(--line);border-radius:12px;display:grid;place-items:center;text-align:center;color:var(--muted);cursor:pointer;overflow:hidden;background:var(--card);font-size:.82rem}
.cvd:hover,.cvd.ov{border-color:var(--main)}.cvd img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;display:none}
.sp{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}.sp div{position:relative;width:80px;height:46px;border-radius:8px;overflow:hidden;cursor:pointer}.sp img{width:100%;height:100%;object-fit:cover}
.sp div:hover:after{content:"✕";position:absolute;inset:0;background:rgba(0,0,0,.6);display:grid;place-items:center;color:#fff}
.fl{display:block;margin:12px 0 4px;font-size:.82rem;color:var(--muted)}.fl:first-child{margin-top:0}
.mb input[type=text],.mb textarea,.mb select{width:100%;padding:9px 12px;border-radius:12px;border:1px solid var(--line);background:var(--card);color:var(--text);font:inherit;outline:0;font-size:.9rem}
.mb input:focus,.mb textarea:focus,.mb select:focus{border-color:var(--main)}.mb textarea{min-height:60px;resize:vertical}
.fr{display:grid;grid-template-columns:1fr 70px;gap:10px}.fr2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.cl{display:flex;gap:8px;flex-wrap:wrap}.cl label{padding:5px 10px;border:1px solid var(--line);border-radius:20px;font-size:.78rem;cursor:pointer;background:var(--card)}.cl input{margin-left:4px;accent-color:var(--main)}
.inf{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:10px 12px;margin-top:8px;font-size:.8rem;color:var(--muted);display:none}
.note{font-size:.75rem;color:var(--muted);margin-top:10px;line-height:1.7}
#lb{position:fixed;inset:0;z-index:90;background:rgba(0,0,0,.88);display:none;place-items:center;cursor:zoom-out;padding:16px}#lb img{max-width:100%;max-height:100%;border-radius:12px}
@media(max-width:1000px){.gp{grid-template-columns:1fr}}
@media(max-width:820px){
 #menu{display:grid}aside{transform:translateX(100%);width:250px}aside.open{transform:none;box-shadow:-20px 0 60px rgba(0,0,0,.5)}
 main{margin-right:0;padding:calc(74px + env(safe-area-inset-top,0px)) 12px calc(40px + env(safe-area-inset-bottom,0px))}.hero{min-height:220px;padding:18px}.hero h1{font-size:1.4rem}.hero .big{font-size:4rem;left:4%;opacity:.5}.hero p{font-size:.85rem}
 .grid{grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:10px}.row .tile{flex-basis:150px}.logo{font-size:1rem}
 .fg{grid-template-columns:1fr}.mb{padding:16px}.upb span{display:none}.upb{padding:8px 12px!important}
}
.uchip{display:flex;align-items:center;gap:6px;padding:5px 12px 5px 6px;border-radius:30px;background:var(--card);border:1px solid var(--line);font-size:.82rem;white-space:nowrap;max-width:160px;flex:none}.uchip span{font-size:1.25rem}.uchip b{overflow:hidden;text-overflow:ellipsis}.uchip:hover{border-color:var(--main)}
.ac{max-width:620px;margin-inline:auto;margin-bottom:22px;padding:22px}.ac.w{max-width:none}.ac h2{margin-bottom:2px;font-size:1.1rem}.ac .sub{color:var(--muted);font-size:.85rem;margin-bottom:14px}
.ac.dev{border-color:var(--main2);background:linear-gradient(180deg,var(--card),var(--card2))}
.tabs{display:flex;gap:4px;background:var(--bg);padding:4px;border-radius:12px;margin-bottom:12px}.tb{flex:1;padding:7px;border-radius:9px;color:var(--muted);font-size:.85rem}.tb.on{background:var(--card2);color:var(--text);box-shadow:0 2px 10px rgba(0,0,0,.2)}
.ac input{width:100%;padding:10px 12px;border-radius:12px;border:1px solid var(--line);background:var(--bg);color:var(--text);font:inherit;outline:0;margin-bottom:10px}.ac input:focus{border-color:var(--main)}
.ac[data-m=in] .reg{display:none}.ac[data-m=in] .lbup,.ac[data-m=up] .lbin{display:none}
.pw{position:relative}.pw button{position:absolute;left:8px;top:8px}
.err{color:#ff6b6b;font-size:.82rem;min-height:20px;margin-bottom:4px}
.pf{display:flex;align-items:center;gap:16px;flex-wrap:wrap}.av{width:76px;height:76px;border-radius:50%;display:grid;place-items:center;font-size:2.5rem;background:linear-gradient(135deg,var(--main),var(--main2));flex:none}
.avs{display:flex;gap:6px;flex-wrap:wrap;margin:8px 0 12px}.avs button{width:40px;height:40px;border-radius:12px;font-size:1.2rem;background:var(--card2);border:2px solid transparent}.avs button.on{border-color:var(--main)}
.kp{display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:10px;margin:14px 0}.kp div{background:var(--bg);border:1px solid var(--line);border-radius:12px;padding:12px;text-align:center}.kp b{display:block;font-size:1.5rem;color:var(--main)}.kp small{color:var(--muted);font-size:.75rem}
.lab{display:block;color:var(--muted);font-size:.82rem;margin:10px 0 4px}
.rl{display:flex;align-items:center;gap:10px;padding:10px;border:1px solid var(--line);border-radius:12px;background:var(--card);margin-bottom:10px;flex-wrap:wrap}.rl .t{width:56px;height:56px;border-radius:10px;background-size:cover!important;display:grid;place-items:center;font-size:1.6rem;flex:none}.rl .i{flex:1;min-width:140px}.rl .i small{color:var(--muted);display:block;font-size:.78rem}.rl .btn{padding:6px 10px;font-size:.78rem}
.rb{display:inline-block;padding:2px 10px;border-radius:20px;font-size:.7rem;background:var(--main);color:#fff;vertical-align:middle}
@media(max-width:820px){.lgb span{display:none}.lgb{padding:8px 12px!important}.uchip b{display:none}.uchip{padding:5px 8px}}
.hero.car:after{display:none}.hero .sl{position:absolute;inset:0;display:flex;align-items:flex-end;padding:28px;opacity:0;transition:opacity .7s;pointer-events:none;isolation:isolate}.hero .sl.on{opacity:1;pointer-events:auto}.hero .sl:before{content:'';position:absolute;inset:0;z-index:-1;background:linear-gradient(0deg,rgba(8,8,18,.92),rgba(8,8,18,.1) 75%)}
.dots{position:absolute;bottom:12px;left:50%;transform:translateX(-50%);display:flex;gap:6px;z-index:3}.dots i{width:8px;height:8px;border-radius:8px;background:rgba(255,255,255,.4);cursor:pointer;transition:.3s}.dots i.on{width:22px;background:#fff}
.ann{background:var(--card);border:1px solid var(--main);border-radius:12px;padding:10px 14px;margin:10px 0;font-size:.88rem}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:10px 0}.dc{display:flex;align-items:center;gap:10px;padding:12px 14px;border-radius:var(--r);background:var(--card);border:1px solid var(--line);transition:.2s}.dc:hover{border-color:var(--main);transform:translateY(-3px)}.dc>span:first-child{font-size:1.8rem}.dc div{flex:1}.dc small{display:block;color:var(--muted);font-size:.78rem}
.st{display:inline-block;padding:1px 8px;border-radius:20px;background:var(--card2);font-size:.7rem;margin-inline-start:4px}
.xpb{height:8px;border-radius:8px;background:var(--bg);overflow:hidden;margin-bottom:6px}.xpb i{display:block;height:100%;background:linear-gradient(90deg,var(--main),var(--main2));transition:width .25s ease}
.xpmsg{font-size:.8rem;color:var(--muted)}
.lv{background:var(--main);color:#fff;border-radius:10px;padding:0 6px;font-size:.65rem}
.cm{display:flex;gap:10px;padding:10px 0;border-top:1px solid var(--line)}.cm small{color:var(--muted)}.cm p{color:var(--text)!important;margin-top:2px}.cav{width:34px;height:34px;border-radius:50%;display:grid;place-items:center;background:var(--card2);font-size:1.1rem;flex:none}.cx{color:#ff6b6b;font-size:.72rem}
.srt{margin-inline-start:8px;background:var(--card);color:var(--text);border:1px solid var(--line);border-radius:10px;padding:4px 8px;font:inherit;font-size:.78rem}
.ar{display:block;background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:16px;transition:.2s}.ar:hover{border-color:var(--main);transform:translateY(-4px)}.ar b{display:block;margin:6px 0}.ar small{color:var(--muted)}.ar .ae{font-size:2.2rem}
.art{max-width:760px;margin:auto}.art p{margin:12px 0;line-height:2}
.inp{width:100%;padding:10px 12px;border-radius:12px;border:1px solid var(--line);background:var(--bg);color:var(--text);font:inherit;outline:0;margin:8px 0}
.tg{display:flex;gap:10px;align-items:center;cursor:pointer}.tg input{accent-color:var(--main);width:18px;height:18px}
#ck{position:fixed;bottom:calc(14px + env(safe-area-inset-bottom,0px));inset-inline:14px;max-width:560px;margin:auto;background:var(--card2);border:1px solid var(--line);border-radius:16px;padding:12px 16px;display:none;align-items:center;gap:12px;z-index:50;font-size:.82rem}#ck a{color:var(--main)}
@media(max-width:820px){.two{grid-template-columns:1fr}.hero .sl{padding:18px}}
.pcb{position:absolute;top:-6px;left:-6px;background:var(--main2);color:#fff;border-radius:10px;font-size:.62rem;font-style:normal;padding:0 6px;font-weight:800}
.diag{background:#1a0d0d;border:1px solid #ff4d4d;border-radius:12px;padding:14px;margin-top:10px;font-size:.85rem;line-height:1.7}
.diag h4{color:#ff6b6b;margin-bottom:8px;font-size:.95rem}
.diag ul{padding-right:18px;margin:6px 0}.diag li{margin:4px 0;color:#ffb4b4}
.diag .fix{color:#8f8;font-weight:600}
.diag .btn{margin-top:8px;margin-inline-end:6px}
</style>
</head>
<body>
<header>
  <button class="ib" id="menu" aria-label="القائمة">☰</button>
  <a class="logo" href="#">🎮 PlayVerse</a>
  <div class="sbox"><i>🔍</i><input id="q" type="search" placeholder="ابحث بين الألعاب..." autocomplete="off"><div id="sug"></div></div>
  <span id="hacc" style="display:flex"></span>
  <button class="btn upb" id="up" style="padding:8px 16px;font-size:.85rem">＋ <span>انشر لعبة</span></button>
  <button class="ib" id="th" aria-label="الوضع">🌓</button>
</header>
<aside id="side"></aside>
<main id="app"></main>

<div class="md" id="md"><div class="mb">
 <button class="x" id="mx" aria-label="إغلاق">✕</button>
 <h2 id="mt">📤 انشر لعبتك</h2>
 <p class="sub">ارفع ملف index.html أولاً، ثم ملفات اللعبة. يتم فحص اللعبة تلقائياً قبل النشر.</p>
 <div class="fg">
  <div>
   <label class="fl">① ملف index.html (إلزامي) *</label>
   <div class="dz" id="dz1"><span class="badge-step">الخطوة 1</span><div style="font-size:2.2rem">📄</div><b id="dzt1">اسحب index.html هنا</b><small>الملف الرئيسي الذي يفتح اللعبة</small></div>
   <input type="file" id="fi1" accept=".html,.htm" hidden>

   <label class="fl" style="margin-top:14px">② ملفات اللعبة (مجلد كامل، ملفات، أو zip)</label>
   <div class="dz" id="dz2"><span class="badge-step">الخطوة 2</span><div style="font-size:2.2rem">📦</div><b id="dzt2">اسحب ملفات اللعبة هنا</b><small>اسحب مجلد اللعبة كاملاً أو أي ملفات (Build, TemplateData, StreamingAssets...) أو zip</small></div>
   <div style="display:flex;gap:8px;margin-top:8px;flex-wrap:wrap"><button class="btn g" id="pf1" type="button" style="padding:7px 14px;font-size:.82rem">📁 اختر مجلداً</button><button class="btn g" id="pf2" type="button" style="padding:7px 14px;font-size:.82rem">📄 اختر ملفات / zip</button><button class="btn g d" id="pf3" type="button" style="padding:7px 14px;font-size:.82rem">🗑 مسح</button></div>
   <input type="file" id="fi2" multiple hidden><input type="file" id="fi3" webkitdirectory multiple hidden>

   <div class="inf" id="inf"></div>

   <label class="fl" style="margin-top:14px">③ صورة الغلاف (16:9)</label>
   <div class="cvd" id="cvd"><img id="cvp" alt=""><span id="cvt">🖼️ اضغط للاختيار</span></div>
   <input type="file" id="cvf" accept="image/*" hidden>

   <label class="fl" style="margin-top:14px">④ لقطات (حتى 4)</label>
   <button class="btn g" id="ssb" style="padding:7px 14px;font-size:.82rem" type="button">＋ أضف لقطات</button>
   <input type="file" id="ssf" accept="image/*" multiple hidden>
   <div class="sp" id="ssp"></div>
  </div>
  <div>
   <div class="fr"><div><label class="fl">اسم اللعبة *</label><input type="text" id="ft" maxlength="40"></div><div><label class="fl">أيقونة</label><input type="text" id="fe" maxlength="2" placeholder="🎮"></div></div>
   <div class="fr2"><div><label class="fl">التصنيف</label><input type="text" id="fc" list="cl" placeholder="مغامرات"><datalist id="cl"></datalist></div>
   <div><label class="fl">الاتجاه</label><select id="fo"><option value="l">أفقي</option><option value="p">عمودي</option></select></div></div>
   <label class="fl">وصف مختصر</label><input type="text" id="fs" maxlength="120">
   <label class="fl">وصف كامل</label><textarea id="fd" maxlength="1200"></textarea>
   <label class="fl">طريقة اللعب</label><textarea id="fh"></textarea>
   <label class="fl">أدوات التحكم</label>
   <div class="cl"><label><input type="checkbox" class="ctl" value="kb">⌨️ لوحة المفاتيح</label><label><input type="checkbox" class="ctl" value="ms">🖱️ الماوس</label><label><input type="checkbox" class="ctl" value="tc">👆 اللمس</label><label><input type="checkbox" class="ctl" value="gp">🎮 يد التحكم</label></div>
   <div class="fr2"><div><label class="fl">وسوم</label><input type="text" id="fg" placeholder="سريع، ممتع"></div><div><label class="fl">المطوّر</label><input type="text" id="fa" maxlength="30"></div></div>
   <button class="btn" id="fp" style="width:100%;margin-top:16px;padding:13px">🔍 فحص ونشر اللعبة</button>
  </div>
 </div>
 <p class="note">⚠️ يتم فحص اللعبة تلقائياً. الألعاب تُحفظ في متصفحك فقط. لضمان عمل Unity WebGL، استخدم خادماً محلياً مثل <b>unity-serve</b>.</p>
</div></div>
<div id='ck'><span>🍪 نستخدم ملفات تعريف الارتباط. <a href='#privacy'>سياسة الخصوصية</a></span><button class='btn' id='cka' style='padding:7px 16px;font-size:.82rem'>موافق</button></div>
<div id="lb"><img alt=""></div>
<div id="toast"></div>

<script>
'use strict';

/* ============================================================
   الإعدادات العامة
   ============================================================ */
const ADMIN_CODE="112233445566";
const SITE={name:"PlayVerse",email:"your-email@example.com"};
let CFG={approval:true,announce:'',hidden:[],hot:[]};
try{const s=localStorage.getItem('pv_cfg');if(s)Object.assign(CFG,JSON.parse(s))}catch(e){}

const CTL={kb:'⌨️ لوحة المفاتيح',ms:'🖱️ الماوس',tc:'👆 اللمس',gp:'🎮 يد التحكم'};
const cid=c=>'c'+[...c].reduce((a,x)=>(a*31+x.charCodeAt(0))>>>0,7).toString(36);
const CI={"أركيد":"🕹️","مغامرات":"🗺️","ألغاز":"🧩","سباق":"🏁","رياضة":"⚽","أكشن":"💥"};

const ALL=[
 {id:"circle-rush",title:"زحمة الدوائر",cat:"أركيد",emoji:"🎯",thumb:"",demo:"circle",date:"2026-11-20",seed:48210,hot:1,desc:"اضغط على الدوائر الملونة قبل أن تختفي!",long:"لعبة سريعة مدتها 30 ثانية.",how:["اضغط الدائرة لتجمع نقطة.","كن سريعاً."],author:"PlayVerse",tags:["سريع"],ctl:["ms","tc"],ori:"l"},
 {id:"snake",title:"الثعبان",cat:"أركيد",emoji:"🐍",thumb:"",demo:"snake",date:"2026-11-26",seed:31500,hot:0,desc:"كُل التفاحة وكبّر ثعبانك.",long:"اللعبة الكلاسيكية.",how:["الأسهم للحركة.","لا تصطدم."],author:"PlayVerse",tags:["كلاسيكي"],ctl:["kb","tc"],ori:"p"},
 {id:"memory-flip",title:"ذاكرة الأزواج",cat:"ألغاز",emoji:"🧠",thumb:"",demo:"memory",date:"2026-11-29",seed:12700,hot:0,desc:"طابق الأزواج بأقل حركات.",long:"لعبة ذاكرة.",how:["اضغط بطاقتين."],author:"PlayVerse",tags:["ذاكرة"],ctl:["ms","tc"],ori:"l"},
 {id:"tic-tac-toe",title:"إكس أو",cat:"ألغاز",emoji:"❌",thumb:"",demo:"ttt",date:"2026-11-30",seed:20400,hot:0,desc:"تحدَّ ذكاءً اصطناعياً.",long:"إكس أو ضد AI.",how:["اضغط خانة."],author:"PlayVerse",tags:["ذكاء"],ctl:["ms","tc"],ori:"p"},
 {id:"reaction",title:"اختبار رد الفعل",cat:"أركيد",emoji:"⚡",thumb:"",demo:"react",date:"2026-11-27",seed:9800,hot:0,desc:"قِس سرعتك بالميلي ثانية.",long:"اختبار سرعة.",how:["اضغط عند الأخضر."],author:"PlayVerse",tags:["سرعة"],ctl:["ms","tc"],ori:"l"}
];
const GAMES=[];
const PAGES={
 about:["من نحن","<p>"+SITE.name+" منصة ألعاب متصفح مجانية.</p>"],
 privacy:["سياسة الخصوصية","<p>نحترم خصوصيتك. نخزّن تفضيلاتك على جهازك فقط.</p>"],
 terms:["شروط الاستخدام","<p>الألعاب للاستخدام الشخصي والترفيه.</p>"],
 contact:["اتصل بنا","<p>📧 <b>"+SITE.email+"</b></p>"]
};
const DEMOS={
memory:`<!DOCTYPE html><html><body style="margin:0;background:#12131f;color:#fff;font-family:Arial;display:flex;flex-direction:column;align-items:center;justify-content:center;height:100vh;user-select:none"><div id=i style="margin-bottom:10px;font-size:18px">الحركات: 0</div><div id=g style="display:grid;grid-template-columns:repeat(4,1fr);gap:10px;width:min(90vw,70vh)"></div><script>var E='🍎🍌🍇🍒🍉🥝🍑🍋'.match(/./gu),a=E.concat(E).sort(function(){return Math.random()-.5}),o=[],m=0,done=0,g=document.getElementById('g');a.forEach(function(e){var c=document.createElement('div');c.style.cssText='aspect-ratio:1;border-radius:14px;background:#7c5cff;display:grid;place-items:center;font-size:min(9vw,8vh);cursor:pointer';c.onclick=function(){if(o.length>1||c.dataset.u)return;c.dataset.u=1;c.style.background='#232640';c.textContent=e;o.push(c);if(o.length==2){m++;document.getElementById('i').textContent='الحركات: '+m;if(o[0].textContent==o[1].textContent){o=[];if(++done==8)document.getElementById('i').textContent='🎉 أنهيتها في '+m+' حركة!'}else setTimeout(function(){o.forEach(function(x){x.textContent='';x.style.background='#7c5cff';delete x.dataset.u});o=[]},700)}};g.appendChild(c)});<\/script></body></html>`,
ttt:`<!DOCTYPE html><html><body style="margin:0;background:#12131f;color:#fff;font-family:Arial;display:flex;flex-direction:column;align-items:center;justify-content:center;height:100vh;user-select:none"><div id=i style="font-size:20px;margin-bottom:12px">دورك (❌)</div><div id=g style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;width:min(85vw,55vh)"></div><button onclick="location.reload()" style="margin-top:14px;padding:8px 22px;border:0;border-radius:10px;background:#7c5cff;color:#fff;font-size:16px">جديدة</button><script>var b=Array(9).fill(''),L=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]],over=0,g=document.getElementById('g'),cs=[];function w(b){for(var i=0;i<8;i++){var l=L[i];if(b[l[0]]&&b[l[0]]==b[l[1]]&&b[l[0]]==b[l[2]])return b[l[0]]}return b.indexOf('')<0?'T':''}function mm(b,p){var r=w(b);if(r=='O')return 1;if(r=='X')return-1;if(r=='T')return 0;var best=p=='O'?-2:2;for(var i=0;i<9;i++)if(!b[i]){b[i]=p;var s=mm(b,p=='O'?'X':'O');b[i]='';if(p=='O'?s>best:s<best)best=s}return best}function ai(){var bi=-1,bs=-2;for(var i=0;i<9;i++)if(!b[i]){b[i]='O';var s=mm(b,'X');b[i]='';if(s>bs){bs=s;bi=i}}b[bi]='O'}function draw(){cs.forEach(function(c,i){c.textContent=b[i]=='X'?'❌':b[i]=='O'?'⭕':''});var r=w(b);if(r){over=1;document.getElementById('i').textContent=r=='X'?'🎉 فزت!':r=='O'?'🤖 فاز':'🤝 تعادل'}}for(var i=0;i<9;i++)(function(i){var c=document.createElement('div');c.style.cssText='aspect-ratio:1;border-radius:14px;background:#232640;display:grid;place-items:center;font-size:min(14vw,10vh);cursor:pointer';c.onclick=function(){if(over||b[i])return;b[i]='X';draw();if(!over){ai();draw()}};cs.push(c);g.appendChild(c)})(i);<\/script></body></html>`,
react:`<!DOCTYPE html><html><body id=b style="margin:0;height:100vh;display:grid;place-items:center;background:#c0392b;color:#fff;font-family:Arial;text-align:center;user-select:none;cursor:pointer"><div><div id=t style="font-size:34px;font-weight:bold">اضغط للبدء</div><div id=s style="margin-top:12px;font-size:18px"></div></div><script>var st=0,tm,go=0,best=0,bd=document.getElementById('b'),t=document.getElementById('t'),s=document.getElementById('s');bd.onpointerdown=function(){if(st==0||st==3){st=1;bd.style.background='#c0392b';t.textContent='انتظر...';s.textContent='';tm=setTimeout(function(){st=2;go=Date.now();bd.style.background='#27ae60';t.textContent='اضغط!'},1500+Math.random()*3000)}else if(st==1){clearTimeout(tm);st=3;t.textContent='مبكر! 😅';s.textContent='اضغط مجدداً'}else if(st==2){var d=Date.now()-go;st=3;bd.style.background='#2980b9';best=best?Math.min(best,d):d;t.textContent=d+' ms';s.textContent='أفضل: '+best+' ms'}};<\/script></body></html>`,
circle:`<!DOCTYPE html><html><body style="margin:0;background:#12131f;color:#fff;font-family:Arial;overflow:hidden;user-select:none;touch-action:manipulation"><div style="position:absolute;top:10px;width:100%;text-align:center;font-size:20px;z-index:2">النقاط: <b id=s>0</b> | الوقت: <b id=t>30</b></div><div id=c style="position:absolute;inset:0"></div><script>var s=0,t=30,run=1,c=document.getElementById('c');function sp(){if(!run)return;var d=document.createElement('div'),z=46+Math.random()*44;d.style.cssText='position:absolute;border-radius:50%;cursor:pointer;box-shadow:0 0 24px currentColor;color:hsl('+Math.random()*360+',90%,62%);background:currentColor;width:'+z+'px;height:'+z+'px;left:'+Math.random()*(innerWidth-z)+'px;top:'+(50+Math.random()*(innerHeight-z-50))+'px';d.onpointerdown=function(){s++;document.getElementById('s').textContent=s;d.remove()};c.appendChild(d);setTimeout(function(){d.remove()},1000);setTimeout(sp,380)}sp();var i=setInterval(function(){t--;document.getElementById('t').textContent=t;if(t<=0){run=0;clearInterval(i);c.innerHTML='<div style="text-align:center;margin-top:18vh;font-size:30px">انتهى! 🎉<br>نتيجتك: '+s+'<br><br><button onclick="location.reload()" style="font-size:18px;padding:10px 26px;border-radius:12px;border:0;background:#7c5cff;color:#fff">العب</button></div>'}},1000);<\/script></body></html>`,
snake:`<!DOCTYPE html><html><body style="margin:0;background:#12131f;display:grid;place-items:center;height:100vh;touch-action:none;overflow:hidden"><canvas id=c></canvas><script>var c=document.getElementById('c'),x=c.getContext('2d'),N=20,Z,s,d,nd,f,sc,dead;function fit(){Z=Math.floor(Math.min(innerWidth,innerHeight)/N);c.width=c.height=Z*N}function food(){f=[Math.random()*N|0,Math.random()*N|0]}function init(){s=[[10,10],[9,10],[8,10]];d=[1,0];nd=d;sc=0;dead=0;food()}function turn(a,b){if(a!==-d[0]||b!==-d[1])nd=[a,b]}onkeydown=function(e){var k=e.key;if(k=='ArrowLeft')turn(-1,0);if(k=='ArrowRight')turn(1,0);if(k=='ArrowUp')turn(0,-1);if(k=='ArrowDown')turn(0,1);if(dead&&k==' ')init()};var tx,ty;ontouchstart=function(e){tx=e.touches[0].clientX;ty=e.touches[0].clientY;if(dead)init()};ontouchend=function(e){var a=e.changedTouches[0].clientX-tx,b=e.changedTouches[0].clientY-ty;if(Math.abs(a)>Math.abs(b))turn(a>0?1:-1,0);else turn(0,b>0?1:-1)};function step(){if(dead)return;d=nd;var h=[s[0][0]+d[0],s[0][1]+d[1]];if(h[0]<0||h[1]<0||h[0]>=N||h[1]>=N||s.some(function(p){return p[0]==h[0]&&p[1]==h[1]}))dead=1;else{s.unshift(h);if(h[0]==f[0]&&h[1]==f[1]){sc++;food()}else s.pop()}}function draw(){x.fillStyle='#1a1c2b';x.fillRect(0,0,c.width,c.height);x.fillStyle='#ff5c93';x.beginPath();x.arc(f[0]*Z+Z/2,f[1]*Z+Z/2,Z/2.4,0,7);x.fill();s.forEach(function(p,i){x.fillStyle=i?'#7c5cff':'#b9a8ff';x.fillRect(p[0]*Z+1,p[1]*Z+1,Z-2,Z-2)});x.fillStyle='#fff';x.font='16px Arial';x.fillText('النقاط: '+sc,8,20);if(dead){x.font='20px Arial';x.textAlign='center';x.fillText('انتهت - المس أو مسافة',c.width/2,c.height/2);x.textAlign='left'}}fit();init();onresize=fit;setInterval(function(){step();draw()},120);<\/script></body></html>`};

/* ============================================================
   أدوات مساعدة آمنة
   ============================================================ */
const $=s=>document.querySelector(s);
const $$=s=>document.querySelectorAll(s);
const app=$('#app'),side=$('#side');
const esc=s=>String(s==null?'':s).replace(/[&<>"']/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]));
const fmt=n=>{n=+n||0;return n>=1000?(n/1000).toFixed(n>=10000?0:1)+'K':String(n)};
const go=h=>{try{location.hash=h}catch(e){}};
const debounce=(fn,ms=200)=>{let t;return(...a)=>{clearTimeout(t);t=setTimeout(()=>fn(...a),ms)}};
const sleep=ms=>new Promise(r=>setTimeout(r,ms));
const safeRun=(fn,label)=>{try{return fn()}catch(e){console.warn('['+label+']',e);return null}};

/* ============================================================
   الحالة العامة
   ============================================================ */
let U=null;
let S={likes:{},fav:[],recent:[],plays:{}};
const skey=()=>'pv'+(U&&U.id?':'+U.id:'');
function loadS(){S={likes:{},fav:[],recent:[],plays:{}};
 try{const raw=localStorage.getItem(skey());if(raw)S=Object.assign(S,JSON.parse(raw))}catch(e){}
 if(!Array.isArray(S.fav))S.fav=[];
 if(!Array.isArray(S.recent))S.recent=[];
 if(typeof S.likes!=='object'||!S.likes)S.likes={};
 if(typeof S.plays!=='object'||!S.plays)S.plays={};
}
const save=()=>{try{localStorage.setItem(skey(),JSON.stringify(S))}catch(e){console.warn('save',e)}};
const plays=g=>{const base=+g.seed||0;const extra=S.plays&&S.plays[g.id]?+S.plays[g.id]:0;return base+extra};
const hue=t=>[...String(t||'')].reduce((a,c)=>a+c.charCodeAt(0),0)*37%360;
const grad=g=>`linear-gradient(135deg,hsl(${hue(g.id)},75%,52%),hsl(${(hue(g.id)+55)%360},80%,38%))`;
const bgOf=g=>g.thumb?`url(${g.thumb}) center/cover`:grad(g);
const isNew=g=>{try{return(Date.now()-new Date(g.date))/864e5<30}catch(e){return false}};

let CATS=[];
function calcCats(){
 GAMES.length=0;
 ALL.forEach(g=>{
  const s=g.status||'live';
  if(s==='live'&&!CFG.hidden.includes(g.id))GAMES.push(g);
 });
 CATS=[...new Set(GAMES.map(g=>g.cat).filter(Boolean))];
}

/* Toast محسّن — يمنع التراكم */
let toastTimer=null;
function toast(m){
 const t=$('#toast');if(!t)return;
 t.textContent=m;
 t.classList.add('s');
 clearTimeout(toastTimer);
 toastTimer=setTimeout(()=>t.classList.remove('s'),2600);
}

/* ============================================================
   حماية IndexedDB
   ============================================================ */
let idbPromise=null,idbFailed=false;
const idb=()=>{
 if(idbFailed)return Promise.reject(new Error('IndexedDB غير متاح'));
 if(idbPromise)return idbPromise;
 idbPromise=new Promise((ok,no)=>{
  let r;
  try{r=indexedDB.open('pv-games5',1)}
  catch(e){idbFailed=true;return no(e)}
  r.onupgradeneeded=()=>{
   const d=r.result;
   try{
    if(!d.objectStoreNames.contains('meta'))d.createObjectStore('meta',{keyPath:'id'});
    if(!d.objectStoreNames.contains('files'))d.createObjectStore('files');
   }catch(e){console.warn('upgrade',e)}
  };
  r.onsuccess=()=>{
   const db=r.result;
   db.onversionchange=()=>{try{db.close()}catch(e){}};
   ok(db)
  };
  r.onerror=()=>{idbFailed=true;no(r.error)};
  r.onblocked=()=>{console.warn('IDB blocked')};
 });
 return idbPromise;
};

const RNG=id=>IDBKeyRange.bound(id+'/',id+'/\uffff');

/* ============================================================
   MIME + كشف الضغط
   ============================================================ */
const MT={html:'text/html',htm:'text/html',js:'text/javascript',mjs:'text/javascript',css:'text/css',json:'application/json',wasm:'application/wasm',png:'image/png',jpg:'image/jpeg',jpeg:'image/jpeg',gif:'image/gif',svg:'image/svg+xml',webp:'image/webp',mp3:'audio/mpeg',ogg:'audio/ogg',wav:'audio/wav',txt:'text/plain',xml:'text/xml',ttf:'font/ttf',woff:'font/woff',woff2:'font/woff2',ico:'image/x-icon',unityweb:'application/octet-stream',data:'application/octet-stream',mem:'application/octet-stream',bin:'application/octet-stream'};
const mime=p=>MT[String(p||'').toLowerCase().split('.').pop()]||'application/octet-stream';

const isGzip=h=>h&&h.length>=2&&h[0]===0x1f&&h[1]===0x8b;
function looksCompressed(h){
 if(!h||h.length<2)return null;
 if(isGzip(h))return 'gzip';
 const hints=[0x0B,0x1B,0x21,0x5B,0x8B,0x9B,0xCB,0xDB];
 if(hints.includes(h[0]))return 'brotli';
 return null;
}

/* ============================================================
   تحميل السكربتات + فك الضغط
   ============================================================ */
function loadScript(src,name){
 if(window[name])return Promise.resolve(window[name]);
 return new Promise((ok,no)=>{
  const s=document.createElement('script');
  s.src=src;s.crossOrigin='anonymous';
  const t=setTimeout(()=>{no(new Error('timeout: '+name))},15000);
  s.onload=()=>{clearTimeout(t);ok(window[name])};
  s.onerror=()=>{clearTimeout(t);no(new Error('تعذر تحميل: '+src))};
  document.head.appendChild(s);
 });
}

async function gunzip(b){
 if(!window.DecompressionStream){
  const pako=await loadScript('https://cdn.jsdelivr.net/npm/pako@2.1.0/dist/pako.min.js','pako');
  try{return new Blob([pako.ungzip(new Uint8Array(await b.arrayBuffer()))])}catch(e){throw new Error('Gzip تالف')}
 }
 try{return await new Response(b.stream().pipeThrough(new DecompressionStream('gzip'))).blob()}
 catch(e){throw new Error('Gzip: '+e.message)}
}

/* ===== فك Brotli: عدة مصادر، يجرّبها بالترتيب حتى ينجح أحدها ===== */
const wasmSrc=(host,v)=>({t:'wasm',id:host+v,js:`https://${host}/brotli-wasm@${v}/pkg.web/brotli_wasm.js`,wasm:`https://${host}/brotli-wasm@${v}/pkg.web/brotli_wasm_bg.wasm`});
const BR_SRCS=[
 wasmSrc('cdn.jsdelivr.net/npm','3.0.1'),
 wasmSrc('unpkg.com','3.0.1'),
 wasmSrc('cdn.jsdelivr.net/npm','2.0.1'),
 wasmSrc('unpkg.com','2.0.1'),
 wasmSrc('cdn.jsdelivr.net/npm','1.3.1'),
 {t:'js',id:'gh-decode',url:'https://cdn.jsdelivr.net/gh/google/brotli@1.0.9/js/decode.min.js'},
 {t:'js',id:'npm-decode',url:'https://cdn.jsdelivr.net/npm/brotli@1.3.2/build/decode.min.js'}
];
const BR_CACHE=new Map();
let BRDEC=null;
function brLoad(src){
 if(BR_CACHE.has(src.id))return BR_CACHE.get(src.id);
 const pr=(async()=>{
  if(src.t==='wasm'){
   const m=await import(/* @vite-ignore */src.js);
   const init=m.default;
   if(typeof init==='function')await init(src.wasm);
   const dec=m.decompress||(m.default&&m.default.decompress);
   if(typeof dec!=='function')throw new Error('لا توجد دالة decompress');
   return u8=>{const o=dec(u8);return o instanceof Uint8Array?o:new Uint8Array(o)};
  }
  await loadScript(src.url,'BrotliDecode');
  if(typeof window.BrotliDecode!=='function')throw new Error('BrotliDecode غير معرّفة');
  return u8=>{const o=window.BrotliDecode(new Int8Array(u8.buffer,u8.byteOffset,u8.length));return new Uint8Array(o.buffer,o.byteOffset,o.length)};
 })();
 BR_CACHE.set(src.id,pr);
 return pr;
}
const brCheck=p=>/\.wasm$/i.test(p)?(u=>u[0]===0&&u[1]===0x61&&u[2]===0x73&&u[3]===0x6d):((/\.data$/i.test(p)&&(!p.includes('/')||/^Build\//i.test(p)))?(u=>u[0]===0x55&&u[1]===0x6e&&u[2]===0x69):null);
async function unbr(b,check){
 if(window.DecompressionStream){
  try{return await new Response(b.stream().pipeThrough(new DecompressionStream('brotli'))).blob()}
  catch(e){/* غير مدعوم في هذا المتصفح */}
 }
 const buf=new Uint8Array(await b.arrayBuffer());
 if(BRDEC){
  try{const o=BRDEC(buf);if(o&&o.length&&(!check||check(o)))return new Blob([o])}catch(e){console.warn('brotli cached',e)}
  BRDEC=null;
 }
 const errs=[];
 for(const s of BR_SRCS){
  try{
   const f=await brLoad(s);const out=f(buf);
   if(!out||!out.length)throw new Error('ناتج فارغ');
   if(check&&!check(out))throw new Error('ناتج غير صالح');
   BRDEC=f;return new Blob([out]);
  }catch(e){console.warn('brotli',s.id,e);errs.push(s.id+': '+((e&&e.message)||e))}
 }
 throw new Error(errs.join(' | '));
}

const loadJSZip=()=>window.JSZip?Promise.resolve(window.JSZip):loadScript('https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js','JSZip');

const imgURL=(f,W,H)=>new Promise(ok=>{
 const im=new Image(),u=URL.createObjectURL(f);
 const t=setTimeout(()=>{URL.revokeObjectURL(u);ok('')},10000);
 im.onload=()=>{
  clearTimeout(t);
  try{
   const c=document.createElement('canvas');c.width=W;c.height=H;
   const k=Math.max(W/im.width,H/im.height),w=im.width*k,h=im.height*k;
   c.getContext('2d').drawImage(im,(W-w)/2,(H-h)/2,w,h);
   ok(c.toDataURL('image/jpeg',.85))
  }catch(e){ok('')}
  finally{URL.revokeObjectURL(u)}
 };
 im.onerror=()=>{clearTimeout(t);URL.revokeObjectURL(u);ok('')};
 im.src=u;
});

/* ============================================================
   تحميل الألعاب المحفوظة
   ============================================================ */
async function loadSaved(){
 try{
  const db=await idb();
  const all=await new Promise(ok=>{
   const r=db.transaction('meta').objectStore('meta').getAll();
   r.onsuccess=()=>ok(r.result||[]);
   r.onerror=()=>ok([]);
  });
  all.forEach(m=>{
   if(!m||!m.id)return;
   if(!ALL.some(g=>g.id===m.id))ALL.push(m);
  });
  calcCats();
 }catch(e){console.warn('loadSaved',e)}
}

/* ============================================================
   عرض الألعاب والواجهة الرئيسية
   ============================================================ */
function tile(g){
 const img=g.thumb?`<img src="${esc(g.thumb)}" alt="${esc(g.title)}" loading="lazy">`:'';
 return `<a class="tile" href="#game-${esc(g.id)}"><div class="th" style="background:${grad(g)}">${img}${g.thumb?'':`<em>${esc(g.emoji||'🎮')}</em>`}</div>${isHot(g)?'<span class="badge">🔥 رائج</span>':isNew(g)?'<span class="badge">جديد</span>':''}<div class="nm">${esc(g.title)}<small>${esc(g.cat||'لعبة')} • ${fmt(plays(g))}</small></div></a>`;
}
const rowOf=(t,l,href)=>l.length?`<div class="rh"><h2>${t}</h2>${href?`<a href="${href}">عرض الكل ←</a>`:''}</div><div class="row">${l.map(tile).join('')}</div>`:'';

function nav(cur){
 const it=(h,i,t)=>`<a class="nv ${cur===h?'on':''}" href="#${h}"><span>${i}</span>${t}</a>`;
 side.innerHTML=
  it('','🏠','الرئيسية')+
  it('new','✨','جديد')+
  it('top','🔥','الأكثر لعباً')+
  it('fav','❤️','المفضلة')+
  it('recent','🕘','لعبت مؤخراً')+
  it('news','📰','الأخبار')+
  it('leaders','🏆','المتصدرون')+
  (U&&U.role==='dev'?it('studio','🧑‍💻','استوديو المطور'):it('mine','📤','ألعابي'))+
  (U?it('profile','👤','حسابي'):it('login','🔑','دخول'))+
  '<h4>التصنيفات</h4>'+
  CATS.map(c=>it('cat-'+cid(c),CI[c]||'🎮',c)).join('')+
  '<h4>الموقع</h4>'+
  (ADM?it('admin','🛡️','لوحة الإدارة'):'')+
  it('about','ℹ️','من نحن')+
  it('contact','✉️','اتصل بنا');
 side.classList.remove('open');
}

const foot=()=>`<footer><a href="#about">من نحن</a><a href="#privacy">الخصوصية</a><a href="#terms">الشروط</a><a href="#news">الأخبار</a><a href="#contact">اتصل</a><a href="#admin" style="opacity:.45">🔐</a><p style="margin-top:8px">© ${new Date().getFullYear()} ${SITE.name}</p></footer>`;

function heroHTML(){
 const l=[...GAMES.filter(isHot),...[...GAMES].sort((a,b)=>plays(b)-plays(a))].filter((g,i,a)=>a.indexOf(g)===i).slice(0,4);
 if(!l.length)return '';
 return `<div class='hero car'>${l.map((f,i)=>`<div class='sl ${i?'':'on'}'><div class='bg' style='background:${bgOf(f)}'></div>${f.thumb?'':`<div class='big'>${esc(f.emoji||'🎮')}</div>`}<div><span class='tag'>${i?'⭐ مختارة':'🔥 لعبة اليوم'}</span><h1>${esc(f.title)}</h1><p>${esc(f.desc||'')}</p><a class='btn' href='#game-${esc(f.id)}'>▶ العب الآن</a></div></div>`).join('')}<div class='dots'>${l.map((_,i)=>`<i class='${i?'':'on'}' data-i='${i}'></i>`).join('')}</div></div>`;
}

let HT=0;
function startHero(){
 clearInterval(HT);
 const s=[...document.querySelectorAll('.hero .sl')],d=[...document.querySelectorAll('.hero .dots i')];
 if(s.length<2)return;
 let k=0;
 const show=n=>{k=n;s.forEach((e,i)=>e.classList.toggle('on',i===n));d.forEach((e,i)=>e.classList.toggle('on',i===n))};
 d.forEach((e,i)=>e.onclick=()=>show(i));
 HT=setInterval(()=>show((k+1)%s.length),5500);
}

function homeExtras(){
 const d=daily();
 const top=Object.values(users()).filter(u=>!u.banned).sort((a,b)=>(b.xp||0)-(a.xp||0)).slice(0,3);
 return `${ADM&&pc()?`<a class='ann' href='#admin' style='display:block;border-color:#ffb454'>⏳ ${pc()} لعبة بانتظار المراجعة.</a>`:''}
 ${CFG.announce?`<div class='ann'>📢 ${esc(CFG.announce)}</div>`:''}
 <div class='two'>
  ${d?`<a class='dc' href='#game-${esc(d.id)}'><span>🎯</span><div><b>تحدي اليوم</b><small>«${esc(d.title)}» +25 XP${U&&U.daily===today()?' ✅':''}</small></div><span class='btn'>العب</span></a>`:''}
  <a class='dc' href='#leaders'><span>🏆</span><div><b>المتصدرون</b><small>${top.length?top.map(u=>esc(u.avatar)+' '+esc(u.name)).join(' • '):'كن أولهم'}</small></div><span class='btn g'>عرض</span></a>
 </div>`;
}

function home(){
 document.title=SITE.name+" - ألعاب مجانية";
 if(!GAMES.length){
  app.innerHTML=`<div class="empty"><b>🎮</b>لا توجد ألعاب<br><button class="btn" onclick="openUp()">انشر أول لعبة</button></div>`;
  return;
 }
 app.innerHTML=`<div class="fade">${heroHTML()}
 <div class="dzb" onclick="openUp()"><span>📤</span><div><b>مطور ألعاب؟ ارفع لعبتك الآن</b><small>index.html + ملفات اللعبة (Unity WebGL مدعوم)</small></div><span class="btn">انشر لعبة</span></div>
 <div class="chips" style="margin-top:12px">${CATS.map(c=>`<a class="chip" href="#cat-${cid(c)}">${CI[c]||'🎮'} ${esc(c)}</a>`).join('')}</div>
 ${homeExtras()}
 ${rowOf('🔥 الأكثر لعباً',[...GAMES].sort((a,b)=>plays(b)-plays(a)),'#top')}
 ${rowOf('✨ جديد',[...GAMES].sort((a,b)=>new Date(b.date)-new Date(a.date)),'#new')}
 ${CATS.map(c=>rowOf((CI[c]||'🎮')+' '+esc(c),GAMES.filter(g=>g.cat===c),'#cat-'+cid(c))).join('')}
 ${newsRow()}${foot()}</div>`;
}

let LASTL=[];
function list(t,l,msg){
 LASTL=l;
 document.title=t+" - "+SITE.name;
 const sortSel=l.length>1?`<select id="srt" class="srt"><option value="">ترتيب</option><option value="new">الأحدث</option><option value="top">الأكثر لعباً</option><option value="az">الاسم</option></select>`:'';
 app.innerHTML=`<div class="fade"><div class="rh"><h2>${t}</h2><span style="color:var(--muted);font-size:.85rem">${l.length} لعبة${sortSel}</span></div>${l.length?`<div class="grid" id="lg">${l.map(tile).join('')}</div>`:`<div class="empty"><b>🫥</b>${esc(msg||'لا توجد ألعاب')}<br><button class="btn" onclick="openUp()">＋ انشر لعبة</button></div>`}${foot()}</div>`;
}

/* ============================================================
   صفحة اللعبة
   ============================================================ */
function game(id){
 const g=ALL.find(x=>x.id===id);
 if(!g||!canView(g)){home();return}
 document.title=g.title+" - "+SITE.name;
 const l=S.likes[id],fv=S.fav.includes(id);
 const sim=GAMES.filter(x=>x.id!==id).sort((a,b)=>(b.cat===g.cat)-(a.cat===g.cat)).slice(0,6);
 app.innerHTML=`<div class="fade">${statusBanner(g)}<div class="gp"><div>
 <div class="pl ${g.ori==='p'?'pt':''}" id="pl"><div class="cover" id="cv" style="background:${g.thumb?`linear-gradient(rgba(0,0,0,.4),rgba(0,0,0,.7)),${bgOf(g)}`:grad(g)}">${g.thumb?'':`<div class="ic">${esc(g.emoji||'🎮')}</div>`}<h2>${esc(g.title)}</h2><button class="btn" id="go">▶ ابدأ اللعب</button></div></div>
 <div class="bar">
  <button class="btn g ${l==1?'on':''}" id="lk">👍 <span>${fmt(Math.round((g.seed||0)/40)+(l==1?1:0))}</span></button>
  <button class="btn g ${l==-1?'on':''}" id="dl">👎</button>
  <button class="btn g ${fv?'on':''}" id="fv">${fv?'❤️':'🤍'} مفضلة</button>
  <button class="btn g" id="sh">🔗 مشاركة</button>
  <button class="btn g" id="rl">↻</button>
  ${canManage(g)?'<button class="btn g" id="eg">✏️</button><button class="btn g d" id="dg">🗑</button>':''}
  <button class="btn" id="fs">⛶ ملء</button>
 </div>
 <div class="box" id="glog" style="display:none"></div>
 <div class="box"><h3>عن ${esc(g.title)}</h3><p>${esc(g.desc||'')}</p>${g.long?`<p class="pre">${esc(g.long)}</p>`:''}<div class="stats"><span>🎮 <b>${fmt(plays(g))}</b></span><span>📂 <b>${esc(g.cat||'')}</b></span><span>👤 <b>${esc(g.author||'')}</b></span></div>
 ${(g.ctl&&g.ctl.length)||(g.tags&&g.tags.length)?`<div class="chips" style="margin-top:10px">${(g.ctl||[]).map(c=>`<span class="chip">${CTL[c]||c}</span>`).join('')}${(g.tags||[]).map(t=>`<span class="chip">#${esc(t)}</span>`).join('')}</div>`:''}</div>
 ${g.shots&&g.shots.length?`<div class="box"><h3>لقطات</h3><div class="shots">${g.shots.map(s=>`<img src="${esc(s)}" alt="">`).join('')}</div></div>`:''}
 <div class="box"><h3>طريقة اللعب</h3><ul>${(g.how||[]).map(h=>`<li>${esc(h)}</li>`).join('')}</ul></div>
 ${commentsHTML(g)}</div>
 <div class="side"><div class="ad">إعلان</div><div class="rh" style="margin-top:0"><h2>مشابهة</h2></div><div class="grid">${sim.map(tile).join('')}</div></div></div>${foot()}</div>`;
 
 const pl=$('#pl');let started=0;
 const start=async()=>{
  if(g.up){
   const result=await diagnose(g);
   if(!result.ok){
    pl.innerHTML=`<div class="diag"><h4>⚠️ تعذر تشغيل اللعبة</h4><p>${esc(result.reason)}</p>${result.fixes&&result.fixes.length?`<ul>${result.fixes.map(f=>`<li class="fix">${esc(f)}</li>`).join('')}</ul>`:''}<p style="margin-top:10px"><button class="btn g" onclick="location.reload()">↻ إعادة</button> <button class="btn" onclick="location.hash=''">← الرئيسية</button></p></div>`;
    return;
   }
   if(result.fixes&&result.fixes.length)toast(result.fixes[0]);
  }
  const f=document.createElement('iframe');
  f.allowFullscreen=true;
  f.allow='autoplay; fullscreen; gamepad';
  f.title=g.title;
  pl.querySelector('iframe')?.remove();
  GLOG.length=0;GFRAME=f;renderGlog();
  pl.prepend(f);
  if(g.up)launch(g,f);
  else if(g.demo&&DEMOS[g.demo])f.srcdoc=DEMOS[g.demo];
  else if(g.path)f.src=g.path;
  else f.srcdoc='<div style="color:#fff;padding:20px;font-family:sans-serif">⚠️ لا توجد لعبة</div>';
  const cv=$('#cv');if(cv)cv.style.cssText+=';opacity:0;pointer-events:none';
  if(!started){
   started=1;
   S.plays[id]=(S.plays[id]||0)+1;
   S.recent=[id,...S.recent.filter(x=>x!==id)].slice(0,20);
   save();
   if(U){addXP(10);const dg=daily();if(dg&&dg.id===id&&U.daily!==today()){updUser({daily:today()});addXP(25);toast('🎯 أنجزت تحدي اليوم! +25 XP')}}
  }
 };
 
 $('#go').onclick=start;
 $('#rl').onclick=start;
 $('#fs').onclick=()=>{if(!started)start();(pl.requestFullscreen||pl.webkitRequestFullscreen||(()=>toast('غير مدعوم')))?.call(pl)};
 const rate=v=>{S.likes[id]=S.likes[id]==v?0:v;save();game(id)};
 $('#lk').onclick=()=>rate(1);
 $('#dl').onclick=()=>rate(-1);
 $('#fv').onclick=()=>{S.fav=fv?S.fav.filter(x=>x!==id):[...S.fav,id];save();toast(fv?'أُزيلت':'أُضيفت ❤️');game(id)};
 $('#sh').onclick=async()=>{try{if(navigator.share)await navigator.share({title:g.title,url:location.href});else{await navigator.clipboard.writeText(location.href);toast('تم النسخ ✅')}}catch(e){}};
 if(canManage(g)){const eg=$('#eg'),dg=$('#dg');if(eg)eg.onclick=()=>openUp(g);if(dg)dg.onclick=()=>delGame(g)}
 bindComments(g);
 document.querySelectorAll('.shots img').forEach(i=>i.onclick=()=>{$('#lb img').src=i.src;$('#lb').style.display='grid'});
 window.scrollTo(0,0);
}
const GLOG=[];let GFRAME=null;
function renderGlog(){
 const el=$('#glog');if(!el)return;
 el.style.display=GLOG.length?'block':'none';
 el.innerHTML=`<h3>🛠 سجل اللعبة (${GLOG.length})</h3>`+GLOG.slice(-25).map(x=>`<div style="font-size:.78rem;direction:ltr;text-align:left;word-break:break-all;color:${x.t==='console.warn'?'#ffb454':x.t==='info'?'#7fdc9a':'#ff8b8b'}">[${esc(x.t)}] ${esc(x.m)}</div>`).join('');
}
window.addEventListener('message',e=>{
 const d=e.data;if(!d||d.pv!==1)return;
 if(GFRAME&&e.source!==GFRAME.contentWindow)return;
 GLOG.push(d);if(GLOG.length>60)GLOG.shift();renderGlog();
});
const _lb=$('#lb');if(_lb)_lb.onclick=()=>_lb.style.display='none';

/* ============================================================
   التوجيه
   ============================================================ */
let ROUTE_READY=false;
function route(){
 if(!ROUTE_READY)return;
 const h=decodeURIComponent(location.hash.slice(1));
 nav(h.startsWith('game-')?'':h);
 if(h.startsWith('game-'))game(h.slice(5));
 else if(h==='new')list('✨ جديد',[...GAMES].sort((a,b)=>new Date(b.date)-new Date(a.date)));
 else if(h==='top')list('🔥 الأكثر لعباً',[...GAMES].sort((a,b)=>plays(b)-plays(a)));
 else if(h==='fav')list('❤️ المفضلة',GAMES.filter(g=>S.fav.includes(g.id)),'لم تضف بعد');
 else if(h==='recent')list('🕘 مؤخراً',S.recent.map(i=>GAMES.find(g=>g.id===i)).filter(Boolean),'لم تلعب بعد');
 else if(h==='admin')adminPage();
 else if(h==='news')newsPage();
 else if(h.startsWith('post-'))postPage(h.slice(5));
 else if(h==='leaders')leadersPage();
 else if(h==='login')loginPage();
 else if(h==='profile')profilePage();
 else if(h==='studio')studioPage();
 else if(h==='mine')list('📤 ألعابي',ALL.filter(g=>g.up&&canView(g)),'لم ترفع بعد');
 else if(h.startsWith('cat-')){const c=CATS.find(x=>cid(x)===h.slice(4));if(c)list((CI[c]||'🎮')+' '+esc(c),GAMES.filter(g=>g.cat===c));else home()}
 else if(PAGES[h]){document.title=PAGES[h][0];app.innerHTML=`<div class="fade box"><h2 style="margin-bottom:10px">${PAGES[h][0]}</h2>${PAGES[h][1]}</div>${foot()}`}
 else home();
 startHero();
 window.scrollTo(0,0);
}

/* ============================================================
   البحث
   ============================================================ */
const q=$('#q'),sg=$('#sug');
if(q&&sg){
 const doSearch=debounce(()=>{
  const v=q.value.trim().toLowerCase();
  if(!v){sg.style.display='none';return}
  const r=GAMES.filter(g=>(String(g.title||'')+String(g.cat||'')+String(g.desc||'')+((g.tags||[]).join(' '))).toLowerCase().includes(v)).slice(0,6);
  sg.innerHTML=r.length?r.map(g=>`<a href="#game-${esc(g.id)}"><div class="mini" style="background:${bgOf(g)}">${g.thumb?'':esc(g.emoji||'🎮')}</div><div><b>${esc(g.title)}</b><br><small style="color:var(--muted)">${esc(g.cat||'')}</small></div></a>`).join(''):'<div style="padding:14px;color:var(--muted)">لا نتائج 🔍</div>';
  sg.style.display='block';
 },180);
 q.oninput=doSearch;
 sg.addEventListener('mousedown',e=>e.preventDefault());
 sg.onclick=()=>{sg.style.display='none';q.value=''};
 document.addEventListener('click',e=>{if(!e.target.closest('.sbox'))sg.style.display='none'});
}

const menuBtn=$('#menu');
if(menuBtn)menuBtn.onclick=()=>side.classList.toggle('open');

const thBtn=$('#th');
if(thBtn)thBtn.onclick=()=>{
 const r=document.documentElement,n=r.dataset.theme==='light'?'dark':'light';
 r.dataset.theme=n;
 try{localStorage.setItem('pvt',n)}catch(e){}
};
try{const t=localStorage.getItem('pvt');if(t)document.documentElement.dataset.theme=t}catch(e){}

/* ============================================================
   قراءة الملفات
   ============================================================ */
async function readSingleHtml(file){
 if(!/\.html?$/i.test(file.name))throw new Error('يجب أن يكون ملف .html');
 const text=await file.text();
 if(text.length<50)throw new Error('الملف فارغ أو صغير جداً');
 return{name:'index.html',blob:file};
}

/* ============================================================
   SHIM + تشغيل اللعبة (محسّن لإصلاح Invalid URL)
   ============================================================ */
const SHIM=`(function(){
var M=__MAP__,B='https://pv.local/';
function rp(t,m){try{parent.postMessage({pv:1,t:t,m:String(m).slice(0,400)},'*')}catch(e){}}
function safeUrl(u,b){
 try{
  if(b===undefined||b===null||b==='')b=B;
  return new URL(u,b);
 }catch(e){
  try{
   if(typeof u==='string'){
    var c=u.replace(/[^\x20-\x7E]/g,'').trim();
    if(c&&!c.startsWith('//'))return new URL(c,b);
   }
  }catch(e2){}
  rp('url-fail',String(u).slice(0,200));
  throw e;
 }
}
var OU=window.URL;
function FU(u,b){
 var bs=(b===undefined||b===null||b==='')?null:String(b);
 if(bs!==null&&/^(about:|blob:)/i.test(bs))b=B;
 if(b===undefined||b===null||b==='')b=B;
 try{return safeUrl(u,b)}catch(e){
  if(b!==B){try{return safeUrl(u,B)}catch(e2){}}
  throw e;
 }
}
FU.prototype=OU.prototype;
['createObjectURL','revokeObjectURL','canParse','parse'].forEach(function(k){if(OU[k]){try{FU[k]=OU[k].bind(OU)}catch(e){}}});
window.URL=FU;
try{Object.defineProperty(document,'URL',{get:function(){return B+'index.html'},configurable:true})}catch(e){}
try{Object.defineProperty(document,'documentURI',{get:function(){return B+'index.html'},configurable:true})}catch(e){}
function R(u){
 try{
  if(!u)return u;
  if(typeof u!=='string'){
   if(u&&u.href)u=String(u.href);
   else if(u&&u.url)u=String(u.url);
   else return u;
  }
  if(typeof u!=='string')return u;
  if(/^(data:|blob:|about:|javascript:|mailto:|tel:)/i.test(u))return u;
  if(/^\/\//.test(u))u='https:'+u;
  if(/^https?:\/\//i.test(u)){
   if(u.indexOf(B)===0){
    var k0=decodeURIComponent(u.slice(B.length).split('#')[0].split('?')[0]);
    if(M[k0])return M[k0];
    var bn0=k0.split('/').pop();
    if(M[bn0])return M[bn0];
   }
   return u;
  }
  var a;
  try{a=new URL(u,B).href}
  catch(e){
   try{a=new URL(String(u).replace(/[^\x20-\x7E]/g,''),B).href}
   catch(e2){rp('url-skip',String(u).slice(0,200));return u}
  }
  if(a.indexOf(B)===0){
   var k=decodeURIComponent(a.slice(B.length).split('#')[0].split('?')[0]);
   if(M[k])return M[k];
   var bn=k.split('/').pop();
   if(M[bn])return M[bn];
   if(k)rp('missing',k);
  }
  return u;
 }catch(e){
  rp('url-err',String(e)+' | u='+String(u).slice(0,120));
  return u;
 }
}
addEventListener('error',function(e){
 var t=e.target;
 if(t&&t!==window&&(t.src||t.href))rp('load-fail',t.src||t.href);
 else rp('error',(e.message||'')+' @'+String(e.filename||'').slice(-60)+':'+(e.lineno||'')+(e.error&&e.error.stack?' | '+String(e.error.stack).slice(0,300):''));
},true);
addEventListener('unhandledrejection',function(e){var r=e.reason;rp('promise',(r&&r.message)||r)});
var ce=console.error;console.error=function(){try{rp('console.error',[].slice.call(arguments).join(' '))}catch(x){}return ce.apply(console,arguments)};
var cw=console.warn;console.warn=function(){try{rp('console.warn',[].slice.call(arguments).join(' '))}catch(x){}return cw.apply(console,arguments)};
var F=window.fetch;window.fetch=function(u,o){
 var isReq=(typeof Request!=='undefined')&&(u instanceof Request);
 var url=isReq?u.url:((u&&u.href)||u);
 var meth=String((o&&o.method)||(isReq&&u.method)||'GET').toUpperCase();
 var r=R(url);
 if(meth==='HEAD'&&r!==url){return Promise.resolve(new Response(null,{status:200,headers:{'Content-Type':'application/octet-stream'}}))}
 var arg=(r===url)?u:(isReq?new Request(r,u):r);
 return F.call(this,arg,o).then(function(x){if(!x.ok)rp('http',x.status+' '+url);return x},function(e){rp('fetch-fail',url+' : '+e);throw e})};
var XO=XMLHttpRequest.prototype.open;XMLHttpRequest.prototype.open=function(m,u){var a=[].slice.call(arguments);a[1]=R(u);return XO.apply(this,a)};
[[HTMLScriptElement,'src'],[HTMLImageElement,'src'],[HTMLMediaElement,'src'],[HTMLSourceElement,'src'],[HTMLLinkElement,'href'],[HTMLIFrameElement,'src']].forEach(function(p){var d=Object.getOwnPropertyDescriptor(p[0].prototype,p[1]);if(!d)return;Object.defineProperty(p[0].prototype,p[1],{get:d.get,set:function(v){d.set.call(this,R(v))},configurable:true})});
var SA=Element.prototype.setAttribute;Element.prototype.setAttribute=function(n,v){if(n==='src'||n==='href')v=R(v);return SA.call(this,n,v)};
rp('info','shim ok');})();`;

function norm(base,u){
 if(!u||/^(data:|blob:|https?:|file:|\/\/|#|javascript:|mailto:)/i.test(u))return null;
 try{u=decodeURIComponent(u.split('#')[0].split('?')[0])}catch(e){}
 u=u.replace(/^\.\//,'');
 const parts=(u[0]==='/'?[]:base.split('/').slice(0,-1)).concat(u.split('/')),o=[];
 parts.forEach(p=>{if(p==='..')o.pop();else if(p&&p!=='.')o.push(p)});
 return o.join('/');
}
const pick=(map,k)=>k?(map[k]||map[k.split('/').pop()]||null):null;
const fixCss=(t,path,map)=>t.replace(/url\(\s*(['"]?)([^)'"]+)\1\s*\)/g,(m,q,u)=>{const r=pick(map,norm(path,u));return r?`url("${r}")`:m});

let BLOBS=[];
function clearBlobs(){BLOBS.forEach(u=>{try{URL.revokeObjectURL(u)}catch(e){}});BLOBS=[]}
addEventListener('beforeunload',clearBlobs);

/* ============================================================
   🔍 التشخيص الذكي
   ============================================================ */
async function diagnose(g){
 try{
  const db=await idb();
  const rows=await new Promise(ok=>{const r=db.transaction('files').objectStore('files').getAll(RNG(g.id));r.onsuccess=()=>ok(r.result||[]);r.onerror=()=>ok([])});
  if(!rows.length)return{ok:false,reason:'لم يتم العثور على ملفات اللعبة.',fixes:['احذف اللعبة وأعد رفعها.','تأكد من رفع index.html وملفات اللعبة.']};
  const html=rows.find(r=>r.p==='index.html');
  if(!html)return{ok:false,reason:'index.html مفقود.',fixes:['أعد الرفع مع التأكد من اختيار ملف HTML.']};
  const htmlText=await html.b.text();
  const isUnity=htmlText.includes('createUnityInstance');
  if(isUnity){
   const hasLoader=rows.some(r=>/\.loader\.js$/i.test(r.p)||/loader/i.test(r.p));
   const hasData=rows.some(r=>/\.data/i.test(r.p));
   const hasWasm=rows.some(r=>/\.wasm/i.test(r.p));
   const hasFramework=rows.some(r=>/framework/i.test(r.p));
   const miss=[];
   if(!hasLoader)miss.push('game.loader.js');
   if(!hasData)miss.push('game.data');
   if(!hasWasm)miss.push('game.wasm');
   if(!hasFramework)miss.push('framework.js');
   if(miss.length)return{ok:false,reason:'لعبة Unity WebGL ناقصة:',fixes:[...miss.map(m=>'❌ مفقود: '+m),'ارفع كل ملفات مجلد Build كاملاً.']};
   if(location.protocol!=='https:'&&location.hostname!=='localhost'&&location.hostname!=='127.0.0.1'){
    return{ok:true,reason:'',fixes:['💡 افتح عبر https:// أو localhost لتشغيل Unity WebGL.']};
   }
  }
  for(const r of rows){
   if(/\.(br|gz)$/i.test(r.p)&&!r.a){
    return{ok:false,reason:'ملف مضغوط لم يُفك: '+r.p,fixes:['أعد الرفع بعد التأكد من عدم وجود .br/.gz.']};
   }
  }
  return{ok:true};
 }catch(e){
  return{ok:false,reason:'خطأ في التشخيص: '+e.message,fixes:[]};
 }
}

async function launch(g,f){
 try{
  clearBlobs();
  const db=await idb();
  const rows=await new Promise(ok=>{const r=db.transaction('files').objectStore('files').getAll(RNG(g.id));r.onsuccess=()=>ok(r.result||[]);r.onerror=()=>ok([])});
  if(!rows.length)throw new Error('ملفات اللعبة مفقودة');
  const map={};
  const mk=(b,t)=>{const u=URL.createObjectURL(new Blob([b],{type:t}));BLOBS.push(u);return u};
  rows.filter(r=>!/\.(html?|css)$/i.test(r.p)).forEach(r=>{const u=mk(r.b,mime(r.p));map[r.p]=u;if(r.a)map[r.a]=u});
  for(const r of rows.filter(r=>/\.css$/i.test(r.p))){const txt=await r.b.text();map[r.p]=mk(fixCss(txt,r.p,map),'text/css')}
  const ix=rows.find(r=>r.p==='index.html');
  if(!ix)throw new Error('index.html مفقود');
  const d=new DOMParser().parseFromString(await ix.b.text(),'text/html');
  // إزالة أي base قديم قبل إضافة الجديد
  d.querySelectorAll('base').forEach(b=>b.remove());
  d.querySelectorAll('[src],[href],[data-src],[poster]').forEach(el=>{
   ['src','href','data-src','poster'].forEach(attr=>{
    const v=el.getAttribute(attr);if(!v)return;
    const r=pick(map,norm('index.html',v));if(r)el.setAttribute(attr,r);
   });
  });
  d.querySelectorAll('style').forEach(s=>{s.textContent=fixCss(s.textContent,'index.html',map)});
  const base=d.createElement('base');base.href='https://pv.local/';
  const shim=d.createElement('script');
  shim.textContent=SHIM.replace('__MAP__',()=>JSON.stringify(map).replace(/</g,'\\u003c'));
  d.head.prepend(shim);
  d.head.prepend(base);
  f.srcdoc='<!DOCTYPE html>'+d.documentElement.outerHTML;
 }catch(e){
  console.error('launch',e);
  f.srcdoc='<div style="color:#fff;background:#1a0d0d;padding:20px;font-family:sans-serif;height:100vh"><h2>⚠️ خطأ</h2><p>'+esc(e.message)+'</p></div>';
 }
}

async function delGame(g){
 if(!canManage(g))return;
 if(!confirm('حذف «'+g.title+'» نهائياً؟'))return;
 try{
  const db=await idb();
  await new Promise(ok=>{const x=db.transaction(['meta','files'],'readwrite');x.objectStore('meta').delete(g.id);x.objectStore('files').delete(RNG(g.id));x.oncomplete=ok;x.onerror=ok;x.onabort=ok});
  const idx=ALL.indexOf(g);if(idx>=0)ALL.splice(idx,1);
  calcCats();toast('تم الحذف');
  go(ADM?'admin':(U&&U.role==='dev'?'studio':'mine'));route();
 }catch(e){toast('فشل الحذف: '+e.message)}
}

/* ============================================================
   نموذج النشر
   ============================================================ */
let PEND=null,HTML_FILE=null,COVER='',SHOTS=[],EDIT=null;

function renderShots(){
 const p=$('#ssp');if(!p)return;
 p.innerHTML=SHOTS.map((s,i)=>`<div data-i="${i}"><img src="${esc(s)}" alt=""></div>`).join('');
 p.querySelectorAll('div').forEach(d=>d.onclick=()=>{SHOTS.splice(+d.dataset.i,1);renderShots()});
}
function renderCover(){
 const i=$('#cvp');if(!i)return;
 i.style.display=COVER?'block':'none';if(COVER)i.src=COVER;
 const t=$('#cvt');if(t)t.style.display=COVER?'none':'';
}
function resetForm(){
 PEND=null;HTML_FILE=null;COVER='';SHOTS=[];EDIT=null;FILEMAP.clear();
 ['ft','fe','fc','fs','fd','fh','fg','fa'].forEach(i=>{const el=$('#'+i);if(el)el.value=''});
 const fo=$('#fo');if(fo)fo.value='l';
 document.querySelectorAll('.ctl').forEach(c=>c.checked=false);
 ['fi1','fi2','cvf','ssf'].forEach(i=>{const el=$('#'+i);if(el)el.value=''});
 const dz1=$('#dz1'),dz2=$('#dz2');
 if(dz1)dz1.classList.remove('ok');
 if(dz2)dz2.classList.remove('ok');
 const dzt1=$('#dzt1'),dzt2=$('#dzt2');
 if(dzt1)dzt1.textContent='اسحب index.html هنا';
 if(dzt2)dzt2.textContent='اسحب ملفات اللعبة هنا';
 const inf=$('#inf');if(inf)inf.style.display='none';
 const mt=$('#mt');if(mt)mt.textContent='📤 انشر لعبتك';
 const fp=$('#fp');if(fp)fp.textContent='🔍 فحص ونشر اللعبة';
 renderShots();renderCover();
}
function openUp(g){
 if(!devGate())return;
 if(g&&g.id){
  EDIT=g;
  const mt=$('#mt');if(mt)mt.textContent='✏️ تعديل «'+g.title+'»';
  const fp=$('#fp');if(fp)fp.textContent='💾 حفظ التعديلات';
  $('#ft').value=g.title;$('#fe').value=g.emoji||'';$('#fc').value=g.cat||'';
  $('#fs').value=g.desc||'';$('#fd').value=g.long||'';
  $('#fh').value=(g.how||[]).join('\n');
  $('#fg').value=(g.tags||[]).join('، ');$('#fa').value=g.author||'';$('#fo').value=g.ori||'l';
  document.querySelectorAll('.ctl').forEach(c=>c.checked=(g.ctl||[]).includes(c.value));
  COVER=g.thumb||'';SHOTS=[...(g.shots||[])];renderCover();renderShots();
  const d1=$('#dzt1'),d2=$('#dzt2');
  if(d1)d1.textContent='اتركه فارغاً للاحتفاظ باللعبة الحالية';
  if(d2)d2.textContent='ارفع ملفات جديدة لاستبدال القديمة (اختياري)';
 }
 $('#cl').innerHTML=CATS.map(c=>`<option value="${esc(c)}">`).join('');
 if(!(g&&g.id)&&U&&!$('#fa').value)$('#fa').value=U.studio||U.name;
 $('#md').classList.add('on');
}
function closeUp(){const md=$('#md');if(md)md.classList.remove('on');resetForm()}

async function handleHtml(file){
 const inf=$('#inf');if(!inf)return;
 inf.style.display='block';
 try{
  if(!/\.html?$/i.test(file.name))throw new Error('اختر ملف .html');
  const text=await file.text();
  if(text.length<50)throw new Error('الملف صغير جداً');
  HTML_FILE={name:'index.html',blob:file};
  inf.innerHTML=`<div class="xpb"><i style="width:100%"></i></div><div class="xpmsg">✅ ${esc(file.name)} • ${(file.size/1024).toFixed(1)} KB</div>`;
  const dz1=$('#dz1'),dzt1=$('#dzt1');
  if(dz1)dz1.classList.add('ok');
  if(dzt1)dzt1.textContent='✓ '+file.name;
  toast('HTML جاهز ✅');
 }catch(e){inf.innerHTML=`<div class="xpmsg" style="color:#ff6b6b">❌ ${esc(e.message)}</div>`;HTML_FILE=null}
}

const FILEMAP=new Map();
let WARN=[],BUSY=false;
function setInfo(m,p,warn){
 const inf=$('#inf');if(!inf)return;inf.style.display='block';
 inf.innerHTML=`<div class="xpb"><i style="width:${Math.max(5,Math.min(100,p||0))}%"></i></div><div class="xpmsg">${esc(m)}</div>${warn&&warn.length?`<div class="xpmsg" style="color:#ffb454;margin-top:6px">${warn.map(w=>'⚠️ '+esc(w)).join('<br>')}</div>`:''}`;
}
async function processOne(path,blob){
 let alias='';
 try{
  const head=new Uint8Array(await blob.slice(0,16).arrayBuffer());
  if(/\.br$/i.test(path)){
   try{blob=await unbr(blob,brCheck(path.slice(0,-3)));alias=path;path=path.slice(0,-3)}
   catch(e){WARN.push('تعذر فك Brotli: '+path+' ('+((e&&e.message)||e).slice(0,160)+')')}
  }else if(/\.gz$/i.test(path)){
   try{blob=await gunzip(blob);alias=path;path=path.slice(0,-3)}
   catch(e){WARN.push('تعذر فك Gzip: '+path)}
  }else if(isGzip(head)&&/\.(unityweb|data|wasm|mem|bin)$/i.test(path)){
   try{blob=await gunzip(blob);alias=path+'.orig'}catch(e){}
  }
 }catch(e){WARN.push('تعذر قراءة: '+path)}
 FILEMAP.set(path,{path,blob,alias});
}
async function addFiles(items){
 if(BUSY){toast('انتظر انتهاء المعالجة');return}
 BUSY=true;WARN=[];
 try{
  setInfo('قراءة الملفات...',5);
  let list=[];
  for(const it of items){
   const nm=(it.file&&it.file.name)||it.path;
   if(/\.zip$/i.test(nm)){
    setInfo('فك ضغط '+nm+'...',8);
    await loadJSZip();
    const z=await JSZip.loadAsync(it.file);
    for(const f of Object.values(z.files)){if(f.dir)continue;list.push({path:f.name,file:await f.async('blob')})}
   }else list.push({path:it.path,file:it.file});
  }
  list=list.map(x=>({path:String(x.path).replace(/\\/g,'/').replace(/^\/+/,''),file:x.file}))
   .filter(x=>x.path&&!x.path.startsWith('__MACOSX/')&&!x.path.split('/').pop().startsWith('.')&&!/^(Thumbs\.db|desktop\.ini)$/i.test(x.path.split('/').pop()));
  if(!list.length)throw new Error('لم يتم العثور على ملفات');
  /* إزالة المجلد الجذر المشترك */
  while(list.every(x=>x.path.includes('/'))){
   const r=list[0].path.split('/')[0];
   if(list.every(x=>x.path.split('/')[0]===r))list.forEach(x=>{x.path=x.path.slice(r.length+1)});else break;
  }
  /* العثور على index.html */
  let ix=list.find(x=>x.path.toLowerCase()==='index.html');
  if(!ix){
   const c=list.filter(x=>/(^|\/)index\.html$/i.test(x.path)).sort((a,b)=>a.path.split('/').length-b.path.split('/').length)[0];
   if(c){
    const pre=c.path.slice(0,c.path.length-10);
    list=list.filter(x=>x.path.startsWith(pre)).map(x=>({path:x.path.slice(pre.length),file:x.file}));
    ix=list.find(x=>x.path.toLowerCase()==='index.html');
   }
  }
  if(ix){
   list=list.filter(x=>x!==ix);
   if(!HTML_FILE){
    const hf=(ix.file instanceof File)?ix.file:new File([ix.file],'index.html',{type:'text/html'});
    await handleHtml(hf);
   }
  }
  let n=0;
  for(const x of list){
   await processOne(x.path,x.file);n++;
   if(n%4===0||n===list.length)setInfo(`معالجة ${n}/${list.length}...`,10+80*n/list.length);
  }
  PEND=[...FILEMAP.values()];
  const sz=PEND.reduce((a,f)=>a+f.blob.size,0);
  setInfo(PEND.length?`✅ ${PEND.length} ملف • ${(sz/1048576).toFixed(1)} MB`:'✅ تم استخدام index.html فقط',100,WARN);
  const dz2=$('#dz2'),dzt2=$('#dzt2');
  if(PEND.length){if(dz2)dz2.classList.add('ok');if(dzt2)dzt2.textContent=`✓ ${PEND.length} ملف جاهز`}
  toast(WARN.length?'تمت الإضافة مع تحذيرات ⚠️':'ملفات اللعبة جاهزة ✅');
 }catch(e){setInfo('❌ '+((e&&e.message)||e),0)}
 BUSY=false;
}
function clearGameFiles(){
 FILEMAP.clear();PEND=null;WARN=[];
 const dz2=$('#dz2'),dzt2=$('#dzt2');
 if(dz2)dz2.classList.remove('ok');
 if(dzt2)dzt2.textContent='اسحب ملفات اللعبة هنا';
 const inf=$('#inf');if(inf)inf.style.display='none';
 toast('تم المسح');
}

async function setCover(f){if(f&&f.type&&f.type.startsWith('image/')){COVER=await imgURL(f,800,450);renderCover()}}
async function addShots(fs){for(const f of [...fs]){if(SHOTS.length>=4)break;if(f.type&&f.type.startsWith('image/')){const u=await imgURL(f,800,450);if(u)SHOTS.push(u)}}renderShots()}

async function publish(){
 const t=$('#ft').value.trim();
 if(!t)return toast('اكتب اسم اللعبة');
 if(!EDIT&&!HTML_FILE)return toast('أضف ملف index.html أولاً');
 const b=$('#fp'),old=b.textContent;b.disabled=true;b.textContent='جارٍ الحفظ...';
 try{
  const how=$('#fh').value.split('\n').map(x=>x.trim()).filter(Boolean);
  const base={
   title:t,cat:$('#fc').value.trim()||'أخرى',emoji:$('#fe').value.trim()||'🎮',
   thumb:COVER,shots:SHOTS,desc:$('#fs').value.trim()||'لعبة ممتعة على '+SITE.name,
   long:$('#fd').value.trim(),how:how.length?how:['اتبع التعليمات داخل اللعبة.'],
   tags:$('#fg').value.split(/[,،]/).map(x=>x.trim()).filter(Boolean).slice(0,8),
   ctl:[...document.querySelectorAll('.ctl:checked')].map(x=>x.value),
   ori:$('#fo').value,author:$('#fa').value.trim()||(U&&U.studio)||'مطوّر مستقل'
  };
  const id=EDIT?EDIT.id:(t.toLowerCase().replace(/[^a-z0-9]+/g,'-').replace(/^-|-$/g,'')||'game')+'-'+Date.now().toString(36);
  const g=EDIT?Object.assign(EDIT,base):{id,...base,path:'',date:new Date().toISOString().slice(0,10),seed:0,hot:0,up:1,owner:U?U.id:'admin',status:(CFG.approval&&!ADM)?'pending':'live'};
  if(EDIT&&g.status==='rejected'&&!ADM)g.status='pending';
  let allFiles=PEND?[...PEND]:[];
  if(HTML_FILE&&!allFiles.some(f=>f.path==='index.html')){
   allFiles.unshift({path:'index.html',blob:HTML_FILE.blob,alias:''});
  }
  const db=await idb();
  await new Promise((ok,no)=>{const x=db.transaction(['meta','files'],'readwrite'),fs=x.objectStore('files');
   if(allFiles.length){if(!EDIT||(PEND&&PEND.length))fs.delete(RNG(id));allFiles.forEach(f=>fs.put({p:f.path,b:f.blob,a:f.alias||''},id+'/'+f.path))}
   x.objectStore('meta').put(g);x.oncomplete=ok;x.onerror=()=>no(x.error);x.onabort=()=>no(x.error);
  });
  if(!EDIT)ALL.unshift(g);
  calcCats();
  const wasEdit=!!EDIT;closeUp();renderHead();
  toast(wasEdit?'تم الحفظ ✅':(g.status==='pending'?'أُرسلت للمراجعة ⏳':'تم النشر 🎉'));
  if(location.hash==='#game-'+id)route();else go('game-'+id);
 }catch(e){toast('فشل: '+((e&&e.message)||'ربما المساحة ممتلئة'))}
 b.disabled=false;b.textContent=old;
}

/* ربط النموذج */
const upBtn=$('#up');if(upBtn)upBtn.onclick=()=>openUp();
const mxBtn=$('#mx');if(mxBtn)mxBtn.onclick=closeUp;
const mdEl=$('#md');if(mdEl)mdEl.onclick=e=>{if(e.target.id==='md')closeUp()};

const fromInput=files=>[...files].map(f=>({path:f.webkitRelativePath||f.name,file:f}));
async function walkEntry(en,prefix,out){
 if(en.isFile){await new Promise(ok=>en.file(f=>{out.push({path:prefix+en.name,file:f});ok()},()=>ok()))}
 else if(en.isDirectory){
  const rd=en.createReader();
  while(true){
   const batch=await new Promise(ok=>rd.readEntries(ok,()=>ok([])));
   if(!batch.length)break;
   for(const c of batch)await walkEntry(c,prefix+en.name+'/',out);
  }
 }
}
async function fromDrop(dt){
 const ents=[];
 if(dt.items)for(const it of dt.items){const e=it.webkitGetAsEntry&&it.webkitGetAsEntry();if(e)ents.push(e)}
 if(!ents.length)return fromInput(dt.files);
 const out=[];for(const e of ents)await walkEntry(e,'',out);return out;
}
['dragover','drop'].forEach(ev=>window.addEventListener(ev,e=>{const t=e.target;if(!(t&&t.closest&&t.closest('.dz,.cvd')))e.preventDefault()}));

['dz1','dz2'].forEach(id=>{
 const dz=$('#'+id);if(!dz)return;
 const input=id==='dz1'?$('#fi1'):$('#fi2');
 dz.onclick=()=>{if(input)input.click()};
 dz.ondragover=e=>{e.preventDefault();dz.classList.add('ov')};
 dz.ondragleave=()=>dz.classList.remove('ov');
 dz.ondrop=async e=>{
  e.preventDefault();e.stopPropagation();dz.classList.remove('ov');
  const items=await fromDrop(e.dataTransfer);
  if(!items.length)return;
  if(id==='dz1'&&items.length===1&&/\.html?$/i.test(items[0].file.name))handleHtml(items[0].file);
  else addFiles(items);
 };
});

const fi1=$('#fi1');if(fi1)fi1.onchange=e=>{const f=e.target.files[0];if(f)handleHtml(f)};
[$('#fi2'),$('#fi3')].forEach(inp=>{if(inp)inp.onchange=e=>{const items=fromInput(e.target.files);e.target.value='';if(items.length)addFiles(items)}});
const pf1=$('#pf1');if(pf1)pf1.onclick=()=>$('#fi3').click();
const pf2=$('#pf2');if(pf2)pf2.onclick=()=>$('#fi2').click();
const pf3=$('#pf3');if(pf3)pf3.onclick=clearGameFiles;

const cvd=$('#cvd');if(cvd){
 cvd.onclick=()=>$('#cvf').click();
 cvd.ondragover=e=>{e.preventDefault();cvd.classList.add('ov')};
 cvd.ondragleave=()=>cvd.classList.remove('ov');
 cvd.ondrop=e=>{e.preventDefault();e.stopPropagation();cvd.classList.remove('ov');setCover(e.dataTransfer.files[0])};
}
const cvf=$('#cvf');if(cvf)cvf.onchange=e=>setCover(e.target.files[0]);
const ssb=$('#ssb');if(ssb)ssb.onclick=()=>$('#ssf').click();
const ssf=$('#ssf');if(ssf)ssf.onchange=e=>addShots(e.target.files);
const fpBtn=$('#fp');if(fpBtn)fpBtn.onclick=publish;

/* ============================================================
   الحسابات
   ============================================================ */
const UK='pv_users',SK='pv_session';
const lsGet=(k,d)=>{try{const v=JSON.parse(localStorage.getItem(k));return v==null?d:v}catch(e){return d}};
const lsSet=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
const users=()=>lsGet(UK,{});
const AV=['😎','🦊','🐼','🐯','🦄','🐲','🤖','👾','🎮','🚀','🔥','⭐'];
const hex=a=>[...new Uint8Array(a)].map(b=>b.toString(16).padStart(2,'0')).join('');
const rid=()=>{try{return hex(crypto.getRandomValues(new Uint8Array(8)))}catch(e){return Math.random().toString(16).slice(2,18)}};

async function hashPw(pw,salt){
 try{
  const k=await crypto.subtle.importKey('raw',new TextEncoder().encode(pw),'PBKDF2',false,['deriveBits']);
  return hex(await crypto.subtle.deriveBits({name:'PBKDF2',hash:'SHA-256',salt:new TextEncoder().encode(salt),iterations:120000},k,256));
 }catch(e){
  let h=5381;for(const c of salt+pw)h=((h<<5)+h+c.charCodeAt(0))>>>0;return 'w'+h.toString(16);
 }
}

const canManage=g=>!!g.up&&(ADM||!g.owner||(!!U&&g.owner===U.id));

async function register(role,f){
 const name=f.name.trim(),email=f.email.trim().toLowerCase();
 if(name.length<3||name.length>24)throw 'اسم المستخدم من 3 إلى 24 حرفاً';
 if(!/^\S+@\S+\.\S+$/.test(email))throw 'البريد غير صحيح';
 if(f.pw.length<6)throw 'كلمة المرور 6 أحرف على الأقل';
 if(f.pw!==f.pw2)throw 'كلمتا المرور غير متطابقتين';
 const all=users();
 if(Object.values(all).some(u=>u.email===email))throw 'البريد مسجل مسبقاً';
 const salt=rid(),id=rid();
 all[id]={id,name,email,role,salt,hash:await hashPw(f.pw,salt),avatar:AV[Math.floor(Math.random()*AV.length)],studio:role==='dev'?(f.studio||'').trim()||name:'',bio:'',created:Date.now(),xp:0};
 lsSet(UK,all);setSession(id);
}

let FAIL=0,LOCK=0;
async function login(role,email,pw){
 if(Date.now()<LOCK)throw 'انتظر '+Math.ceil((LOCK-Date.now())/1000)+' ثانية';
 const u=Object.values(users()).find(x=>x.email===email.trim().toLowerCase());
 if(!u||u.hash!==await hashPw(pw,u.salt)){if(++FAIL>=5){LOCK=Date.now()+30000;FAIL=0}throw 'البريد أو كلمة المرور غير صحيحة'}
 if(u.banned)throw 'الحساب موقوف';
 if(u.role!==role)throw u.role==='dev'?'هذا حساب مطوّر':'هذا حساب لاعب';
 FAIL=0;setSession(u.id);
}

function setSession(id){lsSet(SK,id);applyUser()}
function applyUser(){
 const id=lsGet(SK,null);
 const all=users();
 U=(id&&all[id])||null;
 if(U&&U.banned)U=null;
 if(U&&typeof U.xp!=='number')U.xp=0;
 loadS();renderHead();
}
function logout(){try{localStorage.removeItem(SK)}catch(e){}U=null;loadS();renderHead();toast('تم الخروج');go('');route()}
function updUser(p){const all=users();if(!U||!all[U.id])return;Object.assign(all[U.id],p);lsSet(UK,all);U=all[U.id];renderHead()}

function renderHead(){
 const h=$('#hacc');if(!h)return;
 h.innerHTML=(ADM?'<a class="ib" href="#admin" title="الإدارة" style="margin-inline-end:8px;position:relative">'+(pc()?'<i class="pcb">'+pc()+'</i>':'')+'🛡️</a>':'')+
 (U?`<a class="uchip" href="#${U.role==='dev'?'studio':'profile'}"><span>${esc(U.avatar||'😎')}</span><b>${esc(U.name)}</b><small class='lv'>Lv${lvl(U.xp)}</small></a>`:`<a class="btn g lgb" href="#login" style="padding:8px 14px;font-size:.82rem">🔑 <span>دخول</span></a>`);
}

function devGate(){
 if(ADM||(U&&U.role==='dev'))return true;
 if(U){toast('النشر للمطورين فقط')}
 else{toast('سجّل دخول المطوّر أولاً');go('login');setTimeout(()=>{const e=$('#ac-dev');if(e)e.scrollIntoView({behavior:'smooth'})},200)}
 return false;
}

const authCard=role=>{const dev=role==='dev';return `<section class="box ac ${dev?'dev':''}" data-role="${role}" data-m="in" id="ac-${role}">
 <h2>${dev?'🧑‍💻 بوابة المطورين':'🎮 دخول اللاعبين'}</h2>
 <p class="sub">${dev?'انشر ألعابك.':'احفظ مفضلتك.'}</p>
 <div class="tabs"><button class="tb on" data-m="in">دخول</button><button class="tb" data-m="up">حساب جديد</button></div>
 <input class="reg" name="name" placeholder="${dev?'اسم المطوّر':'اسم المستخدم'}" maxlength="24">
 ${dev?'<input class="reg" name="studio" placeholder="الاستوديو (اختياري)" maxlength="30">':''}
 <input name="email" type="email" placeholder="البريد" autocomplete="email">
 <div class="pw"><input name="pw" type="password" placeholder="كلمة المرور" autocomplete="current-password"><button class="pwt" type="button">👁</button></div>
 <input class="reg" name="pw2" type="password" placeholder="تأكيد كلمة المرور">
 <div class="err"></div>
 <button class="btn sub-b" style="width:100%;padding:12px"><span class="lbin">دخول</span><span class="lbup">إنشاء الحساب</span></button></section>`};

function loginPage(){
 if(U){go(U.role==='dev'?'studio':'profile');return}
 document.title='تسجيل الدخول - '+SITE.name;
 app.innerHTML=`<div class="fade"><div class="rh" style="max-width:620px;margin-inline:auto"><h2>🔑 تسجيل الدخول</h2></div>${authCard('player')}${authCard('dev')}<p class="note" style="max-width:620px;margin:0 auto">🔒 الحسابات محلية على هذا الجهاز.</p>${foot()}</div>`;
 document.querySelectorAll('.ac[data-role]').forEach(sec=>{
  const role=sec.dataset.role,$$=s=>sec.querySelector(s),er=$$('.err'),v=n=>($$('[name='+n+']')||{value:''}).value;
  sec.querySelectorAll('.tb').forEach(b=>b.onclick=()=>{sec.dataset.m=b.dataset.m;sec.querySelectorAll('.tb').forEach(x=>x.classList.toggle('on',x===b));er.textContent=''});
  $$('.pwt').onclick=()=>{const i=$$('[name=pw]');i.type=i.type==='password'?'text':'password'};
  const submit=async()=>{er.textContent='';const btn=$$('.sub-b');btn.disabled=true;
   try{
    if(sec.dataset.m==='up')await register(role,{name:v('name'),email:v('email'),pw:v('pw'),pw2:v('pw2'),studio:v('studio')});
    else await login(role,v('email'),v('pw'));
    toast('أهلاً '+(U?U.name:'')+' 👋');go(role==='dev'?'studio':'profile');
   }catch(e){er.textContent=typeof e==='string'?e:'حدث خطأ'}
   btn.disabled=false;
  };
  $$('.sub-b').onclick=submit;
  sec.querySelectorAll('input').forEach(i=>i.onkeydown=e=>{if(e.key==='Enter')submit()});
 });
}

function profilePage(){
 if(!U){toast('سجّل دخولك أولاً');go('login');return}
 document.title='حسابي - '+SITE.name;
 const favs=GAMES.filter(g=>S.fav.includes(g.id));
 const rec=S.recent.map(i=>GAMES.find(g=>g.id===i)).filter(Boolean).slice(0,10);
 const pl=Object.values(S.plays).reduce((a,b)=>a+(+b||0),0);
 const lk=Object.values(S.likes).filter(x=>x==1).length;
 app.innerHTML=`<div class="fade"><section class="box ac w"><div class="pf"><div class="av">${esc(U.avatar||'😎')}</div><div><h2>${esc(U.name)} <span class="rb">${U.role==='dev'?'مطوّر':'لاعب'}</span></h2><p style="color:var(--muted)">${esc(U.email)} • عضو منذ ${new Date(U.created).toLocaleDateString('ar')}</p></div><button class="btn g d" id="lo" style="margin-inline-start:auto">⎋ خروج</button></div>
 <div class="kp"><div><b>${favs.length}</b><small>مفضلة</small></div><div><b>${pl}</b><small>لعبت</small></div><div><b>${lk}</b><small>إعجابات</small></div><div><b>Lv ${lvl(U.xp)}</b><small>${U.xp||0} XP</small></div></div><div class='xpb'><i style='width:${xpPct(U.xp)}%'></i></div>
 <span class="lab">الصورة</span><div class="avs">${AV.map(a=>`<button data-a="${a}" class="${a===U.avatar?'on':''}">${a}</button>`).join('')}</div>
 <span class="lab">اسم العرض</span><input id="pn" maxlength="24" value="${esc(U.name)}"><button class="btn" id="ps">💾 حفظ</button>
 ${U.role==='dev'?'<a class="btn g" href="#studio" style="margin-inline-start:8px">🧑‍💻 استوديو</a>':''}</section>
 ${rowOf('❤️ مفضلتي',favs)}${rowOf('🕘 لعبت مؤخراً',rec)}${!favs.length&&!rec.length?'<div class="empty"><b>🎮</b>ابدأ اللعب</div>':''}${foot()}</div>`;
 $('#lo').onclick=logout;
 app.querySelectorAll('.avs button').forEach(b=>b.onclick=()=>{updUser({avatar:b.dataset.a});profilePage()});
 $('#ps').onclick=()=>{const n=$('#pn').value.trim();if(n.length<3)return toast('الاسم 3 أحرف');updUser({name:n});toast('تم الحفظ ✅');profilePage()};
}

async function claimGame(g){
 g.owner=U.id;
 try{const db=await idb();await new Promise(ok=>{const x=db.transaction('meta','readwrite');x.objectStore('meta').put(g);x.oncomplete=ok;x.onerror=ok})}catch(e){}
 toast('تم ✅');studioPage();
}

function studioPage(){
 if(!U){toast('سجّل دخول المطوّر');go('login');return}
 if(U.role!=='dev'){toast('للمطورين فقط');go('profile');return}
 document.title='استوديو المطور - '+SITE.name;
 const own=ALL.filter(g=>g.up&&g.owner===U.id);
 const orph=ALL.filter(g=>g.up&&!g.owner);
 const tot=own.reduce((a,g)=>a+plays(g),0);
 const row=(g,claim)=>`<div class="rl"><div class="t" style="background:${bgOf(g)}">${g.thumb?'':esc(g.emoji||'🎮')}</div><div class="i"><b>${esc(g.title)}</b><small>${esc(g.cat||'')} • ${fmt(plays(g))} • ${esc(g.date||'')} <span class='st'>${stLabel(g)}</span></small>${g.reason?`<small>سبب الرفض: ${esc(g.reason)}</small>`:''}</div>${claim?`<button class="btn" data-claim="${esc(g.id)}">استلم</button>`:`<a class="btn g" href="#game-${esc(g.id)}">▶</a><button class="btn g" data-edit="${esc(g.id)}">✏️</button><button class="btn g d" data-del="${esc(g.id)}">🗑</button>`}</div>`;
 app.innerHTML=`<div class="fade"><section class="box ac w dev"><div class="pf"><div class="av">${esc(U.avatar||'😎')}</div><div><h2>🧑‍💻 ${esc(U.studio||U.name)} <span class="rb">مطوّر</span></h2><p style="color:var(--muted)">${esc(U.email)}</p></div><button class="btn g d" id="lo" style="margin-inline-start:auto">⎋ خروج</button></div>
 <div class="kp"><div><b>${own.length}</b><small>منشورة</small></div><div><b>${fmt(tot)}</b><small>مرات اللعب</small></div></div>
 <button class="btn" id="nw" style="width:100%;padding:12px">＋ انشر لعبة</button>
 <span class="lab">اسم الاستوديو</span><input id="sn" maxlength="30" value="${esc(U.studio||'')}">
 <span class="lab">نبذة</span><input id="sb" maxlength="140" value="${esc(U.bio||'')}"><button class="btn g" id="ss2">💾 حفظ</button></section>
 <div class="rh"><h2>🎮 ألعابي</h2></div>${own.length?own.map(g=>row(g)).join(''):'<div class="empty"><b>🚀</b>لم تنشر بعد</div>'}
 ${orph.length?`<div class="rh"><h2>📦 بلا مالك</h2></div>${orph.map(g=>row(g,1)).join('')}`:''}${foot()}</div>`;
 const by=id=>ALL.find(x=>x.id===id);
 $('#lo').onclick=logout;
 $('#nw').onclick=()=>openUp();
 $('#ss2').onclick=()=>{updUser({studio:$('#sn').value.trim()||U.name,bio:$('#sb').value.trim()});toast('تم ✅');studioPage()};
 app.querySelectorAll('[data-edit]').forEach(b=>b.onclick=()=>openUp(by(b.dataset.edit)));
 app.querySelectorAll('[data-del]').forEach(b=>b.onclick=()=>delGame(by(b.dataset.del)));
 app.querySelectorAll('[data-claim]').forEach(b=>b.onclick=()=>claimGame(by(b.dataset.claim)));
}

/* ============================================================
   الإدارة + التعليقات + النقاط
   ============================================================ */
let ADM=false;
try{ADM=sessionStorage.getItem('pv_adm')==='1'}catch(e){}

const canView=g=>{const s=g.status||'live';return(s==='live'&&!CFG.hidden.includes(g.id))||ADM||(!!U&&g.owner===U.id)};
const isHot=g=>!!g.hot||CFG.hot.includes(g.id);
const stLabel=g=>({pending:'⏳ مراجعة',rejected:'❌ مرفوضة',hidden:'🙈 مخفية'}[g.status]||(CFG.hidden.includes(g.id)?'🙈':'✅ منشورة'));
const saveCfg=()=>lsSet('pv_cfg',CFG);

async function saveMeta(g){
 try{const db=await idb();await new Promise(ok=>{const x=db.transaction('meta','readwrite');x.objectStore('meta').put(g);x.oncomplete=ok;x.onerror=ok})}catch(e){}
}

const statusBanner=g=>g.status==='pending'?"<div class='ann' style='border-color:#ffb454'>⏳ قيد المراجعة.</div>":g.status==='rejected'?`<div class='ann' style='border-color:#ff6b6b'>❌ رُفضت${g.reason?': '+esc(g.reason):''}.</div>`:g.status==='hidden'?"<div class='ann'>🙈 مخفية.</div>":'';

const lvl=x=>Math.floor(Math.sqrt((+x||0)/20))+1;
const xpPct=x=>{const n=lvl(x),a=20*(n-1)*(n-1),b=20*n*n;return Math.round((((+x||0))-a)/(b-a)*100)};
function addXP(n){if(!U)return;const o=lvl(U.xp);updUser({xp:(U.xp||0)+n});if(lvl(U.xp)>o)toast('🎉 المستوى '+lvl(U.xp)+'!')}
const today=()=>new Date().toISOString().slice(0,10);
const daily=()=>GAMES.length?GAMES[Math.floor(Date.now()/864e5)%GAMES.length]:null;

const CMK='pv_cm',cms=()=>lsGet(CMK,{});
function commentsHTML(g){
 const l=(cms()[g.id]||[]).slice().reverse();
 return `<div class='box' id='cmb'><h3>💬 التعليقات (${l.length})</h3>${U?`<textarea id='cmt' maxlength='300' placeholder='رأيك...' style='width:100%;min-height:60px;padding:10px;border-radius:12px;border:1px solid var(--line);background:var(--bg);color:var(--text);font:inherit;margin-bottom:8px'></textarea><button class='btn' id='cmp' style='padding:7px 16px;font-size:.85rem'>نشر</button>`:`<p>سجّل دخولك. <a href='#login' style='color:var(--main)'>دخول</a></p>`}<div style='margin-top:12px'>${l.length?l.map(c=>`<div class='cm'><div class='cav'>${esc(c.av||'😎')}</div><div style='flex:1'><b>${esc(c.n)}</b> <small>${new Date(c.t).toLocaleDateString('ar')}</small>${(U&&U.id===c.u)||ADM?` <button class='cx' data-cx='${esc(c.id)}'>حذف</button>`:''}<p style='white-space:pre-line'>${esc(c.x)}</p></div></div>`).join(''):'<p>لا تعليقات.</p>'}</div></div>`;
}
function bindComments(g){
 const p=$('#cmp');
 if(p)p.onclick=()=>{
  const x=$('#cmt').value.trim();if(x.length<2)return toast('أطول');
  const a=cms();(a[g.id]=a[g.id]||[]).push({id:rid(),u:U.id,n:U.name,av:U.avatar,x,t:Date.now()});
  lsSet(CMK,a);addXP(5);toast('تم 💬');
  const cb=$('#cmb');if(cb)cb.outerHTML=commentsHTML(g);bindComments(g);
 };
 document.querySelectorAll('[data-cx]').forEach(b=>b.onclick=()=>{const a=cms();a[g.id]=(a[g.id]||[]).filter(c=>c.id!==b.dataset.cx);lsSet(CMK,a);const cb=$('#cmb');if(cb)cb.outerHTML=commentsHTML(g);bindComments(g)});
}

const ARTICLES=[
 {id:'unity-webgl',e:'🧊',t:'إعدادات Unity WebGL',d:'2026-11-18',p:['سرعة التحميل أول اختبار.','فعّل Code Stripping.','الموقع يقبل Disabled وGzip وBrotli.']},
 {id:'first-30s',e:'⏱️',t:'الثواني الثلاثون الأولى',d:'2026-11-21',p:['اللاعب يحكم سريعاً.','قدّم خطّافاً.','أعطه سبباً للعودة.']},
 {id:'mobile-tips',e:'📱',t:'نصائح للجوال',d:'2026-11-24',p:['أزرار كبيرة.','حدّد الاتجاه.','وفّر الذاكرة.']},
 {id:'publish-guide',e:'🚀',t:'قبل النشر',d:'2026-11-28',p:['العبها مرتين.','غلاف 16:9.','تأكد من الحقوق.']}
];
const artCard=a=>`<a class='ar' href='#post-${esc(a.id)}'><span class='ae'>${a.e}</span><b>${esc(a.t)}</b><small>${esc(a.d)}</small><p style='color:var(--muted);font-size:.82rem;margin-top:6px'>${esc((a.p[0]||'').slice(0,80))}...</p></a>`;
const artGrid=l=>`<div class='grid' style='grid-template-columns:repeat(auto-fill,minmax(230px,1fr))'>${l.map(artCard).join('')}</div>`;
const newsRow=()=>`<div class='rh'><h2>📰 الأخبار</h2><a href='#news'>الكل ←</a></div>${artGrid(ARTICLES.slice(0,3))}`;

function newsPage(){document.title='الأخبار - '+SITE.name;app.innerHTML=`<div class='fade'><div class='rh'><h2>📰 الأخبار</h2></div>${artGrid(ARTICLES)}${foot()}</div>`}
function postPage(id){const a=ARTICLES.find(x=>x.id===id);if(!a)return newsPage();document.title=a.t+' - '+SITE.name;app.innerHTML=`<div class='fade art'><a href='#news' style='color:var(--main)'>← كل المقالات</a><h1 style='margin:14px 0 4px;font-size:1.4rem'>${a.e} ${esc(a.t)}</h1><small style='color:var(--muted)'>${esc(a.d)}</small>${a.p.map(p=>`<p>${esc(p)}</p>`).join('')}<div class='rh'><h2>مقالات أخرى</h2></div>${artGrid(ARTICLES.filter(x=>x.id!==id).slice(0,2))}${foot()}</div>`;window.scrollTo(0,0)}

function leadersPage(){
 document.title='المتصدرون - '+SITE.name;
 const l=Object.values(users()).filter(u=>!u.banned).sort((a,b)=>(b.xp||0)-(a.xp||0)).slice(0,20);
 app.innerHTML=`<div class='fade'><div class='rh'><h2>🏆 المتصدرون</h2></div>${l.length?l.map((u,i)=>`<div class='rl'><div class='t' style='background:var(--card2)'>${['🥇','🥈','🥉'][i]||i+1}</div><div class='i'><b>${esc(u.avatar||'😎')} ${esc(u.name)}</b><small>Lv${lvl(u.xp)} • ${u.xp||0} XP ${u.role==='dev'?'• مطوّر':''}</small></div></div>`).join(''):"<div class='empty'><b>🏆</b>لا لاعبين.<br><a class='btn' href='#login'>سجّل</a></div>"}${foot()}</div>`;
}

/* ============================================================
   لوحة الإدارة
   ============================================================ */
let AF=0,AL=0,AT='ov';
function pc(){return ALL.filter(g=>g.status==='pending').length}
function adminLogin(code){
 if(Date.now()<AL)throw 'انتظر '+Math.ceil((AL-Date.now())/1000)+' ثانية';
 if(code!==ADMIN_CODE){if(++AF>=5){AL=Date.now()+60000;AF=0}throw 'كود خاطئ'}
 AF=0;ADM=true;try{sessionStorage.setItem('pv_adm','1')}catch(e){}renderHead();
}
function adminOut(){ADM=false;try{sessionStorage.removeItem('pv_adm')}catch(e){}renderHead();toast('خرجت');go('');route()}

function adminPage(){
 document.title='لوحة الإدارة - '+SITE.name;
 renderHead();
 if(!ADM){
  app.innerHTML=`<div class='fade'><section class='box ac'><h2>🛡️ دخول الإدارة</h2><p class='sub'>أدخل كود الإدارة.</p><input id='ac' type='password' placeholder='الكود'><div class='err' id='aerr'></div><button class='btn' id='ago' style='width:100%;padding:12px'>دخول</button></section>${foot()}</div>`;
  const go2=()=>{try{adminLogin($('#ac').value);toast('أهلاً 🛡️');route()}catch(e){$('#aerr').textContent=typeof e==='string'?e:'خطأ'}};
  $('#ago').onclick=go2;$('#ac').onkeydown=e=>{if(e.key==='Enter')go2()};
  return;
 }
 const us=Object.values(users());
 const pend=ALL.filter(g=>g.status==='pending');
 const nc=Object.values(cms()).reduce((a,l)=>a+l.length,0);
 const tabs=[['ov','📊 نظرة'],['pe','⏳ المراجعة ('+pend.length+')'],['ga','🎮 الألعاب'],['us','👥 المستخدمون'],['cf','⚙️ الإعدادات']];
 const arow=g=>`<div class='rl'><div class='t' style='background:${bgOf(g)}'>${g.thumb?'':esc(g.emoji||'🎮')}</div><div class='i'><b>${esc(g.title)}</b><small>${esc(g.cat||'')} • ${esc(g.author||'')} <span class='st'>${stLabel(g)}</span></small></div><a class='btn g' href='#game-${esc(g.id)}'>▶</a>${['pending','rejected','hidden'].includes(g.status)?`<button class='btn' data-ap='${esc(g.id)}'>✅</button>`:''}${g.status==='pending'?`<button class='btn g d' data-rj='${esc(g.id)}'>❌</button>`:''}${!g.status||g.status==='live'?`<button class='btn g' data-hot='${esc(g.id)}'>⭐</button><button class='btn g' data-hd='${esc(g.id)}'>🙈</button>`:''}${g.up?`<button class='btn g' data-ed='${esc(g.id)}'>✏️</button><button class='btn g d' data-dl='${esc(g.id)}'>🗑</button>`:''}</div>`;
 const urow=u=>`<div class='rl'><div class='t' style='background:var(--card2)'>${esc(u.avatar||'😎')}</div><div class='i'><b>${esc(u.name)}</b> <span class='rb'>${u.role==='dev'?'مطوّر':'لاعب'}</span><small>${esc(u.email)} • ${u.xp||0} XP${u.banned?' • 🚫':''}</small></div><button class='btn g' data-ban='${esc(u.id)}'>${u.banned?'إلغاء':'🚫'}</button><button class='btn g d' data-ud='${esc(u.id)}'>🗑</button></div>`;
 let body='';
 if(AT==='ov')body=`<div class='kp'><div><b>${GAMES.length}</b><small>منشورة</small></div><div><b>${pend.length}</b><small>مراجعة</small></div><div><b>${us.filter(u=>u.role==='dev').length}</b><small>مطورون</small></div><div><b>${us.filter(u=>u.role!=='dev').length}</b><small>لاعبون</small></div><div><b>${nc}</b><small>تعليقات</small></div></div>${pend.length?`<div class='ann' style='border-color:#ffb454'>⏳ ${pend.length} لعبة للمراجعة.</div>`:''}`;
 else if(AT==='pe')body=pend.length?pend.map(arow).join(''):"<div class='empty'><b>✅</b>لا مراجعات</div>";
 else if(AT==='ga')body=ALL.map(arow).join('');
 else if(AT==='us')body=us.length?us.map(urow).join(''):"<div class='empty'><b>👥</b>لا مستخدمين</div>";
 else body=`<div class='box'><h3>⚙️ إعدادات</h3><label class='tg'><input type='checkbox' id='cfa' ${CFG.approval?'checked':''}> مراجعة المطورين</label></div><div class='box'><h3>📢 إعلان</h3><input class='inp' id='cfn' maxlength='160' value='${esc(CFG.announce)}'><button class='btn' id='cfs'>حفظ</button></div><div class='box'><button class='btn g d' id='aout'>⎋ خروج</button></div>`;
 app.innerHTML=`<div class='fade'><div class='rh'><h2>🛡️ لوحة الإدارة</h2></div><div class='tabs' style='flex-wrap:wrap'>${tabs.map(t=>`<button class='tb ${AT===t[0]?'on':''}' data-t='${t[0]}'>${t[1]}</button>`).join('')}</div>${body}${foot()}</div>`;
 const q2=s=>app.querySelectorAll(s),by=id=>ALL.find(x=>x.id===id);
 q2('[data-t]').forEach(b=>b.onclick=()=>{AT=b.dataset.t;adminPage()});
 q2('[data-ap]').forEach(b=>b.onclick=async()=>{const g=by(b.dataset.ap);if(!g)return;g.status='live';delete g.reason;await saveMeta(g);calcCats();toast('✅');adminPage()});
 q2('[data-rj]').forEach(b=>b.onclick=async()=>{const g=by(b.dataset.rj);if(!g)return;const r=prompt('السبب:','');if(r===null)return;g.status='rejected';g.reason=r.trim();await saveMeta(g);calcCats();toast('❌');adminPage()});
 q2('[data-hot]').forEach(b=>b.onclick=()=>{const i=b.dataset.hot,k=CFG.hot.indexOf(i);if(k<0)CFG.hot.push(i);else CFG.hot.splice(k,1);saveCfg();adminPage()});
 q2('[data-hd]').forEach(b=>b.onclick=async()=>{const g=by(b.dataset.hd);if(!g)return;if(g.up){g.status='hidden';await saveMeta(g)}else{const k=CFG.hidden.indexOf(g.id);if(k<0)CFG.hidden.push(g.id);else CFG.hidden.splice(k,1);saveCfg()}calcCats();adminPage()});
 q2('[data-ed]').forEach(b=>b.onclick=()=>openUp(by(b.dataset.ed)));
 q2('[data-dl]').forEach(b=>b.onclick=()=>delGame(by(b.dataset.dl)));
 q2('[data-ban]').forEach(b=>b.onclick=()=>{const a=users();if(!a[b.dataset.ban])return;a[b.dataset.ban].banned=!a[b.dataset.ban].banned;lsSet(UK,a);applyUser();adminPage()});
 q2('[data-ud]').forEach(b=>b.onclick=()=>{if(!confirm('حذف نهائي؟'))return;const a=users();delete a[b.dataset.ud];lsSet(UK,a);applyUser();adminPage()});
 const ca=$('#cfa');if(ca)ca.onchange=()=>{CFG.approval=ca.checked;saveCfg();toast('✅')};
 const cs=$('#cfs');if(cs)cs.onclick=()=>{CFG.announce=$('#cfn').value.trim();saveCfg();toast('✅')};
 const ao=$('#aout');if(ao)ao.onclick=adminOut;
}

/* ============================================================
   الإقلاع
   ============================================================ */
window.openUp=openUp;
window.addEventListener('hashchange',route);
document.addEventListener('change',e=>{
 if(e.target.id!=='srt')return;
 const v=e.target.value,l=[...LASTL];
 if(v==='new')l.sort((a,b)=>new Date(b.date)-new Date(a.date));
 if(v==='top')l.sort((a,b)=>plays(b)-plays(a));
 if(v==='az')l.sort((a,b)=>String(a.title||'').localeCompare(String(b.title||''),'ar'));
 const lg=$('#lg');if(lg)lg.innerHTML=l.map(tile).join('');
});
addEventListener('keydown',e=>{
 if(e.key==='/'&&!/INPUT|TEXTAREA|SELECT/.test(document.activeElement.tagName)){e.preventDefault();if(q)q.focus()}
});
try{if(!localStorage.getItem('pv_ck')){const ck=$('#ck');if(ck)ck.style.display='flex'}}catch(e){}
const cka=$('#cka');if(cka)cka.onclick=()=>{try{localStorage.setItem('pv_ck','1')}catch(e){}const ck=$('#ck');if(ck)ck.style.display='none'};

(async()=>{
 await loadSaved();
 applyUser();
 ROUTE_READY=true;
 route();
})();
</script>
</body>
</html>
