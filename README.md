# Day-49
Personal AI Playbook
[vivek-ai-playbook.html](https://github.com/user-attachments/files/30176165/vivek-ai-playbook.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vivek's AI Playbook</title>
<style>
:root{
  --bg:#0D1117;
  --bg-elevated:#131B24;
  --card:#161F2B;
  --card-hover:#1B2634;
  --border:#233043;
  --border-soft:#1B2530;
  --text:#E7EBF0;
  --text-dim:#8B99AC;
  --text-faint:#5A6B80;
  --accent:#4FD1C5;
  --accent-dim:#2E7D74;
  --accent-glow:rgba(79,209,197,0.18);
  --amber:#F2A65A;
  --amber-dim:#8A5A2A;
  --danger:#E8685A;
  --radius:10px;
  --radius-lg:16px;
  --mono:'SFMono-Regular',Consolas,'Liberation Mono',Menlo,monospace;
  --sans:-apple-system,BlinkMacSystemFont,'Segoe UI',Inter,Roboto,sans-serif;
  --shadow:0 8px 30px rgba(0,0,0,0.35);
  --grid-dot:rgba(79,209,197,0.06);
}
:root[data-theme="light"]{
  --bg:#F4F6F8;
  --bg-elevated:#FFFFFF;
  --card:#FFFFFF;
  --card-hover:#F0F3F6;
  --border:#DDE3EA;
  --border-soft:#E7EBEF;
  --text:#151B23;
  --text-dim:#5A6B80;
  --text-faint:#8B99AC;
  --accent:#0F9C8E;
  --accent-dim:#0B776C;
  --accent-glow:rgba(15,156,142,0.12);
  --amber:#C97A2E;
  --amber-dim:#A5651F;
  --danger:#C0392B;
  --shadow:0 8px 30px rgba(20,30,40,0.10);
  --grid-dot:rgba(15,156,142,0.08);
}
*{box-sizing:border-box;margin:0;padding:0;}
html{scroll-behavior:smooth;}
body{
  background:
    radial-gradient(circle at 1px 1px, var(--grid-dot) 1.4px, transparent 0) 0 0/22px 22px,
    var(--bg);
  color:var(--text);
  font-family:var(--sans);
  min-height:100vh;
  transition:background-color .25s ease,color .25s ease;
}
@media (prefers-reduced-motion: reduce){ *{animation-duration:.001ms !important; transition-duration:.001ms !important;} }
::selection{background:var(--accent-glow);color:var(--text);}
button{font-family:inherit;cursor:pointer;}
a{color:inherit;}
input,select,textarea{font-family:inherit;}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px;border-radius:4px;}
.scrollbar::-webkit-scrollbar{width:8px;height:8px;}
.scrollbar::-webkit-scrollbar-thumb{background:var(--border);border-radius:4px;}

/* ---------- LAYOUT ---------- */
.app{display:flex;min-height:100vh;}
.sidebar{
  width:230px;flex:none;background:var(--bg-elevated);
  border-right:1px solid var(--border-soft);
  display:flex;flex-direction:column;
  position:sticky;top:0;height:100vh;overflow-y:auto;
}
.brand{padding:22px 20px 16px;border-bottom:1px solid var(--border-soft);}
.brand-mark{display:flex;align-items:center;gap:10px;}
.brand-glyph{
  width:30px;height:30px;border-radius:8px;
  background:linear-gradient(135deg,var(--accent),var(--accent-dim));
  display:flex;align-items:center;justify-content:center;
  font-family:var(--mono);font-weight:700;color:#06201C;font-size:14px;
}
.brand-name{font-weight:700;font-size:15px;letter-spacing:.2px;}
.brand-sub{font-family:var(--mono);font-size:10.5px;color:var(--text-faint);margin-top:4px;letter-spacing:.4px;text-transform:uppercase;}

nav.primary{padding:14px 10px;flex:1;}
.nav-item{
  display:flex;align-items:center;gap:10px;padding:10px 12px;border-radius:8px;
  color:var(--text-dim);font-size:13.5px;font-weight:600;margin-bottom:2px;
  border:1px solid transparent;transition:background .15s,color .15s;
}
.nav-item:hover{background:var(--card-hover);color:var(--text);}
.nav-item.active{background:var(--accent-glow);color:var(--accent);border-color:var(--accent-dim);}
.nav-icon{width:16px;text-align:center;font-family:var(--mono);font-size:12px;}
.nav-key{margin-left:auto;font-family:var(--mono);font-size:10px;color:var(--text-faint);border:1px solid var(--border);border-radius:4px;padding:1px 5px;}

.sidebar-foot{padding:14px 16px;border-top:1px solid var(--border-soft);}
.foot-btn{
  width:100%;display:flex;align-items:center;gap:8px;background:transparent;color:var(--text-dim);
  border:1px solid var(--border);padding:8px 10px;border-radius:8px;font-size:12.5px;margin-bottom:8px;
}
.foot-btn:hover{color:var(--text);border-color:var(--accent-dim);}

.main{flex:1;min-width:0;display:flex;flex-direction:column;}
.topbar{
  position:sticky;top:0;z-index:20;background:color-mix(in srgb, var(--bg) 88%, transparent);
  backdrop-filter:blur(10px);border-bottom:1px solid var(--border-soft);
  padding:14px 28px;display:flex;align-items:center;gap:14px;
}
.topbar h1{font-size:16px;font-weight:700;}
.topbar .path{font-family:var(--mono);font-size:11px;color:var(--text-faint);}
.searchbox{
  margin-left:auto;display:flex;align-items:center;gap:8px;background:var(--card);
  border:1px solid var(--border);border-radius:8px;padding:7px 10px;width:260px;
}
.searchbox input{background:transparent;border:none;color:var(--text);font-size:13px;width:100%;}
.searchbox input:focus{outline:none;}
.searchbox .k{font-family:var(--mono);font-size:10px;color:var(--text-faint);border:1px solid var(--border);border-radius:4px;padding:1px 5px;}

.content{padding:26px 28px 60px;max-width:1180px;width:100%;margin:0 auto;}

/* ---------- EXPLAINER BANNER ---------- */
.explainer{
  background:linear-gradient(120deg, var(--accent-glow), transparent 60%), var(--card);
  border:1px solid var(--border);border-radius:var(--radius-lg);
  padding:18px 20px;margin-bottom:22px;position:relative;
}
.explainer h3{font-size:14px;margin-bottom:6px;}
.explainer p{font-size:13px;color:var(--text-dim);line-height:1.55;max-width:820px;}
.explainer .sections{display:flex;gap:18px;flex-wrap:wrap;margin-top:12px;}
.explainer .sec{font-size:12px;color:var(--text-dim);display:flex;gap:6px;align-items:flex-start;}
.explainer .sec b{color:var(--text);}
.explainer .close{
  position:absolute;top:14px;right:14px;background:transparent;border:1px solid var(--border);
  color:var(--text-faint);border-radius:6px;width:26px;height:26px;font-size:13px;
}
.explainer .close:hover{color:var(--text);}

/* ---------- SECTION HEADERS ---------- */
.section-head{margin-bottom:18px;}
.section-head h2{font-size:20px;font-weight:700;margin-bottom:4px;}
.section-head p{font-size:13px;color:var(--text-dim);}

/* ---------- DASHBOARD ---------- */
.stat-row{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-bottom:22px;}
.stat-card{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:16px;}
.stat-card .n{font-family:var(--mono);font-size:24px;font-weight:700;color:var(--accent);}
.stat-card .l{font-size:11.5px;color:var(--text-dim);margin-top:4px;}
.dash-grid{display:grid;grid-template-columns:1.6fr 1fr;gap:18px;}
.panel{background:var(--card);border:1px solid var(--border);border-radius:var(--radius-lg);padding:20px;}
.panel h3{font-size:14px;margin-bottom:12px;display:flex;align-items:center;gap:8px;}
.quicklinks{display:flex;flex-direction:column;gap:8px;}
.quicklink{
  display:flex;align-items:center;gap:10px;padding:10px 12px;border-radius:8px;background:var(--bg-elevated);
  border:1px solid var(--border-soft);font-size:13px;
}
.quicklink:hover{border-color:var(--accent-dim);}
.quicklink .tag{margin-left:auto;font-family:var(--mono);font-size:10px;color:var(--text-faint);}
.recent-item{padding:9px 0;border-bottom:1px solid var(--border-soft);font-size:12.5px;color:var(--text-dim);display:flex;justify-content:space-between;}
.recent-item:last-child{border-bottom:none;}

