<!--
Fichier: index.html — Site graciu-x
--><!doctype html>

<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>graciu-x — Brille comme t'es une étoile</title>
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#1e90ff;--muted:#94a3b8;--white:#ffffff}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,-apple-system,'Segoe UI',Roboto,'Helvetica Neue',Arial;background:linear-gradient(180deg,#071020 0%,var(--bg)100%);color:var(--white);-webkit-font-smoothing:antialiased}
    .container{max-width:1000px;margin:0 auto;padding:24px}
    header{display:flex;justify-content:space-between;align-items:center;padding:12px 0}
    .logo{font-weight:800;letter-spacing:0.6px}
    nav a{color:var(--muted);text-decoration:none;margin-left:18px}
    nav a:hover{color:var(--white)}
    .hero{display:grid;grid-template-columns:1fr;gap:20px;align-items:center;padding:40px 0}
    .hero h1{font-size:28px;margin:0 0 8px}
    .hero p{color:var(--muted);margin:0 0 16px}
    .btn{background:var(--accent);color:#062235;padding:10px 16px;border-radius:10px;text-decoration:none;font-weight:700}
    .card{background:rgba(255,255,255,0.03);padding:18px;border-radius:14px;margin-bottom:16px}
    .grid{display:grid;grid-template-columns:repeat(2,1fr);gap:16px}
    .skills{display:flex;flex-wrap:wrap;gap:10px}
    .skill{background:rgba(255,255,255,0.04);padding:8px 12px;border-radius:999px;font-size:14px;color:var(--muted)}
    footer{padding:24px 0;color:var(--muted);text-align:center}
    form input,form textarea{width:100%;padding:8px 10px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:var(--white);margin-bottom:8px}
    form label{font-size:14px;color:var(--muted)}
    @media(min-width:800px){.hero{grid-template-columns:1fr 360px}.grid{grid-template-columns:repeat(3,1fr)}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">graciu-x</div>
      <nav>
        <a href="#about">À propos</a>
        <a href="#projects">Projets</a>
        <a href="#contact">Contact</a>
      </nav>
    </header><section class="hero">
  <div>
    <h1>graciu-x — Brille comme t'es une étoile 🌟</h1>
    <p>Je suis Graci, développeur Python et créateur d'applications web modernes. Je conçois des solutions élégantes et performantes pour inspirer et connecter le monde.</p>
    <a class="btn" href="#contact">Me contacter</a>
  </div>

  <aside class="card">
    <h3>Contact rapide</h3>
    <p style="color:var(--muted)">📧 <strong>graciux82@gmail.com</strong></p>
    <p style="color:var(--muted)">📞 <strong>+243 811 645 195</strong></p>
    <p style="color:var(--muted)">📍 Kinshasa, RDC</p>
    <div style="margin-top:10px" class="skills">
      <span class="skill">Python</span>
      <span class="skill">Flask/Django</span>
      <span class="skill">HTML/CSS</span>
      <span class="skill">Design</span>
    </div>
  </aside>
</section>

<section id="about" class="card">
  <h2>À propos</h2>
  <p style="color:var(--muted)">Je suis étudiant en informatique et passionné par la création numérique : développement web, design graphique, art visuel et musique. Mon objectif est de fusionner créativité et technologie pour briller comme une étoile ✨.</p>
</section>

<section id="projects" class="card">
  <h2>Projets récents</h2>
  <div class="grid">
    <div>
      <h4>Application de gestion</h4>
      <p style="color:var(--muted)">Une app Python pour suivre les dépenses mensuelles et automatiser les calculs.</p>
    </div>
    <div>
      <h4>Portfolio graciu-x</h4>
      <p style="color:var(--muted)">Ce site web responsive pour présenter mes talents et mes créations.</p>
    </div>
    <div>
      <h4>API REST Flask</h4>
      <p style="color:var(--muted)">API sécurisée pour la gestion de projets avec authentification JWT.</p>
    </div>
  </div>
</section>

<section id="contact" class="card">
  <h2>Contact</h2>
  <form id="contactForm">
    <label for="name">Nom</label>
    <input id="name" type="text" placeholder="Ton nom" required>
    <label for="email">Email</label>
    <input id="email" type="email" placeholder="ton.email@example.com" required>
    <label for="message">Message</label>
    <textarea id="message" rows="5" placeholder="Écris ton message ici..." required></textarea>
    <button type="submit" class="btn">Envoyer</button>
    <p id="formResult" style="margin-top:8px;color:var(--muted)"></p>
  </form>
</section>

<footer>
  © <span id="year">2025</span> graciu-x — Brille comme t'es une étoile 🌟
</footer>

  </div>
  <script>
    const form=document.getElementById('contactForm');
    const result=document.getElementById('formResult');
    form.addEventListener('submit',e=>{e.preventDefault();
      const n=document.getElementById('name').value.trim();
      const m=document.getElementById('message').value.trim();
      if(!n||!m){result.textContent='Remplis tous les champs.';return;}
      result.style.color='lightgreen';result.textContent='Merci '+n+' — ton message a été pris en compte (démo).';form.reset();});
    document.getElementById('year').textContent=new Date().getFullYear();
  </script>
</body>
</html>## Hi there 👋

<!--
**graciu-x/graciu-x** iindex.htmls a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
