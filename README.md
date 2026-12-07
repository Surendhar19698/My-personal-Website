<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080b18">
<meta name="description" content="Surendhar — Citrix Engineer portfolio">
<title>Surendhar | Citrix Engineer</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Manrope:wght@400;500;600;700;800&display=swap');
:root{--bg:#080b18;--panel:rgba(20,27,52,.72);--line:rgba(166,184,255,.16);--ink:#f3f5ff;--muted:#a8b1ce;--cyan:#68e1f5;--violet:#a58cff;--pink:#ff83c8;--lime:#b8f28c}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--ink);font-family:Manrope,Arial,sans-serif;overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;z-index:-3;background:radial-gradient(ellipse at 18% 12%,#30245c 0,transparent 34%),radial-gradient(ellipse at 85% 25%,#123e59 0,transparent 31%),radial-gradient(ellipse at 50% 90%,#24173d 0,transparent 38%),#080b18}
body:after{content:"";position:fixed;inset:0;z-index:-2;opacity:.17;background-image:linear-gradient(rgba(130,160,255,.12) 1px,transparent 1px),linear-gradient(90deg,rgba(130,160,255,.12) 1px,transparent 1px);background-size:54px 54px;mask-image:linear-gradient(to bottom,black,transparent 88%)}
a{color:inherit;text-decoration:none}.shell{width:min(1160px,91%);margin:auto}
#stars{position:fixed;inset:0;pointer-events:none;z-index:-1;overflow:hidden}.star{position:absolute;width:3px;height:3px;border-radius:50%;background:#a8eaff;box-shadow:0 0 13px 3px #55cfff77;animation:float 9s ease-in-out infinite alternate}
@keyframes float{to{transform:translate3d(30px,-55px,0);opacity:.25}}
header{position:fixed;top:0;left:0;right:0;z-index:20;background:rgba(8,11,24,.58);backdrop-filter:blur(18px);border-bottom:1px solid #ffffff12}
.nav{height:76px;display:flex;align-items:center;justify-content:space-between}.brand{font-weight:800;letter-spacing:.02em}.brand span{color:var(--cyan)}.navlinks{display:flex;gap:26px;color:#c1c9e0;font-size:13px}.navlinks a:hover{color:var(--cyan)}
.menu{display:none;border:1px solid var(--line);background:#ffffff0c;color:white;border-radius:12px;padding:8px 12px}
.hero{min-height:100vh;display:grid;align-items:center;padding:130px 0 80px;position:relative}
.hero-grid{display:grid;grid-template-columns:1.2fr .8fr;align-items:center;gap:40px}
.kicker{font:500 11px 'DM Mono',monospace;letter-spacing:.2em;text-transform:uppercase;color:var(--cyan);display:flex;align-items:center;gap:10px}
.kicker:before{content:"";width:32px;height:1px;background:var(--cyan);box-shadow:0 0 12px var(--cyan)}
h1{font-size:clamp(48px,8vw,94px);line-height:.98;letter-spacing:-.075em;margin:22px 0 12px;font-weight:800}
.name-gradient{background:linear-gradient(100deg,#fff 5%,#8ceaff 43%,#b99cff 78%,#ff9bd3);background-clip:text;-webkit-background-clip:text;color:transparent;background-size:220% auto;animation:shine 6s linear infinite}
@keyframes shine{to{background-position:220% center}}
.role{font-size:clamp(19px,2.5vw,27px);font-weight:600;color:#d5dcf5;letter-spacing:-.04em}.role b{color:var(--cyan)}
.intro{max-width:650px;color:var(--muted);font-size:15px;line-height:1.9;margin:24px 0}
.ctas{display:flex;gap:13px;flex-wrap:wrap;margin-top:28px}.btn{display:inline-flex;align-items:center;gap:9px;padding:13px 19px;border-radius:14px;font-weight:800;font-size:13px;transition:.25s}
.btn.primary{color:#07111d;background:linear-gradient(110deg,var(--cyan),#b3a0ff);box-shadow:0 10px 35px #66dff533}.btn.secondary{border:1px solid var(--line);background:#ffffff08;color:#e8edff}.btn:hover{transform:translateY(-4px);filter:brightness(1.1)}
.meta{display:flex;gap:22px;flex-wrap:wrap;margin-top:36px;color:#9ca8c8;font:11px 'DM Mono',monospace;text-transform:uppercase;letter-spacing:.1em}.meta span:before{content:"✦";color:var(--lime);margin-right:8px}
.orbit-wrap{height:470px;display:grid;place-items:center;position:relative;perspective:900px}
.orbit{width:min(390px,78vw);aspect-ratio:1;border-radius:50%;position:relative;display:grid;place-items:center;transform-style:preserve-3d;animation:orbitFloat 7s ease-in-out infinite}
@keyframes orbitFloat{50%{transform:translateY(-16px) rotateX(5deg) rotateY(-8deg)}}
.core{width:55%;aspect-ratio:1;border-radius:36%;display:grid;place-items:center;text-align:center;background:linear-gradient(145deg,#263a67,#171a3a 55%,#3a235a);border:1px solid #a7cfff66;box-shadow:inset 0 0 50px #9acaff22,0 0 70px #6c8dff33,0 25px 70px #0009;transform:rotate(-12deg);position:relative}
.core:before{content:"";position:absolute;inset:-13px;border:1px solid #7ce7ff66;border-radius:40%;transform:rotate(25deg);box-shadow:0 0 35px #65dfff22}
.core strong{font-size:42px;letter-spacing:-.08em;transform:rotate(12deg)}.core small{display:block;color:#a9c9e7;font:10px 'DM Mono';letter-spacing:.16em;transform:rotate(12deg)}
.ring{position:absolute;inset:5%;border:1px solid #81dfff55;border-radius:50%;transform:rotateX(68deg) rotateZ(-24deg);box-shadow:0 0 20px #64cfff22;animation:spin 16s linear infinite}
.ring.two{inset:0;border-color:#c5a3ff66;transform:rotateY(67deg) rotateZ(28deg);animation:spin 21s linear infinite reverse}
.ring.three{inset:12%;border-style:dashed;border-color:#ff9bd355;transform:rotateX(72deg) rotateZ(65deg);animation:spin 26s linear infinite}
@keyframes spin{to{rotate:360deg}}
.float-chip{position:absolute;padding:10px 13px;border:1px solid #b9d8ff38;border-radius:14px;background:#111a32cc;backdrop-filter:blur(12px);font:11px 'DM Mono';color:#e9f5ff;box-shadow:0 12px 35px #0007;animation:chip 5s ease-in-out infinite}
.float-chip i{font-style:normal;color:var(--cyan);margin-right:7px}.c1{top:9%;left:0}.c2{right:-3%;top:23%;animation-delay:-1s}.c3{bottom:16%;left:0;animation-delay:-2s}.c4{bottom:8%;right:4%;animation-delay:-3s}
@keyframes chip{50%{transform:translateY(-12px) rotate(2deg)}}
.section{padding:100px 0;position:relative}.section-head{display:flex;align-items:end;justify-content:space-between;gap:25px;margin-bottom:34px}
.overline{font:11px 'DM Mono';letter-spacing:.2em;color:var(--cyan);text-transform:uppercase}.section h2{font-size:clamp(32px,5vw,52px);letter-spacing:-.06em;line-height:1.1;margin:12px 0 0}.section-head p{max-width:420px;color:var(--muted);font-size:13px;line-height:1.8}
.glass{background:linear-gradient(145deg,#ffffff0e,#ffffff04);border:1px solid var(--line);box-shadow:0 25px 80px #0003,inset 0 1px #ffffff0d;backdrop-filter:blur(16px);border-radius:26px}
.about-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:20px}.about-card{padding:30px}.about-card p{color:var(--muted);line-height:1.95;font-size:14px}.stat-grid{display:grid;grid-template-columns:1fr 1fr;gap:13px}.stat{padding:24px;min-height:140px;display:flex;flex-direction:column;justify-content:space-between}.stat strong{font-size:36px;letter-spacing:-.07em;color:var(--cyan)}.stat span{font:11px 'DM Mono';color:var(--muted);text-transform:uppercase;letter-spacing:.08em}
.skill-groups{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}
.skill-card{padding:24px;position:relative;overflow:hidden;transition:transform .35s,border-color .35s;transform-style:preserve-3d}
.skill-card:after{content:"";position:absolute;width:170px;height:170px;border-radius:50%;right:-80px;top:-100px;background:var(--glow,#68e1f5);filter:blur(70px);opacity:.16;pointer-events:none}
.skill-card:hover{transform:translateY(-7px) rotateX(2deg);border-color:#91dfff66}
.skill-title{display:flex;align-items:center;gap:13px;margin-bottom:18px}.logo{width:48px;height:48px;border-radius:15px;display:grid;place-items:center;background:linear-gradient(145deg,#ffffff19,#ffffff05);border:1px solid #ffffff20;font-weight:800;font-size:14px;box-shadow:inset 0 1px #ffffff18;flex:none}.logo svg{width:27px;height:27px}.skill-title h3{margin:0;font-size:17px}.skill-title small{color:var(--muted);font:10px 'DM Mono';letter-spacing:.12em;text-transform:uppercase}
.pills{display:flex;flex-wrap:wrap;gap:8px}.pill{font-size:11px;color:#dce5ff;padding:8px 11px;border-radius:11px;background:#ffffff08;border:1px solid #ffffff12;transition:.25s}.pill:hover{background:#68e1f51c;border-color:#68e1f566;transform:translateY(-3px)}
.marquee{overflow:hidden;border-block:1px solid var(--line);padding:17px 0;margin:42px 0 0;background:#ffffff04}.marquee-track{display:flex;width:max-content;gap:42px;animation:marquee 28s linear infinite}.marquee span{font:12px 'DM Mono';color:#aab9d8;letter-spacing:.12em;white-space:nowrap}.marquee b{color:var(--cyan);margin-right:10px}@keyframes marquee{to{transform:translateX(-50%)}}
.projects{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}.project{padding:26px;min-height:230px;position:relative;overflow:hidden;transition:.35s}.project:hover{transform:translateY(-8px);border-color:#a58cff77}.project .num{font:11px 'DM Mono';color:var(--cyan);letter-spacing:.15em}.project h3{font-size:21px;letter-spacing:-.04em;margin:16px 0 10px}.project p{color:var(--muted);font-size:13px;line-height:1.8;max-width:490px}.project .project-tags{display:flex;gap:7px;flex-wrap:wrap;margin-top:18px}.project-tags span{font:10px 'DM Mono';color:#c6caff;background:#a58cff12;border:1px solid #a58cff25;padding:6px 9px;border-radius:8px}

.impact-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:13px;margin-top:18px}
.impact-card{padding:22px;min-height:130px;display:flex;flex-direction:column;justify-content:space-between}
.impact-card strong{font-size:clamp(30px,4vw,43px);letter-spacing:-.07em;background:linear-gradient(100deg,var(--cyan),var(--violet));background-clip:text;-webkit-background-clip:text;color:transparent}
.impact-card span{font:11px 'DM Mono';line-height:1.6;color:var(--muted);text-transform:uppercase;letter-spacing:.07em}
.operations-card{margin-top:14px;padding:26px}
.operations-card h3{font-size:22px;letter-spacing:-.04em;margin:12px 0 16px}
.operations-card p{font-size:13px;color:var(--muted);line-height:1.85;margin:16px 0 0}
.workflow{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}.step{padding:20px}.step b{font:12px 'DM Mono';color:var(--cyan)}.step h3{font-size:14px;margin:14px 0 6px}.step p{font-size:11px;color:var(--muted);line-height:1.7;margin:0}
.contact{padding:38px;display:flex;align-items:center;justify-content:space-between;gap:30px}.contact h2{font-size:clamp(30px,4vw,46px);letter-spacing:-.06em;margin:8px 0}.contact p{color:var(--muted);font-size:13px}
footer{padding:30px 0 40px;color:#7985a5;font:10px 'DM Mono';letter-spacing:.12em;display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap}
.reveal{opacity:0;transform:translateY(35px);transition:opacity .8s ease,transform .8s cubic-bezier(.2,.7,.2,1)}.reveal.show{opacity:1;transform:none}
@media(max-width:850px){.impact-grid{grid-template-columns:repeat(2,1fr)}.hero-grid{grid-template-columns:1fr}.orbit-wrap{height:390px;max-width:550px;margin:auto;width:100%}.about-grid{grid-template-columns:1fr}.workflow{grid-template-columns:repeat(2,1fr)}}
@media(max-width:620px){.impact-grid{grid-template-columns:repeat(2,1fr)}.c5{left:-2%}.navlinks{display:none;position:absolute;top:75px;left:4.5%;right:4.5%;padding:20px;background:#11182e;border:1px solid var(--line);border-radius:18px;flex-direction:column}.navlinks.open{display:flex}.menu{display:block}.hero{padding-top:120px}.hero-grid{gap:0}.orbit-wrap{height:340px}.float-chip{font-size:9px;padding:8px}.c2{right:0}.section{padding:72px 0}.section-head{display:block}.skill-groups,.projects{grid-template-columns:1fr}.contact{display:block;padding:26px}.contact .btn{margin-top:15px}.meta{gap:12px}.workflow{gap:9px}.step{padding:15px}}
@media(prefers-reduced-motion:reduce){*,*:before,*:after{animation-duration:.01ms!important;animation-iteration-count:1!important;scroll-behavior:auto!important;transition-duration:.01ms!important}.reveal{opacity:1;transform:none}}
</style>
</head>
<body>
<div id="stars" aria-hidden="true"></div>
<header><div class="shell nav">
<a class="brand" href="#home">SURENDHAR<span>.</span></a>
<nav class="navlinks" id="navlinks"><a href="#about">ABOUT</a><a href="#skills">SKILLS</a><a href="#projects">PROJECTS</a><a href="#contact">CONTACT</a></nav>
<button class="menu" id="menu" aria-label="Toggle navigation">☰</button>
</div></header>
<main>
<section class="hero" id="home"><div class="shell hero-grid">
<div>
<div class="kicker">Portfolio / 2026 · India</div>
<h1><span class="name-gradient">Surendhar</span><br> M.</h1>
<div class="role">Citrix <b>Engineer</b> <span style="color:#8290b5">|</span> EUC & Infrastructure</div>
<p class="intro">Designing, supporting and evolving virtual workspace environments. Focused on Citrix Virtual Apps and Desktops, Citrix DaaS, NetScaler ADC and enterprise infrastructure operations.</p>
<div class="ctas"><a class="btn primary" href="#projects">Explore my work <span>↗</span></a><a class="btn secondary" href="#contact">Get in touch</a></div>
<div class="meta"><span>3.6 years experience</span><span>Citrix & EUC</span><span>Cloud foundations</span></div>
</div>
<div class="orbit-wrap" aria-label="Animated technology orbit graphic">
<div class="orbit"><div class="ring"></div><div class="ring two"></div><div class="ring three"></div>
<div class="core"><div><strong>SM</strong><small>CITRIX ENGINEER</small></div></div>
<div class="float-chip c1"><i>◈</i> CITRIX CVAD</div><div class="float-chip c2"><i>☁</i> AWS / AZURE</div><div class="float-chip c3"><i>⌘</i> NETSCALER ADC</div><div class="float-chip c4"><i>▣</i> F5 BIG-IP LTM</div><div class="float-chip c5"><i>⌁</i> LINUX</div>
</div></div>
</div></section>

<section class="section" id="about"><div class="shell">
<div class="section-head reveal"><div><div class="overline">01 / Profile</div><h2>Infrastructure.<br><span class="name-gradient">Without limits.</span></h2></div><p>A practical infrastructure engineer profile combining virtual desktop delivery, access technologies and foundational cloud knowledge.</p></div>
<div class="about-grid reveal"><div class="glass about-card"><div class="overline">Professional summary</div><p>Citrix VDI Engineer with 3.6 years of experience in enterprise EUC environments. Technical focus includes on-premises Citrix CVAD and Citrix DaaS, StoreFront, Delivery Controllers, VDA deployment and upgrades, FAS, Local Host Cache (LHC), NetScaler ADC and infrastructure health checks. Also familiar with AWS services, Azure virtual machines, Linux administration and Windows infrastructure fundamentals.</p><p style="margin-bottom:0">Interested in Citrix Administrator, Citrix VDI Engineer, EUC Engineer and infrastructure engineering opportunities.</p></div>
<div class="stat-grid"><div class="glass stat"><strong>3.6+</strong><span>Years in Citrix VDI</span></div><div class="glass stat"><strong>CVAD</strong><span>On-prem & DaaS</span></div><div class="glass stat"><strong>ADC</strong><span>NetScaler & Gateway</span></div><div class="glass stat"><strong>Cloud</strong><span>AWS & Azure basics</span></div></div></div>
<div class="impact-grid reveal">
<div class="glass impact-card"><strong>10+</strong><span>Customer environments supported</span></div>
<div class="glass impact-card"><strong>6,000</strong><span>Users supported across environments</span></div>
<div class="glass impact-card"><strong>P1</strong><span>Critical incident troubleshooting</span></div>
<div class="glass impact-card"><strong>P1</strong><span>Production-down incident handling</span></div>
</div>
<div class="glass operations-card reveal">
<div class="overline">Operational experience</div>
<h3>Production support & critical incident handling</h3>
<div class="pills"><span class="pill">Multiple P1 incidents</span><span class="pill">Production-down troubleshooting</span><span class="pill">Major incident coordination</span><span class="pill">Root-cause investigation</span><span class="pill">Cross-customer support</span><span class="pill">Service restoration</span><span class="pill">Citrix environment health checks</span></div>
<p>Supported multiple customer environments, handled high-priority incidents and worked on production-impacting issues to investigate faults, restore services and validate recovery.</p>
</div>
</div></section>

<section class="section" id="skills"><div class="shell">
<div class="section-head reveal"><div><div class="overline">02 / Technical stack</div><h2>Tools of the <span class="name-gradient">trade.</span></h2></div><p>Core Citrix expertise supported by networking, operating systems and cloud platform fundamentals.</p></div>
<div class="skill-groups">
<div class="glass skill-card reveal" style="--glow:#65dfff"><div class="skill-title"><div class="logo" style="color:#65dfff">CTX</div><div><h3>Citrix Technologies</h3><small>Primary expertise</small></div></div><div class="pills"><span class="pill">On-prem CVAD</span><span class="pill">Citrix DaaS</span><span class="pill">Delivery Controller</span><span class="pill">StoreFront</span><span class="pill">Windows VDA</span><span class="pill">Linux VDA</span><span class="pill">Linux VDA configuration</span><span class="pill">Linux VDA–FAS integration</span><span class="pill">FAS</span><span class="pill">Local Host Cache (LHC)</span><span class="pill">Citrix Cloud Connector</span><span class="pill">Citrix Director</span><span class="pill">Citrix Studio</span><span class="pill">Citrix UPM</span><span class="pill">Machine Catalogs</span><span class="pill">Delivery Groups</span><span class="pill">Deployment health checks</span><span class="pill">Troubleshooting</span></div></div>
<div class="glass skill-card reveal" style="--glow:#ff9b70"><div class="skill-title"><div class="logo" style="color:#ffae70">ADC</div><div><h3>NetScaler & F5</h3><small>Application delivery</small></div></div><div class="pills"><span class="pill">NetScaler implementation</span><span class="pill">NetScaler upgrades</span><span class="pill">Gateway configuration</span><span class="pill">Load Balancing</span><span class="pill">SSL certificates</span><span class="pill">Access troubleshooting</span><span class="pill">F5 BIG-IP LTM</span></div></div>
<div class="glass skill-card reveal" style="--glow:#ffb04f"><div class="skill-title"><div class="logo" style="color:#ffb04f">AWS</div><div><h3>Amazon Web Services</h3><small>Foundational knowledge</small></div></div><div class="pills"><span class="pill">EC2</span><span class="pill">ELB</span><span class="pill">ECS</span><span class="pill">EBS</span><span class="pill">EFS</span><span class="pill">CloudWatch</span><span class="pill">S3</span><span class="pill">IAM</span><span class="pill">VPC</span><span class="pill">Linux Administration</span></div></div>
<div class="glass skill-card reveal" style="--glow:#60aaff"><div class="skill-title"><div class="logo" style="color:#65aaff">AZ</div><div><h3>Microsoft Azure</h3><small>Foundational knowledge</small></div></div><div class="pills"><span class="pill">VM creation</span><span class="pill">Azure VM management</span><span class="pill">Network management</span><span class="pill">Storage management</span><span class="pill">Virtual Networks</span><span class="pill">Managed Disks</span></div></div>
<div class="glass skill-card reveal" style="--glow:#b6f18b"><div class="skill-title"><div class="logo" style="color:#b6f18b">LNX</div><div><h3>Linux Administration</h3><small>Dedicated Linux skill area</small></div></div><div class="pills"><span class="pill">Linux CLI</span><span class="pill">User & group basics</span><span class="pill">File permissions</span><span class="pill">Service management</span><span class="pill">Package management</span><span class="pill">Disk & filesystem checks</span><span class="pill">Process management</span><span class="pill">Log review</span><span class="pill">Network troubleshooting</span><span class="pill">Basic Linux troubleshooting</span></div></div>
<div class="glass skill-card reveal" style="--glow:#a58cff"><div class="skill-title"><div class="logo" style="color:#b49bff">WIN</div><div><h3>Windows Infrastructure</h3><small>Core infrastructure</small></div></div><div class="pills"><span class="pill">Active Directory</span><span class="pill">DNS</span><span class="pill">AD user & computer basics</span><span class="pill">DNS lookup / name resolution</span><span class="pill">Group Policy (GPO)</span><span class="pill">Windows Server</span><span class="pill">Networking</span><span class="pill">Storage management</span></div></div>
</div>
</div>
<div class="marquee" aria-label="Technology highlights"><div class="marquee-track">
<span><b>✦</b>CITRIX CVAD</span><span><b>✦</b>CITRIX DaaS</span><span><b>✦</b>FAS</span><span><b>✦</b>LOCAL HOST CACHE</span><span><b>✦</b>NETSCALER ADC</span><span><b>✦</b>F5 LTM</span><span><b>✦</b>AWS EC2</span><span><b>✦</b>LINUX</span><span><b>✦</b>AZURE</span><span><b>✦</b>ACTIVE DIRECTORY</span>
<span><b>✦</b>CITRIX CVAD</span><span><b>✦</b>CITRIX DaaS</span><span><b>✦</b>FAS</span><span><b>✦</b>LOCAL HOST CACHE</span><span><b>✦</b>NETSCALER ADC</span><span><b>✦</b>F5 LTM</span><span><b>✦</b>AWS EC2</span><span><b>✦</b>LINUX</span><span><b>✦</b>AZURE</span><span><b>✦</b>ACTIVE DIRECTORY</span>
</div></div>
</section>

<section class="section" id="projects"><div class="shell">
<div class="section-head reveal"><div><div class="overline">03 / Project portfolio</div><h2>Selected <span class="name-gradient">workstreams.</span></h2></div><p>Project capability areas presented as portfolio summaries. Tailor each description to match the exact work performed and approved disclosure.</p></div>
<div class="projects">
<article class="glass project reveal"><div class="num">ON-PREMISES CVAD</div><h3>Citrix CVAD Implementation</h3><p>End-to-end implementation workstream for an on-premises Citrix Virtual Apps and Desktops environment, from readiness checks through configuration and validation.</p><div class="project-tags"><span>Initial health checks</span><span>StoreFront installation & configuration</span><span>Delivery Controller installation & configuration</span><span>VDA installation & configuration</span><span>Profile configuration</span><span>Profile optimization</span><span>FAS configuration</span><span>Testing & validation</span></div></article>
<article class="glass project reveal"><div class="num">ON-PREMISES CVAD</div><h3>Citrix CVAD Upgrade</h3><p>Upgrade activities for Citrix components, including pre-upgrade assessment, compatibility and backup checks, component upgrade coordination, and post-upgrade verification.</p><div class="project-tags"><span>Pre-upgrade checks</span><span>Delivery Controller upgrade</span><span>StoreFront upgrade</span><span>VDA upgrade</span><span>Configuration review</span><span>Post-upgrade health checks</span></div></article>
<article class="glass project reveal"><div class="num">CITRIX DAAS</div><h3>Citrix DaaS Implementation</h3><p>Citrix DaaS resource-location onboarding and configuration, including Cloud Connector readiness, connectivity, VDA deployment and end-to-end service validation.</p><div class="project-tags"><span>Initial readiness checks</span><span>Cloud Connector installation</span><span>Cloud Connector configuration</span><span>Resource Location configuration</span><span>VDA installation & configuration</span><span>Registration checks</span><span>FAS / authentication validation</span></div></article>
<article class="glass project reveal"><div class="num">CITRIX DAAS</div><h3>Citrix DaaS Upgrade</h3><p>Maintenance and upgrade workstream for Citrix DaaS components and workloads, with a focus on compatibility, connector health, VDA versions and post-change validation.</p><div class="project-tags"><span>Pre-change checks</span><span>Cloud Connector health</span><span>VDA upgrade</span><span>Resource Location validation</span><span>Connectivity testing</span><span>Post-upgrade checks</span></div></article>
<article class="glass project reveal"><div class="num">NETSCALER ADC</div><h3>NetScaler Implementation & Gateway</h3><p>NetScaler ADC setup and access configuration to support secure Citrix connectivity, application delivery and load-balanced services.</p><div class="project-tags"><span>ADC initial checks</span><span>NetScaler VM creation</span><span>Gateway configuration</span><span>Load Balancing configuration</span><span>Virtual Server setup</span><span>SSL certificate basics</span><span>Connectivity troubleshooting</span></div></article>
<article class="glass project reveal"><div class="num">NETSCALER ADC</div><h3>NetScaler Upgrade</h3><p>NetScaler upgrade workstream covering readiness and configuration checks, upgrade support, service verification and Gateway / load-balancing validation after changes.</p><div class="project-tags"><span>Pre-upgrade checks</span><span>Configuration backup</span><span>Upgrade execution support</span><span>Gateway validation</span><span>LB validation</span><span>Post-upgrade troubleshooting</span></div></article>
<article class="glass project reveal"><div class="num">LINUX VDA</div><h3>Linux VDA Installation & Configuration</h3><p>Linux-based VDA deployment and integration tasks, including operating-system preparation, Linux VDA installation, configuration, registration validation and FAS integration checks.</p><div class="project-tags"><span>Linux OS readiness</span><span>Linux VDA installation</span><span>Linux VDA configuration</span><span>FAS integration</span><span>VDA registration checks</span><span>Session validation</span></div></article>
<article class="glass project reveal"><div class="num">LINUX OPERATIONS</div><h3>Basic Linux Administration & Troubleshooting</h3><p>Basic Linux administration and troubleshooting tasks for VDI and infrastructure environments, including service, disk, permission, log and network checks.</p><div class="project-tags"><span>CLI commands</span><span>Service status</span><span>Logs review</span><span>Disk & filesystem checks</span><span>Permissions</span><span>Network troubleshooting</span></div></article>
<article class="glass project reveal"><div class="num">WINDOWS INFRASTRUCTURE</div><h3>Active Directory & DNS</h3><p>Windows infrastructure support covering directory services and name-resolution fundamentals used by enterprise VDI environments.</p><div class="project-tags"><span>Active Directory</span><span>User & computer basics</span><span>DNS records & lookup</span><span>Name resolution checks</span><span>Group Policy basics</span><span>Connectivity troubleshooting</span></div></article>
<article class="glass project reveal"><div class="num">PERSONAL LAB</div><h3>My Simulation Project</h3><p>My own simulation project, created as a practical website experiment. The HTML file and project screenshots can be added here to showcase the work.</p><div class="project-tags"><span>Simulation project</span><span>Personal lab</span><span>HTML showcase to be added</span><span>Showcase page to be added</span></div></article>
</div>
</div></section>

<section class="section"><div class="shell">
<div class="section-head reveal"><div><div class="overline">04 / Delivery approach</div><h2>From build to <span class="name-gradient">steady state.</span></h2></div></div>
<div class="workflow reveal"><div class="glass step"><b>01 / PLAN</b><h3>Design & readiness</h3><p>Requirements, compatibility and infrastructure checks.</p></div><div class="glass step"><b>02 / BUILD</b><h3>Deploy & configure</h3><p>Core components, machines, access and policies.</p></div><div class="glass step"><b>03 / VALIDATE</b><h3>Health checks</h3><p>Registration, connectivity, authentication and access testing.</p></div><div class="glass step"><b>04 / SUPPORT</b><h3>Operate & improve</h3><p>Monitoring, troubleshooting, upgrades and documentation.</p></div></div>
</div></section>

<section class="section" id="contact"><div class="shell">
<div class="glass contact reveal"><div><div class="overline">05 / Contact</div><h2>Let's build better<br><span class="name-gradient">workspaces.</span></h2><p>Open to Citrix, EUC and infrastructure engineering opportunities.</p><p style="font-family:'DM Mono';font-size:11px">EMAIL · YOUR_EMAIL@example.com &nbsp; / &nbsp; INDIA</p></div><a class="btn primary" href="mailto:YOUR_EMAIL@example.com">Connect with me ↗</a></div>
<footer><span>© 2026 SURENDHAR M · CITRIX ENGINEER</span><span>BUILT FOR THE NEXT CHAPTER ✦</span></footer>
</div></section>
</main>
<script>
const stars=document.getElementById('stars');
for(let i=0;i<48;i++){const s=document.createElement('i');s.className='star';s.style.left=Math.random()*100+'%';s.style.top=Math.random()*100+'%';s.style.animationDelay=(-Math.random()*9)+'s';s.style.animationDuration=(6+Math.random()*8)+'s';s.style.opacity=.25+Math.random()*.65;stars.appendChild(s)}
const observer=new IntersectionObserver(entries=>entries.forEach(e=>{if(e.isIntersecting){e.target.classList.add('show');observer.unobserve(e.target)}}),{threshold:.12});
document.querySelectorAll('.reveal').forEach(el=>observer.observe(el));
const menu=document.getElementById('menu'),nav=document.getElementById('navlinks');
menu.addEventListener('click',()=>nav.classList.toggle('open'));
nav.querySelectorAll('a').forEach(a=>a.addEventListener('click',()=>nav.classList.remove('open')));
</script>
</body>
</html>
