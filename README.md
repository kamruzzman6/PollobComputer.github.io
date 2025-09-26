<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Photocopy & Application Services — Portfolio</title>
  <meta name="description" content="Professional photocopy, print, scan, and guided application services. Portfolio, services, work samples, testimonials, and contact." />
  <style>
    :root{
      --bg:#0b0f14;
      --panel:rgba(255,255,255,0.06);
      --panel-2:rgba(255,255,255,0.1);
      --ink:#e6eef7;
      --muted:#9fb0c3;
      --brand:#64f4ac;
      --brand-2:#57b8ff;
      --accent:#ffd166;
      --danger:#ff6b6b;
      --radius:16px;
      --shadow: 0 20px 50px rgba(0,0,0,0.35);
    }
    *{box-sizing:border-box}
    html{scroll-behavior:smooth} /* smooth section jumps */
    body{
      margin:0; color:var(--ink); background:
        radial-gradient(1200px 800px at 0% 0%, #0a1220 10%, transparent 55%),
        radial-gradient(1200px 800px at 100% 100%, #0a1a18 10%, transparent 55%),
        linear-gradient(120deg,#0b0f14,#0f131b);
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Inter, "Helvetica Neue", Arial, "Noto Sans", sans-serif;
    }
    a{color:inherit; text-decoration:none}
    .wrap{max-width:1100px; margin:0 auto; padding:0 18px}
    /* Navbar */
    .nav{
      position:sticky; top:0; z-index:20;
      backdrop-filter: blur(10px);
      background: linear-gradient(0deg, rgba(255,255,255,0.03), rgba(255,255,255,0.08));
      border-bottom:1px solid rgba(255,255,255,0.1);
    }
    .nav .row{display:flex; align-items:center; justify-content:space-between; gap:16px; padding:14px 0}
    .brand{
      display:flex; align-items:center; gap:12px;
    }
    .logo{
      width:40px; height:40px; border-radius:12px;
      background: radial-gradient(100% 100% at 35% 30%, var(--brand) 0%, #27e2a1 35%, #1a9fff 100%);
      box-shadow: 0 6px 18px rgba(39,226,161,0.35), inset 0 0 18px rgba(255,255,255,0.25);
    }
    .brand .title{font-weight:800; letter-spacing:0.2px}
    .menu{display:flex; gap:10px; flex-wrap:wrap}
    .menu a{
      padding:8px 12px; border-radius:10px; border:1px solid transparent;
      background: linear-gradient(180deg, rgba(255,255,255,0.08), rgba(255,255,255,0.03));
      transition:.2s ease;
      font-weight:600; color:var(--ink)
    }
    .menu a.active{box-shadow: 0 0 0 3px rgba(100,244,172,0.25); border-color: rgba(100,244,172,0.4)}
    /* Hero */
    .hero{
      padding:64px 0 24px; position:relative; overflow:hidden;
    }
    .hero .grid{display:grid; gap:22px}
    @media(min-width:960px){.hero .grid{grid-template-columns: 1.2fr 1fr}}
    .badge{display:inline-flex; align-items:center; gap:8px; padding:6px 10px; border-radius:999px; font-size:12px; color:#071018; background:linear-gradient(180deg,#9afaa3,#5bdc76); border:1px solid rgba(0,0,0,0.08)}
    .headline{font-size:clamp(28px,4vw,44px); font-weight:900; line-height:1.1; margin:10px 0 8px}
    .muted{color:var(--muted)}
    .panel{
      background: var(--panel);
      border:1px solid rgba(255,255,255,0.1);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
    }
    .p16{padding:16px}
    .p24{padding:24px}
    .btn{
      appearance:none; border:none; cursor:pointer; border-radius:12px; font-weight:700; padding:12px 16px;
      background: linear-gradient(180deg, #9afaa3, #5bdc76); color:#071018; border:1px solid rgba(0,0,0,0.1); transition:.15s ease;
    }
    .btn:hover{transform:translateY(-1px)}
    .btn.alt{background: linear-gradient(180deg,#9fd8ff,#57b8ff)}
    .btn.ghost{background: transparent; color:var(--ink); border:1px solid rgba(255,255,255,0.2)}
    .cta{display:flex; gap:10px; flex-wrap:wrap}
    /* Sections */
    section{scroll-margin-top:90px; padding:40px 0}
    .sec-head{display:flex; align-items:flex-end; justify-content:space-between; gap:12px; margin-bottom:16px}
    .sec-title{font-weight:800; font-size:22px}
    .grid{display:grid; gap:16px}
    @media(min-width:860px){.grid-3{grid-template-columns: repeat(3,1fr)}}
    @media(min-width:860px){.grid-2{grid-template-columns: repeat(2,1fr)}}
    .card{background: var(--panel); border:1px solid rgba(255,255,255,0.1); border-radius:16px; padding:16px; box-shadow: var(--shadow)}
    .card .icon{width:40px; height:40px; border-radius:10px; display:grid; place-items:center; background: linear-gradient(180deg, rgba(100,244,172,0.2), rgba(100,244,172,0.06)); border:1px solid rgba(100,244,172,0.35)}
    .price{font-weight:800; color:#9afaa3}
    .gallery{display:grid; grid-template-columns: repeat(2,1fr); gap:12px}
    @media(min-width:680px){.gallery{grid-template-columns: repeat(3,1fr)}}
    .shot{
      aspect-ratio: 4/3; border-radius:14px; border:1px solid rgba(255,255,255,0.12); overflow:hidden;
      background:
        radial-gradient(120% 120% at 80% 0%, rgba(100,244,172,0.2), transparent 55%),
        radial-gradient(120% 120% at 20% 100%, rgba(87,184,255,0.2), transparent 55%),
        linear-gradient(180deg, rgba(255,255,255,0.06), rgba(255,255,255,0.02));
    }
    .testi{display:flex; gap:12px; align-items:flex-start}
    .bubble{
      background: rgba(255,255,255,0.06); border:1px solid rgba(255,255,255,0.12); padding:12px 14px; border-radius:12px
    }
    .faq dt{font-weight:700; margin-top:8px}
    .faq dd{margin:4px 0 12px 0; color:var(--muted)}
    .contact-form .field{display:flex; flex-direction:column; gap:6px; margin-bottom:12px}
    .contact-form input, .contact-form select, .contact-form textarea{
      width:100%; padding:12px; border-radius:10px; border:1px solid rgba(255,255,255,0.15);
      background: rgba(255,255,255,0.04); color:var(--ink); outline:none; transition:.15s ease;
    }
    .contact-form input:focus, .contact-form select:focus, .contact-form textarea:focus{box-shadow: 0 0 0 3px rgba(100,244,172,0.25); border-color: rgba(100,244,172,0.45)}
    .foot{padding:24px 0 40px; color:var(--muted); text-align:center}
    /* Reveal animations */
    .reveal{opacity:0; transform: translateY(14px); transition: opacity .6s ease, transform .6s ease}
    .reveal.in{opacity:1; transform:none}
    /* Theme toggle */
    .toggle{display:inline-flex; align-items:center; gap:8px; padding:8px 10px; border:1px solid rgba(255,255,255,0.15); border-radius:10px; background: rgba(255,255,255,0.05); cursor:pointer}
  </style>
</head>
<body>

  <!-- Nav -->
  <nav class="nav">
    <div class="wrap row">
      <div class="brand">
        <div class="logo" aria-hidden="true"></div>
        <div>
          <div class="title" id="shopName">Copy & Care Studio</div>
          <div class="muted" id="tagline">Photocopy • Print • Scan • Application help</div>
        </div>
      </div>
      <div class="menu" id="menu">
        <a href="#home" class="active">Home</a>
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#work">Work</a>
        <a href="#testimonials">Testimonials</a>
        <a href="#contact">Contact</a>
        <button class="toggle" id="themeToggle" title="Toggle theme">Theme</button>
      </div>
    </div>
  </nav>

  <!-- Hero -->
  <header id="home" class="hero">
    <div class="wrap grid">
      <div class="panel p24 reveal">
        <span class="badge">Fast • Neat • Affordable</span>
        <h1 class="headline">High‑quality copies and guided applications that make paperwork effortless</h1>
        <p class="muted">B/W and color photocopy, crisp prints, quick scans, and hands‑on help for university, college, and job portals—presented here as a clean portfolio for an instant overview.</p>
        <div class="cta" style="margin-top:14px">
          <a id="ctaWhatsApp" class="btn">WhatsApp</a>
          <a id="ctaCall" class="btn alt">Call</a>
          <a id="ctaEmail" class="btn ghost">Email</a>
        </div>
        <div class="muted" style="margin-top:10px; font-size:12px">Open hours: <span id="hours">Sat–Thu 9:00–21:00</span> • <span id="address">Mirpur, Dhaka</span></div>
      </div>
      <div class="reveal">
        <div class="panel p16">
          <div class="card" style="margin-bottom:12px">
            <div class="icon" aria-hidden="true">📄</div>
            <div style="font-weight:700; margin-top:8px">Copy & Print</div>
            <div class="muted">Sharp B/W and vibrant color on premium paper, A4–A3.</div>
          </div>
          <div class="card" style="margin-bottom:12px">
            <div class="icon" aria-hidden="true">🖨️</div>
            <div style="font-weight:700; margin-top:8px">Scan & Email</div>
            <div class="muted">Multi‑page PDFs, crop/rotate, and quick share options.</div>
          </div>
          <div class="card">
            <div class="icon" aria-hidden="true">🧭</div>
            <div style="font-weight:700; margin-top:8px">Application Help</div>
            <div class="muted">Account setup and guided form filling for portals.</div>
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- About -->
  <section id="about">
    <div class="wrap">
      <div class="sec-head">
        <div class="sec-title">About</div>
      </div>
      <div class="grid grid-2">
        <article class="card reveal">
          <h3 style="margin:0 0 6px 0">Reliable counter partner</h3>
          <p class="muted" style="margin:0">From urgent copies to complex online applications, services are tuned for accuracy, speed, and clear communication.</p>
        </article>
        <article class="card reveal">
          <h3 style="margin:0 0 6px 0">Tools and workflow</h3>
          <p class="muted" style="margin:0">Color‑calibrated printing, document cleanup for scans, and a step‑by‑step portal checklist keep jobs consistent.</p>
        </article>
      </div>
    </div>
  </section>

  <!-- Services -->
  <section id="services">
    <div class="wrap">
      <div class="sec-head">
        <div class="sec-title">Services & Pricing</div>
        <div class="muted" style="font-size:12px">Samples • Custom jobs welcome</div>
      </div>
      <div class="grid grid-3">
        <div class="card reveal">
          <div class="icon">🖨️</div>
          <h4 style="margin:10px 0 4px 0">Photocopy (B/W)</h4>
          <div class="muted">A4 plain, crisp mono copies for study or office.</div>
          <div class="price" style="margin-top:8px">৳ 2.5 / page</div>
        </div>
        <div class="card reveal">
          <div class="icon">🖨️</div>
          <h4 style="margin:10px 0 4px 0">Photocopy (Color)</h4>
          <div class="muted">Vivid color copies on quality stock, A4/A3.</div>
          <div class="price" style="margin-top:8px">৳ 12 / page</div>
        </div>
        <div class="card reveal">
          <div class="icon">📠</div>
          <h4 style="margin:10px 0 4px 0">Scanning</h4>
          <div class="muted">Clean PDFs, auto‑contrast, multi‑page merge.</div>
          <div class="price" style="margin-top:8px">৳ 8 / page</div>
        </div>
        <div class="card reveal">
          <div class="icon">🧷</div>
          <h4 style="margin:10px 0 4px 0">Binding</h4>
          <div class="muted">Staple or spiral options for notes and reports.</div>
          <div class="price" style="margin-top:8px">৳ 5–40</div>
        </div>
        <div class="card reveal">
          <div class="icon">🧭</div>
          <h4 style="margin:10px 0 4px 0">Application Help</h4>
          <div class="muted">Email creation, document prep, and portal submission.</div>
          <div class="price" style="margin-top:8px">৳ 150–500 / job</div>
        </div>
        <div class="card reveal">
          <div class="icon">🧾</div>
          <h4 style="margin:10px 0 4px 0">Resume Print</h4>
          <div class="muted">Neat layout checks and premium paper options.</div>
          <div class="price" style="margin-top:8px">৳ 20–40 / page</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Work -->
  <section id="work">
    <div class="wrap">
      <div class="sec-head">
        <div class="sec-title">Work Samples</div>
        <div class="muted" style="font-size:12px">Representative visuals</div>
      </div>
      <div class="gallery">
        <div class="shot reveal" title="Color copy sample"></div>
        <div class="shot reveal" title="Scan cleanup sample"></div>
        <div class="shot reveal" title="Application form summary"></div>
        <div class="shot reveal" title="Binding set"></div>
        <div class="shot reveal" title="Resume print"></div>
        <div class="shot reveal" title="Bulk copy job"></div>
      </div>
    </div>
  </section>

  <!-- Testimonials -->
  <section id="testimonials">
    <div class="wrap">
      <div class="sec-head">
        <div class="sec-title">Testimonials</div>
        <div class="muted" style="font-size:12px">What customers say</div>
      </div>
      <div class="grid grid-2">
        <div class="card reveal testi">
          <div class="icon">⭐</div>
          <div>
            <div class="bubble">Quick copy and scan—saved time before class.</div>
            <div class="muted" style="margin-top:6px; font-size:12px">Student • BSc</div>
          </div>
        </div>
        <div class="card reveal testi">
          <div class="icon">⭐</div>
          <div>
            <div class="bubble">Helped open accounts and submit college form correctly.</div>
            <div class="muted" style="margin-top:6px; font-size:12px">Guardian</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact">
    <div class="wrap">
      <div class="sec-head">
        <div class="sec-title">Contact</div>
        <div class="muted" style="font-size:12px">WhatsApp • Call • Email</div>
      </div>
      <div class="grid grid-2">
        <div class="card p16 reveal">
          <div style="font-weight:700; margin-bottom:8px">Quick actions</div>
          <div class="cta" style="margin-bottom:12px">
            <a id="waQuick" class="btn">WhatsApp now</a>
            <a id="callQuick" class="btn alt">Call</a>
            <a id="mailQuick" class="btn ghost">Email</a>
          </div>
          <address style="font-style:normal" class="muted">
            <div id="addressBlock">Mirpur, Dhaka</div>
            <div><span id="phoneBlock">+8801XXXXXXXXX</span> • <span id="emailBlock">hello@example.com</span></div>
            <div>Hours: <span id="hoursBlock">Sat–Thu 9:00–21:00</span></div>
          </address>
          <div class="muted" style="font-size:12px; margin-top:8px">Response time: typically within minutes during open hours</div>
        </div>
        <form class="card p16 contact-form reveal" id="contactForm" novalidate>
          <div class="field">
            <label for="name">Name</label>
            <input id="name" placeholder="Full name" required />
          </div>
          <div class="field">
            <label for="phone">Phone</label>
            <input id="phone" type="tel" inputmode="tel" placeholder="+8801XXXXXXXXX" />
          </div>
          <div class="field">
            <label for="email">Email</label>
            <input id="email" type="email" placeholder="name@example.com" />
          </div>
          <div class="field">
            <label for="service">Service</label>
            <select id="service">
              <option>Photocopy</option>
              <option>Printing</option>
              <option>Scanning</option>
              <option>Application Help</option>
              <option>Resume Print</option>
            </select>
          </div>
          <div class="field">
            <label for="msg">Message</label>
            <textarea id="msg" placeholder="What’s needed?"></textarea>
          </div>
          <div class="cta">
            <button class="btn" type="submit">Send via WhatsApp</button>
            <button class="btn ghost" type="button" id="sendEmail">Send Email</button>
          </div>
          <div class="muted" style="font-size:12px; margin-top:8px">No server required—opens WhatsApp or the default email app with a pre‑filled message</div>
        </form>
      </div>

      <dl class="faq wrap" style="margin-top:20px">
        <dt class="reveal">What to bring for applications?</dt>
        <dd class="reveal">Bring NID/passport, academic certificates, a photo, and an active phone/email for account verification.</dd>
        <dt class="reveal">Are custom sizes supported?</dt>
        <dd class="reveal">Yes—ask for photo sizes, A3, or bulk sets; pricing depends on paper and quantity.</dd>
      </dl>
    </div>
  </section>

  <footer class="foot">
    <div class="wrap">© <span id="year"></span> <span id="shopNameFoot">Copy & Care Studio</span> • Portfolio</div>
  </footer>

  <script>
    // --- CONFIG: customize these values ---
    const CONFIG = {
      shopName: "Copy & Care Studio",
      tagline: "Photocopy • Print • Scan • Application help",
      phone: "+8801XXXXXXXXX",          // display format
      telHref: "+8801XXXXXXXXX",        // tel: number (can keep +)
      whatsappNumber: "8801XXXXXXXXX",  // wa.me format: country code + number, no plus or spaces
      email: "hello@example.com",
      hours: "Sat–Thu 9:00–21:00",
      address: "Mirpur, Dhaka"
    };

    // --- Apply config to DOM ---
    function applyConfig(){
      const $ = (s)=>document.querySelector(s);
      $("#shopName").textContent = CONFIG.shopName;
      $("#shopNameFoot").textContent = CONFIG.shopName;
      $("#tagline").textContent = CONFIG.tagline;
      $("#hours").textContent = CONFIG.hours;
      $("#hoursBlock").textContent = CONFIG.hours;
      $("#address").textContent = CONFIG.address;
      $("#addressBlock").textContent = CONFIG.address;
      $("#phoneBlock").textContent = CONFIG.phone;
      $("#emailBlock").textContent = CONFIG.email;

      // Click-to-chat / call / email
      const waMsg = encodeURIComponent("Hello, I’d like to inquire about your services.");
      const waLink = `https://wa.me/${CONFIG.whatsappNumber}?text=${waMsg}`;
      const telLink = `tel:${CONFIG.telHref}`;
      const mailSub = encodeURIComponent("Service inquiry");
      const mailBody = encodeURIComponent("Hi,\n\nI’d like to know more about your services.\n\nThanks.");
      const mailLink = `mailto:${CONFIG.email}?subject=${mailSub}&body=${mailBody}`;

      // Header CTA
      $("#ctaWhatsApp").setAttribute("href", waLink);
      $("#ctaWhatsApp").setAttribute("target","_blank");
      $("#ctaCall").setAttribute("href", telLink);
      $("#ctaEmail").setAttribute("href", mailLink);

      // Contact quick
      $("#waQuick").setAttribute("href", waLink);
      $("#waQuick").setAttribute("target","_blank");
      $("#callQuick").setAttribute("href", telLink);
      $("#mailQuick").setAttribute("href", mailLink);
    }

    // --- Smooth active menu state via IntersectionObserver ---
    function setupScrollSpy(){
      const links = Array.from(document.querySelectorAll('.menu a[href^="#"]'));
      const map = new Map();
      links.forEach(a=>{
        const id = a.getAttribute('href');
        const sec = document.querySelector(id);
        if(sec) map.set(sec, a);
      });
      const obs = new IntersectionObserver((entries)=>{
        entries.forEach(entry=>{
          const a = map.get(entry.target);
          if(!a) return;
          if(entry.isIntersecting){
            links.forEach(l=>l.classList.remove('active'));
            a.classList.add('active');
          }
        });
      }, {root:null, rootMargin:"-45% 0px -50% 0px", threshold: 0.01});
      map.forEach((_, sec)=> obs.observe(sec));
    }

    // --- Reveal on scroll using IntersectionObserver ---
    function setupReveals(){
      const obs = new IntersectionObserver((entries, observer)=>{
        entries.forEach(e=>{
          if(e.isIntersecting){
            e.target.classList.add('in');
            observer.unobserve(e.target);
          }
        });
      }, {threshold: 0.12, rootMargin: "0px 0px -10% 0px"});
      document.querySelectorAll('.reveal').forEach(el=> obs.observe(el));
    }

    // --- Contact form handlers ---
    function setupContactForm(){
      const f = document.getElementById('contactForm');
      const sendEmailBtn = document.getElementById('sendEmail');
      f.addEventListener('submit', (e)=>{
        e.preventDefault();
        const name = document.getElementById('name').value.trim();
        const phone = document.getElementById('phone').value.trim();
        const email = document.getElementById('email').value.trim();
        const service = document.getElementById('service').value;
        const msg = document.getElementById('msg').value.trim();

        const txt =
`Hello, I’d like ${service}.
Name: ${name || '-'}
Phone: ${phone || '-'}
Email: ${email || '-'}
Message: ${msg || '-'}
— Sent from the portfolio site`;
        const wa = `https://wa.me/${CONFIG.whatsappNumber}?text=${encodeURIComponent(txt)}`;
        window.open(wa, '_blank');
      });

      sendEmailBtn.addEventListener('click', ()=>{
        const name = document.getElementById('name').value.trim();
        const phone = document.getElementById('phone').value.trim();
        const email = document.getElementById('email').value.trim();
        const service = document.getElementById('service').value;
        const msg = document.getElementById('msg').value.trim();

        const sub = `Inquiry: ${service}`;
        const body =
`Hello,

I’d like ${service}.
Name: ${name || '-'}
Phone: ${phone || '-'}
Email: ${email || '-'}
Message: ${msg || '-'}

— Sent from the portfolio site`;
        const mail = `mailto:${CONFIG.email}?subject=${encodeURIComponent(sub)}&body=${encodeURIComponent(body)}`;
        window.location.href = mail;
      });
    }

    // --- Theme toggle (light/dark) ---
    function setupTheme(){
      const key = 'portfolio_theme_v1';
      const btn = document.getElementById('themeToggle');
      function apply(theme){
        if(theme==='light'){
          document.documentElement.style.setProperty('--bg','#f7fafc');
          document.body.style.background = 'linear-gradient(180deg,#f7fafc,#eef2f7)';
          document.documentElement.style.setProperty('--ink','#0b0f14');
          document.documentElement.style.setProperty('--panel','rgba(0,0,0,0.04)');
          document.documentElement.style.setProperty('--panel-2','rgba(0,0,0,0.08)');
        }else{
          document.documentElement.style.removeProperty('--bg');
          document.documentElement.style.removeProperty('--ink');
          document.documentElement.style.removeProperty('--panel');
          document.documentElement.style.removeProperty('--panel-2');
          document.body.removeAttribute('style');
        }
      }
      let theme = localStorage.getItem(key) || 'dark';
      apply(theme);
      btn.addEventListener('click', ()=>{
        theme = theme==='dark' ? 'light' : 'dark';
        localStorage.setItem(key, theme);
        apply(theme);
      });
    }

    // --- Nav link smooth scroll focus fix (optional) ---
    function setupNavClicks(){
      document.querySelectorAll('.menu a[href^="#"]').forEach(a=>{
        a.addEventListener('click', ()=>{
          // default CSS smooth-behavior handles the scroll
        });
      });
    }

    // --- Footer year ---
    function setYear(){
      document.getElementById('year').textContent = new Date().getFullYear();
    }

    // Init
    applyConfig();
    setupScrollSpy();
    setupReveals();
    setupContactForm();
    setupTheme();
    setupNavClicks();
    setYear();
  </script>
</body>
</html>
