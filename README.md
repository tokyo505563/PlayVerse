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

.gp{display:grid;grid-template-columns:minmax(0,1fr) 300px;gap:18px;align-items:start;max-width:1600px;margin:0 auto}
.pl{position:relative;border-radius:18px;overflow:hidden;background:#000;width:100%;min-height:min(85vh,900px);box-shadow:0 24px 60px var(--glow);border:1px solid var(--line);transition:all .3s}
.pl.pt{aspect-ratio:9/16;height:min(90vh,900px);width:auto;max-width:100%;margin-inline:auto}
.pl iframe{position:absolute;inset:0;width:100%;height:100%;border:0;display:block;background:#000}
.pl:fullscreen,.pl:-webkit-full-screen{width:100vw;height:100vh;border-radius:0;max-height:none;min-height:0}
.pl:fullscreen iframe,.pl:-webkit-full-screen iframe{width:100vw;height:100vh}
.pl.fs-fallback{position:fixed!important;inset:0!important;z-index:9999!important;width:100vw!important;height:100vh!important;max-height:none!important;border-radius:0!important;margin:0!important;min-height:0!important}
.pl.fs-fallback iframe{width:100vw!important;height:100vh!important}
body:has(.pl.fs-fallback){overflow:hidden}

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
 .pl{min-height:60vh}.pl.pt{height:70vh;width:100%}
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
.rb{display:inline-block;padding:2px 10px;border-radius:20px;font-size:.7rem;background:var(--main);color:#fff;vertical-align:middle}
@media(max-width:820px){.lgb span{display:none}.lgb{padding:8px 12px!important}.uchip b{display:none}.uchip{padding:5px 8px}}
.hero.car:after{display:none}.hero .sl{position:absolute;inset:0;display:flex;align-items:flex-end;padding:28px;opacity:0;transition:opacity .7s;pointer-events:none;isolation:isolate}.hero .sl.on{opacity:1;pointer-events:auto}.hero .sl:before{content:'';position:absolute;inset:0;z-index:-1;background:linear-gradient(0deg,rgba(8,8,18,.92),rgba(8,8,18,.1) 75%)}
.dots{position:absolute;bottom:12px;left:50%;transform:translateX(-50%);display:flex;gap:6px;z-index:3}.dots i{width:8px;height:8px;border-radius:8px;background:rgba(255,255,255,.4);cursor:pointer;transition:.3s}.dots i.on{width:22px;background:#fff}
.ann{background:var(--card);border:1px solid var(--main);border-radius:12px;padding:10px 14px;margin:10px 0;font-size:.88rem}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:10px 0}.dc{display:flex;align-items:center;gap:10px;padding:12px 14px;border-radius:var(--r);background:var(--card);border:1px solid var(--line);transition:.2s}.dc:hover{border-color:var(--main);transform:translateY(-3px)}.dc>span:first-child{font-size:1.8rem}.dc div{flex:1}.dc small{display:block;color:var(--muted);font-size:.78rem}
.xpb{height:8px;border-radius:8px;background:var(--bg);overflow:hidden;margin-bottom:6px}.xpb i{display:block;height:100%;background:linear-gradient(90deg,var(--main),var(--main2));transition:width .25s ease}
.xpmsg{font-size:.8rem;color:var(--muted)}
.lv{background:var(--main);color:#fff;border-radius:10px;padding:0 6px;font-size:.65rem}
@media(max-width:820px){.two{grid-template-columns:1fr}.hero .sl{padding:18px}}
.diag{background:#1a0d0d;border:1px solid #ff4d4d;border-radius:12px;padding:14px;margin-top:10px;font-size:.85rem;line-height:1.7}
.diag h4{color:#ff6b6b;margin-bottom:8px;font-size:.95rem}
.diag ul{padding-right:18px;margin:6px 0}.diag li{margin:4px 0;color:#ffb4b4}
.diag .fix{color:#8f8;font-weight:600}
.diag .btn{margin-top:8px;margin-inline-end:6px}
.diag code{background:#2a1010;padding:1px 6px;border-radius:4px;color:#ffb4b4;font-size:.8rem}
.warnbar{position:absolute;bottom:10px;left:10px;right:10px;background:#3a2a0d;border:1px solid #ffb454;border-radius:12px;padding:10px 14px;color:#ffd580;font-size:.82rem;z-index:5;display:flex;align-items:center;gap:10px}

.pcard{background:#0f1018;border:1px solid var(--line);border-radius:18px;overflow:hidden;box-shadow:0 24px 60px var(--glow)}
.pbar{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:8px 20px;background:#0f1018;color:#fff;flex-wrap:wrap}
.gtitle{display:flex;align-items:center;gap:10px;font-weight:800;font-size:1.05rem;min-width:0}
.gtitle .gi{width:34px;height:34px;border-radius:10px;display:grid;place-items:center;background:linear-gradient(135deg,var(--main),var(--main2));font-size:1.1rem;flex:none}
.gtitle b{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.pbtns{display:flex;gap:8px;flex-wrap:wrap}
.pb{min-width:44px;height:40px;padding:0 14px;border-radius:12px;background:#1c1e2e;color:#fff;display:inline-flex;align-items:center;justify-content:center;gap:6px;font-weight:700;font-size:.9rem;transition:.2s;border:1px solid transparent}
.pb:hover{background:#2a2d45;border-color:var(--main)}
.pb.on{border-color:var(--main2);color:var(--main2)}
.pb.d:hover{border-color:#ff4d4d;color:#ff4d4d}

body:has(.gp) aside{display:none!important}
body:has(.gp) main{margin:0!important;max-width:none!important;width:100%!important;padding:calc(66px + env(safe-area-inset-top,0px)) 0 30px!important}
body:has(.gp) .fade{max-width:none!important;width:100%!important}
body:has(.gp) .gp{
  display:grid!important;
  grid-template-columns:170px minmax(0,1fr) 170px!important;
  gap:12px;align-items:start;
  box-sizing:border-box;
  width:100%!important;max-width:none!important;
  margin:0!important;
  padding:0 12px!important;
}
.gp>.gm{min-width:0;width:100%!important;max-width:none!important}
.pcard .pl,.pcard .pl.pt{
  width:100%!important;max-width:none!important;
  aspect-ratio:auto!important;
  height:calc(100vh - 125px)!important;
  min-height:560px!important;max-height:none!important;
  border-radius:0!important;margin:0!important;border:0!important;box-shadow:none!important;
}
.pcard .pl:fullscreen,.pcard .pl:-webkit-full-screen{width:100vw!important;height:100vh!important;min-height:0!important}
.pcard .pl.fs-fallback{position:fixed!important;inset:0!important;width:100vw!important;height:100vh!important;min-height:0!important;z-index:9999!important}
.gm .box{margin-inline:0!important}
.fade>footer{margin-inline:12px!important}
.sd{display:flex;flex-direction:column;gap:12px;position:sticky;top:76px;max-height:calc(100vh - 90px);overflow-y:auto;scrollbar-width:none}
.sd::-webkit-scrollbar{display:none}
.sd .tile{flex:none}
.sd .th{aspect-ratio:4/3;font-size:2.4rem}
@media(max-width:1000px){
  body:has(.gp) .gp{grid-template-columns:1fr!important}
  .gp>.gm{order:-1}
  .sd{flex-direction:row;position:static;max-height:none;overflow-x:auto}
  .sd .tile{flex:0 0 150px}
}
@media(max-width:820px){
  body:has(.gp) aside{display:block!important}
  .pcard .pl,.pcard .pl.pt{height:75vh!important;min-height:360px!important}
}
:root[data-accent=blue]{--main:#3b82f6;--main2:#06b6d4;--glow:rgba(59,130,246,.35)}
:root[data-accent=green]{--main:#10b981;--main2:#84cc16;--glow:rgba(16,185,129,.35)}
:root[data-accent=orange]{--main:#f97316;--main2:#eab308;--glow:rgba(249,115,22,.35)}
:root[data-accent=rose]{--main:#ec4899;--main2:#f43f5e;--glow:rgba(236,72,153,.35)}
body{background-image:radial-gradient(900px 500px at 85% -5%,color-mix(in srgb,var(--main) 16%,transparent),transparent),radial-gradient(700px 400px at 5% 30%,color-mix(in srgb,var(--main2) 10%,transparent),transparent);background-attachment:fixed}
.stat-strip{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:12px;margin:16px 0}
.st{position:relative;overflow:hidden;background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:14px 16px;display:flex;flex-direction:column;align-items:center;gap:2px}
.st span{font-size:1.4rem}
.st b{font-size:1.7rem;font-weight:900;background:linear-gradient(90deg,var(--main),var(--main2));-webkit-background-clip:text;background-clip:text;color:transparent}
.st small{color:var(--muted);font-size:.78rem}
.catgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:12px}
.catc{--h:260;display:flex;flex-direction:column;gap:2px;padding:16px;border-radius:var(--r);color:#fff;background:linear-gradient(135deg,hsl(var(--h),70%,52%),hsl(calc(var(--h) + 50),75%,36%));transition:transform .2s,box-shadow .2s;position:relative;overflow:hidden}
.catc:hover{transform:translateY(-4px);box-shadow:0 16px 36px rgba(0,0,0,.35)}
.catc .ce{font-size:2.2rem;filter:drop-shadow(0 6px 10px rgba(0,0,0,.3))}
.catc b{font-size:1rem}
.catc small{opacity:.8;font-size:.75rem}
.catc:after{content:"";position:absolute;inset-inline-end:-18px;bottom:-18px;width:80px;height:80px;border-radius:50%;background:rgba(255,255,255,.12)}
.devgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:12px}
.devc{display:flex;align-items:center;gap:12px;padding:12px 14px;border-radius:var(--r);background:var(--card);border:1px solid var(--line);transition:.2s}
.devc:hover{border-color:var(--main);transform:translateY(-3px);box-shadow:0 14px 30px var(--glow)}
.dav{width:52px;height:52px;border-radius:16px;display:grid;place-items:center;font-size:1.7rem;flex:none;color:#fff}
.dav.big{width:96px;height:96px;border-radius:26px;font-size:3rem;box-shadow:0 18px 40px rgba(0,0,0,.35)}
.dinfo{min-width:0}
.dinfo b{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.dinfo small{color:var(--muted);font-size:.78rem}
.vf{display:inline-grid;place-items:center;width:18px;height:18px;border-radius:50%;background:var(--main);color:#fff;font-size:.65rem;vertical-align:middle}
.devhead{--h:260;display:flex;align-items:center;gap:20px;flex-wrap:wrap;padding:26px;border-radius:22px;margin-bottom:6px;color:#fff;background:linear-gradient(135deg,hsl(var(--h),60%,38%),hsl(calc(var(--h) + 60),65%,24%));box-shadow:0 24px 60px var(--glow)}
.devhead h1{font-size:1.7rem;font-weight:900}
.devhead p{opacity:.85;max-width:560px;margin:4px 0 10px}
.cta{display:flex;align-items:center;gap:16px;flex-wrap:wrap;padding:22px;margin:22px 0;border-radius:20px;background:linear-gradient(135deg,var(--main),var(--main2));color:#fff;box-shadow:0 20px 50px var(--glow)}
.cta div{flex:1;min-width:200px}
.cta h3{font-size:1.2rem;margin-bottom:4px}
.cta p{opacity:.92;font-size:.9rem;color:#fff}
.cta .btn{background:#fff;color:#111;box-shadow:none}
.rank{position:absolute;top:8px;right:8px;z-index:1;min-width:30px;height:30px;padding:0 6px;border-radius:10px;display:grid;place-items:center;background:rgba(0,0,0,.62);backdrop-filter:blur(6px);color:#fff;font-weight:900;font-size:.9rem}
.toolbar{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;margin-bottom:14px}
.rtools{display:flex;align-items:center;gap:10px}
.sel{background:var(--card);color:var(--text);border:1px solid var(--line);border-radius:12px;padding:7px 12px;font:inherit;font-size:.85rem;outline:0}
.sel:focus{border-color:var(--main)}
button.chip{font:inherit;cursor:pointer}
.chip.on{border-color:var(--main);color:var(--text);background:var(--card2)}
footer.ft{text-align:start;margin-top:48px;padding-top:28px}
.ftg{display:grid;grid-template-columns:1.6fr 1fr 1fr 1fr;gap:24px}
footer.ft h5{font-size:.85rem;margin-bottom:8px;color:var(--text)}
footer.ft a{display:block;margin:0 0 6px;color:var(--muted);font-size:.85rem}
footer.ft a:hover{color:var(--main)}
footer.ft p{margin:8px 0 0;line-height:1.8}
.ft .cp{text-align:center;margin-top:22px;padding-top:14px;border-top:1px solid var(--line);font-size:.78rem}
@media(max-width:700px){.ftg{grid-template-columns:1fr 1fr}.ftb{grid-column:1/-1}}
.sharerow{display:flex;gap:8px;flex-wrap:wrap}
.sharerow .btn{padding:8px 14px;font-size:.85rem}
.doc h3{margin:18px 0 6px;font-size:1.05rem}
.doc p,.doc li{color:var(--muted);line-height:1.9}
.doc ul,.doc ol{padding-right:22px}
details{background:var(--bg);border:1px solid var(--line);border-radius:12px;padding:10px 14px;margin:8px 0}
details summary{cursor:pointer;font-weight:700}
details[open] summary{margin-bottom:6px;color:var(--main)}
details p{color:var(--muted);line-height:1.9}
#totop{position:fixed;bottom:20px;left:16px;width:44px;height:44px;border-radius:14px;background:linear-gradient(135deg,var(--main),var(--main2));color:#fff;font-size:1.2rem;z-index:40;opacity:0;pointer-events:none;transition:.25s;box-shadow:0 10px 28px var(--glow)}
#totop.s{opacity:1;pointer-events:auto}
@media(max-width:600px){#acc{display:none}}

.adl{display:flex;flex-direction:column;gap:8px}
.adr{display:flex;align-items:center;gap:8px;padding:8px 10px;border:1px solid var(--line);border-radius:12px;background:var(--bg)}
.adi{font-size:1.5rem;width:36px;text-align:center;flex:none}
.adn{flex:1;min-width:0}
.adn b{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.adn small{color:var(--muted);font-size:.75rem}
.adr .btn{padding:6px 12px;font-size:.9rem}
@keyframes pulse{0%,100%{box-shadow:0 10px 28px var(--glow)}50%{box-shadow:0 10px 44px rgba(255,92,147,.6)}}
.cover .btn{animation:pulse 2.2s ease-in-out infinite}
@media(prefers-reduced-motion:reduce){.cover .btn,.cover .ic{animation:none}}

body:has(.gp) .gp{grid-template-columns:140px minmax(0,1fr) 140px!important;gap:10px;padding:0 8px!important}
.pcard .pl,.pcard .pl.pt{height:calc(100vh - 112px)!important;min-height:600px!important}
body:has(.gp.wide) .gp{grid-template-columns:minmax(0,1fr)!important}
.gp.wide>.sd{display:none}
@media(max-width:1000px){
  body:has(.gp) .gp{grid-template-columns:1fr!important}
}
@media(max-width:820px){
  .pcard .pl,.pcard .pl.pt{height:75vh!important;min-height:360px!important}
}
@media(orientation:landscape) and (max-height:520px){
  body:has(.gp) header{display:none}
  body:has(.gp) main{padding-top:6px!important}
  body:has(.gp) .gp{grid-template-columns:1fr!important}
  .gp>.sd{display:none}
  .pcard .pl,.pcard .pl.pt{height:calc(100vh - 64px)!important;min-height:0!important}
}

/* ⭐ NEW: تحسينات إضافية */
.ptimer{position:absolute;top:10px;right:10px;z-index:6;background:rgba(0,0,0,.7);backdrop-filter:blur(8px);color:#fff;padding:6px 12px;border-radius:10px;font-size:.82rem;border:1px solid rgba(255,255,255,.2);font-family:monospace}
.xp-widget{position:fixed;bottom:80px;left:16px;z-index:41;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:10px 14px;min-width:180px;box-shadow:0 10px 30px rgba(0,0,0,.3);transition:.3s;opacity:0;pointer-events:none}
.xp-widget.s{opacity:1;pointer-events:auto}
.xp-widget .lv-badge{display:inline-grid;place-items:center;width:32px;height:32px;border-radius:10px;background:linear-gradient(135deg,var(--main),var(--main2));color:#fff;font-weight:900;font-size:.9rem;margin-inline-end:8px}
@media(max-width:600px){.xp-widget{left:8px;bottom:70px;min-width:150px;padding:8px 10px}}
</style>
</head>
<body>
<header>
  <button class="ib" id="menu" aria-label="القائمة">☰</button>
  <a class="logo" href="#">🎮 PlayVerse</a>
  <div class="sbox"><i>🔍</i><input id="q" type="search" placeholder="ابحث بين الألعاب..." autocomplete="off"><div id="sug"></div></div>
  <span id="hacc" style="display:flex"></span>
  <button class="btn upb" id="up" style="padding:8px 16px;font-size:.85rem">＋ <span>انشر لعبة</span></button>
  <button class="ib" id="acc" aria-label="اللون" title="تغيير لون الموقع">🎨</button>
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
   <div class="dz" id="dz2"><span class="badge-step">الخطوة 2</span><div style="font-size:2.2rem">📦</div><b id="dzt2">اسحب ملفات اللعبة هنا</b><small>اسحب مجلد اللعبة كاملاً أو أي ملفات أو zip</small></div>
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
   <label class="fl">نبذة عن المطوّر (تظهر في صفحتك)</label><input type="text" id="fb" maxlength="160">
   <label class="fl">رابط موقعك أو حسابك (اختياري)</label><input type="text" id="fk" placeholder="https://" dir="ltr">
   <button class="btn" id="fp" style="width:100%;margin-top:16px;padding:13px">🔍 فحص ونشر اللعبة</button>
  </div>
 </div>
 <p class="note">☁️ الألعاب تُرفع إلى السحابة وتظهر لجميع الزوار على كل الأجهزة. لضمان عمل Unity WebGL، افتح الموقع عبر HTTPS.</p>
</div></div>
<div id='ck'><span>🍪 نستخدم ملفات تعريف الارتباط. <a href='#privacy'>سياسة الخصوصية</a></span><button class='btn' id='cka' style='padding:7px 16px;font-size:.82rem'>موافق</button></div>
<div id="lb"><img alt=""></div>
<button id="totop" aria-label="للأعلى">↑</button>
<div id="toast"></div>

<script>
'use strict';

/* ============================================================
   الإعدادات
   ============================================================ */
const SITE={name:"PlayVerse",email:"your-email@example.com"};
let CFG={approval:true,announce:'',hidden:[],hot:['circle-rush']};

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
 about:["من نحن",`<div class="doc"><p>${SITE.name} منصة ألعاب متصفح مجانية تعمل على الجوال والكمبيوتر بدون تحميل أو تسجيل.</p>
 <h3>🎯 رؤيتنا</h3><p>أن نجمع ألعاباً ممتعة في مكان واحد، ونمنح المطورين المستقلين منصة بسيطة لنشر ألعابهم ووصولها لجمهور حقيقي.</p>
 <h3>✨ ماذا نقدم؟</h3><ul><li>ألعاب مجانية تعمل مباشرة من المتصفح.</li><li>أدوات نشر سهلة للمطورين: ارفع المجلد أو ملف zip وانتهى.</li><li>صفحة خاصة لكل مطوّر وإحصائيات حقيقية لألعابه.</li></ul>
 <p><a class="btn" href="#docs">📘 دليل النشر للمطورين</a></p></div>`],
 privacy:["سياسة الخصوصية",`<div class="doc"><p>نحترم خصوصيتك ونجمع أقل قدر ممكن من البيانات.</p>
 <h3>ما الذي نخزّنه؟</h3><ul><li>تفضيلاتك (المفضلة، آخر ما لعبت، الوضع الليلي) على جهازك فقط.</li><li>حسابات اللاعبين والمطورين محلية على جهازك ولا تُرسل لأي خادم.</li><li>الألعاب التي ينشرها المطورون وبياناتها (الاسم، الوصف، الغلاف) تُخزَّن على خوادمنا وتظهر لجميع الزوار.</li><li>عدّادات التشغيل والإعجابات أرقام مجهولة بلا هوية.</li></ul>
 <h3>ملفات تعريف الارتباط</h3><p>نستخدم التخزين المحلي لحفظ تفضيلاتك فقط، ولا نستخدمه للتتبع الإعلاني.</p>
 <h3>التواصل</h3><p>لأي استفسار عن خصوصيتك راسلنا من صفحة <a href="#contact">اتصل بنا</a>.</p></div>`],
 terms:["شروط الاستخدام",`<div class="doc"><p>باستخدامك الموقع فإنك توافق على الشروط التالية:</p>
 <ul><li>الألعاب للاستخدام الشخصي والترفيه.</li><li>يلتزم المطوّر بأنه يملك حقوق لعبته أو مصرّح له بنشرها، ولا يجوز نشر محتوى مخالف للقانون أو مسيء أو ينتهك حقوق الآخرين.</li><li>يحق للإدارة إخفاء أو حذف أي لعبة مخالفة دون إشعار مسبق.</li><li>لا نتحمل مسؤولية محتوى الألعاب التي ينشرها المطورون.</li><li>يمكن تعديل هذه الشروط في أي وقت.</li></ul>
 <p>للإبلاغ عن لعبة مخالفة استخدم زر «🚩 إبلاغ» في صفحة اللعبة.</p></div>`],
 contact:["اتصل بنا",`<div class="doc"><p>يسعدنا سماع رأيك أو اقتراحك أو بلاغك.</p>
 <p>📧 <b>${SITE.email}</b></p>
 <p><a class="btn" href="mailto:${SITE.email}">✉️ أرسل رسالة</a></p>
 <h3>قبل أن تراسلنا</h3><p>قد تجد إجابتك في <a href="#faq">الأسئلة الشائعة</a> أو في <a href="#docs">دليل المطورين</a>.</p></div>`],
 faq:["الأسئلة الشائعة",`<div class="doc">
 <details><summary>هل الألعاب مجانية؟</summary><p>نعم، جميع الألعاب مجانية وتعمل مباشرة من المتصفح.</p></details>
 <details><summary>هل أحتاج لإنشاء حساب للعب؟</summary><p>لا. الحساب اختياري، ويفيدك لحفظ مفضلتك وآخر ما لعبت.</p></details>
 <details><summary>كيف أنشر لعبتي؟</summary><p>اضغط «انشر لعبة» في الأعلى، واختر ملف index.html ثم مجلد اللعبة أو ملف zip، وأضف الغلاف والوصف. التفاصيل في <a href="#docs">دليل المطورين</a>.</p></details>
 <details><summary>هل تدعمون ألعاب Unity؟</summary><p>نعم، ارفع مجلد Build كاملاً مع index.html. الملفات المضغوطة بصيغة br وgz تُفك تلقائياً.</p></details>
 <details><summary>ما الحجم الأقصى للعبة؟</summary><p>الحد الأقصى لكل ملف 50MB. اضغط الصور والأصوات لتقليل الحجم.</p></details>
 <details><summary>لماذا لا تعمل لعبتي؟</summary><p>تأكد أن index.html في جذر المجلد وأن المسارات نسبية، وراجع «سجل اللعبة» أسفل شاشة اللعب لمعرفة الأخطاء.</p></details>
 <details><summary>كيف أبلغ عن لعبة مخالفة؟</summary><p>من صفحة اللعبة اضغط «🚩 إبلاغ» وسيفتح لك بريداً جاهزاً للإرسال.</p></details></div>`],
 docs:["دليل المطورين",`<div class="doc">
 <h3>🚀 انشر لعبتك في 3 خطوات</h3><ol><li>جهّز لعبتك كمجلد فيه ملف <b>index.html</b> في الجذر (أو ملف zip).</li><li>اضغط «انشر لعبة» واختر index.html ثم المجلد أو الملفات.</li><li>أضف الغلاف واللقطات والوصف ثم «فحص ونشر».</li></ol>
 <h3>🎮 الأنواع المدعومة</h3><ul><li>HTML5 / JavaScript / Canvas / Phaser.</li><li>Unity WebGL: ارفع مجلد Build كاملاً.</li><li>Godot وConstruct وأي محرك يصدّر للويب.</li></ul>
 <h3>📏 المتطلبات</h3><ul><li>ملف index.html في الجذر.</li><li>مسارات الملفات نسبية (مثل ./game.js).</li><li>الحد الأقصى لكل ملف 50MB.</li><li>غلاف بنسبة 16:9، ويمكن إضافة 4 لقطات شاشة.</li></ul>
 <h3>✅ نصائح لتنجح لعبتك</h3><ul><li>اجعل أول 10 ثوانٍ ممتعة وواضحة.</li><li>أضف وصفاً قصيراً جذاباً ووسوماً مناسبة.</li><li>حدّد أدوات التحكم (لوحة مفاتيح، لمس، ماوس).</li><li>اجعل اللعبة تتكيف مع الجوال والكمبيوتر.</li></ul>
 <h3>📊 تابع نتائجك</h3><p>من «لوحة المطوّر» ترى عدد التشغيلات والإعجابات لكل لعبة، وتعدّلها أو تحذفها. وصفحتك العامة تظهر في قسم <a href="#devs">المطورون</a>.</p>
 <p><button class="btn" onclick="openUp()">＋ انشر لعبتك الآن</button></p></div>`]
};
const DEMOS={
memory:`<!DOCTYPE html><html><body style="margin:0;background:#12131f;color:#fff;font-family:Arial;display:flex;flex-direction:column;align-items:center;justify-content:center;height:100vh;user-select:none"><div id=i style="margin-bottom:10px;font-size:18px">الحركات: 0</div><div id=g style="display:grid;grid-template-columns:repeat(4,1fr);gap:10px;width:min(90vw,70vh)"></div><script>var E='🍎🍌🍇🍒🍉🥝🍑🍋'.match(/./gu),a=E.concat(E).sort(function(){return Math.random()-.5}),o=[],m=0,done=0,g=document.getElementById('g');a.forEach(function(e){var c=document.createElement('div');c.style.cssText='aspect-ratio:1;border-radius:14px;background:#7c5cff;display:grid;place-items:center;font-size:min(9vw,8vh);cursor:pointer';c.onclick=function(){if(o.length>1||c.dataset.u)return;c.dataset.u=1;c.style.background='#232640';c.textContent=e;o.push(c);if(o.length==2){m++;document.getElementById('i').textContent='الحركات: '+m;if(o[0].textContent==o[1].textContent){o=[];if(++done==8)document.getElementById('i').textContent='🎉 أنهيتها في '+m+' حركة!'}else setTimeout(function(){o.forEach(function(x){x.textContent='';x.style.background='#7c5cff';delete x.dataset.u});o=[]},700)}};g.appendChild(c)});<\/script></body></html>`,
ttt:`<!DOCTYPE html><html><body style="margin:0;background:#12131f;color:#fff;font-family:Arial;display:flex;flex-direction:column;align-items:center;justify-content:center;height:100vh;user-select:none"><div id=i style="font-size:20px;margin-bottom:12px">دورك (❌)</div><div id=g style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;width:min(85vw,55vh)"></div><button onclick="location.reload()" style="margin-top:14px;padding:8px 22px;border:0;border-radius:10px;background:#7c5cff;color:#fff;font-size:16px">جديدة</button><script>var b=Array(9).fill(''),L=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]],over=0,g=document.getElementById('g'),cs=[];function w(b){for(var i=0;i<8;i++){var l=L[i];if(b[l[0]]&&b[l[0]]==b[l[1]]&&b[l[0]]==b[l[2]])return b[l[0]]}return b.indexOf('')<0?'T':''}function mm(b,p){var r=w(b);if(r=='O')return 1;if(r=='X')return-1;if(r=='T')return 0;var best=p=='O'?-2:2;for(var i=0;i<9;i++)if(!b[i]){b[i]=p;var s=mm(b,p=='O'?'X':'O');b[i]='';if(p=='O'?s>best:s<best)best=s}return best}function ai(){var bi=-1,bs=-2;for(var i=0;i<9;i++)if(!b[i]){b[i]='O';var s=mm(b,'X');b[i]='';if(s>bs){bs=s;bi=i}}b[bi]='O'}function draw(){cs.forEach(function(c,i){c.textContent=b[i]=='X'?'❌':b[i]=='O'?'⭕':''});var r=w(b);if(r){over=1;document.getElementById('i').textContent=r=='X'?'🎉 فزت!':r=='O'?'🤖 فاز':'🤝 تعادل'}}for(var i=0;i<9;i++)(function(i){var c=document.createElement('div');c.style.cssText='aspect-ratio:1;border-radius:14px;background:#232640;display:grid;place-items:center;font-size:min(14vw,10vh);cursor:pointer';c.onclick=function(){if(over||b[i])return;b[i]='X';draw();if(!over){ai();draw()}};cs.push(c);g.appendChild(c)})(i);<\/script></body></html>`,
react:`<!DOCTYPE html><html><body id=b style="margin:0;height:100vh;display:grid;place-items:center;background:#c0392b;color:#fff;font-family:Arial;text-align:center;user-select:none;cursor:pointer"><div><div id=t style="font-size:34px;font-weight:bold">اضغط للبدء</div><div id=s style="margin-top:12px;font-size:18px"></div></div><script>var st=0,tm,go=0,best=0,bd=document.getElementById('b'),t=document.getElementById('t'),s=document.getElementById('s');bd.onpointerdown=function(){if(st==0||st==3){st=1;bd.style.background='#c0392b';t.textContent='انتظر...';s.textContent='';tm=setTimeout(function(){st=2;go=Date.now();bd.style.background='#27ae60';t.textContent='اضغط!'},1500+Math.random()*3000)}else if(st==1){clearTimeout(tm);st=3;t.textContent='مبكر! 😅';s.textContent='اضغط مجدداً'}else if(st==2){var d=Date.now()-go;st=3;bd.style.background='#2980b9';best=best?Math.min(best,d):d;t.textContent=d+' ms';s.textContent='أفضل: '+best+' ms'}};<\/script></body></html>`,
circle:`<!DOCTYPE html><html><body style="margin:0;background:#12131f;color:#fff;font-family:Arial;overflow:hidden;user-select:none;touch-action:manipulation"><div style="position:absolute;top:10px;width:100%;text-align:center;font-size:20px;z-index:2">النقاط: <b id=s>0</b> | الوقت: <b id=t>30</b></div><div id=c style="position:absolute;inset:0"></div><script>var s=0,t=30,run=1,c=document.getElementById('c');function sp(){if(!run)return;var d=document.createElement('div'),z=46+Math.random()*44;d.style.cssText='position:absolute;border-radius:50%;cursor:pointer;box-shadow:0 0 24px currentColor;color:hsl('+Math.random()*360+',90%,62%);background:currentColor;width:'+z+'px;height:'+z+'px;left:'+Math.random()*(innerWidth-z)+'px;top:'+(50+Math.random()*(innerHeight-z-50))+'px';d.onpointerdown=function(){s++;document.getElementById('s').textContent=s;d.remove()};c.appendChild(d);setTimeout(function(){d.remove()},1000);setTimeout(sp,380)}sp();var i=setInterval(function(){t--;document.getElementById('t').textContent=t;if(t<=0){run=0;clearInterval(i);c.innerHTML='<div style="text-align:center;margin-top:18vh;font-size:30px">انتهى! 🎉<br>نتيجتك: '+s+'<br><br><button onclick="location.reload()" style="font-size:18px;padding:10px 26px;border-radius:12px;border:0;background:#7c5cff;color:#fff">العب</button></div>'}},1000);<\/script></body></html>`,
snake:`<!DOCTYPE html><html><body style="margin:0;background:#12131f;display:grid;place-items:center;height:100vh;touch-action:none;overflow:hidden"><canvas id=c></canvas><script>var c=document.getElementById('c'),x=c.getContext('2d'),N=20,Z,s,d,nd,f,sc,dead;function fit(){Z=Math.floor(Math.min(innerWidth,innerHeight)/N);c.width=c.height=Z*N}function food(){f=[Math.random()*N|0,Math.random()*N|0]}function init(){s=[[10,10],[9,10],[8,10]];d=[1,0];nd=d;sc=0;dead=0;food()}function turn(a,b){if(a!==-d[0]||b!==-d[1])nd=[a,b]}onkeydown=function(e){var k=e.key;if(k=='ArrowLeft')turn(-1,0);if(k=='ArrowRight')turn(1,0);if(k=='ArrowUp')turn(0,-1);if(k=='ArrowDown')turn(0,1);if(dead&&k==' ')init()};var tx,ty;ontouchstart=function(e){tx=e.touches[0].clientX;ty=e.touches[0].clientY;if(dead)init()};ontouchend=function(e){var a=e.changedTouches[0].clientX-tx,b=e.changedTouches[0].clientY-ty;if(Math.abs(a)>Math.abs(b))turn(a>0?1:-1,0);else turn(0,b>0?1:-1)};function step(){if(dead)return;d=nd;var h=[s[0][0]+d[0],s[0][1]+d[1]];if(h[0]<0||h[1]<0||h[0]>=N||h[1]>=N||s.some(function(p){return p[0]==h[0]&&p[1]==h[1]}))dead=1;else{s.unshift(h);if(h[0]==f[0]&&h[1]==f[1]){sc++;food()}else s.pop()}}function draw(){x.fillStyle='#1a1c2b';x.fillRect(0,0,c.width,c.height);x.fillStyle='#ff5c93';x.beginPath();x.arc(f[0]*Z+Z/2,f[1]*Z+Z/2,Z/2.4,0,7);x.fill();s.forEach(function(p,i){x.fillStyle=i?'#7c5cff':'#b9a8ff';x.fillRect(p[0]*Z+1,p[1]*Z+1,Z-2,Z-2)});x.fillStyle='#fff';x.font='16px Arial';x.fillText('النقاط: '+sc,8,20);if(dead){x.font='20px Arial';x.textAlign='center';x.fillText('انتهت - المس أو مسافة',c.width/2,c.height/2);x.textAlign='left'}}fit();init();onresize=fit;setInterval(function(){step();draw()},120);<\/script></body></html>`};

/* ============================================================
   أدوات مساعدة
   ============================================================ */
const $=s=>document.querySelector(s);
const $$=s=>document.querySelectorAll(s);
const app=$('#app'),side=$('#side');
const esc=s=>String(s==null?'':s).replace(/[&<>"']/g,m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]));
const fmt=n=>{n=+n||0;return n>=1000?(n/1000).toFixed(n>=10000?0:1)+'K':String(n)};
const go=h=>{try{location.hash=h}catch(e){}};
const debounce=(fn,ms=200)=>{let t;return(...a)=>{clearTimeout(t);t=setTimeout(()=>fn(...a),ms)}};
const sleep=ms=>new Promise(r=>setTimeout(r,ms));
const safeLink=u=>/^https?:\/\//i.test(String(u||'').trim())?String(u).trim():'';
const cleanLink=u=>{u=String(u||'').trim();if(!u)return '';if(!/^https?:\/\//i.test(u))u='https://'+u;return safeLink(u).slice(0,200)};
const devName=g=>((g.author||'').trim())||'مطوّر مستقل';

/* ⭐ NEW: تنسيق الوقت */
const fmtTime=sec=>{
  sec=+sec||0;if(sec<60)return sec+'ث';
  const h=Math.floor(sec/3600),m=Math.floor((sec%3600)/60);
  if(h>0)return h+'س '+m+'د';return m+'د';
};

/* ============================================================
   الحالة
   ============================================================ */
let U=null;
let ADMIN=false;
let S={likes:{},fav:[],recent:[],plays:{}};
const skey=()=>'pv'+(U&&U.id?':'+U.id:'');
function loadS(){S={likes:{},fav:[],recent:[],plays:{}};
 try{const raw=localStorage.getItem(skey());if(raw)S=Object.assign(S,JSON.parse(raw))}catch(e){}
 if(!Array.isArray(S.fav))S.fav=[];
 if(!Array.isArray(S.recent))S.recent=[];
 if(typeof S.likes!=='object'||!S.likes)S.likes={};
 if(typeof S.plays!=='object'||!S.plays)S.plays={};
}
const save=()=>{try{localStorage.setItem(skey(),JSON.stringify(S))}catch(e){}};
const STATS={};let STATS_OK=false;
const plays=g=>{const base=+g.seed||0;const st=STATS[g.id];const extra=STATS_OK?(st?+st.plays||0:0):(S.plays&&S.plays[g.id]?+S.plays[g.id]:0);return base+extra};
const likesOf=g=>{const st=STATS[g.id];return Math.round((+g.seed||0)/40)+(STATS_OK?(st?+st.likes||0:0):(S.likes&&S.likes[g.id]==1?1:0))};
const hue=t=>[...String(t||'')].reduce((a,c)=>a+c.charCodeAt(0),0)*37%360;
const grad=g=>`linear-gradient(135deg,hsl(${hue(g.id)},75%,52%),hsl(${(hue(g.id)+55)%360},80%,38%))`;
const bgOf=g=>g.thumb?`url(${g.thumb}) center/cover`:grad(g);
const isNew=g=>{try{return(Date.now()-new Date(g.date))/864e5<30}catch(e){return false}};
const isHot=g=>CFG.hot.includes(g.id);

/* ⭐ NEW: XP System */
function getXP(){try{return +localStorage.getItem('pv_xp')||0}catch(e){return 0}}
function addXP(amount,reason){
  const old=getXP(),nv=old+amount;
  try{localStorage.setItem('pv_xp',String(nv))}catch(e){}
  const oldLv=Math.floor(old/100)+1,nLv=Math.floor(nv/100)+1;
  if(nLv>oldLv)toast(`🎉 المستوى ${nLv}! +${amount} XP`);
  else if(reason)toast(`+${amount} XP — ${reason}`);
  updateXPWidget();
}
function updateXPWidget(){
  const w=document.getElementById('xpWidget');
  if(!w)return;
  const xp=getXP(),lv=Math.floor(xp/100)+1,prog=xp%100;
  w.innerHTML=`<div style="display:flex;align-items:center;margin-bottom:6px"><span class="lv-badge">${lv}</span><div style="flex:1;min-width:0"><div style="font-size:.78rem;color:var(--muted)">المستوى ${lv}</div><div class="xpb" style="margin:0;height:6px"><i style="width:${prog}%"></i></div></div></div><div style="font-size:.7rem;color:var(--muted);text-align:center">${prog}/100 XP</div>`;
  w.classList.add('s');
  clearTimeout(w._t);
  w._t=setTimeout(()=>w.classList.remove('s'),4000);
}

/* ⭐ NEW: تتبع وقت اللعب */
const PLAY_TIME={};
function startPlayTimer(id){
  if(PLAY_TIME[id])return;
  PLAY_TIME[id]={start:Date.now(),total:0};
  const save_=()=>{
    if(PLAY_TIME[id]&&PLAY_TIME[id].start){
      const sec=Math.floor((Date.now()-PLAY_TIME[id].start)/1000);
      PLAY_TIME[id].total+=sec;PLAY_TIME[id].start=Date.now();
      try{
        const key='pv_time_'+id;
        const old=+localStorage.getItem(key)||0;
        localStorage.setItem(key,String(old+sec));
      }catch(e){}
    }
  };
  PLAY_TIME[id]._iv=setInterval(save_,30000);
  window.addEventListener('beforeunload',save_);
}
function getPlayTime(id){try{return +localStorage.getItem('pv_time_'+id)||0}catch(e){return 0}}

let CATS=[];
function calcCats(){
 GAMES.length=0;
 ALL.forEach(g=>{if((g.status||'live')==='live'&&!CFG.hidden.includes(g.id))GAMES.push(g)});
 CATS=[...new Set(GAMES.map(g=>g.cat).filter(Boolean))];
}

let toastTimer=null;
function toast(m){
 const t=$('#toast');if(!t)return;
 t.textContent=m;t.classList.add('s');
 clearTimeout(toastTimer);
 toastTimer=setTimeout(()=>t.classList.remove('s'),2600);
}

const canManage=g=>U&&(ADMIN||(g.author&&U.name&&g.author===U.name));

/* ============================================================
   IndexedDB
   ============================================================ */
let idbPromise=null,idbFailed=false;
const idb=()=>{
 if(idbFailed)return Promise.reject(new Error('IndexedDB غير متاح'));
 if(idbPromise)return idbPromise;
 idbPromise=new Promise((ok,no)=>{
  let r;
  try{r=indexedDB.open('pv-games5',1)}catch(e){idbFailed=true;return no(e)}
  r.onupgradeneeded=()=>{
   const d=r.result;
   try{
    if(!d.objectStoreNames.contains('meta'))d.createObjectStore('meta',{keyPath:'id'});
    if(!d.objectStoreNames.contains('files'))d.createObjectStore('files');
   }catch(e){}
  };
  r.onsuccess=()=>{
   const db=r.result;
   db.onversionchange=()=>{try{db.close()}catch(e){}};
   ok(db)
  };
  r.onerror=()=>{idbFailed=true;no(r.error)};
 });
 return idbPromise;
};
const RNG=id=>IDBKeyRange.bound(id+'/',id+'/\uffff');

/* ============================================================
   ☁️ Supabase
   ============================================================ */
const SB_URL='https://tprhtcrljejhqmgwpzxs.supabase.co';
const SB_KEY='sb_publishable_roDHgbHpbTHmMhqlLxNXtA_vPaybAjP';
const sbH={apikey:SB_KEY};
const pubURL=(id,k,v)=>`${SB_URL}/storage/v1/object/public/games/${id}/${k}${v?'?v='+v:''}`;
async function sbUpload(id,k,blob,name){
 const r=await fetch(`${SB_URL}/storage/v1/object/games/${id}/${k}`,{method:'POST',headers:{...sbH,'x-upsert':'true','Content-Type':'application/octet-stream'},body:blob});
 if(!r.ok){
  let body='';try{body=(await r.text()).slice(0,220)}catch(e){}
  throw new Error('فشل رفع «'+(name||k)+'» ('+(blob.size/1048576).toFixed(1)+' MB) — '+r.status+' '+body);
 }
}
async function sbSaveMeta(g){
 const r=await fetch(`${SB_URL}/rest/v1/games?on_conflict=id`,{method:'POST',headers:{...sbH,'Content-Type':'application/json',Prefer:'resolution=merge-duplicates'},body:JSON.stringify({id:g.id,meta:g})});
 if(!r.ok)throw new Error('فشل حفظ بيانات اللعبة ('+r.status+')');
}
async function sbLoadMeta(){
 const ac=new AbortController();
 const t=setTimeout(()=>ac.abort(),8000);
 try{
  const r=await fetch(`${SB_URL}/rest/v1/games?select=id,meta&order=created.desc`,{headers:sbH,signal:ac.signal});
  if(!r.ok)return[];
  return await r.json();
 }catch(e){return[]}
 finally{clearTimeout(t)}
}
const ROWS={};
async function getRows(g,onProg){
 if(ROWS[g.id])return ROWS[g.id];
 let rows;
 if(g.files){
  let done=0;const total=g.files.length;
  rows=await Promise.all(g.files.map(async f=>{
   const r=await fetch(pubURL(g.id,f.k,g.ver));
   if(!r.ok)throw new Error('تعذر تحميل '+f.p+' ('+r.status+')');
   const b=await r.blob();
   done++;if(onProg)onProg(done,total);
   return{p:f.p,a:f.a||'',b};
  }));
 }else{
  const db=await idb();
  rows=await new Promise(ok=>{const r=db.transaction('files').objectStore('files').getAll(RNG(g.id));r.onsuccess=()=>ok(r.result||[]);r.onerror=()=>ok([])});
 }
 return ROWS[g.id]=rows;
}
async function sbRpc(fn,args){
 const r=await fetch(`${SB_URL}/rest/v1/rpc/${fn}`,{method:'POST',headers:{...sbH,'Content-Type':'application/json'},body:JSON.stringify(args)});
 if(!r.ok){
  let m='';try{m=(await r.json()).message||''}catch(e){}
  if(/bad code/.test(m))throw new Error('رمز الأدمن غير صحيح');
  if(r.status===404)throw new Error('دوال الأدمن غير موجودة — نفّذ كود SQL الخاص بالأدمن في Supabase');
  throw new Error('خطأ '+r.status+' '+m);
 }
 return r.json();
}
async function sbLoadStats(){
 const ac=new AbortController();
 const t=setTimeout(()=>ac.abort(),6000);
 try{
  const r=await fetch(`${SB_URL}/rest/v1/game_stats?select=id,plays,likes`,{headers:sbH,signal:ac.signal});
  if(!r.ok)return;
  (await r.json()).forEach(x=>{STATS[x.id]=x});
  STATS_OK=true;
 }catch(e){}
 finally{clearTimeout(t)}
}
function bumpPlay(id){
 try{if(sessionStorage.getItem('pvp:'+id))return;sessionStorage.setItem('pvp:'+id,'1')}catch(e){}
 if(!STATS_OK)return;
 STATS[id]=STATS[id]||{id,plays:0,likes:0};
 STATS[id].plays=(+STATS[id].plays||0)+1;
 sbRpc('bump_play',{gid:id}).catch(()=>{});
}
function bumpLike(id,d){
 if(!STATS_OK)return;
 STATS[id]=STATS[id]||{id,plays:0,likes:0};
 STATS[id].likes=Math.max(0,(+STATS[id].likes||0)+d);
 sbRpc('bump_like',{gid:id,delta:d}).catch(()=>{});
}
async function sbRemoveFiles(g){
 if(!g.files||!g.files.length)return;
 await fetch(`${SB_URL}/storage/v1/object/games`,{method:'DELETE',headers:{...sbH,'Content-Type':'application/json'},body:JSON.stringify({prefixes:g.files.map(f=>g.id+'/'+f.k)})});
}

/* ============================================================
   MIME + تحميل السكربتات
   ============================================================ */
const MT={html:'text/html',htm:'text/html',js:'text/javascript',mjs:'text/javascript',css:'text/css',json:'application/json',wasm:'application/wasm',png:'image/png',jpg:'image/jpeg',jpeg:'image/jpeg',gif:'image/gif',svg:'image/svg+xml',webp:'image/webp',mp3:'audio/mpeg',ogg:'audio/ogg',wav:'audio/wav',txt:'text/plain',xml:'text/xml',ttf:'font/ttf',woff:'font/woff',woff2:'font/woff2',ico:'image/x-icon',unityweb:'application/octet-stream',data:'application/octet-stream',mem:'application/octet-stream',bin:'application/octet-stream'};
const mime=p=>MT[String(p||'').toLowerCase().split('.').pop()]||'application/octet-stream';
const isGzip=h=>h&&h.length>=2&&h[0]===0x1f&&h[1]===0x8b;

function loadScript(src,name){
 if(window[name])return Promise.resolve(window[name]);
 return new Promise((ok,no)=>{
  const s=document.createElement('script');
  s.src=src;s.crossOrigin='anonymous';
  const t=setTimeout(()=>no(new Error('timeout: '+name)),15000);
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
const wasmSrc=(host,v)=>({t:'wasm',id:host+v,js:`https://${host}/brotli-wasm@${v}/pkg.web/brotli_wasm.js`,wasm:`https://${host}/brotli-wasm@${v}/pkg.web/brotli_wasm_bg.wasm`});
const BR_SRCS=[wasmSrc('cdn.jsdelivr.net/npm','3.0.1'),wasmSrc('unpkg.com','3.0.1'),wasmSrc('cdn.jsdelivr.net/npm','2.0.1'),{t:'js',id:'gh-decode',url:'https://cdn.jsdelivr.net/gh/google/brotli@1.0.9/js/decode.min.js'}];
const BR_CACHE=new Map();let BRDEC=null;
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
  try{return await new Response(b.stream().pipeThrough(new DecompressionStream('brotli'))).blob()}catch(e){}
 }
 const buf=new Uint8Array(await b.arrayBuffer());
 if(BRDEC){try{const o=BRDEC(buf);if(o&&o.length&&(!check||check(o)))return new Blob([o])}catch(e){}BRDEC=null}
 const errs=[];
 for(const s of BR_SRCS){
  try{
   const f=await brLoad(s);const out=f(buf);
   if(!out||!out.length)throw new Error('ناتج فارغ');
   if(check&&!check(out))throw new Error('ناتج غير صالح');
   BRDEC=f;return new Blob([out]);
  }catch(e){errs.push(s.id)}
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

async function loadSaved(){
 const stP=sbLoadStats();
 try{
  for(const row of await sbLoadMeta()){
   if(row.id==='__config'){
    const c=row.meta||{};
    CFG.hot=Array.isArray(c.hot)?c.hot:[];
    CFG.hidden=Array.isArray(c.hidden)?c.hidden:[];
    CFG.announce=String(c.announce||'');
   }else if(row.meta&&row.meta.id&&!ALL.some(g=>g.id===row.meta.id))ALL.push(row.meta);
  }
 }catch(e){}
 try{
  const db=await idb();
  const all=await new Promise(ok=>{const r=db.transaction('meta').objectStore('meta').getAll();r.onsuccess=()=>ok(r.result||[]);r.onerror=()=>ok([])});
  all.forEach(m=>{if(m&&m.id&&!ALL.some(g=>g.id===m.id))ALL.push(m)});
 }catch(e){}
 await stP;
 calcCats();
}

/* ============================================================
   SHIM
   ============================================================ */
const SHIM=`(function(){
var M=__MAP__,B='https://pv.local/';
function rp(t,m){try{parent.postMessage({pv:1,t:t,m:String(m).slice(0,400)},'*')}catch(e){}}
window.__pv_started=false;
var __pvStarted=false;
function markStarted(reason){
  if(__pvStarted)return;
  __pvStarted=true;window.__pv_started=true;
  rp('started',reason||'ok');
}
window.__pv_markStarted=markStarted;
var __mo=new MutationObserver(function(){if(document.querySelector('canvas'))markStarted('canvas')});
try{__mo.observe(document.documentElement,{childList:true,subtree:true})}catch(e){}
setTimeout(function(){if(document.querySelector('canvas'))markStarted('canvas')},1500);
var __firstLog=false;
['log','info','debug'].forEach(function(k){
  var _o=console[k];
  console[k]=function(){if(!__firstLog){__firstLog=true;markStarted('console.'+k)}return _o.apply(console,arguments)};
});
setTimeout(function(){if(!__pvStarted&&/createUnityInstance/.test(document.documentElement.innerHTML)){rp('unity-timeout','Unity لم يبدأ خلال 20 ثوان')}},20000);
window.addEventListener('error',function(e){rp('unity-error',(e.message||'')+' @ '+String(e.filename||'').slice(-60)+':'+(e.lineno||''))},true);
window.addEventListener('unhandledrejection',function(e){rp('unity-promise',String((e.reason&&e.reason.message)||e.reason).slice(0,400))});
var _URL=window.URL;
var FU=function(u,b){
  try{return new _URL(u,(b===undefined||b===null||b==='')?B:b)}
  catch(e){
    try{if(typeof u==='string'){var c=u.replace(/[^\\x20-\\x7E]/g,'').trim();if(c&&c.indexOf('//')!==0)return new _URL(c,B)}}catch(e2){}
    rp('url-fail',String(u).slice(0,200));throw e;
  }
};
FU.prototype=_URL.prototype;
['createObjectURL','revokeObjectURL','canParse','parse'].forEach(function(k){if(_URL[k]){try{FU[k]=_URL[k].bind(_URL)}catch(e){}}});
window.URL=FU;
function R(u){
 try{
  if(!u)return u;
  if(typeof u!=='string'){
   if(u&&u.href)u=String(u.href);
   else if(u&&u.url)u=String(u.url);
   else return u;
  }
  if(/^(data:|blob:|about:|javascript:|mailto:|tel:)/i.test(u))return u;
  if(/^\\/\\//.test(u))u='https:'+u;
  if(/^https?:\\/\\//i.test(u)){
   if(u.indexOf(B)===0){
    var k0=decodeURIComponent(u.slice(B.length).split('#')[0].split('?')[0]);
    if(M[k0])return M[k0];
    var bn0=k0.split('/').pop();
    if(M[bn0])return M[bn0];
   }
   return u;
  }
  var a;
  try{a=new _URL(u,B).href}
  catch(e){
   try{a=new _URL(String(u).replace(/[^\\x20-\\x7E]/g,''),B).href}
   catch(e2){return u}
  }
  if(a.indexOf(B)===0){
   var k=decodeURIComponent(a.slice(B.length).split('#')[0].split('?')[0]);
   if(M[k])return M[k];
   var bn=k.split('/').pop();
   if(M[bn])return M[bn];
   if(k)rp('missing',k);
  }
  return u;
 }catch(e){return u}
}
addEventListener('error',function(e){var t=e.target;if(t&&t!==window&&(t.src||t.href))rp('load-fail',t.src||t.href)},true);
var ce=console.error;console.error=function(){try{rp('console.error',[].slice.call(arguments).join(' '))}catch(x){}return ce.apply(console,arguments)};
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
   التشخيص
   ============================================================ */
async function diagnose(g,onProg){
 try{
  const rows=await getRows(g,onProg);
  if(!rows.length)return{ok:false,reason:'لم يتم العثور على ملفات اللعبة.',fixes:['احذف اللعبة وأعد رفعها.']};
  const html=rows.find(r=>r.p==='index.html');
  if(!html)return{ok:false,reason:'index.html مفقود.',fixes:['أعد الرفع مع اختيار ملف HTML.']};
  const htmlText=await html.b.text();
  const isUnity=htmlText.includes('createUnityInstance');
  if(isUnity){
   const required=[];
   const m1=htmlText.match(/dataUrl\s*:\s*["']([^"']+)["']/);
   const m2=htmlText.match(/wasmUrl\s*:\s*["']([^"']+)["']/);
   const m3=htmlText.match(/frameworkUrl\s*:\s*["']([^"']+)["']/);
   if(m1)required.push(m1[1].replace(/^.*\//,''));
   if(m2)required.push(m2[1].replace(/^.*\//,''));
   if(m3)required.push(m3[1].replace(/^.*\//,''));
   if(!required.length)required.push('.loader.js','.data','.wasm','framework.js');
   const missing=required.filter(name=>!rows.some(r=>r.p.endsWith(name)||r.p.includes(name)));
   if(missing.length){
    return{ok:false,reason:'ملفات Unity WebGL ناقصة',fixes:missing.map(m=>'❌ مفقود: '+m).concat(['📦 ارفع مجلد Build كاملاً.'])};
   }
   if(location.protocol!=='https:'&&!['localhost','127.0.0.1'].includes(location.hostname)){
    return{ok:true,reason:'',fixes:['💡 افتح الموقع عبر HTTPS.']};
   }
  }
  return{ok:true};
 }catch(e){return{ok:false,reason:'خطأ: '+e.message,fixes:[]}}
}

/* ============================================================
   التشغيل — Blob URL
   ============================================================ */
async function launch(g,f){
 try{
  clearBlobs();GLOG.length=0;
  const rows=await getRows(g);
  if(!rows.length)throw new Error('ملفات اللعبة مفقودة');

  const map={};
  const mk=(b,t)=>{const u=URL.createObjectURL(new Blob([b],{type:t}));BLOBS.push(u);return u};
  rows.filter(r=>!/\.(html?|css)$/i.test(r.p)).forEach(r=>{const u=mk(r.b,mime(r.p));map[r.p]=u;if(r.a)map[r.a]=u});
  for(const r of rows.filter(r=>/\.css$/i.test(r.p))){const txt=await r.b.text();map[r.p]=mk(fixCss(txt,r.p,map),'text/css')}
  const ix=rows.find(r=>r.p==='index.html');
  if(!ix)throw new Error('index.html مفقود');

  const d=new DOMParser().parseFromString(await ix.b.text(),'text/html');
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
  d.head.prepend(shim);d.head.prepend(base);

  const html='<!DOCTYPE html>'+d.documentElement.outerHTML;
  const blobUrl=URL.createObjectURL(new Blob([html],{type:'text/html'}));
  BLOBS.push(blobUrl);

  f.removeAttribute('srcdoc');
  f.src=blobUrl;
  f.onerror=()=>showGameFail(g,'تعذر تحميل إطار اللعبة');
  startWatchdog(g,f);
 }catch(e){showGameFail(g,e.message)}
}

function showGameFail(g,reason){
 const pl=document.getElementById('pl');
 if(!pl)return;
 pl.innerHTML=renderFailPanel(g,reason);
 document.getElementById('retryBtn')?.addEventListener('click',()=>{
  const f=document.createElement('iframe');
  f.allowFullscreen=true;f.allow='autoplay; fullscreen; gamepad';
  f.title=g.title;f.style.cssText='position:absolute;inset:0;width:100%;height:100%;border:0;display:block;background:#000';
  pl.innerHTML='';pl.appendChild(f);GFRAME=f;
  launch(g,f);
 });
}

function renderFailPanel(g,reason){
 const checks=g.up?`
    <li>📄 <b>index.html</b> في الجذر؟</li>
    <li>📦 مجلد <b>Build/</b> فيه <code>*.loader.js</code> و <code>*.data</code> و <code>*.wasm</code>؟</li>
    <li>🔒 HTTPS أو localhost؟</li>
    <li>🧠 WebAssembly مدعوم؟</li>
  `:`<li>لعبة تجريبية مدمجة.</li>`;
 return `<div class="diag">
    <h4>⚠️ اللعبة لا تعمل</h4>
    <p><b>السبب:</b> ${esc(reason||'غير معروف')}</p>
    <p style="margin-top:8px"><b>تحقق من:</b></p>
    <ul>${checks}</ul>
    <button class="btn" id="retryBtn">↻ إعادة المحاولة</button>
    <button class="btn g" onclick="location.hash=''">← الرئيسية</button>
  </div>`;
}

function showGameWarning(g,msg){
 const pl=document.getElementById('pl');
 if(!pl||pl.dataset.started==='1')return;
 const old=pl.querySelector('.warnbar');if(old)old.remove();
 const w=document.createElement('div');
 w.className='warnbar';
 w.innerHTML=`<span>⚠️ ${esc(msg)}</span><button style="margin-inline-start:auto;background:none;border:0;color:#ffd580;font-size:1.2rem;cursor:pointer">✕</button>`;
 w.querySelector('button').onclick=()=>w.remove();
 pl.appendChild(w);
}

function startWatchdog(g,f){
 let fired=false;
 const t=setTimeout(()=>{
  if(fired)return;fired=true;
  if(!GLOG.some(x=>x.t==='started')&&!GLOG.some(x=>x.t==='info')){
   showGameWarning(g,'اللعبة لم تستجب خلال 20 ثانية — قد تكون ثقيلة أو تحتاج وقتاً أطول');
  }
 },20000);
 const iv=setInterval(()=>{
  if(GLOG.some(x=>x.t==='started')||GLOG.some(x=>x.t==='info')){
   fired=true;clearTimeout(t);clearInterval(iv);
   const pl=document.getElementById('pl');
   if(pl)pl.dataset.started='1';
  }
 },500);
}

/* ============================================================
   GLOG + GFRAME
   ============================================================ */
const GLOG=[];
let GFRAME=null;

window.addEventListener('message',e=>{
 if(!e.data||e.data.pv!==1)return;
 GLOG.push({t:e.data.t,m:e.data.m});
 if(e.data.t==='started'){
  const pl=document.getElementById('pl');
  if(pl)pl.dataset.started='1';
  const w=document.querySelector('.warnbar');if(w)w.remove();
 }
});

/* ============================================================
   العرض
   ============================================================ */
function tile(g){
 const img=g.thumb?`<img src="${esc(g.thumb)}" alt="${esc(g.title)}" loading="lazy">`:'';
 return `<a class="tile" href="#game-${esc(g.id)}"><div class="th" style="background:${grad(g)}">${img}${g.thumb?'':`<em>${esc(g.emoji||'🎮')}</em>`}</div>${isHot(g)?'<span class="badge">🔥 رائج</span>':isNew(g)?'<span class="badge">جديد</span>':''}<div class="nm">${esc(g.title)}<small>${esc(g.cat||'لعبة')} • ${fmt(plays(g))}</small></div></a>`;
}
const rtile=g=>tile(g);
const rowOf=(t,l,href,fn)=>l.length?`<div class="rh"><h2>${t}</h2>${href?`<a href="${href}">عرض الكل ←</a>`:''}</div><div class="row">${l.map(fn||tile).join('')}</div>`:'';

function catCard(c){return `<a class="catc" href="#cat-${cid(c)}" style="--h:${hue(c)}"><span class="ce">${CI[c]||'🎮'}</span><b>${esc(c)}</b><small>${GAMES.filter(g=>g.cat===c).length} لعبة</small></a>`}
function devCard(g){const n=g.count;return `<a class="devc" href="#dev-${encodeURIComponent(g.name)}"><div class="dav" style="background:${grad({id:g.name})}">${esc(g.avatar||'🧑‍💻')}</div><div class="dinfo"><b>${esc(g.name)}</b><small>${g.count} لعبة</small></div></a>`}
function devList(){
 const m={};
 GAMES.forEach(g=>{const n=devName(g);if(!m[n])m[n]={name:n,count:0,avatar:'🧑‍💻',bio:''};m[n].count++;if(g.bio)m[n].bio=g.bio;if(g.avatar)m[n].avatar=g.avatar});
 return Object.values(m).sort((a,b)=>b.count-a.count);
}
const ADMIN_DEV='/';

function nav(cur){
 const it=(h,i,t)=>`<a class="nv ${cur===h?'on':''}" href="#${h}"><span>${i}</span>${t}</a>`;
 side.innerHTML=
  it('','🏠','الرئيسية')+
  it('new','✨','جديد')+
  it('top','🔥','الأكثر لعباً')+
  it('fav','❤️','المفضلة')+
  it('recent','🕘','لعبت مؤخراً')+
  it('random','🎲','لعبة عشوائية')+
  it('devs','🧑‍💻','المطورون')+
  (U?it('mine','📊','لوحة المطوّر'):it('login','🔑','دخول'))+
  '<h4>التصنيفات</h4>'+
  CATS.map(c=>it('cat-'+cid(c),CI[c]||'🎮',c)).join('')+
  (ADMIN?'<h4>الإدارة</h4>'+it('admin','🛡️','لوحة الأدمن'):'')+
  '<h4>الموقع</h4>'+
  it('docs','📘','دليل المطورين')+
  it('faq','❓','الأسئلة الشائعة')+
  it('about','ℹ️','من نحن')+
  it('contact','✉️','اتصل بنا');
 side.classList.remove('open');
}

const foot=()=>`<footer class="ft"><div class="ftg"><div class="ftb"><div class="logo" style="display:inline-block">🎮 ${SITE.name}</div><p>منصة ألعاب متصفح مجانية. العب فوراً بدون تحميل، وانشر ألعابك ليراها الجميع.</p></div><div><h5>استكشف</h5><a href="#top">الأكثر لعباً</a><a href="#new">جديد</a><a href="#cats">التصنيفات</a><a href="#random">لعبة عشوائية</a></div><div><h5>للمطورين</h5><a href="#devs">المطورون</a><a href="#docs">دليل النشر</a><a href="#mine">لوحة المطوّر</a></div><div><h5>الموقع</h5><a href="#about">من نحن</a><a href="#faq">الأسئلة الشائعة</a><a href="#privacy">الخصوصية</a><a href="#terms">الشروط</a><a href="#contact">اتصل بنا</a></div></div><p class="cp">© ${new Date().getFullYear()} ${SITE.name} — جميع الحقوق محفوظة</p></footer>`;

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

function home(){
 document.title=SITE.name+" - ألعاب مجانية";
 if(!GAMES.length){app.innerHTML=`<div class="empty"><b>🎮</b>لا توجد ألعاب<br><button class="btn" onclick="openUp()">انشر أول لعبة</button></div>`;return}
 const byP=(a,b)=>plays(b)-plays(a),byD=(a,b)=>new Date(b.date)-new Date(a.date);
 const tp=GAMES.reduce((a,g)=>a+plays(g),0),devs=devList();
 const rec=S.recent.map(i=>GAMES.find(g=>g.id===i)).filter(Boolean).slice(0,10);
 const picks=GAMES.filter(isHot);
 app.innerHTML=`<div class="fade">${CFG.announce?`<div class="ann">📢 ${esc(CFG.announce)}</div>`:''}${heroHTML()}
 <div class="stat-strip">
  <div class="st"><span>🎮</span><b data-count="${GAMES.length}">0</b><small>لعبة</small></div>
  <div class="st"><span>🕹️</span><b data-count="${tp}">0</b><small>مرة لعب</small></div>
  <div class="st"><span>🧑‍💻</span><b data-count="${devs.length}">0</b><small>مطوّر</small></div>
  <div class="st"><span>📂</span><b data-count="${CATS.length}">0</b><small>تصنيف</small></div>
 </div>
 ${rec.length?rowOf('▶ أكمل اللعب',rec):''}
 <div class="rh"><h2>📂 تصفّح التصنيفات</h2><a href="#cats">عرض الكل ←</a></div>
 <div class="catgrid">${CATS.slice(0,8).map(catCard).join('')}</div>
 ${rowOf('🏆 الأفضل — ترتيب اللعب',[...GAMES].sort(byP).slice(0,10),'#top',rtile)}
 ${picks.length?rowOf('⭐ اختيارات المحررين',picks):''}
 ${rowOf('✨ أضيفت حديثاً',[...GAMES].sort(byD).slice(0,12),'#new')}
 <div class="rh"><h2>🧑‍💻 أبرز المطورين</h2><a href="#devs">عرض الكل ←</a></div>
 <div class="devgrid">${devs.slice(0,4).map(devCard).join('')}</div>
 <div class="cta"><div><h3>هل أنت مطوّر ألعاب؟</h3><p>انشر لعبتك مجاناً واحصل على صفحتك الخاصة وإحصائيات حقيقية. ندعم HTML5 وUnity WebGL وغيرها.</p></div><button class="btn" onclick="openUp()">＋ انشر لعبتك</button><a class="btn" href="#docs" style="background:rgba(255,255,255,.2);color:#fff">📘 دليل النشر</a></div>
 ${CATS.map(c=>rowOf((CI[c]||'🎮')+' '+esc(c),GAMES.filter(g=>g.cat===c),'#cat-'+cid(c))).join('')}
 ${foot()}</div>`;
 startHero();
 animateCounters();
}

function animateCounters(){
 const els=document.querySelectorAll('[data-count]');
 els.forEach(el=>{
  const target=+el.dataset.count||0;let cur=0;
  const step=Math.max(1,Math.floor(target/30));
  const iv=setInterval(()=>{
   cur+=step;if(cur>=target){cur=target;clearInterval(iv)}
   el.textContent=fmt(cur);
  },30);
 });
}

function list(t,l,msg){
 document.title=t+" - "+SITE.name;
 app.innerHTML=`<div class="fade"><div class="rh"><h2>${t}</h2><div class="rtools"><span style="color:var(--muted);font-size:.85rem">${l.length} لعبة</span>${l.length>1?`<select id="lsrt" class="sel"><option value="">الترتيب: الافتراضي</option><option value="plays">الأكثر لعباً</option><option value="new">الأحدث</option><option value="az">أ - ي</option></select>`:''}</div></div>${l.length?`<div class="grid" id="lg">${l.map(tile).join('')}</div>`:`<div class="empty"><b>🫥</b>${esc(msg||'لا توجد ألعاب')}<br><button class="btn" onclick="openUp()">＋ انشر لعبة</button></div>`}${foot()}</div>`;
 const sel=$('#lsrt');
 if(sel)sel.onchange=()=>{
  const a=[...l];
  if(sel.value==='plays')a.sort((x,y)=>plays(y)-plays(x));
  else if(sel.value==='new')a.sort((x,y)=>new Date(y.date)-new Date(x.date));
  else if(sel.value==='az')a.sort((x,y)=>String(x.title).localeCompare(String(y.title),'ar'));
  $('#lg').innerHTML=a.map(tile).join('');
 };
}

/* ============================================================
   ⭐ صفحة اللعبة (بدون إعادة تشغيل عند التفاعل)
   ============================================================ */
function game(id){
 const g=ALL.find(x=>x.id===id);
 if(!g){notFound('لم نجد هذه اللعبة. ربما حُذفت.');return}
 document.title=g.title+" - "+SITE.name;
 const l=S.likes[id],fv=S.fav.includes(id);
 const sim=GAMES.filter(x=>x.id!==id).sort((a,b)=>(b.cat===g.cat)-(a.cat===g.cat)).slice(0,8);
 const au=devName(g);
 const more=GAMES.filter(x=>x.id!==id&&devName(x)===au).slice(0,10);
 const shotsBox=g.shots&&g.shots.length?`<div class="box"><h3>📸 لقطات الشاشة</h3><div class="shots">${g.shots.map(s=>`<img src="${esc(s)}" alt="">`).join('')}</div></div>`:'';
 const surl=encodeURIComponent(location.href.split('#')[0]+'#game-'+id),stxt=encodeURIComponent('العب '+g.title+' على '+SITE.name);
 const shareBox=`<div class="box"><h3>📣 شارك اللعبة</h3><div class="sharerow"><a class="btn g" target="_blank" rel="noopener" href="https://wa.me/?text=${stxt}%20${surl}">واتساب</a><a class="btn g" target="_blank" rel="noopener" href="https://t.me/share/url?url=${surl}&text=${stxt}">تيليجرام</a><a class="btn g" target="_blank" rel="noopener" href="https://twitter.com/intent/tweet?text=${stxt}&url=${surl}">X</a><a class="btn g" target="_blank" rel="noopener" href="https://www.facebook.com/sharer/sharer.php?u=${surl}">فيسبوك</a><button class="btn g" id="cpy">🔗 نسخ الرابط</button><a class="btn g d" href="mailto:${SITE.email}?subject=${encodeURIComponent('بلاغ عن لعبة: '+g.title)}&body=${surl}">🚩 إبلاغ</a></div></div>`;
 app.innerHTML=`<div class="fade"><div class="gp"><div class="sd">${sim.slice(0,4).map(tile).join('')}</div><div class="gm">
 <div class="pcard">
  <div class="pl ${g.ori==='p'?'pt':''}" id="pl">
   <div class="cover" id="cv" style="background:${g.thumb?`linear-gradient(rgba(0,0,0,.4),rgba(0,0,0,.7)),${bgOf(g)}`:grad(g)}">${g.thumb?'':`<div class="ic">${esc(g.emoji||'🎮')}</div>`}<h2>${esc(g.title)}</h2><button class="btn" id="go">▶ ابدأ اللعب</button></div>
  </div>
  <div class="pbar">
   <div class="gtitle"><span class="gi">${esc(g.emoji||'🎮')}</span><b>${esc(g.title)}</b></div>
   <div class="pbtns">
    <button class="pb ${l==1?'on':''}" id="lk" title="إعجاب">👍 <span>${fmt(likesOf(g))}</span></button>
    <button class="pb ${l==-1?'on':''}" id="dl" title="لم تعجبني">👎</button>
    <button class="pb ${fv?'on':''}" id="fv" title="المفضلة">${fv?'❤️':'🤍'}</button>
    <button class="pb" id="sh" title="مشاركة">🔗</button>
    <button class="pb" id="rl" title="إعادة">↻</button>
    ${canManage(g)?'<button class="pb" id="eg" title="تعديل">✏️</button><button class="pb d" id="dg" title="حذف">🗑</button>':''}
    <button class="pb" id="wd" title="وضع واسع">🖥</button>
    <button class="pb" id="fs" title="ملء الشاشة">⛶</button>
   </div>
  </div>
 </div>
 <div class="box" id="glog" style="display:none;margin-top:14px"></div>
 <div class="box" style="margin-top:14px"><h3>عن ${esc(g.title)}</h3><p>${esc(g.desc||'')}</p>${g.long?`<p class="pre">${esc(g.long)}</p>`:''}<div class="stats"><span>🎮 <b>${fmt(plays(g))}</b></span><span>📂 <b>${esc(g.cat||'')}</b></span><a href="#dev-${encodeURIComponent(au)}">👤 <b>${esc(au)}</b></a><span>⏱️ <b>${fmtTime(getPlayTime(id))}</b></span></div>
 ${(g.ctl&&g.ctl.length)||(g.tags&&g.tags.length)?`<div class="chips" style="margin-top:10px">${(g.ctl||[]).map(c=>`<span class="chip">${CTL[c]||c}</span>`).join('')}${(g.tags||[]).map(t=>`<span class="chip">#${esc(t)}</span>`).join('')}</div>`:''}</div>
${shotsBox}${shareBox}
 <div class="box"><h3>طريقة اللعب</h3><ul>${(g.how||[]).map(h=>`<li>${esc(h)}</li>`).join('')}</ul></div>
${more.length?rowOf('🧑‍💻 المزيد من '+esc(au),more):''}
 </div><div class="sd">${sim.slice(4,8).map(tile).join('')}</div></div>${foot()}</div>`;

 const pl=$('#pl');let started=0;
 const start=async()=>{
  if(g.up){
   const gb=$('#go');
   if(gb){gb.disabled=true;gb.textContent='⏳ جارٍ التحميل...'}
   const result=await diagnose(g,(d,t)=>{const b2=$('#go');if(b2)b2.textContent='⏳ تحميل '+d+' / '+t});
   if(!result.ok){showGameFail(g,result.reason);return}
   if(result.fixes&&result.fixes.length)toast(result.fixes[0]);
  }
  const f=document.createElement('iframe');
  f.allowFullscreen=true;f.allow='autoplay; fullscreen; gamepad';
  f.title=g.title;
  f.style.cssText='position:absolute;inset:0;width:100%;height:100%;border:0;display:block;background:#000';
  pl.querySelector('iframe')?.remove();
  GLOG.length=0;GFRAME=f;
  pl.prepend(f);
  if(g.up)launch(g,f);
  else if(g.demo&&DEMOS[g.demo])f.srcdoc=DEMOS[g.demo];
  else f.srcdoc='<div style="color:#fff;padding:20px;font-family:sans-serif">⚠️ لا توجد لعبة</div>';
  const cv=$('#cv');if(cv)cv.style.cssText+=';opacity:0;pointer-events:none';
  if(!started){
   started=1;
   S.plays[id]=(S.plays[id]||0)+1;
   S.recent=[id,...S.recent.filter(x=>x!==id)].slice(0,20);
   save();
   bumpPlay(id);
   startPlayTimer(id);
   showPlayTimer();
   addXP(5,'لعبة جديدة');
  }
 };

 // ⭐ مؤقت مرئي داخل شاشة اللعب
 function showPlayTimer(){
  const old=document.getElementById('ptimer');if(old)old.remove();
  const timer=document.createElement('div');
  timer.id='ptimer';timer.className='ptimer';
  timer.textContent='⏱️ 0ث';
  pl.appendChild(timer);
  let sec=0;
  const iv=setInterval(()=>{
   if(!document.getElementById('ptimer')){clearInterval(iv);return}
   sec++;timer.textContent='⏱️ '+fmtTime(sec);
  },1000);
 }

 const toggleFS=async()=>{
  if(!started)await start();
  await sleep(100);
  const el=pl;
  try{
   if(document.fullscreenElement||document.webkitFullscreenElement){
    if(document.exitFullscreen)await document.exitFullscreen();
    else if(document.webkitExitFullscreen)document.webkitExitFullscreen();
    return;
   }
   if(el.requestFullscreen)await el.requestFullscreen();
   else if(el.webkitRequestFullscreen)el.webkitRequestFullscreen();
   else if(el.msRequestFullscreen)el.msRequestFullscreen();
   else throw new Error('not supported');
  }catch(e){
   if(/iPhone|iPad|iPod/.test(navigator.userAgent)){
    el.classList.toggle('fs-fallback');
    toast(el.classList.contains('fs-fallback')?'ملء الشاشة (iOS)':'خرجت');
   }else{
    toast('تعذر الملء: '+e.message);
   }
  }
 };

 $('#go').onclick=start;
 $('#rl').onclick=start;
 $('#fs').onclick=toggleFS;
 const gpEl=document.querySelector('.gp');
 try{if(gpEl&&localStorage.getItem('pv_wide')==='1')gpEl.classList.add('wide')}catch(e){}
 $('#wd').onclick=()=>{
  const on=gpEl.classList.toggle('wide');
  try{localStorage.setItem('pv_wide',on?'1':'0')}catch(e){}
  toast(on?'الوضع الواسع ✅':'عادت القوائم الجانبية');
 };

 // ⭐ دوال تفاعل محدّثة (بدون إعادة بناء الصفحة)
 function refreshGameButtons(){
  const cur=ALL.find(x=>x.id===id);if(!cur)return;
  const lk=document.getElementById('lk');
  const dl=document.getElementById('dl');
  const fvb=document.getElementById('fv');
  if(lk){lk.classList.toggle('on',S.likes[id]===1);const sp=lk.querySelector('span');if(sp)sp.textContent=fmt(likesOf(cur))}
  if(dl)dl.classList.toggle('on',S.likes[id]===-1);
  if(fvb){const isF=S.fav.includes(id);fvb.classList.toggle('on',isF);fvb.textContent=isF?'❤️':'🤍'}
 }
 const rate=v=>{
  const old=S.likes[id]||0;
  const nv=old===v?0:v;
  S.likes[id]=nv;save();
  const d=(nv===1?1:0)-(old===1?1:0);
  if(d)bumpLike(id,d);
  refreshGameButtons();
  toast(nv===1?'👍 أعجبتك':nv===-1?'👎 لم تعجبك':'تم الإلغاء');
 };
 const toggleFav=()=>{
  const isF=S.fav.includes(id);
  S.fav=isF?S.fav.filter(x=>x!==id):[...S.fav,id];
  save();
  refreshGameButtons();
  toast(isF?'أُزيلت من المفضلة':'أُضيفت للمفضلة ❤️');
  if(!isF)addXP(2,'إضافة للمفضلة');
 };

 $('#lk').onclick=()=>rate(1);
 $('#dl').onclick=()=>rate(-1);
 $('#fv').onclick=toggleFav;
 $('#sh').onclick=async()=>{try{if(navigator.share)await navigator.share({title:g.title,url:location.href});else{await navigator.clipboard.writeText(location.href);toast('تم النسخ ✅')}}catch(e){}};
 const cp=$('#cpy');
 if(cp)cp.onclick=async()=>{try{await navigator.clipboard.writeText(location.href);toast('تم النسخ ✅')}catch(e){toast('فشل النسخ')}};
 const eg=$('#eg');if(eg)eg.onclick=()=>editGame(id);
 const dg=$('#dg');if(dg)dg.onclick=()=>{if(confirm('حذف اللعبة نهائياً؟')){const i=ALL.findIndex(x=>x.id===id);if(i>-1){ALL.splice(i,1);try{idb().then(db=>{const tx=db.transaction(['meta','files'],'readwrite');tx.objectStore('meta').delete(id);tx.objectStore('files').delete(RNG(id))})}catch(e){};calcCats();go('');toast('تم الحذف')}}};

 // شاشة اللعب fullscreen
 document.addEventListener('fullscreenchange',()=>{});
}

/* ⭐ دالة تعديل لعبة */
function editGame(id){
 const g=ALL.find(x=>x.id===id);if(!g)return;
 if(!canManage(g))return toast('لا تملك صلاحية');
 document.getElementById('ft').value=g.title||'';
 document.getElementById('fe').value=g.emoji||'🎮';
 document.getElementById('fc').value=g.cat||'';
 document.getElementById('fs').value=g.desc||'';
 document.getElementById('fd').value=g.long||'';
 document.getElementById('fh').value=(g.how||[]).join('\n');
 document.getElementById('fa').value=g.author||'';
 document.getElementById('fg').value=(g.tags||[]).join('، ');
 document.getElementById('fo').value=g.ori||'l';
 window.__editingId=id;
 document.getElementById('mt').textContent='✏️ تعديل اللعبة';
 document.getElementById('fp').textContent='💾 حفظ التعديلات';
 document.getElementById('md').classList.add('on');
}

/* ⭐ صفحة المطوّر — إحصائيات شاملة */
function developerDashboard(){
 if(!U){
  app.innerHTML=`<div class="fade"><div class="empty"><b>🔑</b>سجّل الدخول لعرض لوحة المطوّر<br><button class="btn" onclick="location.hash='login'">دخول</button></div>${foot()}</div>`;
  return;
 }
 const me=U.name;
 const myGames=GAMES.filter(g=>devName(g)===me);
 const totalPlays=myGames.reduce((s,g)=>s+plays(g),0);
 const totalLikes=myGames.reduce((s,g)=>s+likesOf(g),0);
 const totalTime=myGames.reduce((s,g)=>s+getPlayTime(g.id),0);

 const gameCards=myGames.map(g=>{
  const p=plays(g),l=likesOf(g),t=getPlayTime(g.id);
  const avg=p>0?Math.floor(t/p):0;
  const rating=p>0?Math.round((l/p)*100):0;
  return `
   <div class="box" style="padding:16px">
    <div style="display:flex;gap:12px;align-items:flex-start;flex-wrap:wrap">
     <div style="width:72px;height:72px;border-radius:14px;flex:none;background:${grad(g)};font-size:2rem;display:grid;place-items:center;overflow:hidden">${g.thumb?`<img src="${esc(g.thumb)}" style="width:100%;height:100%;object-fit:cover">`:esc(g.emoji||'🎮')}</div>
     <div style="flex:1;min-width:140px">
      <b style="font-size:1.05rem">${esc(g.title)}</b>
      <div style="color:var(--muted);font-size:.8rem">${esc(g.cat||'')} • ${new Date(g.date).toLocaleDateString('ar')}</div>
      <div style="display:flex;gap:8px;margin-top:8px;flex-wrap:wrap">
       <a class="btn g" href="#game-${esc(g.id)}" style="padding:5px 10px;font-size:.78rem">▶ العب</a>
       <button class="btn g" onclick="editGame('${esc(g.id)}')" style="padding:5px 10px;font-size:.78rem">✏️ تعديل</button>
      </div>
     </div>
    </div>
    <div class="kp" style="grid-template-columns:repeat(4,1fr);gap:8px;margin-top:12px">
     <div><b>${fmt(p)}</b><small>🕹️ تشغيل</small></div>
     <div><b>${fmt(l)}</b><small>👍 إعجاب</small></div>
     <div><b>${fmtTime(t)}</b><small>⏱️ وقت لعب</small></div>
     <div><b>${avg?fmtTime(avg):'—'}</b><small>📊 متوسط</small></div>
    </div>
    <div class="xpb" style="margin-top:10px"><i style="width:${Math.min(100,rating)}%"></i></div>
    <small style="color:var(--muted);font-size:.75rem">معدل الإعجاب: ${rating}%</small>
   </div>`;
 }).join('');

 document.title='لوحة المطوّر - '+SITE.name;
 app.innerHTML=`<div class="fade">
  <div class="devhead" style="--h:${hue(U.name)}">
   <div class="dav big" style="background:${grad({id:U.name})}">${esc(U.avatar||'🧑‍💻')}</div>
   <div style="flex:1">
    <h1>${esc(U.name)}</h1>
    <p>لوحة المطوّر — إحصائيات حقيقية لألعابك</p>
    <button class="btn" onclick="openUp()" style="background:#fff;color:#111">＋ لعبة جديدة</button>
   </div>
  </div>
  <div class="stat-strip">
   <div class="st"><span>🎮</span><b>${myGames.length}</b><small>لعبة منشورة</small></div>
   <div class="st"><span>🕹️</span><b>${fmt(totalPlays)}</b><small>إجمالي التشغيل</small></div>
   <div class="st"><span>👍</span><b>${fmt(totalLikes)}</b><small>إجمالي الإعجابات</small></div>
   <div class="st"><span>⏱️</span><b>${fmtTime(totalTime)}</b><small>إجمالي وقت اللعب</small></div>
  </div>
  <div class="rh"><h2>📊 أداء ألعابك</h2><span style="color:var(--muted);font-size:.85rem">${myGames.length} لعبة</span></div>
  ${myGames.length?`<div class="grid" style="grid-template-columns:repeat(auto-fill,minmax(300px,1fr))">${gameCards}</div>`:`<div class="empty"><b>📭</b>لم تنشر أي لعبة بعد<br><button class="btn" onclick="openUp()">＋ انشر لعبتك الأولى</button></div>`}
  ${foot()}
 </div>`;
}

/* ⭐ لعبة عشوائية ذكية */
function smartRandom(){
 if(!GAMES.length)return toast('لا توجد ألعاب');
 const catCount={};
 S.recent.forEach(id=>{const g=GAMES.find(x=>x.id===id);if(g&&g.cat)catCount[g.cat]=(catCount[g.cat]||0)+1});
 let pool=GAMES.filter(g=>!S.recent.slice(0,3).includes(g.id));
 if(!pool.length)pool=GAMES;
 const weighted=[];
 pool.forEach(g=>{const w=1+(catCount[g.cat]||0);for(let i=0;i<w;i++)weighted.push(g)});
 const pick=weighted[Math.floor(Math.random()*weighted.length)];
 go('game-'+pick.id);
}

function notFound(m){app.innerHTML=`<div class="fade"><div class="empty"><b>🫥</b>${esc(m||'الصفحة غير موجودة')}<br><a class="btn" href="#">← الرئيسية</a></div>${foot()}</div>`}

/* ============================================================
   التوجيه
   ============================================================ */
function route(){
 const h=location.hash.replace(/^#/,'');
 const cur=nav.bind(null,h);
 if(h.startsWith('game-')){
  nav('');game(h.slice(5));return;
 }
 if(h.startsWith('cat-')){
  const c=CATS.find(x=>cid(x)===h.slice(4));
  if(c){nav(h);list((CI[c]||'🎮')+' '+c,GAMES.filter(g=>g.cat===c));return}
 }
 if(h.startsWith('dev-')){
  const n=decodeURIComponent(h.slice(4));
  const games=GAMES.filter(g=>devName(g)===n);
  if(games.length||n){nav('');devPage(n,games);return}
 }
 if(h==='new'){nav(h);list('✨ جديد',[...GAMES].sort((a,b)=>new Date(b.date)-new Date(a.date)));return}
 if(h==='top'){nav(h);list('🔥 الأكثر لعباً',[...GAMES].sort((a,b)=>plays(b)-plays(a)));return}
 if(h==='fav'){nav(h);list('❤️ المفضلة',GAMES.filter(g=>S.fav.includes(g.id)),'لم تضف ألعاباً للمفضلة بعد');return}
 if(h==='recent'){nav(h);list('🕘 لعبت مؤخراً',S.recent.map(i=>GAMES.find(g=>g.id===i)).filter(Boolean),'لم تلعب شيئاً بعد');return}
 if(h==='random'){smartRandom();return}
 if(h==='devs'){nav(h);devPage(null);return}
 if(h==='mine'||h==='profile'){nav(h);developerDashboard();return}
 if(h==='login'){nav(h);loginPage();return}
 if(h==='admin'&&ADMIN){nav(h);adminPage();return}
 if(h==='cats'){nav(h);catsPage();return}
 if(PAGES[h]){nav(h);page(h);return}
 if(h===''){nav('');home();return}
 nav('');notFound();
}

/* ⭐ صفحة مطوّر عام */
function devPage(name,games){
 if(!name){
  const devs=devList();
  app.innerHTML=`<div class="fade"><div class="rh"><h2>🧑‍💻 المطورون</h2></div><div class="devgrid">${devs.map(devCard).join('')}</div>${foot()}</div>`;
  return;
 }
 const dev=devList().find(d=>d.name===name)||{name,count:games.length};
 document.title=name+' - '+SITE.name;
 app.innerHTML=`<div class="fade">
  <div class="devhead" style="--h:${hue(name)}">
   <div class="dav big" style="background:${grad({id:name})}">${esc(dev.avatar||'🧑‍💻')}</div>
   <div style="flex:1">
    <h1>${esc(name)}</h1>
    <p>${esc(dev.bio||'مطوّر ألعاب مستقل')}</p>
    <div class="stat-strip" style="margin:8px 0 0">
     <div class="st" style="background:rgba(255,255,255,.15);border-color:rgba(255,255,255,.2)"><b style="background:#fff;-webkit-background-clip:text;background-clip:text;color:transparent">${dev.count}</b><small style="color:rgba(255,255,255,.8)">لعبة</small></div>
     <div class="st" style="background:rgba(255,255,255,.15);border-color:rgba(255,255,255,.2)"><b style="background:#fff;-webkit-background-clip:text;background-clip:text;color:transparent">${fmt(games.reduce((s,g)=>s+plays(g),0))}</b><small style="color:rgba(255,255,255,.8)">تشغيل</small></div>
     <div class="st" style="background:rgba(255,255,255,.15);border-color:rgba(255,255,255,.2)"><b style="background:#fff;-webkit-background-clip:text;background-clip:text;color:transparent">${fmt(games.reduce((s,g)=>s+likesOf(g),0))}</b><small style="color:rgba(255,255,255,.8)">إعجاب</small></div>
    </div>
   </div>
  </div>
  <div class="rh"><h2>ألعاب ${esc(name)}</h2></div>
  <div class="grid">${games.map(tile).join('')}</div>
  ${foot()}
 </div>`;
}

function catsPage(){
 app.innerHTML=`<div class="fade"><div class="rh"><h2>📂 كل التصنيفات</h2></div><div class="catgrid">${CATS.map(catCard).join('')}</div>${foot()}</div>`;
}

function page(h){
 const [t,c]=PAGES[h];
 document.title=t+' - '+SITE.name;
 app.innerHTML=`<div class="fade"><div class="box ac w"><h2>${t}</h2>${c}</div>${foot()}</div>`;
}

function loginPage(){
 document.title='دخول - '+SITE.name;
 app.innerHTML=`<div class="fade"><div class="box ac"><h2>🔑 دخول المطوّر</h2><p class="sub">سجّل الدخول بنفس اسمك المستخدم في نشر الألعاب</p>
  <label class="lab">اسم المطوّر</label><input type="text" id="lname" placeholder="اسمك">
  <div class="err" id="lerr"></div>
  <button class="btn" id="lbtn" style="width:100%">دخول</button>
 </div>${foot()}</div>`;
 $('#lbtn').onclick=()=>{
  const n=$('#lname').value.trim();
  if(!n)return $('#lerr').textContent='أدخل الاسم';
  U={id:n.toLowerCase(),name:n,avatar:'🧑‍💻'};
  try{localStorage.setItem('pv_user',JSON.stringify(U))}catch(e){}
  toast('مرحباً '+n);
  go('mine');
 };
}

function adminPage(){
 if(!ADMIN)return notFound();
 app.innerHTML=`<div class="fade"><div class="box"><h2>🛡️ لوحة الأدمن</h2><p>إدارة الإعدادات والألعاب</p></div>${foot()}</div>`;
}

/* ============================================================
   النموذج / الرفع
   ============================================================ */
function openUp(){
 $('#mt').textContent='📤 انشر لعبتك';
 $('#fp').textContent='🔍 فحص ونشر اللعبة';
 window.__editingId=null;
 $('#md').classList.add('on');
}
window.openUp=openUp;
window.editGame=editGame;

$('#mx').onclick=()=>$('#md').classList.remove('on');
$('#up').onclick=openUp;
$('#md').addEventListener('click',e=>{if(e.target.id==='md')$('#md').classList.remove('on')});

/* ============================================================
   البحث
   ============================================================ */
const q=$('#q');
if(q)q.addEventListener('input',debounce(()=>{
 const v=q.value.trim().toLowerCase();
 const s=$('#sug');
 if(!v){s.style.display='none';return}
 const res=GAMES.filter(g=>g.title.toLowerCase().includes(v)||(g.desc||'').toLowerCase().includes(v)||(g.tags||[]).some(t=>t.toLowerCase().includes(v))).slice(0,8);
 if(!res.length){s.innerHTML='<div style="padding:14px;text-align:center;color:var(--muted);font-size:.85rem">لا نتائج</div>';s.style.display='block';return}
 s.innerHTML=res.map(g=>`<a href="#game-${esc(g.id)}"><div class="mini" style="background:${grad(g)}">${g.thumb?`<img src="${esc(g.thumb)}" style="width:100%;height:100%;object-fit:cover;border-radius:10px">`:esc(g.emoji||'🎮')}</div><div><div style="font-weight:700;font-size:.9rem">${esc(g.title)}</div><div style="font-size:.75rem;color:var(--muted)">${esc(g.cat||'')} • ${fmt(plays(g))}</div></div></a>`).join('');
 s.style.display='block';
 s.querySelectorAll('a').forEach(a=>a.onclick=()=>{s.style.display='none';q.value=''});
},200));
document.addEventListener('click',e=>{
 if(!e.target.closest('.sbox'))$('#sug').style.display='none';
});

/* ============================================================
   الوضع الليلي / اللون
   ============================================================ */
const thBtn=$('#th');
const applyTheme=()=>{
 try{
  const t=localStorage.getItem('pv_theme')||'dark';
  document.documentElement.dataset.theme=t;
  if(thBtn)thBtn.textContent=t==='dark'?'🌙':'☀️';
 }catch(e){}
};
thBtn&&(thBtn.onclick=()=>{
 try{
  const cur=document.documentElement.dataset.theme||'dark';
  const nv=cur==='dark'?'light':'dark';
  localStorage.setItem('pv_theme',nv);
  applyTheme();
 }catch(e){}
});

const accBtn=$('#acc');
const ACCENTS=['','blue','green','orange','rose'];
const applyAccent=()=>{
 try{
  const a=localStorage.getItem('pv_accent')||'';
  if(a)document.documentElement.dataset.accent=a;
 }catch(e){}
};
accBtn&&(accBtn.onclick=()=>{
 try{
  const cur=localStorage.getItem('pv_accent')||'';
  const idx=ACCENTS.indexOf(cur);
  const nv=ACCENTS[(idx+1)%ACCENTS.length];
  localStorage.setItem('pv_accent',nv);
  document.documentElement.dataset.accent=nv;
  toast('تم تغيير اللون 🎨');
 }catch(e){}
});

/* ============================================================
   للاعلى
   ============================================================ */
const tt=$('#totop');
if(tt){
 tt.onclick=()=>window.scrollTo({top:0,behavior:'smooth'});
 window.addEventListener('scroll',()=>{tt.classList.toggle('s',window.scrollY>400)},{passive:true});
}

/* ============================================================
   القائمة
   ============================================================ */
$('#menu').onclick=()=>side.classList.toggle('open');
document.addEventListener('click',e=>{
 if(side.classList.contains('open')&&!side.contains(e.target)&&e.target.id!=='menu')side.classList.remove('open');
});

/* ============================================================
   Init
   ============================================================ */
async function init(){
 applyTheme();
 applyAccent();
 try{const u=localStorage.getItem('pv_user');if(u)U=JSON.parse(u)}catch(e){}
 try{ADMIN=localStorage.getItem('pv_admin')==='1'}catch(e){}
 loadS();
 try{if(localStorage.getItem('pv_ck')!=='1')$('#ck').style.display='flex'}catch(e){}
 await loadSaved();
 // XP widget
 const xw=document.createElement('div');
 xw.id='xpWidget';xw.className='xp-widget';
 document.body.appendChild(xw);
 route();
}
window.addEventListener('hashchange',route);

$('#cka')&&($('#cka').onclick=()=>{
 try{localStorage.setItem('pv_ck','1')}catch(e){}
 const ck=$('#ck');if(ck)ck.style.display='none';
});

init();

/* ⭐ NEW: ربط زر اللعبة العشوائية */
window.smartRandom=smartRandom;
</script>
<style>#ck{position:fixed;bottom:0;inset-inline:0;background:var(--card2);border-top:1px solid var(--line);padding:14px;display:none;align-items:center;justify-content:space-between;gap:12px;z-index:50;flex-wrap:wrap;font-size:.85rem}#ck a{color:var(--main)}</style>
</body>
</html>
