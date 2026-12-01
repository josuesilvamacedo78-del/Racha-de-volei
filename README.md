<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rachão de Vôlei</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700&family=Barlow:wght@400;500;600&display=swap">
<style>
/* ===== Tokens ===== */
:root{
  --paper:#f3f0ea; --surface:#fffdf8; --ink:#111214; --muted:#5f636b;
  --line:#d9d4c8; --accent:#f26a00; --accent-text:#c2410c; --accent-ink:#111214; --good:#2f7d4f; --bad:#b42318;
  --display:"Barlow Condensed","Arial Narrow",Impact,sans-serif;
  --body:"Barlow",system-ui,-apple-system,"Segoe UI",sans-serif;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --paper:#0c0c0e; --surface:#17171a; --ink:#f4efe6; --muted:#a0a3ab;
    --line:#2c2c31; --accent:#ff7a1a; --accent-text:#ff8a3d; --accent-ink:#111214; --good:#5fc08a; --bad:#ff7a6b;
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --paper:#0c0c0e; --surface:#17171a; --ink:#f4efe6; --muted:#a0a3ab;
  --line:#2c2c31; --accent:#ff7a1a; --accent-text:#ff8a3d; --accent-ink:#111214; --good:#5fc08a; --bad:#ff7a6b;
  color-scheme:dark;
}

/* ===== Base ===== */
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--paper);color:var(--ink);font:400 1rem/1.45 var(--body);background-image:radial-gradient(color-mix(in srgb,var(--ink) 8%,transparent) 1px,transparent 1.3px);background-size:9px 9px}
main{max-width:760px;margin:0 auto;padding:20px 16px 48px}
button,input,select{font:inherit;color:inherit}
button{cursor:pointer}
button:disabled{opacity:.35;cursor:not-allowed}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
[hidden],body.viewer .host-only{display:none!important}

