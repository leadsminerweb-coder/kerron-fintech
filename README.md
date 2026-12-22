<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#071b42">
<title>KERRON — Your Money. Your World.</title>
<style>
:root{--navy:#071b42;--navy2:#102b59;--blue:#123a78;--gold:#e6b64e;--gold2:#f6cf72;--ink:#101d36;--muted:#71809a;--bg:#f3f6fc;--white:#fff;--line:#e8edf5;--green:#159a68;--red:#d84c57;--shadow:0 12px 32px rgba(9,30,66,.08)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:14px/1.45 Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif}button{font:inherit;cursor:pointer;border:0} .app{min-height:100vh;display:grid;grid-template-columns:248px 1fr}
.sidebar{background:linear-gradient(180deg,#061633,#0b2450);color:#fff;padding:27px 18px;display:flex;flex-direction:column;min-height:100vh;position:sticky;top:0;height:100vh}
.brand{display:flex;align-items:center;gap:11px;padding:2px 10px 34px}.mark{width:38px;height:38px;border-radius:11px;background:linear-gradient(135deg,var(--gold2),#c48b23);color:#071b42;font-weight:1000;font-size:27px;display:grid;place-items:center;transform:skew(-8deg);box-shadow:0 5px 15px #0004}.brandname{font-weight:900;letter-spacing:1.4px;font-size:20px}.brandtag{font-size:9px;letter-spacing:1.5px;color:#c9d3e5;margin-top:1px}
.navlabel{font-size:9px;letter-spacing:1.7px;color:#8194b5;padding:0 13px 10px}.nav{display:grid;gap:6px}.nav button{color:#d7e0ef;background:transparent;border-radius:12px;text-align:left;padding:12px 13px;display:flex;gap:13px;align-items:center;font-size:13px;transition:.2s}.nav button:hover,.nav button.active{background:linear-gradient(90deg,#eab94f,#dba63b);color:#081b3e;font-weight:800;box-shadow:0 5px 15px #0002}.ico{width:20px;text-align:center;font-size:17px}.sidebottom{margin-top:auto}.sidebottom .nav{margin-bottom:22px}.sideprofile{border-top:1px solid #ffffff22;padding:18px 8px 0;display:flex;gap:10px;align-items:center}.avatar{width:35px;height:35px;border-radius:50%;background:linear-gradient(135deg,#eac16c,#f5e2b6);color:#102b50;display:grid;place-items:center;font-weight:900}.sideprofile small{display:block;color:#9eacc4;font-size:10px}
.main{min-width:0;padding:26px 32px 42px;max-width:1600px;width:100%;margin:auto}.topbar{display:flex;align-items:center;justify-content:space-between;margin-bottom:24px}.crumb{font-size:13px;color:var(--muted)}.crumb strong{color:var(--ink);font-size:19px;margin-left:8px}.topright{display:flex;align-items:center;gap:18px}.iconbtn{width:39px;height:39px;border-radius:12px;background:#fff;color:var(--navy);box-shadow:0 3px 12px #0c245012;position:relative}.dot{position:absolute;width:7px;height:7px;background:#e45155;border-radius:50%;top:8px;right:9px}.userchip{display:flex;align-items:center;gap:9px;font-weight:700}.userchip .avatar{width:37px;height:37px}
.welcome{background:linear-gradient(105deg,#071b42,#123d7c);border-radius:20px;color:#fff;padding:24px 28px;display:flex;align-items:center;justify-content:space-between;overflow:hidden;position:relative;box-shadow:0 12px 28px #0b28501f;margin-bottom:22px}.welcome:after{content:"";position:absolute;width:240px;height:240px;border:1px solid #ffffff19;border-radius:50%;right:12%;top:-150px;box-shadow:0 0 0 28px #ffffff08,0 0 0 58px #ffffff06}.welcome h1{font-size:23px;margin:0 0 5px}.welcome p{color:#cbd7e9;margin:0}.welcomeart{font-size:54px;color:var(--gold);padding-right:16px;filter:drop-shadow(0 5px 8px #0004)}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin-bottom:20px}.balance{background:#fff;border:1px solid var(--line);border-radius:16px;padding:18px 19px;box-shadow:var(--shadow);min-height:116px}.balhead{display:flex;justify-content:space-between;align-items:center;color:var(--muted);font-size:12px}.balicon{width:34px;height:34px;border-radius:10px;background:#eef3fb;color:#123b77;display:grid;place-items:center;font-size:17px}.amount{font-size:24px;font-weight:850;letter-spacing:-.5px;margin:8px 0 2px}.trend{font-size:11px;color:var(--green);font-weight:700}
.sectionhead{display:flex;justify-content:space-between;align-items:center;margin:24px 0 13px}.sectionhead h2{font-size:15px;margin:0}.link{color:#123b77;font-weight:750;font-size:11px;background:none}
.contentgrid{display:grid;grid-template-columns:minmax(0,1.45fr) minmax(260px,.85fr);gap:17px}.panel{background:#fff;border:1px solid var(--line);border-radius:16px;padding:18px;box-shadow:var(--shadow);min-width:0}.transactions{width:100%;border-collapse:collapse}.transactions th{text-align:left;color:#91a0b5;font-size:10px;font-weight:700;padding:10px 7px;border-bottom:1px solid var(--line)}.transactions td{padding:13px 7px;border-bottom:1px solid #f0f3f8;font-size:11px}.transactions tr:last-child td{border:0}.txname{display:flex;align-items:center;gap:9px;font-weight:750}.txicon{width:30px;height:30px;border-radius:50%;display:grid;place-items:center;background:#e9f7f0;color:var(--green);font-size:14px}.txicon.out{background:#fff0f0;color:var(--red)}.txicon.bill{background:#fff6df;color:#c28a1b}.sub{display:block;color:#99a5b6;font-size:9px;font-weight:500}.positive{color:var(--green);font-weight:800}.negative{color:var(--red);font-weight:800}
.goal{display:flex;align-items:center;gap:16px;padding:7px 0 15px}.ring{width:88px;height:88px;border-radius:50%;background:conic-gradient(var(--gold) 0 70%,#e8edf5 70%);display:grid;place-items:center;flex-shrink:0;position:relative}.ring:before{content:"";position:absolute;inset:8px;border-radius:50%;background:#fff}.ring strong{position:relative;font-size:20px;color:#15345e}.goaltext b{font-size:13px}.goaltext p{margin:4px 0;color:var(--muted);font-size:10px}.goldbtn{background:linear-gradient(100deg,#f5cc6c,#e4ae42);color:#0b2045;padding:9px 15px;border-radius:9px;font-size:11px;font-weight:850;box-shadow:0 5px 12px #c28c2b24}
.quickgrid{display:grid;grid-template-columns:repeat(4,1fr);gap:11px}.quick{border:1px solid var(--line);border-radius:13px;padding:14px 7px;background:#fff;text-align:center;color:var(--navy);box-shadow:0 4px 13px #0c24500a;transition:.2s}.quick:hover{transform:translateY(-3px);border-color:#e5bb5e}.quick .qico{font-size:22px;color:#173e7c;display:block;margin-bottom:6px}.quick b{font-size:11px}
.servicegrid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}.service{background:#f8faff;border:1px solid #e8edf6;border-radius:13px;padding:14px 7px;text-align:center}.service span{font-size:22px;color:#153d7b;display:block;margin-bottom:5px}.service b{font-size:10px}
.globalcard{margin-top:16px;background:linear-gradient(100deg,#071b42,#153f7c);border-radius:15px;color:#fff;padding:17px;display:flex;align-items:center;gap:13px}.globe{font-size:31px;color:var(--gold)}.globalcard b{display:block;font-size:13px}.globalcard small{color:#c6d4e8;font-size:10px}.globalcard button{margin-left:auto;background:var(--gold);color:#071b42;width:30px;height:30px;border-radius:50%;font-weight:900}
.footer{display:flex;justify-content:center;gap:25px;flex-wrap:wrap;margin-top:28px;color:#7b8ba4;font-size:10px}.footer span{display:flex;gap:7px;align-items:center}.footer b{color:#c79531;font-size:15px}
.mobilebar{display:none}.toast{position:fixed;bottom:22px;left:50%;transform:translateX(-50%) translateY(20px);background:#071b42;color:#fff;padding:12px 18px;border-radius:12px;box-shadow:var(--shadow);opacity:0;pointer-events:none;transition:.25s;z-index:10;font-size:12px}.toast.show{opacity:1;transform:translateX(-50%)}
@media(max-width:1000px){.app{grid-template-columns:215px 1fr}.main{padding:22px}.contentgrid{grid-template-columns:1fr}.grid3{gap:10px}.amount{font-size:20px}}
@media(max-width:700px){body{background:#f2f5fb}.app{display:block}.sidebar{display:none}.main{padding:0 14px 84px}.topbar{padding:17px 2px 12px;margin:0}.crumb strong{font-size:17px}.userchip span{display:none}.topright{gap:10px}.welcome{border-radius:17px;padding:19px 18px;margin-bottom:14px}.welcome h1{font-size:18px}.welcome p{font-size:11px}.welcomeart{font-size:39px;padding-right:0}.grid3{grid-template-columns:repeat(2,1fr);gap:9px;margin-bottom:12px}.balance{padding:13px;min-height:103px;border-radius:14px}.balance:first-child{grid-column:span 2;background:linear-gradient(110deg,#071b42,#123d7c);color:#fff}.balance:first-child .balhead{color:#cbd7e9}.balance:first-child .balicon{background:#ffffff20;color:var(--gold)}.balance:first-child .trend{color:#75e0ad}.amount{font-size:21px}.contentgrid{display:block}.panel{padding:14px;border-radius:14px}.sectionhead{margin:18px 0 10px}.transactions th:nth-child(3),.transactions td:nth-child(3){display:none}.transactions td{padding:11px 4px}.transactions th{padding:8px 4px}.goal{gap:12px}.ring{width:76px;height:76px}.quickgrid{gap:8px}.quick{padding:11px 4px;border-radius:11px}.quick .qico{font-size:20px}.quick b{font-size:10px}.servicegrid{gap:7px}.service{padding:11px 4px}.service b{font-size:9px}.globalcard{padding:14px;margin-top:12px}.globalcard b{font-size:12px}.footer{gap:10px 16px;margin-top:18px}.mobilebar{position:fixed;bottom:0;left:0;right:0;height:67px;background:#fff;border-top:1px solid var(--line);display:flex;justify-content:space-around;align-items:center;z-index:5;padding-bottom:env(safe-area-inset-bottom);box-shadow:0 -5px 20px #102b500c}.mobilebar button{background:none;color:#7e8ca4;font-size:9px;display:grid;gap:3px;justify-items:center}.mobilebar button span{font-size:19px}.mobilebar button.active{color:#c18d2d;font-weight:850}}
</style>
</head>
<body>
<div class="app">
<aside class="sidebar">
 <div class="brand"><div class="mark">K</div><div><div class="brandname">KERRON</div><div class="brandtag">YOUR MONEY. YOUR WORLD.</div></div></div>
 <div class="navlabel">MAIN MENU</div>
 <nav class="nav" id="sideNav">
  <button class="active" data-page="Dashboard"><span class="ico">⌂</span>Dashboard</button>
  <button data-page="Accounts"><span class="ico">▣</span>Accounts</button>
  <button data-page="Transactions"><span class="ico">⇄</span>Transactions</button>
  <button data-page="Ajo Groups"><span class="ico">♧</span>Ajo Groups</button>
  <button data-page="Savings"><span class="ico">♙</span>Savings</button>
  <button data-page="Business Tools"><span class="ico">▤</span>Business Tools</button>
  <button data-page="Global Money"><span class="ico">◎</span>Global Money</button>
  <button data-page="Cards"><span class="ico">▰</span>Cards</button>
 </nav>
 <div class="sidebottom"><div class="nav">
  <button data-page="Settings"><span class="ico">⚙</span>Settings</button><button data-page="Support"><span class="ico">◉</span>Support</button>
 </div><div class="sideprofile"><div class="avatar">K</div><div><b>KERRON User</b><small>Personal account · Demo</small></div></div></div>
</aside>
<main class="main">
 <header class="topbar"><div class="crumb">Workspace <strong>Dashboard</strong></div><div class="topright"><button class="iconbtn" aria-label="Notifications" onclick="notify('You are all caught up.')">♧<i class="dot"></i></button><div class="userchip"><div class="avatar">K</div><span>Welcome, Kenny</span></div></div></header>
 <section class="welcome"><div><h1>Good morning, Kenny!</h1><p>Your financial journey is on track.</p></div><div class="welcomeart">↗</div></section>
 <section class="grid3">
  <article class="balance"><div class="balhead">Total Balance <span class="balicon">▣</span></div><div class="amount">₦750,800</div><div class="trend">↗ +12% <span style="color:#9aa8bb;font-weight:500"> this month</span></div></article>
  <article class="balance"><div class="balhead">Savings <span class="balicon">♙</span></div><div class="amount">₦210,000</div><div class="trend">↗ Growing steadily</div></article>
  <article class="balance"><div class="balhead">Ajo Balance <span class="balicon">♧</span></div><div class="amount">₦98,000</div><div class="trend">Next contribution · Demo</div></article>
 </section>
 <div class="sectionhead"><h2>Quick Actions</h2><button class="link" onclick="notify('More actions are coming soon.')">See all →</button></div>
 <section class="quickgrid">
  <button class="quick" onclick="notify('Send money is a demo feature.')"><span class="qico">➤</span><b>Send</b></button>
  <button class="quick" onclick="notify('Receive money is a demo feature.')"><span class="qico">⇩</span><b>Receive</b></button>
  <button class="quick" onclick="notify('Savings tools are a demo feature.')"><span class="qico">♙</span><b>Save</b></button>
  <button class="quick" onclick="notify('Explore KERRON services.')"><span class="qico">▦</span><b>More</b></button>
 </section>
 <div class="contentgrid">
  <div>
   <div class="sectionhead"><h2>Recent Transactions</h2><button class="link" onclick="notify('Transaction history is sample data only.')">See all →</button></div>
   <section class="panel"><table class="transactions"><thead><tr><th>TRANSACTION</th><th>DATE</th><th>STATUS</th><th style="text-align:right">AMOUNT</th></tr></thead><tbody>
    <tr><td><div class="txname"><span class="txicon">↑</span><span>Received from John Doe<span class="sub">Wallet transfer · Demo</span></span></div></td><td>Dec 21, 2026</td><td>Completed</td><td class="positive" style="text-align:right">+₦50,000</td></tr>
    <tr><td><div class="txname"><span class="txicon out">➤</span><span>Sent to Adeola<span class="sub">Wallet transfer · Demo</span></span></div></td><td>Dec 20, 2026</td><td>Completed</td><td class="negative" style="text-align:right">−₦25,000</td></tr>
    <tr><td><div class="txname"><span class="txicon bill">ϟ</span><span>Bills Payment<span class="sub">Electricity · Demo</span></span></div></td><td>Dec 20, 2026</td><td>Completed</td><td class="negative" style="text-align:right">−₦12,500</td></tr>
   </tbody></table></section>
  </div>
  <div>
   <div class="sectionhead"><h2>Your Financial Goals</h2><button class="link" onclick="notify('Your goals are sample data.')">See all →</button></div>
   <section class="panel"><div class="goal"><div class="ring"><strong>70%</strong></div><div class="goaltext"><b>New Laptop</b><p>₦300,000 / ₦430,000</p><button class="goldbtn" onclick="notify('Goal details are available in the demo.')">View Goal →</button></div></div></section>
   <div class="sectionhead"><h2>Your Services</h2><button class="link" onclick="notify('All services are shown below.')">See all →</button></div>
   <section class="panel"><div class="servicegrid">
    <div class="service"><span>♧</span><b>Ajo Groups</b></div><div class="service"><span>◎</span><b>Global Money</b></div><div class="service"><span>▯</span><b>Bills & Airtime</b></div><div class="service"><span>▰</span><b>Cards</b></div>
    <div class="service"><span>▣</span><b>Wallet</b></div><div class="service"><span>♙</span><b>Save</b></div><div class="service"><span>▤</span><b>Business</b></div><div class="service"><span>✦</span><b>Insights</b></div>
   </div></section>
   <div class="globalcard"><span class="globe">◎</span><div><b>Send Money Internationally</b><small>Fast. Secure. Reliable. · Planned service</small></div><button onclick="notify('KERRON Global is a planned feature.')">›</button></div>
  </div>
 </div>
 <div class="footer"><span><b>♢</b> Secure & Reliable</span><span><b>ϟ</b> Fast Transactions</span><span><b>◎</b> Global Access</span><span><b>☏</b> Support</span></div>
 <p style="text-align:center;color:#9aa6b7;font-size:9px;margin:18px 0 0">KERRON prototype · Fictional sample data only. No real accounts, deposits, transfers, payments, FX or card services are enabled.</p>
</main>
</div>
<nav class="mobilebar"><button class="active" onclick="mobileNav(this,'Dashboard')"><span>⌂</span>Home</button><button onclick="mobileNav(this,'Transactions')"><span>◷</span>History</button><button onclick="mobileNav(this,'Support')"><span>♧</span>Support</button><button onclick="mobileNav(this,'Profile')"><span>♙</span>Profile</button></nav>
<div class="toast" id="toast"></div>
<script>
function notify(message){const t=document.getElementById('toast');t.textContent=message;t.classList.add('show');clearTimeout(window.toastTimer);window.toastTimer=setTimeout(()=>t.classList.remove('show'),2500)}
document.querySelectorAll('#sideNav button').forEach(b=>b.addEventListener('click',()=>{document.querySelectorAll('#sideNav button').forEach(x=>x.classList.remove('active'));b.classList.add('active');document.querySelector('.crumb strong').textContent=b.dataset.page;if(b.dataset.page!=='Dashboard')notify(b.dataset.page+' workspace preview coming soon.')}))
function mobileNav(el,page){document.querySelectorAll('.mobilebar button').forEach(b=>b.classList.remove('active'));el.classList.add('active');document.querySelector('.crumb strong').textContent=page;if(page!=='Dashboard')notify(page+' preview coming soon.')}
</script>
</body></html>