/* ---------- WORKFLOW LIBRARY ---------- */
.filter-row{display:flex;gap:10px;margin-bottom:20px;flex-wrap:wrap;align-items:center;}
.chip{
  padding:7px 13px;border-radius:20px;border:1px solid var(--border);background:var(--card);
  font-size:12.5px;color:var(--text-dim);font-weight:600;
}
.chip.active{background:var(--accent-glow);color:var(--accent);border-color:var(--accent-dim);}
.chip:hover{color:var(--text);}
.spacer{flex:1;}
.select-mini{background:var(--card);border:1px solid var(--border);color:var(--text);border-radius:8px;padding:7px 10px;font-size:12.5px;}

.wf-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:16px;}
.wf-card{
  background:var(--card);border:1px solid var(--border);border-radius:var(--radius-lg);
  padding:18px;display:flex;flex-direction:column;gap:10px;transition:border-color .15s,transform .15s;
  position:relative;
}
.wf-card:hover{border-color:var(--accent-dim);transform:translateY(-2px);}
.wf-top{display:flex;justify-content:space-between;align-items:flex-start;gap:8px;}
.wf-cat{font-family:var(--mono);font-size:10px;text-transform:uppercase;letter-spacing:.5px;color:var(--amber);}
.wf-title{font-size:15px;font-weight:700;margin-top:2px;}
.wf-desc{font-size:12.5px;color:var(--text-dim);line-height:1.5;}
.star-btn{background:transparent;border:none;color:var(--text-faint);font-size:16px;}
.star-btn.on{color:var(--amber);}
.wf-foot{display:flex;gap:8px;margin-top:auto;}
.btn{
  border-radius:8px;padding:8px 13px;font-size:12.5px;font-weight:600;border:1px solid var(--border);
  background:var(--bg-elevated);color:var(--text);display:inline-flex;align-items:center;gap:6px;
}
.btn:hover{border-color:var(--accent-dim);color:var(--accent);}
.btn.primary{background:var(--accent);border-color:var(--accent);color:#06201C;}
.btn.primary:hover{background:var(--accent-dim);color:#fff;}
.btn.ghost{background:transparent;}
.btn.danger:hover{border-color:var(--danger);color:var(--danger);}
.btn.small{padding:5px 9px;font-size:11px;}
.empty{
  text-align:center;padding:60px 20px;color:var(--text-dim);border:1px dashed var(--border);border-radius:var(--radius-lg);
}
.empty .big{font-size:28px;margin-bottom:10px;}

/* ---------- MODAL / WORKFLOW EDITOR ---------- */
.modal-overlay{
  position:fixed;inset:0;background:rgba(4,8,12,.6);backdrop-filter:blur(3px);
  display:flex;align-items:center;justify-content:center;z-index:100;padding:24px;
}
.modal{
  background:var(--bg-elevated);border:1px solid var(--border);border-radius:var(--radius-lg);
  width:100%;max-width:720px;max-height:88vh;display:flex;flex-direction:column;box-shadow:var(--shadow);
}
.modal.wide{max-width:980px;}
.modal-head{padding:18px 22px;border-bottom:1px solid var(--border-soft);display:flex;align-items:center;gap:10px;}
.modal-head h3{font-size:15px;}
.modal-head .x{margin-left:auto;background:transparent;border:none;color:var(--text-faint);font-size:18px;}
.modal-body{padding:20px 22px;overflow-y:auto;}
.modal-foot{padding:16px 22px;border-top:1px solid var(--border-soft);display:flex;gap:10px;justify-content:flex-end;}

.field{margin-bottom:16px;}
.field label{display:block;font-size:12px;font-weight:700;color:var(--text-dim);margin-bottom:6px;}
.field .hint{font-size:11.5px;color:var(--text-faint);margin-top:5px;line-height:1.4;}
.field input[type=text],.field textarea,.field select{
  width:100%;background:var(--card);border:1px solid var(--border);color:var(--text);
  border-radius:8px;padding:9px 11px;font-size:13px;
}
.field textarea{min-height:140px;resize:vertical;font-family:var(--mono);line-height:1.55;font-size:12.5px;}
.field input:focus,.field textarea:focus,.field select:focus{outline:none;border-color:var(--accent-dim);}
.var-row{display:flex;gap:8px;margin-bottom:8px;align-items:center;}
.var-row input{flex:1;}
.var-tag{
  display:inline-block;font-family:var(--mono);font-size:11px;background:var(--accent-glow);color:var(--accent);
  padding:2px 6px;border-radius:4px;margin:0 2px;
}

/* ---------- TEMPLATE VIEWER ---------- */
.tpl-render{
  background:var(--card);border:1px solid var(--border);border-radius:var(--radius);
  padding:16px;font-family:var(--mono);font-size:12.5px;line-height:1.7;white-space:pre-wrap;color:var(--text);
  max-height:280px;overflow-y:auto;
}
.tpl-render .fill{color:var(--accent);font-weight:700;}
.varlist{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:16px;}
.varlist .vf label{font-family:var(--mono);font-size:11px;color:var(--amber);}
.practice-list{list-style:none;}
.practice-list li{font-size:12.5px;color:var(--text-dim);padding:6px 0;padding-left:18px;position:relative;line-height:1.5;}
.practice-list li:before{content:"→";position:absolute;left:0;color:var(--accent);}
.tabs{display:flex;gap:4px;border-bottom:1px solid var(--border-soft);margin-bottom:16px;}
.tab{padding:9px 14px;font-size:12.5px;font-weight:600;color:var(--text-dim);border-bottom:2px solid transparent;}
.tab.active{color:var(--accent);border-color:var(--accent);}

/* ---------- PROMPT BUILDER ---------- */
.pb-layout{display:grid;grid-template-columns:300px 1fr;gap:20px;align-items:flex-start;}
.block-picker{display:flex;flex-direction:column;gap:8px;position:sticky;top:90px;}
.block-opt{
  background:var(--card);border:1px solid var(--border);border-radius:10px;padding:11px 12px;cursor:pointer;
}
.block-opt:hover{border-color:var(--accent-dim);}
.block-opt .bo-title{font-size:12.5px;font-weight:700;display:flex;justify-content:space-between;}
.block-opt .bo-desc{font-size:11px;color:var(--text-faint);margin-top:4px;line-height:1.45;}
.pb-canvas{display:flex;flex-direction:column;gap:12px;}
.pb-block{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:14px 16px;}
.pb-block-head{display:flex;align-items:center;gap:8px;margin-bottom:6px;}
.pb-block-head .name{font-size:12.5px;font-weight:700;color:var(--accent);text-transform:uppercase;letter-spacing:.4px;font-family:var(--mono);}
.pb-block-head .why{font-size:11px;color:var(--text-faint);}
.pb-block-head .rm{margin-left:auto;background:transparent;border:none;color:var(--text-faint);font-size:14px;}
.pb-block textarea{width:100%;background:var(--bg-elevated);border:1px solid var(--border-soft);border-radius:6px;padding:8px;color:var(--text);font-size:12.5px;font-family:var(--sans);min-height:52px;}
.pb-block select{width:100%;background:var(--bg-elevated);border:1px solid var(--border-soft);border-radius:6px;padding:8px;color:var(--text);font-size:12.5px;margin-bottom:6px;}
.pb-empty{border:1px dashed var(--border);border-radius:var(--radius);padding:40px 20px;text-align:center;color:var(--text-faint);font-size:12.5px;}
.preview-box{
  background:var(--bg-elevated);border:1px solid var(--border);border-radius:var(--radius);padding:16px;
  font-family:var(--mono);font-size:12.5px;line-height:1.7;white-space:pre-wrap;position:sticky;bottom:0;max-height:260px;overflow-y:auto;
}
.preview-label{font-size:11px;color:var(--text-faint);text-transform:uppercase;letter-spacing:.5px;margin-bottom:8px;font-family:var(--mono);}

/* ---------- LOOP BUILDER ---------- */
.loop-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px;}
.loop-field{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:16px;}
.loop-field label{font-size:12.5px;font-weight:700;display:flex;align-items:center;gap:6px;margin-bottom:6px;}
.loop-field .why{font-size:11.5px;color:var(--text-faint);margin-bottom:8px;line-height:1.45;}
.loop-field textarea,.loop-field input{width:100%;background:var(--bg-elevated);border:1px solid var(--border-soft);border-radius:6px;padding:8px;color:var(--text);font-size:12.5px;min-height:60px;}
.loop-field input{min-height:auto;}

/* ---------- TOASTS ---------- */
.toast{
  position:fixed;bottom:22px;left:50%;transform:translateX(-50%) translateY(10px);
  background:var(--card);border:1px solid var(--accent-dim);color:var(--text);padding:10px 18px;
  border-radius:8px;font-size:12.5px;box-shadow:var(--shadow);z-index:200;opacity:0;pointer-events:none;transition:.2s;
}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0);}

