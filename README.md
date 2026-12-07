<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Phulu’s Logistics (Pty) Ltd | Trucking & Freight</title>
<style>
:root{--bg:#f6f7f9;--surface:#fff;--text:#1b2430;--muted:#5c6776;--brand:#e8590c;--brand-d:#c24a08;--dark:#14202e;--line:#e2e6ec;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0e141c;--surface:#17202b;--text:#eef1f5;--muted:#9aa6b6;--line:#26323f;--dark:#0a1017;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0e141c;--surface:#17202b;--text:#eef1f5;--muted:#9aa6b6;--line:#26323f;--dark:#0a1017;color-scheme:dark}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth;scroll-padding-top:80px}
body{background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif;line-height:1.6}
h1,h2,h3{line-height:1.2}
.wrap{max-width:1100px;margin:auto;padding:0 20px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:var(--dark);color:#fff}
nav{display:flex;align-items:center;justify-content:space-between;height:64px}
.logo{font-weight:800;font-size:1.2rem;color:#fff;text-decoration:none}
.logo span{color:var(--brand)}
.links{display:flex;gap:6px;list-style:none;padding:0}
.links a{color:#dbe2ea;text-decoration:none;padding:8px 12px;border-radius:6px;font-size:.95rem}
.links a:hover,.links a.active{background:var(--brand);color:#fff}
.burger{display:none;background:none;border:0;color:#fff;font-size:1.7rem;cursor:pointer}
.hero{background:linear-gradient(135deg,rgba(20,32,46,.92),rgba(20,32,46,.7)),repeating-linear-gradient(45deg,#1d2d40 0 20px,#223449 20px 40px);color:#fff;padding:110px 0 100px}
.hero h1{font-size:clamp(2rem,5vw,3.4rem);max-width:700px}
.hero h1 em{color:var(--brand);font-style:normal}
.hero p{max-width:560px;margin:18px 0 28px;color:#cfd8e3;font-size:1.1rem}
.btn{display:inline-block;background:var(--brand);color:#fff;padding:13px 26px;border-radius:8px;text-decoration:none;font-weight:600;border:0;cursor:pointer;font-size:1rem}
.btn:hover{background:var(--brand-d)}
.btn.ghost{background:transparent;border:2px solid #fff;margin-left:10px}
.btn.ghost:hover{background:#fff;color:var(--dark)}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:16px;margin-top:-45px;position:relative}
.stat{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:22px;text-align:center;box-shadow:0 6px 20px rgba(0,0,0,.08)}
.stat b{display:block;font-size:2rem;color:var(--brand)}
.stat span{color:var(--muted);font-size:.9rem}
section{padding:80px 0}
.title{text-align:center;margin-bottom:44px}
.title h2{font-size:2rem}
.title h2::after{content:"";display:block;width:60px;height:4px;background:var(--brand);margin:12px auto 0;border-radius:2px}
.title p{color:var(--muted);margin-top:10px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}
.about-img{min-height:300px;border-radius:14px;background:linear-gradient(135deg,var(--brand),#f59f00);display:grid;place-items:center;font-size:6rem}
.checks{list-style:none;padding:0;margin-top:16px}
.checks li{padding-left:28px;position:relative;margin:8px 0}
.checks li::before{content:"✔";position:absolute;left:0;color:var(--brand)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:22px}
.card{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:28px;transition:.25s}
.card:hover{transform:translateY(-6px);box-shadow:0 12px 28px rgba(0,0,0,.12);border-color:var(--brand)}
.card .ic{font-size:2.2rem}
.card h3{margin:10px 0 8px}
.card p{color:var(--muted);font-size:.95rem}
.alt{background:var(--surface)}
.loc-box{background:var(--bg);border:1px solid var(--line);border-radius:14px;padding:30px}
.loc-box h3{margin-bottom:10px}
.loc-box p{margin:8px 0}
.map{min-height:300px;border-radius:14px;background:linear-gradient(rgba(20,32,46,.55),rgba(20,32,46,.55)),repeating-linear-gradient(0deg,#2d4157 0 1px,transparent 1px 40px),repeating-linear-gradient(90deg,#2d4157 0 1px,#1d2d40 1px 40px);display:grid;place-items:center;text-align:center;color:#fff;padding:20px}
.pin{font-size:3rem}
form{display:grid;gap:14px}
label{font-weight:600;font-size:.9rem}
input,select,textarea{width:100%;padding:12px;border:1px solid var(--line);border-radius:8px;background:var(--surface);color:var(--text);font:inherit;margin-top:4px}
input:focus,select:focus,textarea:focus{outline:2px solid var(--brand);border-color:transparent}
.err{color:#d6336c;font-size:.8rem;min-height:1em;display:block}
#ok{display:none;background:#2b8a3e;color:#fff;padding:14px;border-radius:8px}
.info p{margin:14px 0}
footer{background:var(--dark);color:#aab5c3;text-align:center;padding:26px 0;font-size:.9rem}
.reveal{opacity:0;transform:translateY(24px);transition:.7s}
.reveal.show{opacity:1;transform:none}
@media(max-width:760px){
.burger{display:block}
.links{display:none;position:absolute;top:64px;left:0;right:0;background:var(--dark);flex-direction:column;padding:10px 20px 20px}
.links.open{display:flex}
.two{grid-template-columns:1fr}
.btn.ghost{margin:12px 0 0}
section{padding:60px 0}
}
</style>
</head>
<body>

<header>
<div class="wrap"><nav>
<a class="logo" href="#home">🚚 Phulu’s <span>Logistics</span></a>
<button class="burger" id="burger" aria-label="Toggle menu">☰</button>
<ul class="links" id="links">
<li><a href="#home">Home</a></li>
<li><a href="#about">About Us</a></li>
<li><a href="#services">Services</a></li>
<li><a href="#location">Where We Are</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav></div>
</header>

<main>
<section class="hero" id="home" style="padding-top:110px">
<div class="wrap">
<h1>Moving your cargo <em>safely</em> across South Africa</h1>
<p>Phulu’s Logistics (Pty) Ltd delivers reliable, on-time road freight for businesses of every size.</p>
<a class="btn" href="#contact">Get a Free Quote</a>
<a class="btn ghost" href="#services">Our Services</a>
</div>
</section>

<div class="wrap stats reveal">
<div class="stat"><b data-count="150">0</b><span>Deliveries a month</span></div>
<div class="stat"><b data-count="25">0</b><span>Trucks in our fleet</span></div>
<div class="stat"><b data-count="98">0</b><span>% On-time delivery</span></div>
<div class="stat"><b data-count="24">0</b><span>/7 Support</span></div>
</div>

<section id="about">
<div class="wrap two">
<div class="about-img reveal">🚛</div>
<div class="reveal">
<h2>About Us</h2>
<p style="margin-top:12px;color:var(--muted)">Phulu’s Logistics (Pty) Ltd is a proudly South African trucking company built on trust, hard work and dependable service. We move goods for our clients with care, from the first pick-up to the final drop-off.</p>
<p style="margin-top:12px;color:var(--muted)">Our experienced drivers and well-maintained trucks keep your freight safe, on schedule and fully tracked.</p>
<ul class="checks">
<li>Experienced, professional drivers</li>
<li>Well-maintained, tracked vehicles</li>
<li>Transparent pricing, no hidden fees</li>
<li>Goods-in-transit insurance available</li>
</ul>
</div>
</div>
</section>

<section class="alt" id="services">
<div class="wrap">
<div class="title reveal"><h2>Our Services</h2><p>Freight solutions tailored to your business</p></div>
<div class="grid">
<div class="card reveal"><div class="ic">📦</div><h3>Full Load Transport</h3><p>Dedicated trucks for large consignments, direct from origin to destination.</p></div>
<div class="card reveal"><div class="ic">🧱</div><h3>Part Load (LTL)</h3><p>Share truck space and pay only for what you ship.</p></div>
<div class="card reveal"><div class="ic">🌍</div><h3>Cross-Border Freight</h3><p>Reliable transport to neighbouring SADC countries with customs support.</p></div>
<div class="card reveal"><div class="ic">❄️</div><h3>Specialised Cargo</h3><p>Bulk, abnormal and time-sensitive loads handled with care.</p></div>
<div class="card reveal"><div class="ic">🏭</div><h3>Warehousing</h3><p>Secure storage and distribution to keep your supply chain moving.</p></div>
<div class="card reveal"><div class="ic">📍</div><h3>Load Tracking</h3><p>Know where your goods are at every stage of the journey.</p></div>
</div>
</div>
</section>

<section id="location">
<div class="wrap">
<div class="title reveal"><h2>Where We Are</h2><p>Come and visit our depot</p></div>
<div class="two">
<div class="loc-box reveal">
<h3>📍 Head Office &amp; Depot</h3>
<p><b>Address:</b> 694 Main Road, Industrial Area, Gauteng, South Africa</p>
<p><b>Hours:</b> Mon–Fri 06:00–18:00, Sat 07:00–13:00</p>
<p><b>Phone:</b> 0602165861 | 0663922273</p>
<p><b>Email:</b> phulumunyai@gmail.com | mutshidziherold0015@gmail.com </b>
<a class="btn" id="mapBtn" target="_blank" rel="noopener" href="#" style="margin-top:12px">Open in Google Maps</a>
</div>
<div class="map reveal"><div><div class="pin">📍</div><h3>Phulu’s Logistics</h3><p>Gauteng, South Africa</p></div></div>
</div>
</div>
</section>

<section class="alt" id="contact">
<div class="wrap">
<div class="title reveal"><h2>Contact Us</h2><p>Request a quote or ask us anything</p></div>
<div class="two" style="align-items:start">
<div class="info reveal">
<h3>Let’s get your freight moving</h3>
<p>📞0602165861 | 0663922273</p>
<p>✉️ phulumunyai@gmail.com | mutshidziherold0015@gmail.com</p>
<p>🕒 Mon–Fri 06:00–18:00</p>
<p>📍 694 Main Road, Industrial Area, Gauteng</p>
</div>
<form id="form" class="reveal" novalidate>
<div><label for="name">Full name</label><input id="name" required><span class="err"></span></div>
<div><label for="email">Email</label><input id="email" type="email" required><span class="err"></span></div>
<div><label for="phone">Phone</label><input id="phone" type="tel"><span class="err"></span></div>
<div><label for="svc">Service needed</label>
<select id="svc"><option>Full Load Transport</option><option>Part Load (LTL)</option><option>Cross-Border Freight</option><option>Specialised Cargo</option><option>Warehousing</option></select></div>
<div><label for="msg">Message</label><textarea id="msg" rows="4" required></textarea><span class="err"></span></div>
<button class="btn" type="submit">Send Message</button>
<div id="ok">✅ Thank you! We’ll get back to you shortly.</div>
</form>
</div>
</div>
</section>
</main>

<footer>© <span id="yr"></span> Phulu’s Logistics (Pty) Ltd. All rights reserved.</footer>

<script>
// Mobile menu
const links=document.getElementById('links');
document.getElementById('burger').onclick=()=>links.classList.toggle('open');
links.querySelectorAll('a').forEach(a=>a.onclick=()=>links.classList.remove('open'));

// Footer year & map link
document.getElementById('yr').textContent=new Date().getFullYear();
document.getElementById('mapBtn').href='https://www.google.com/maps/search/?api=1&query='+encodeURIComponent('123 Main Road, Industrial Area, Gauteng, South Africa');

// Active nav link on scroll
const secs=[...document.querySelectorAll('main section')];
addEventListener('scroll',()=>{
  const y=scrollY+120;let cur=secs[0].id;
  secs.forEach(s=>{if(s.offsetTop<=y)cur=s.id});
  links.querySelectorAll('a').forEach(a=>a.classList.toggle('active',a.getAttribute('href')==='#'+cur));
});

// Reveal on scroll + counters
function count(el){
  const t=+el.dataset.count;let n=0;
  const step=Math.max(1,Math.ceil(t/50));
  const id=setInterval(()=>{n=Math.min(t,n+step);el.textContent=n;if(n>=t)clearInterval(id)},30);
}
const io=new IntersectionObserver(es=>es.forEach(e=>{
  if(e.isIntersecting){
    e.target.classList.add('show');
    e.target.querySelectorAll('[data-count]').forEach(count);
    io.unobserve(e.target);
  }
}),{threshold:.15});
document.querySelectorAll('.reveal').forEach(el=>io.observe(el));

// Contact form validation
document.getElementById('form').addEventListener('submit',e=>{
  e.preventDefault();
  let valid=true;
  const check=(id,ok,msg)=>{
    const f=document.getElementById(id);
    f.parentElement.querySelector('.err').textContent=ok?'':msg;
    if(!ok)valid=false;
  };
  check('name',name.value.trim().length>1,'Please enter your name.');
  check('email',/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value),'Enter a valid email.');
  check('phone',phone.value===''||/^[+\d\s()-]{7,}$/.test(phone.value),'Enter a valid phone number.');
  check('msg',msg.value.trim().length>4,'Please write a short message.');
  if(valid){
    document.getElementById('ok').style.display='block';
    e.target.reset();
    setTimeout(()=>document.getElementById('ok').style.display='none',6000);
  }
});
</script>
</body>
</html>