/* ===== Cabeçalho e blocos ===== */
.top{border-bottom:6px solid var(--accent);padding:18px 16px 16px;margin-bottom:24px;position:relative;overflow:hidden;color:#f4efe6;background:#111214 repeating-linear-gradient(100deg,transparent 0 16px,rgba(255,122,26,.16) 16px 19px)}
.top > *{position:relative;z-index:1}
.top::after{content:"";position:absolute;right:-34px;top:-10px;width:110px;height:200%;background:var(--accent);transform:skewX(-20deg)}
.top h1{margin:0;font:700 clamp(2.2rem,9vw,3.4rem)/.95 var(--display);text-transform:uppercase;letter-spacing:.01em;transform:skewX(-8deg);transform-origin:left bottom}
.top h1 span{color:#ff7a1a}
.kicker{display:block;font:700 .85rem var(--display);letter-spacing:.18em;text-transform:uppercase;color:#ff7a1a;margin-bottom:6px}
.top p{margin:6px 0 0;color:#d6d0c4;max-width:80%}
.top .pill{color:#d6d0c4}.top .pill::before{background:#d6d0c4}
.top .pill.live{color:#7ee0a4}.top .pill.live::before{background:#7ee0a4}
.pill{display:inline-flex;align-items:center;gap:6px;margin-top:10px;font:700 .85rem var(--display);letter-spacing:.08em;text-transform:uppercase;color:var(--muted)}
.pill::before{content:"";width:9px;height:9px;border-radius:50%;background:var(--muted)}
.pill.live{color:var(--good)} .pill.live::before{background:var(--good)}
.notice{margin:0 0 18px;padding:10px 12px;border:1px solid var(--line);background:var(--surface);font-size:.92rem}
.notice.err{border-color:var(--bad);color:var(--bad)}
.block{margin-bottom:34px}
.block-head{display:flex;align-items:baseline;gap:12px;border-bottom:1px solid var(--line);padding-bottom:6px;margin-bottom:14px}
.block-head .n{font:700 1rem var(--display);background:var(--accent);color:var(--accent-ink);padding:2px 9px;transform:skewX(-10deg);letter-spacing:.08em}
.jp{margin-left:auto;font:700 1rem var(--body);color:var(--muted);letter-spacing:.2em}
.block-head h2{margin:0;font:700 1.6rem var(--display);text-transform:uppercase;letter-spacing:.02em}
.hint{margin:0 0 12px;color:var(--muted);font-size:.92rem}
.status{min-height:1.4em;margin:8px 0 0;font-size:.92rem;color:var(--good)}
.empty{color:var(--muted);padding:14px;border:1px dashed var(--line);margin:0;list-style:none}

/* ===== Botões e campos ===== */
.btn{border:2px solid var(--ink);background:var(--ink);color:var(--paper);padding:10px 16px;border-radius:4px;font-weight:600}
.btn.accent{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.btn.ghost{background:transparent;color:var(--ink)}
.btn.armed{background:var(--bad);border-color:var(--bad);color:#fff}
.btn:active{transform:translateY(1px)}
.field,.num-in,select{padding:10px 12px;border:2px solid var(--ink);border-radius:4px;background:var(--surface)}
.field{flex:1;min-width:0}
.num-in{width:68px;text-align:center;padding:8px}
.row{display:flex;gap:8px}
.tools{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin:14px 0}
.lbl{display:flex;align-items:center;gap:8px;font-weight:500}
.seg{display:inline-flex;border:2px solid var(--ink);border-radius:4px;overflow:hidden;margin-right:auto}
.seg button{border:0;background:transparent;padding:8px 14px;font-weight:600}
.seg button[aria-pressed="true"]{background:var(--ink);color:var(--paper)}

/* ===== Jogadores ===== */
.counter{margin:12px 0 4px;font-weight:600}
.players{list-style:none;margin:0;padding:0;border-top:1px solid var(--line)}
.player{display:flex;align-items:center;gap:12px;padding:10px 2px;border-bottom:1px solid var(--line)}
.player label{flex:1;display:flex;align-items:center;gap:12px;cursor:pointer;min-width:0}
.player input{width:22px;height:22px;accent-color:var(--accent);flex:none}
.player span{overflow:hidden;text-overflow:ellipsis}
.player.out span{color:var(--muted);text-decoration:line-through}
.remove{background:none;border:0;color:var(--muted);padding:6px 10px;font-size:.9rem;text-decoration:underline}
.remove:hover{color:var(--bad)}

/* ===== Montagem manual ===== */
.assign-box{border:1px solid var(--line);background:var(--surface);padding:12px 14px;margin-bottom:14px}
.slots{display:flex;align-items:center;gap:10px;font-weight:600;margin-bottom:8px}
.slots b{font:700 1.4rem var(--display);min-width:1.5ch;text-align:center}
.assign{list-style:none;margin:0;padding:0}
.assign li{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:6px 0;border-top:1px solid var(--line)}
.slotnames{display:grid;gap:8px;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));margin-bottom:10px}
.slot-name{padding:8px 10px}
.join{display:grid;gap:8px;margin-bottom:12px}
.mine{margin:0 0 12px;padding:10px 12px;border:2px solid var(--accent);background:var(--surface);font-weight:600}
.queue li.mine{outline:2px solid var(--accent);outline-offset:-2px}

/* ===== Quadra ===== */
.court{display:grid;gap:14px;grid-template-columns:repeat(auto-fit,minmax(250px,1fr))}
.team{background:var(--surface);border:2px solid var(--ink);border-top:8px solid var(--tc,var(--ink));box-shadow:5px 5px 0 var(--tc,var(--ink));padding:12px 14px 14px}
.team.win{outline:3px solid var(--accent);outline-offset:3px}
.team-name{width:100%;border:0;border-bottom:2px dashed var(--line);background:transparent;padding:2px 0 4px;font:700 1.45rem var(--display);text-transform:uppercase;letter-spacing:.02em}
.team-name:focus{outline:none;border-bottom:2px solid var(--accent)}
.team-name[readonly]{border-bottom-color:transparent}
.members{margin:8px 0 12px;color:var(--muted);font-size:.93rem;min-height:2.6em}
.flag{margin-left:8px;color:var(--accent-text);font-weight:600}
.score{display:flex;align-items:center;justify-content:space-between;gap:10px}
.score .num{font:700 3.6rem/1 var(--display);min-width:2ch;text-align:center;flex:1;background:#111214;color:#ff9a3d;padding:4px 0}
.step{width:52px;height:52px;border:2px solid var(--ink);background:transparent;border-radius:4px;font:700 1.6rem var(--display)}
.step.sm{width:38px;height:38px;font-size:1.3rem}
.step.plus{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.banner{border:2px solid var(--accent);background:var(--surface);padding:12px 14px;margin-top:14px;display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:space-between}
.banner p{margin:0;flex:1 1 220px}
.sub{font:700 1.15rem var(--display);text-transform:uppercase;letter-spacing:.04em;margin:22px 0 8px}
.queue{list-style:none;margin:0;padding:0;counter-reset:q}
.queue li{counter-increment:q;padding:9px 0 9px 2.4rem;border-bottom:1px solid var(--line);position:relative}
.queue li::before{content:counter(q);position:absolute;left:0;top:9px;width:1.8rem;height:1.8rem;display:grid;place-items:center;background:var(--ink);color:var(--paper);font:700 1.15rem var(--display)}
.queue li.next{border-left:6px solid var(--tc,var(--accent));padding-left:3.4rem;background:var(--surface)}
.queue li.next::before{left:10px;background:var(--accent);color:var(--accent-ink)}
.queue b{text-transform:uppercase;font:700 1.15rem var(--display)}
.queue em{font:700 .8rem var(--display);font-style:normal;letter-spacing:.08em;text-transform:uppercase;color:var(--accent-text);margin-left:8px}
.queue em.wait{color:var(--muted)}
.queue .remove{position:absolute;right:0;top:8px}
.q-name{width:auto;max-width:62%;display:inline-block;font-size:1.15rem}
.queue span{color:var(--muted);font-size:.92rem;display:block}

/* ===== Classificação ===== */
.ranking{list-style:none;margin:0;padding:0}
.rank{display:grid;grid-template-columns:2.2rem 1fr auto;gap:4px 10px;align-items:center;padding:10px 0;border-bottom:1px solid var(--line)}
.rank .pos{font:700 1.6rem var(--display);color:var(--muted)}
.rank:first-child .pos{color:var(--accent)}
.rank .nm{font-weight:600;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.rank .pt{font:700 1.5rem var(--display)}
.rank .pt small{font:500 .85rem var(--body);color:var(--muted);margin-left:4px}
.bar{grid-column:2 / 4;height:6px;background:var(--line)}
.bar i{display:block;height:100%;background:var(--tc,var(--ink))}
.rank:first-child .nm{color:var(--accent-text)}
.foot{color:var(--muted);font-size:.85rem;margin-top:30px}
.hero{position:relative;margin:0 0 24px;border:2px solid var(--ink);box-shadow:5px 5px 0 var(--accent);background:#111214}
.hero img{display:block;width:100%;max-height:380px;object-fit:cover;object-position:50% 24%}
.hero.open img{max-height:none;object-fit:contain}
.hero button{position:absolute;right:8px;bottom:8px;background:#111214;color:#f4efe6;border-color:#f4efe6;padding:6px 12px;font-size:.85rem}
</style>
</head>
<body class="viewer">
<main>
  <header class="top">
    <span class="kicker">ハイキュー!! · Quadra aberta</span>
    <h1>Rachão de <span>Vôlei</span></h1>
    <p>Coloque seu nome, veja o placar ao vivo e saiba quando é a sua vez.</p>
    <span class="pill" id="pill">Conectando</span>
  </header>
  <figure class="hero" id="hero">
    <img alt="Arte de fã de Haikyuu!!: jogadores de uniforme preto e laranja" src="data:image/jpeg;base64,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