/* ---------- ONBOARDING ---------- */
.onboard-card{max-width:600px;}
.ob-step{display:none;}
.ob-step.active{display:block;}
.ob-dots{display:flex;gap:6px;justify-content:center;margin:16px 0 0;}
.ob-dot{width:6px;height:6px;border-radius:50%;background:var(--border);}
.ob-dot.active{background:var(--accent);width:18px;border-radius:3px;transition:.2s;}
.ob-icon{font-size:32px;margin-bottom:14px;font-family:var(--mono);color:var(--accent);}

/* ---------- HELP button ---------- */
.help-fab{
  position:fixed;bottom:22px;right:22px;width:44px;height:44px;border-radius:50%;
  background:var(--accent);color:#06201C;border:none;font-size:16px;font-weight:700;box-shadow:var(--shadow);z-index:40;
}
.help-fab:hover{background:var(--accent-dim);color:#fff;}

.badge-custom{font-family:var(--mono);font-size:9.5px;background:var(--amber-dim);color:#FCE9D3;padding:1px 6px;border-radius:4px;margin-left:6px;}
.term-def{border-bottom:1px dotted var(--text-faint);cursor:help;}

@media(max-width:900px){
  .sidebar{position:fixed;left:-230px;z-index:60;transition:left .2s;}
  .sidebar.open{left:0;}
  .pb-layout,.loop-grid,.dash-grid{grid-template-columns:1fr;}
  .searchbox{width:160px;}
  .stat-row{grid-template-columns:repeat(2,1fr);}
}
</style>
</head>
<body>

<div class="app">
  <!-- SIDEBAR -->
  <aside class="sidebar" id="sidebar">
    <div class="brand">
      <div class="brand-mark">
        <div class="brand-glyph">VP</div>
        <div>
          <div class="brand-name">Vivek's AI Playbook</div>
        </div>
      </div>
      <div class="brand-sub">Reusable AI workflow system</div>
    </div>
    <nav class="primary" id="primaryNav">
      <div class="nav-item" data-view="dashboard"><span class="nav-icon">◆</span> Dashboard <span class="nav-key">1</span></div>
      <div class="nav-item" data-view="library"><span class="nav-icon">▤</span> Workflow Library <span class="nav-key">2</span></div>
      <div class="nav-item" data-view="promptbuilder"><span class="nav-icon">▣</span> Prompt Builder <span class="nav-key">3</span></div>
      <div class="nav-item" data-view="loopbuilder"><span class="nav-icon">↻</span> Loop Builder <span class="nav-key">4</span></div>
    </nav>
    <div class="sidebar-foot">
      <button class="foot-btn" id="themeToggle">◐ Toggle light / dark</button>
      <button class="foot-btn" id="exportBtn">⇩ Export my data</button>
      <button class="foot-btn" id="importBtn">⇧ Import data</button>
      <input type="file" id="importFile" accept="application/json" style="display:none">
    </div>
  </aside>

  <!-- MAIN -->
  <main class="main">
    <div class="topbar">
      <button class="foot-btn" id="mobileNavToggle" style="display:none;width:auto;">☰</button>
      <div>
        <h1 id="topTitle">Dashboard</h1>
        <div class="path" id="topPath">playbook / dashboard</div>
      </div>
      <div class="searchbox">
        <span>⌕</span>
        <input type="text" id="globalSearch" placeholder="Search workflows...">
        <span class="k">/</span>
      </div>
    </div>

    <div class="content" id="content"></div>
  </main>
</div>

<button class="help-fab" id="helpFab" title="What is this? (?)">?</button>
<div class="toast" id="toast"></div>

<!-- ONBOARDING MODAL -->
<div class="modal-overlay" id="onboardOverlay" style="display:none;">
  <div class="modal onboard-card">
    <div class="modal-body" style="text-align:center;padding:34px 30px;">
      <div id="obSteps"></div>
      <div class="ob-dots" id="obDots"></div>
    </div>
    <div class="modal-foot" style="justify-content:space-between;">
      <button class="btn ghost" id="obSkip">Skip intro</button>
      <div style="display:flex;gap:8px;">
        <button class="btn" id="obBack" style="display:none;">Back</button>
        <button class="btn primary" id="obNext">Next</button>
      </div>
    </div>
  </div>
</div>

<!-- HELP MODAL -->
<div class="modal-overlay" id="helpOverlay" style="display:none;">
  <div class="modal">
    <div class="modal-head"><h3>What is this?</h3><button class="x" data-close>✕</button></div>
    <div class="modal-body">
      <p style="font-size:13px;color:var(--text-dim);line-height:1.6;margin-bottom:14px;">
        This is your personal AI Playbook — a single, self-contained page (everything lives in your browser, saved to local storage on this device) that turns the way you already use Claude and ChatGPT into reusable, editable systems instead of one-off prompts you rewrite from scratch every time.
      </p>
      <div class="explainer" style="padding:14px 16px;">
        <div class="sections">
          <div class="sec">🞄 <span><b>Dashboard</b> — a quick overview of your workflows, favorites, and recent activity.</span></div>
          <div class="sec">🞄 <span><b>Workflow Library</b> — ready-made and custom prompt templates, grouped by what you use AI for (Strategy, Sales/GTM, Public Content). Fill in the blanks, copy, done.</span></div>
          <div class="sec">🞄 <span><b>Prompt Builder</b> — assemble a prompt piece by piece (role, objective, context, etc.) with a live preview, instead of freewriting from a blank box.</span></div>
          <div class="sec">🞄 <span><b>Loop Builder</b> — turn any one-shot prompt into a self-checking, iterating prompt by defining a goal, how to judge output, and when to stop.</span></div>
        </div>
      </div>
      <p style="font-size:12px;color:var(--text-faint);margin-top:14px;">Nothing here is sent anywhere — your saved workflows live only in this browser's local storage. Use "Export my data" to back them up.</p>
    </div>
    <div class="modal-foot"><button class="btn primary" data-close>Got it</button></div>
  </div>
</div>

<!-- WORKFLOW VIEW MODAL -->
<div class="modal-overlay" id="viewOverlay" style="display:none;">
  <div class="modal wide">
    <div class="modal-head">
      <div>
        <div class="wf-cat" id="viewCat">CATEGORY</div>
        <h3 id="viewTitle">Workflow title</h3>
      </div>
      <button class="x" data-close style="margin-left:auto;">✕</button>
    </div>
    <div class="modal-body">
      <div class="tabs">
        <div class="tab active" data-tab="fill">Fill template</div>
        <div class="tab" data-tab="example">Example</div>
        <div class="tab" data-tab="practices">Best practices</div>
      </div>
      <div id="tabFill">
        <div class="varlist" id="viewVars"></div>
        <div class="preview-label">Live preview — copy when ready</div>
        <div class="tpl-render" id="viewRender"></div>
      </div>
      <div id="tabExample" style="display:none;">
        <div class="tpl-render" id="viewExample"></div>
      </div>
      <div id="tabPractices" style="display:none;">
        <ul class="practice-list" id="viewPractices"></ul>
      </div>
    </div>
    <div class="modal-foot">
      <button class="btn" id="viewEditBtn">Edit template</button>
      <button class="btn" id="viewDuplicateBtn">Duplicate</button>
      <button class="btn primary" id="viewCopyBtn">Copy to clipboard</button>
    </div>
  </div>
</div>

<!-- WORKFLOW EDIT MODAL -->
<div class="modal-overlay" id="editOverlay" style="display:none;">
  <div class="modal">
    <div class="modal-head"><h3 id="editHeadTitle">Edit workflow</h3><button class="x" data-close>✕</button></div>
    <div class="modal-body">
      <div class="field">
        <label>Title</label>
        <input type="text" id="editTitle">
      </div>
      <div class="field">
        <label>Category</label>
        <select id="editCategory">
          <option>Strategy & Planning</option>
          <option>Sales & GTM</option>
          <option>Public Content & Brand</option>
          <option>Custom</option>
        </select>
      </div>
      <div class="field">
        <label>Short description</label>
        <input type="text" id="editDesc">
      </div>
      <div class="field">
        <label>Template</label>
        <textarea id="editTemplate" placeholder="Write your prompt. Wrap fillable parts like {{this}}."></textarea>
        <div class="hint">Anything inside <span class="var-tag">{{double_braces}}</span> becomes an editable field when someone fills this out.</div>
      </div>
      <div class="field">
        <label>Best practices (one per line)</label>
        <textarea id="editPractices" style="min-height:80px;"></textarea>
      </div>
    </div>
    <div class="modal-foot">
      <button class="btn danger" id="editDeleteBtn">Delete</button>
      <span class="spacer"></span>
      <button class="btn ghost" data-close>Cancel</button>
      <button class="btn primary" id="editSaveBtn">Save workflow</button>
    </div>
  </div>
</div>

<script>
/* =====================================================================
   DATA
===================================================================== */
const DB_KEY = 'vivek_playbook_v1';
const defaultDB = () => ({
  favorites: [],
  customWorkflows: [],
  editedTemplates: {},
  recent: [],
  onboarded: false,
  explainerDismissed: false,
  theme: 'dark',
  promptBuilder: { blocks: [] },
  loopBuilder: {}
});
let db = loadDB();
function loadDB(){
  try{
    const raw = localStorage.getItem(DB_KEY);
    if(raw) return Object.assign(defaultDB(), JSON.parse(raw));
  }catch(e){}
  return defaultDB();
}
function saveDB(){ localStorage.setItem(DB_KEY, JSON.stringify(db)); }

const CATS = ['Strategy & Planning','Sales & GTM','Public Content & Brand'];

const WORKFLOWS = [
{
  id:'w1', cat:'Strategy & Planning', title:'Market & Competitive Snapshot',
  desc:'Turn a rough idea or region into a structured market read before you commit hours to research.',
  template:`You are a senior market analyst advising a founder.

CONTEXT
Venture: {{venture_description}}
Target market/geography: {{target_market}}
Stage: {{stage}}

TASK
Produce a structured market and competitive snapshot covering:
1. Market size & demand signals for {{target_market}}
2. 3-5 direct or indirect competitors, with their positioning and pricing model
3. Gaps or underserved segments
4. One clear "wedge" recommendation for how {{venture_description}} could enter

CONSTRAINTS
- Flag any claim you are not confident about as [unverified]
- Keep it to {{length}}
- Write for a founder audience, not academics

OUTPUT FORMAT
Use headers for each of the 4 sections above. End with a 3-bullet "so what" summary.`,
  practices:['Give the real venture description, not a category label — "GCC-as-a-Service for US/UK SMEs" beats "consulting business".','Ask for [unverified] flags so you know what to fact-check before it goes in a deck.','Re-run this monthly during pre-launch — market reads go stale fast.']
},
{
  id:'w2', cat:'Strategy & Planning', title:'Positioning Statement Generator',
  desc:'Produce 3 distinct positioning angles you can test, instead of one generic tagline.',
  template:`Act as a positioning strategist in the style of April Dunford.

INPUTS
Product/service: {{product}}
Who it's for: {{audience}}
What they use today instead: {{alternative}}
The one thing you do better: {{differentiator}}

TASK
Generate 3 distinct positioning statements for {{product}}, each taking a different angle (e.g. category creation, head-on comparison, and outcome-led). For each, give:
- The one-sentence positioning statement
- Who it will resonate with most, and who it will repel
- The biggest risk of leading with this angle

Finish by recommending which one to lead with for {{audience}} right now, and why.`,
  practices:['Fill "what they use today instead" honestly — including "doing nothing" or "hiring in-house" if that\'s the real alternative.','Test the 3 angles on 2-3 real prospects before locking one in.']
},
{
  id:'w3', cat:'Strategy & Planning', title:'Report Structurer (SWOT / Blueprint style)',
  desc:'Turns scattered notes or a brain dump into a McKinsey/YC-style structured report outline.',
  template:`You are a strategy consultant structuring a founder's raw notes into a formal report.

RAW INPUT
{{raw_notes}}

TASK
Organize this into a structured business report with these sections:
1. Executive summary (with a verdict: e.g. GO / GO WITH CONDITIONS / NO-GO)
2. Situation overview
3. SWOT (Strengths / Weaknesses / Opportunities / Threats) — reverse-SWOT any threat into a possible strength if there's a real case for it
4. Recommendation with next 3 concrete actions

CONSTRAINTS
- Do not invent numbers or facts that aren't in the raw input — mark gaps as [needs data]
- Tone: {{tone}}
- Length: {{length}}`,
  practices:['Paste your actual brain-dump notes, not a summary of them — the model structures better from raw material.','Use this right before turning notes into a PDF report or investor update.']
},
{
  id:'w4', cat:'Sales & GTM', title:'Discovery Sprint Pitch Writer',
  desc:'Draft a pitch for a fixed-price discovery engagement, tuned to a specific prospect.',
  template:`You are a GTM copywriter for a B2B services founder.

CONTEXT
Offer: A fixed-price "{{offer_name}}" ({{price_range}}) that de-risks a bigger engagement.
Prospect: {{prospect_profile}}
Their likely pain: {{pain_point}}

TASK
Write a pitch (for {{channel}}) that:
1. Opens with the prospect's pain in their own language, not ours
2. Introduces {{offer_name}} as the low-risk first step
3. Names 2-3 concrete deliverables they walk away with
4. Ends with one clear, low-friction call to action

CONSTRAINTS
- No hype words ("revolutionary", "game-changing")
- {{length}}
- Tone: {{tone}}`,
  practices:['Name the specific prospect type (e.g. "50-100 employee US fintech SME") — generic prospect profiles produce generic pitches.','Keep the CTA to one action only — a call, not "let\'s explore synergies".']
},
{
  id:'w5', cat:'Sales & GTM', title:'Cold Outreach Sequence Builder',
  desc:'Builds a 3-touch outreach sequence (not just one email) for a defined ICP.',
  template:`Act as an SDR sequence writer.

ICP: {{icp}}
Value proposition: {{value_prop}}
Channel: {{channel}}
Goal of sequence: {{goal}}

TASK
Write a 3-touch sequence:
- Touch 1: pattern-interrupt open, one specific insight about {{icp}}, soft CTA
- Touch 2 (sent if no reply): new angle, adds proof/credibility, slightly firmer CTA
- Touch 3 (sent if no reply): short "break-up" message that makes it easy to say no

CONSTRAINTS
- Each message under {{max_length}} words
- No generic flattery ("I noticed your impressive company")
- Personalization placeholder: {{personalization_field}}`,
  practices:['Give one real, specific insight type for {{personalization_field}} — e.g. "a recent hire in ops" — so the placeholder is fillable per-prospect.','A/B test touch 1 subject lines outside this tool; feed winners back into the template.']
},
{
  id:'w6', cat:'Sales & GTM', title:'Proposal Drafting System',
  desc:'Structures a client proposal from a discovery call summary.',
  template:`You are drafting a client proposal.

Discovery call summary: {{call_summary}}
Scope: {{scope}}
Price: {{price}}
Timeline: {{timeline}}

TASK
Draft a proposal with sections: Understanding of the problem, Proposed approach, Deliverables, Timeline, Investment, Why us. Mirror the client's own language from the call summary in the "understanding" section so they feel heard.

CONSTRAINTS
- Tone: {{tone}}
- Do not pad with generic filler about "passion" or "partnership" — be concrete
- {{length}}`,
  practices:['Paste raw call notes, even messy ones, into {{call_summary}} — this template does the structuring for you.','Have a human sanity-check the price and timeline before sending; the model won\'t know your real capacity.']
},
{
  id:'w7', cat:'Public Content & Brand', title:'Build-in-Public Daily Post',
  desc:'Turns a day\'s build/learning into a post for the 60 Claude Challenge or similar series.',
  template:`You are helping write a build-in-public post.

What I built/shipped today: {{what_built}}
What I learned or got surprised by: {{learning}}
Series: {{series_name}} — Day {{day_number}}
Platform: {{platform}}

TASK
Write a post that:
1. Opens with the most interesting/surprising line first, not "Day X of..."
2. Shows one concrete detail (a decision, a number, a mistake) — not just "I built an app"
3. Ends with a genuine question or takeaway, not a generic CTA

CONSTRAINTS
- Length: {{length}}
- Voice: first-person, plain, no corporate-speak
- No more than one hashtag block if platform requires it`,
  practices:['Give the actual surprising detail — the post lives or dies on specificity, not the framing.','Keep a running log of {{learning}} answers; they compound into a good "lessons from 60 days" recap later.']
},
{
  id:'w8', cat:'Public Content & Brand', title:'Thread / Carousel Outline Builder',
  desc:'Breaks one idea into a structured multi-part thread or carousel outline.',
  template:`Act as a content strategist.

Core idea: {{core_idea}}
Audience: {{audience}}
Format: {{format}}
Number of parts: {{num_parts}}

TASK
Outline a {{format}} of {{num_parts}} parts:
- Part 1: hook — a claim, question, or number that stops the scroll
- Middle parts: one idea per part, each building on the last, each able to stand alone if screenshotted
- Final part: a takeaway + soft invite to engage (not a hard sell)

OUTPUT FORMAT
Number each part, one or two lines of actual draft copy per part (not just a description of what it should say).`,
  practices:['Ask for actual draft copy per part, not just descriptions — descriptions still leave the real writing to you.','Reuse this for repurposing one report/insight into 3-4 different platform formats.']
},
{
  id:'w9', cat:'Public Content & Brand', title:'Founder Story Reframer',
  desc:'Reframes a plain update or milestone into a story with stakes, not just an announcement.',
  template:`You are a narrative editor helping a founder write a personal update.

Raw update: {{raw_update}}
What was actually hard about it: {{the_hard_part}}
Audience: {{audience}}

TASK
Rewrite this as a short story-driven post: open with the moment of friction or doubt ({{the_hard_part}}), then the decision made, then the outcome. Avoid a triumphant "and then we won" tone if the outcome is still uncertain — end honestly.

CONSTRAINTS
- {{length}}
- No humble-bragging framing ("I'm so blessed to announce...")
- Keep one concrete, checkable detail (a number, a date, a quote)`,
  practices:['Be honest in {{the_hard_part}} — vague difficulty ("it was a journey") produces a vague, forgettable post.','Save the strongest of these into your library as a custom workflow once the voice feels right.']
}
];

/* =====================================================================
   PROMPT BUILDER BLOCK TYPES
===================================================================== */
const BLOCK_TYPES = [
  {key:'role', name:'Role', desc:'Tells the model who to act as. Sets expertise level and perspective before anything else — the single highest-leverage line in a prompt.',
   options:['Senior strategy consultant','Direct-response copywriter','Skeptical editor / fact-checker','Startup GTM advisor','Plain-spoken explainer for a general audience','Custom (type your own)']},
  {key:'objective', name:'Objective', desc:'The one concrete outcome you want. Without this, the model guesses at what "done" looks like.',
   options:['Produce a structured analysis','Draft ready-to-send copy','Generate 3 distinct options to choose from','Critique and improve existing work','Custom (type your own)']},
  {key:'context', name:'Context', desc:'Background the model needs but shouldn\'t have to guess — your venture, audience, prior decisions.',
   options:['My GCC-as-a-Service venture (US/UK/AU/CA SMEs, India-based delivery)','A specific prospect or client situation','A prior report or decision to build on','Custom (type your own)']},
  {key:'constraints', name:'Constraints', desc:'Hard boundaries — length, things to avoid, facts not to invent. Prevents the most common failure modes (padding, hype words, fabrication).',
   options:['Keep under 200 words','No hype/superlative words','Flag unverified claims explicitly','Match a specific tone of voice','Custom (type your own)']},
  {key:'reasoning', name:'Reasoning strategy', desc:'How the model should think before answering — e.g. step-by-step, compare options, or challenge its own first answer. Improves quality on non-trivial tasks.',
   options:['Think step-by-step before the final answer','List 2-3 approaches, then pick the best and say why','Draft, then critique your own draft, then revise','Answer directly, no visible reasoning needed']},
  {key:'format', name:'Output format', desc:'The shape of the response — headers, bullets, table, plain prose. Removes ambiguity about how to structure the answer.',
   options:['Numbered sections with headers','Short bullet points','Plain prose, no formatting','A comparison table','Custom (type your own)']},
  {key:'tone', name:'Tone', desc:'The voice the output should be written in. Keeps output usable without a heavy rewrite pass.',
   options:['Direct and plain, no corporate-speak','Warm and conversational','Formal / investor-grade','Confident but not hypey','Custom (type your own)']},
  {key:'examples', name:'Examples', desc:'A sample of the style or output you want. The fastest way to raise quality — models imitate concrete examples far better than abstract instructions.',
   options:['Paste one example of the target style/output','Skip — no example available']},
  {key:'quality', name:'Quality checks', desc:'A self-check the model runs before giving you the final answer — catches padding, unsupported claims, or missed constraints.',
   options:['Check: no invented numbers or facts','Check: matches the requested length','Check: no generic filler phrases','Check: directly answers the stated objective','Custom (type your own)']}
];

/* =====================================================================
   RENDER: ROUTER
===================================================================== */
let currentView = 'dashboard';
let libraryFilter = { cat:'all', search:'', sort:'default' };

function setView(v){
  currentView = v;
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.toggle('active', n.dataset.view===v));
  const titles = {dashboard:'Dashboard', library:'Workflow Library', promptbuilder:'Prompt Builder', loopbuilder:'Loop Builder'};
  document.getElementById('topTitle').textContent = titles[v];
  document.getElementById('topPath').textContent = 'playbook / '+v;
  render();
  document.getElementById('sidebar').classList.remove('open');
}
document.querySelectorAll('.nav-item').forEach(n=>n.addEventListener('click',()=>setView(n.dataset.view)));

function allWorkflows(){ return WORKFLOWS.concat(db.customWorkflows); }
function getTemplate(w){ return db.editedTemplates[w.id] || w.template; }

function render(){
  const c = document.getElementById('content');
  c.innerHTML = '';
  if(!db.explainerDismissed && currentView==='dashboard'){
    c.appendChild(explainerNode());
  }
  if(currentView==='dashboard') c.appendChild(dashboardNode());
  if(currentView==='library') c.appendChild(libraryNode());
  if(currentView==='promptbuilder') c.appendChild(promptBuilderNode());
  if(currentView==='loopbuilder') c.appendChild(loopBuilderNode());
}

/* ---------- EXPLAINER ---------- */
function explainerNode(){
  const d = document.createElement('div');
  d.className='explainer';
  d.innerHTML = `
    <button class="close" id="dismissExplainer">✕</button>
    <h3>What this page does</h3>
    <p>This turns how you already use Claude/ChatGPT for GCC-as-a-Service work into reusable AI systems — fill-in templates, a block-by-block prompt assembler, and a way to turn any prompt into a self-checking loop — instead of rewriting prompts from scratch and re-explaining your business each time.</p>
    <div class="sections">
      <div class="sec">🞄 <span><b>Workflow Library</b> — ready templates for strategy, sales, and content, grouped by what you actually do.</span></div>
      <div class="sec">🞄 <span><b>Prompt Builder</b> — assemble a prompt from labeled building blocks with a live preview.</span></div>
      <div class="sec">🞄 <span><b>Loop Builder</b> — convert a prompt into one that iterates until it meets your own bar.</span></div>
    </div>`;
  d.querySelector('#dismissExplainer').addEventListener('click', ()=>{
    db.explainerDismissed = true; saveDB(); render();
  });
  return d;
}

/* ---------- DASHBOARD ---------- */
function dashboardNode(){
  const wrap = document.createElement('div');
  const total = allWorkflows().length;
  const fav = db.favorites.length;
  const custom = db.customWorkflows.length;
  const recentCount = db.recent.length;

  wrap.innerHTML = `
  <div class="stat-row">
    <div class="stat-card"><div class="n">${total}</div><div class="l">Total workflows available</div></div>
    <div class="stat-card"><div class="n">${fav}</div><div class="l">Favorited</div></div>
    <div class="stat-card"><div class="n">${custom}</div><div class="l">Custom workflows you've built</div></div>
    <div class="stat-card"><div class="n">${recentCount}</div><div class="l">Used recently</div></div>
  </div>
  <div class="dash-grid">
    <div class="panel">
      <h3>Jump back in</h3>
      <div class="quicklinks">
        <div class="quicklink" data-jump="library"><span>▤</span> Browse the Workflow Library <span class="tag">${CATS.length} categories</span></div>
        <div class="quicklink" data-jump="promptbuilder"><span>▣</span> Assemble a custom prompt <span class="tag">block builder</span></div>
        <div class="quicklink" data-jump="loopbuilder"><span>↻</span> Turn a prompt into a loop <span class="tag">self-checking</span></div>
      </div>
    </div>
    <div class="panel">
      <h3>Recently used</h3>
      ${recentCount===0 ? `<div style="font-size:12.5px;color:var(--text-faint);">Nothing yet — workflows you open will show up here.</div>` :
        db.recent.slice(0,6).map(r=>`<div class="recent-item"><span>${escapeHtml(r.title)}</span><span>${r.cat}</span></div>`).join('')}
    </div>
  </div>`;
  wrap.querySelectorAll('[data-jump]').forEach(el=>el.addEventListener('click',()=>setView(el.dataset.jump)));
  return wrap;
}

/* ---------- LIBRARY ---------- */
function libraryNode(){
  const wrap = document.createElement('div');
  const head = document.createElement('div');
  head.className='section-head';
  head.innerHTML = `<h2>Workflow Library</h2><p>Your saved AI prompt workflows, organized by what you use them for. Fill in the highlighted fields and copy — no rewriting from scratch.</p>`;
  wrap.appendChild(head);

  const filterRow = document.createElement('div');
  filterRow.className='filter-row';
  filterRow.innerHTML = `
    <div class="chip ${libraryFilter.cat==='all'?'active':''}" data-cat="all">All</div>
    ${CATS.map(c=>`<div class="chip ${libraryFilter.cat===c?'active':''}" data-cat="${c}">${c}</div>`).join('')}
    <div class="chip ${libraryFilter.cat==='fav'?'active':''}" data-cat="fav">★ Favorites</div>
    <span class="spacer"></span>
    <select class="select-mini" id="sortSel">
      <option value="default">Sort: default</option>
      <option value="az">Sort: A–Z</option>
    </select>
    <button class="btn primary small" id="newWfBtn">+ New workflow</button>
  `;
  wrap.appendChild(filterRow);

  let items = allWorkflows().filter(w=>{
    if(libraryFilter.cat==='fav') return db.favorites.includes(w.id);
    if(libraryFilter.cat!=='all' && w.cat!==libraryFilter.cat) return false;
    if(libraryFilter.search){
      const s = libraryFilter.search.toLowerCase();
      return (w.title+w.desc).toLowerCase().includes(s);
    }
    return true;
  });
  if(libraryFilter.sort==='az') items = items.slice().sort((a,b)=>a.title.localeCompare(b.title));

  const grid = document.createElement('div');
  if(items.length===0){
    grid.innerHTML = `<div class="empty"><div class="big">∅</div><div>No workflows match this filter yet.</div>
      <div style="font-size:12px;margin-top:6px;">Try another category, clear search, or create your own.</div></div>`;
  } else {
    grid.className='wf-grid';
    items.forEach(w=>grid.appendChild(wfCardNode(w)));
  }
  wrap.appendChild(grid);

  filterRow.querySelectorAll('[data-cat]').forEach(chip=>chip.addEventListener('click',()=>{
    libraryFilter.cat = chip.dataset.cat; render();
  }));
  filterRow.querySelector('#sortSel').value = libraryFilter.sort;
  filterRow.querySelector('#sortSel').addEventListener('change', e=>{ libraryFilter.sort=e.target.value; render(); });
  filterRow.querySelector('#newWfBtn').addEventListener('click', ()=>openEditModal(null));

  return wrap;
}

function wfCardNode(w){
  const isFav = db.favorites.includes(w.id);
  const isCustom = w.cat==='Custom' || db.customWorkflows.some(c=>c.id===w.id);
  const el = document.createElement('div');
  el.className='wf-card';
  el.innerHTML = `
    <div class="wf-top">
      <div><div class="wf-cat">${w.cat}${isCustom?'<span class="badge-custom">custom</span>':''}</div><div class="wf-title">${escapeHtml(w.title)}</div></div>
      <button class="star-btn ${isFav?'on':''}" data-fav="${w.id}">★</button>
    </div>
    <div class="wf-desc">${escapeHtml(w.desc)}</div>
    <div class="wf-foot">
      <button class="btn primary small" data-open="${w.id}">Open</button>
      <button class="btn small" data-dup="${w.id}">Duplicate</button>
    </div>`;
  el.querySelector('[data-fav]').addEventListener('click', e=>{
    e.stopPropagation(); toggleFav(w.id); render();
  });
  el.querySelector('[data-open]').addEventListener('click', ()=>openViewModal(w));
  el.querySelector('[data-dup]').addEventListener('click', ()=>duplicateWorkflow(w));
  return el;
}

function toggleFav(id){
  const i = db.favorites.indexOf(id);
  if(i>=0) db.favorites.splice(i,1); else db.favorites.push(id);
  saveDB();
}

function duplicateWorkflow(w){
  const copy = {
    id:'c'+Date.now(), cat:'Custom', title:w.title+' (copy)', desc:w.desc,
    template:getTemplate(w), practices:w.practices||[]
  };
  db.customWorkflows.push(copy); saveDB(); toast('Duplicated to Custom'); render();
}

/* ---------- VIEW MODAL ---------- */
let activeViewWf = null;
function extractVars(tpl){
  const m = tpl.match(/\{\{[^}]+\}\}/g) || [];
  return [...new Set(m.map(x=>x.slice(2,-2)))];
}
function openViewModal(w){
  activeViewWf = w;
  db.recent = [{title:w.title,cat:w.cat}, ...db.recent.filter(r=>r.title!==w.title)].slice(0,10);
  saveDB();
  document.getElementById('viewCat').textContent = w.cat;
  document.getElementById('viewTitle').textContent = w.title;
  const tpl = getTemplate(w);
  const vars = extractVars(tpl);
  const varsBox = document.getElementById('viewVars');
  varsBox.innerHTML = vars.map(v=>`<div class="vf field" style="margin-bottom:0;"><label>${v.replace(/_/g,' ')}</label><input type="text" data-var="${v}" placeholder="..."></div>`).join('');
  varsBox.querySelectorAll('[data-var]').forEach(inp=>inp.addEventListener('input', ()=>renderViewPreview(tpl)));
  renderViewPreview(tpl);
  document.getElementById('viewExample').textContent = fillWithSample(tpl);
  const pr = document.getElementById('viewPractices');
  pr.innerHTML = (w.practices||[]).map(p=>`<li>${escapeHtml(p)}</li>`).join('') || '<li>No notes yet — add some by editing this workflow.</li>';
  switchTab('fill');
  document.getElementById('viewOverlay').style.display='flex';
}
function renderViewPreview(tpl){
  const varsBox = document.getElementById('viewVars');
  let out = tpl;
  varsBox.querySelectorAll('[data-var]').forEach(inp=>{
    const val = inp.value.trim();
    const re = new RegExp('\\{\\{'+inp.dataset.var+'\\}\\}','g');
    out = out.replace(re, val? `<span class="fill">${escapeHtml(val)}</span>` : `<span class="fill">{{${inp.dataset.var}}}</span>`);
  });
  document.getElementById('viewRender').innerHTML = out;
}
function fillWithSample(tpl){
  const vars = extractVars(tpl);
  let out = tpl;
  vars.forEach(v=>{ out = out.replace(new RegExp('\\{\\{'+v+'\\}\\}','g'), '['+v.replace(/_/g,' ')+' — example]'); });
  return out;
}
function switchTab(name){
  document.querySelectorAll('#viewOverlay .tab').forEach(t=>t.classList.toggle('active', t.dataset.tab===name));
  document.getElementById('tabFill').style.display = name==='fill'?'block':'none';
  document.getElementById('tabExample').style.display = name==='example'?'block':'none';
  document.getElementById('tabPractices').style.display = name==='practices'?'block':'none';
}
document.querySelectorAll('#viewOverlay .tab').forEach(t=>t.addEventListener('click',()=>switchTab(t.dataset.tab)));
document.getElementById('viewCopyBtn').addEventListener('click', ()=>{
  const text = document.getElementById('viewRender').innerText;
  copyText(text);
});
document.getElementById('viewDuplicateBtn').addEventListener('click', ()=>{ duplicateWorkflow(activeViewWf); closeModals(); });
document.getElementById('viewEditBtn').addEventListener('click', ()=>{ closeModals(); openEditModal(activeViewWf); });

/* ---------- EDIT MODAL ---------- */
let editingWf = null;
function openEditModal(w){
  editingWf = w;
  document.getElementById('editHeadTitle').textContent = w ? 'Edit workflow' : 'New workflow';
  document.getElementById('editTitle').value = w? w.title : '';
  document.getElementById('editCategory').value = w? (w.cat==='Custom'?'Custom':w.cat) : 'Custom';
  document.getElementById('editDesc').value = w? w.desc : '';
  document.getElementById('editTemplate').value = w? getTemplate(w) : 'You are {{role}}.\n\nTASK\n{{objective}}\n\nCONTEXT\n{{context}}';
  document.getElementById('editPractices').value = w? (w.practices||[]).join('\n') : '';
  document.getElementById('editDeleteBtn').style.display = (w && db.customWorkflows.some(c=>c.id===w.id)) ? 'inline-flex' : 'none';
  document.getElementById('editOverlay').style.display='flex';
}
document.getElementById('editSaveBtn').addEventListener('click', ()=>{
  const title = document.getElementById('editTitle').value.trim() || 'Untitled workflow';
  const cat = document.getElementById('editCategory').value;
  const desc = document.getElementById('editDesc').value.trim();
  const tpl = document.getElementById('editTemplate').value;
  const practices = document.getElementById('editPractices').value.split('\n').map(s=>s.trim()).filter(Boolean);

  if(editingWf && WORKFLOWS.some(w=>w.id===editingWf.id)){
    // built-in: store as an override to its template only, plus a shadow custom entry for meta changes
    db.editedTemplates[editingWf.id] = tpl;
    saveDB(); toast('Template updated'); closeModals(); render(); return;
  }
  if(editingWf && db.customWorkflows.some(c=>c.id===editingWf.id)){
    const idx = db.customWorkflows.findIndex(c=>c.id===editingWf.id);
    db.customWorkflows[idx] = {id:editingWf.id, cat, title, desc, template:tpl, practices};
  } else {
    db.customWorkflows.push({id:'c'+Date.now(), cat, title, desc, template:tpl, practices});
  }
  saveDB(); toast('Workflow saved'); closeModals(); render();
});
document.getElementById('editDeleteBtn').addEventListener('click', ()=>{
  if(!editingWf) return;
  db.customWorkflows = db.customWorkflows.filter(c=>c.id!==editingWf.id);
  db.favorites = db.favorites.filter(id=>id!==editingWf.id);
  saveDB(); toast('Workflow deleted'); closeModals(); render();
});

/* ---------- PROMPT BUILDER ---------- */
function promptBuilderNode(){
  const wrap = document.createElement('div');
  const head = document.createElement('div');
  head.className='section-head';
  head.innerHTML = `<h2>Prompt Builder</h2><p>Assemble a prompt from labeled building blocks instead of freewriting. Add blocks on the left, fill each one, watch the full prompt take shape on the right.</p>`;
  wrap.appendChild(head);

  const layout = document.createElement('div');
  layout.className='pb-layout';

  const picker = document.createElement('div');
  picker.className='block-picker';
  picker.innerHTML = `<div style="font-size:11.5px;color:var(--text-faint);margin-bottom:2px;">Click a block to add it</div>` +
    BLOCK_TYPES.map(b=>`
    <div class="block-opt" data-add="${b.key}">
      <div class="bo-title">${b.name} <span style="color:var(--text-faint);font-weight:400;">+</span></div>
      <div class="bo-desc">${b.desc}</div>
    </div>`).join('');
  layout.appendChild(picker);

  const right = document.createElement('div');
  const canvas = document.createElement('div');
  canvas.className='pb-canvas';
  canvas.id='pbCanvas';
  right.appendChild(canvas);

  const previewLabel = document.createElement('div');
  previewLabel.className='preview-label';
  previewLabel.style.marginTop='16px';
  previewLabel.textContent='Assembled prompt — live preview';
  right.appendChild(previewLabel);
  const preview = document.createElement('div');
  preview.className='preview-box';
  preview.id='pbPreview';
  right.appendChild(preview);

  const actions = document.createElement('div');
  actions.style.cssText='display:flex;gap:10px;margin-top:12px;';
  actions.innerHTML = `<button class="btn primary" id="pbCopy">Copy assembled prompt</button>
    <button class="btn" id="pbSave">Save as workflow</button>
    <button class="btn ghost" id="pbClear">Clear all blocks</button>`;
  right.appendChild(actions);

  layout.appendChild(right);
  wrap.appendChild(layout);

  renderPbCanvas();

  picker.querySelectorAll('[data-add]').forEach(el=>el.addEventListener('click', ()=>{
    db.promptBuilder.blocks.push({type:el.dataset.add, value:'', preset:''});
    saveDB(); renderPbCanvas();
  }));

  setTimeout(()=>{
    document.getElementById('pbCopy').addEventListener('click', ()=>copyText(assemblePrompt()));
    document.getElementById('pbClear').addEventListener('click', ()=>{ db.promptBuilder.blocks=[]; saveDB(); renderPbCanvas(); });
    document.getElementById('pbSave').addEventListener('click', ()=>{
      const tpl = assemblePrompt();
      if(!tpl.trim()){ toast('Add at least one block first'); return; }
      openEditModal(null);
      document.getElementById('editTemplate').value = tpl;
      document.getElementById('editTitle').value = 'My assembled prompt';
    });
  },0);

  return wrap;
}
function renderPbCanvas(){
  const canvas = document.getElementById('pbCanvas');
  if(!canvas) return;
  const blocks = db.promptBuilder.blocks;
  if(blocks.length===0){
    canvas.innerHTML = `<div class="pb-empty">No blocks yet. Add "Role" and "Objective" first — everything else layers on top of those two.</div>`;
  } else {
    canvas.innerHTML = '';
    blocks.forEach((b,i)=>{
      const def = BLOCK_TYPES.find(t=>t.key===b.type);
      const el = document.createElement('div');
      el.className='pb-block';
      el.innerHTML = `
        <div class="pb-block-head"><span class="name">${def.name}</span><button class="rm" data-rm="${i}">✕</button></div>
        <div class="why">${def.desc}</div>
        <select data-preset="${i}">
          <option value="">— choose a preset or write your own below —</option>
          ${def.options.map(o=>`<option ${b.preset===o?'selected':''}>${o}</option>`).join('')}
        </select>
        <textarea data-val="${i}" placeholder="Write or refine this ${def.name.toLowerCase()}...">${escapeHtml(b.value)}</textarea>
      `;
      canvas.appendChild(el);
    });
    canvas.querySelectorAll('[data-rm]').forEach(btn=>btn.addEventListener('click', ()=>{
      db.promptBuilder.blocks.splice(+btn.dataset.rm,1); saveDB(); renderPbCanvas();
    }));
    canvas.querySelectorAll('[data-preset]').forEach(sel=>sel.addEventListener('change', ()=>{
      const i=+sel.dataset.preset; db.promptBuilder.blocks[i].preset = sel.value;
      if(sel.value && sel.value!=='Custom (type your own)'){
        db.promptBuilder.blocks[i].value = sel.value;
      }
      saveDB(); renderPbCanvas();
    }));
    canvas.querySelectorAll('[data-val]').forEach(ta=>ta.addEventListener('input', ()=>{
      const i=+ta.dataset.val; db.promptBuilder.blocks[i].value = ta.value; saveDB(); updatePbPreview();
    }));
  }
  updatePbPreview();
}
function assemblePrompt(){
  return db.promptBuilder.blocks.filter(b=>b.value.trim()).map(b=>{
    const def = BLOCK_TYPES.find(t=>t.key===b.type);
    return def.name.toUpperCase()+'\n'+b.value.trim();
  }).join('\n\n');
}
function updatePbPreview(){
  const p = document.getElementById('pbPreview');
  if(!p) return;
  const text = assemblePrompt();
  p.textContent = text || 'Nothing to preview yet — add and fill a block on the left.';
}

/* ---------- LOOP BUILDER ---------- */
const LOOP_FIELDS = [
  {key:'basePrompt', label:'Starting prompt', why:'The one-shot prompt you want turned into something that checks and improves its own output.', ta:true},
  {key:'goal', label:'Goal', why:'What "good" looks like when the loop finishes — be concrete, not "make it better".', ta:false},
  {key:'evalCriteria', label:'Evaluation criteria', why:'How each attempt should be judged — the checklist the model grades itself against each round.', ta:true},
  {key:'improveStrategy', label:'Improvement strategy', why:'What to change between attempts — e.g. tighten weakest section, add missing evidence, cut filler.', ta:true},
  {key:'stopConditions', label:'Stop conditions', why:'When the loop should stop — a quality bar met, a max number of attempts, or a specific check passing.', ta:false},
  {key:'safetyRules', label:'Safety rules', why:'Hard limits the loop must never cross while iterating — e.g. never invent data, never exceed a length cap.', ta:true},
];
function loopBuilderNode(){
  const wrap = document.createElement('div');
  const head = document.createElement('div');
  head.className='section-head';
  head.innerHTML = `<h2>Loop Builder</h2><p>Converts a normal, one-shot prompt into an <span class="term-def" title="A prompt that instructs the model to draft, evaluate itself against your criteria, and revise — repeating until a stop condition is met.">autonomous looping prompt</span> that drafts, checks itself against your criteria, and revises until it meets your bar.</p>`;
  wrap.appendChild(head);

  const grid = document.createElement('div');
  grid.className='loop-grid';
  LOOP_FIELDS.forEach(f=>{
    const el = document.createElement('div');
    el.className='loop-field';
    if(f.key==='basePrompt' || f.key==='safetyRules' || f.key==='evalCriteria' || f.key==='improveStrategy'){
      el.style.gridColumn='1 / -1';
    }
    el.innerHTML = `<label>${f.label}</label><div class="why">${f.why}</div>` +
      (f.ta ? `<textarea data-loop="${f.key}">${escapeHtml(db.loopBuilder[f.key]||'')}</textarea>`
            : `<input type="text" data-loop="${f.key}" value="${escapeHtml(db.loopBuilder[f.key]||'')}">`);
    grid.appendChild(el);
  });
  wrap.appendChild(grid);

  const previewLabel = document.createElement('div');
  previewLabel.className='preview-label';
  previewLabel.style.marginTop='18px';
  previewLabel.textContent='Looping prompt — live preview';
  wrap.appendChild(previewLabel);
  const preview = document.createElement('div');
  preview.className='preview-box';
  preview.id='loopPreview';
  wrap.appendChild(preview);

  const actions = document.createElement('div');
  actions.style.cssText='display:flex;gap:10px;margin-top:12px;';
  actions.innerHTML = `<button class="btn primary" id="loopCopy">Copy looping prompt</button>
    <button class="btn" id="loopSave">Save as workflow</button>`;
  wrap.appendChild(actions);

  setTimeout(()=>{
    wrap.querySelectorAll('[data-loop]').forEach(inp=>inp.addEventListener('input', ()=>{
      db.loopBuilder[inp.dataset.loop] = inp.value; saveDB(); updateLoopPreview();
    }));
    document.getElementById('loopCopy').addEventListener('click', ()=>copyText(assembleLoop()));
    document.getElementById('loopSave').addEventListener('click', ()=>{
      const tpl = assembleLoop();
      openEditModal(null);
      document.getElementById('editTemplate').value = tpl;
      document.getElementById('editTitle').value = 'My looping prompt';
    });
    updateLoopPreview();
  },0);

  return wrap;
}
function assembleLoop(){
  const lb = db.loopBuilder;
  if(!lb.basePrompt && !lb.goal) return '';
  return `BASE TASK
${lb.basePrompt||'[starting prompt not set]'}

Run this as a loop: draft an attempt, evaluate it, and revise — repeat until the stop condition is met or you hit 5 attempts, whichever comes first.

GOAL
${lb.goal||'[not set]'}

EVALUATION CRITERIA (score each attempt against these before revising)
${lb.evalCriteria||'[not set]'}

IMPROVEMENT STRATEGY (what to change between attempts)
${lb.improveStrategy||'[not set]'}

STOP CONDITIONS
${lb.stopConditions||'[not set]'}

SAFETY RULES (never violate these while iterating)
${lb.safetyRules||'[not set]'}

For the final response, show only the last attempt plus a one-line note on how many rounds it took and why it stopped.`;
}
function updateLoopPreview(){
  const p = document.getElementById('loopPreview');
  if(!p) return;
  const t = assembleLoop();
  p.textContent = t || 'Fill in the fields above to see the looping prompt take shape.';
}

/* =====================================================================
   UTIL
===================================================================== */
function escapeHtml(s){ return (s||'').replace(/[&<>"']/g, c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }
function copyText(t){
  navigator.clipboard.writeText(t).then(()=>toast('Copied to clipboard')).catch(()=>toast('Could not copy — select and copy manually'));
}
let toastTimer;
function toast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg; t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(()=>t.classList.remove('show'), 2200);
}
function closeModals(){
  document.querySelectorAll('.modal-overlay').forEach(m=>m.style.display='none');
}
document.querySelectorAll('[data-close]').forEach(b=>b.addEventListener('click', closeModals));
document.querySelectorAll('.modal-overlay').forEach(ov=>ov.addEventListener('click', e=>{ if(e.target===ov) closeModals(); }));

/* THEME */
function applyTheme(){
  document.documentElement.setAttribute('data-theme', db.theme);
}
document.getElementById('themeToggle').addEventListener('click', ()=>{
  db.theme = db.theme==='dark' ? 'light' : 'dark'; saveDB(); applyTheme();
});

/* EXPORT / IMPORT */
document.getElementById('exportBtn').addEventListener('click', ()=>{
  const blob = new Blob([JSON.stringify(db,null,2)], {type:'application/json'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'vivek-ai-playbook-export.json';
  a.click();
  toast('Exported');
});
document.getElementById('importBtn').addEventListener('click', ()=>document.getElementById('importFile').click());
document.getElementById('importFile').addEventListener('change', e=>{
  const file = e.target.files[0]; if(!file) return;
  const reader = new FileReader();
  reader.onload = ()=>{
    try{
      const incoming = JSON.parse(reader.result);
      db = Object.assign(defaultDB(), incoming);
      saveDB(); applyTheme(); toast('Imported'); render();
    }catch(err){ toast('Import failed — invalid file'); }
  };
  reader.readAsText(file);
});

/* SEARCH */
document.getElementById('globalSearch').addEventListener('input', e=>{
  libraryFilter.search = e.target.value;
  if(currentView!=='library') setView('library'); else render();
});

/* HELP */
document.getElementById('helpFab').addEventListener('click', ()=>document.getElementById('helpOverlay').style.display='flex');

/* MOBILE NAV */
const mnt = document.getElementById('mobileNavToggle');
function checkMobile(){
  if(window.innerWidth<=900){ mnt.style.display='inline-flex'; } else { mnt.style.display='none'; document.getElementById('sidebar').classList.remove('open'); }
}
window.addEventListener('resize', checkMobile); checkMobile();
mnt.addEventListener('click', ()=>document.getElementById('sidebar').classList.toggle('open'));

/* KEYBOARD SHORTCUTS */
document.addEventListener('keydown', e=>{
  if(e.target.tagName==='INPUT' || e.target.tagName==='TEXTAREA') {
    if(e.key==='Escape'){ closeModals(); e.target.blur(); }
    return;
  }
  if(e.key==='/'){ e.preventDefault(); document.getElementById('globalSearch').focus(); }
  else if(e.key==='1') setView('dashboard');
  else if(e.key==='2') setView('library');
  else if(e.key==='3') setView('promptbuilder');
  else if(e.key==='4') setView('loopbuilder');
  else if(e.key==='?') document.getElementById('helpOverlay').style.display='flex';
  else if(e.key==='n' && currentView==='library') openEditModal(null);
  else if(e.key==='Escape') closeModals();
});

/* ONBOARDING */
const OB_STEPS = [
  {icon:'◆', title:'Welcome to your AI Playbook', body:'A place to turn how you already use Claude and ChatGPT into reusable systems — instead of rewriting prompts and re-explaining your business every time.'},
  {icon:'▤', title:'Workflow Library', body:'Ready-made, editable templates grouped into Strategy & Planning, Sales & GTM, and Public Content & Brand — matched to how you actually use AI. Fill the blanks, copy, done.'},
  {icon:'▣', title:'Prompt Builder', body:'Assemble a prompt block by block — role, objective, context, constraints, and more — each with a plain-language explanation, and a live preview as you go.'},
  {icon:'↻', title:'Loop Builder', body:'Turn any prompt into one that drafts, checks itself against your own criteria, and revises — until it hits your bar or a stop condition.'},
];
let obIndex = 0;
function renderOnboard(){
  document.getElementById('obSteps').innerHTML = OB_STEPS.map((s,i)=>`
    <div class="ob-step ${i===obIndex?'active':''}">
      <div class="ob-icon">${s.icon}</div>
      <h3 style="font-size:17px;margin-bottom:8px;">${s.title}</h3>
      <p style="font-size:13px;color:var(--text-dim);line-height:1.6;">${s.body}</p>
    </div>`).join('');
  document.getElementById('obDots').innerHTML = OB_STEPS.map((_,i)=>`<div class="ob-dot ${i===obIndex?'active':''}"></div>`).join('');
  document.getElementById('obBack').style.display = obIndex>0 ? 'inline-flex' : 'none';
  document.getElementById('obNext').textContent = obIndex===OB_STEPS.length-1 ? 'Get started' : 'Next';
}
document.getElementById('obNext').addEventListener('click', ()=>{
  if(obIndex===OB_STEPS.length-1){ finishOnboard(); return; }
  obIndex++; renderOnboard();
});
document.getElementById('obBack').addEventListener('click', ()=>{ obIndex=Math.max(0,obIndex-1); renderOnboard(); });
document.getElementById('obSkip').addEventListener('click', finishOnboard);
function finishOnboard(){
  db.onboarded = true; saveDB();
  document.getElementById('onboardOverlay').style.display='none';
}

/* INIT */
applyTheme();
setView('dashboard');
if(!db.onboarded){
  renderOnboard();
  document.getElementById('onboardOverlay').style.display='flex';
}
</script>
</body>
</html>
https://claude.ai/public/artifacts/4ac64f01-007d-4459-a26f-3895c8357bd8<img width="2676" height="1228" alt="Image 20-07-26 at 10 22 AM" src="https://github.com/user-attachments/assets/732e78ad-527c-41bd-95ee-5474420acf9a" />
<img width="2676" height="1228" alt="Image 20-07-26 at 10 22 AM (1)" src="https://github.com/user-attachments/assets/46208ff7-1ed9-4aaa-8d7a-cdc2b3669860" />
<img width="2134" height="1270" alt="Image 20-07-26 at 10 22 AM (2)" src="https://github.com/user-attachments/assets/9698a007-632f-4840-a435-34c066b73bd8" />
<img width="2850" height="1434" alt="Image 20-07-26 at 10 23 AM" src="https://github.com/user-attachments/assets/415ec450-e1f2-4575-b841-4ba7196f2853" />
