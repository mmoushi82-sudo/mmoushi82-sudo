<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<meta name="theme-color" content="#080612">

<title>Moushigan R | Python & AI Developer</title>

<style>

@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Manrope:wght@400;500;600;700;800&family=Orbitron:wght@500;600;700;800&display=swap');

:root {

  --bg: #080612;

  --panel: rgba(21,16,39,.72);

  --line: rgba(185,151,255,.17);

  --text: #f5f0ff;

  --muted: #aaa1bf;

  --purple: #a879ff;

  --cyan: #65e8ff;

}

* {

  box-sizing: border-box;

  margin: 0;

  padding: 0;

  scroll-behavior: smooth;

}

body {

  background: var(--bg);

  color: var(--text);

  font-family: Manrope, sans-serif;

  overflow-x: hidden;

}

#stars {

  position: fixed;

  inset: 0;

  width: 100%;

  height: 100%;

  z-index: -3;

}

body::before {

  content: "";

  position: fixed;

  inset: -20%;

  z-index: -2;

  pointer-events: none;

  background:

    radial-gradient(ellipse at 15% 18%, rgba(115,46,190,.27), transparent 34%),

    radial-gradient(ellipse at 82% 35%, rgba(0,177,220,.17), transparent 32%),

    radial-gradient(ellipse at 55% 90%, rgba(128,53,184,.17), transparent 35%);

  filter: blur(30px);

  animation: aurora 16s ease-in-out infinite alternate;

}

@keyframes aurora {

  to {

    transform: translate(3%,-2%) scale(1.08);

    filter: hue-rotate(30deg) blur(40px);

  }

}

a {

  color: inherit;

  text-decoration: none;

}

.wrap {

  width: min(1120px,90%);

  margin: auto;

}

/* NAVIGATION */

nav {

  position: fixed;

  top: 16px;

  left: 50%;

  transform: translateX(-50%);

  width: min(1080px,92%);

  z-index: 20;

  display: flex;

  align-items: center;

  justify-content: space-between;

  padding: 13px 20px;

  border: 1px solid var(--line);

  border-radius: 18px;

  background: rgba(9,6,20,.72);

  backdrop-filter: blur(18px);

  box-shadow: 0 10px 40px #0005;

}

.logo {

  font-family: Orbitron,sans-serif;

  font-size: 14px;

  font-weight: 800;

  letter-spacing: 2px;

}

.logo span {

  color: var(--cyan);

}

.navlinks {

  display: flex;

  gap: 25px;

  color: #c8bfd9;

  font-size: 12px;

  font-weight: 700;

}

.navlinks a:hover {

  color: var(--cyan);

}

.menu {

  display: none;

  background: none;

  color: white;

  border: 0;

  font-size: 23px;

}

/* HERO SECTION */

.hero {

  min-height: 100vh;

  display: grid;

  place-items: center;

  text-align: center;

  padding: 145px 0 90px;

  position: relative;

}

.eyebrow {

  display: inline-flex;

  align-items: center;

  gap: 9px;

  border: 1px solid var(--line);

  padding: 9px 15px;

  border-radius: 99px;

  background: #ffffff08;

  color: #d9caff;

  font: 11px 'DM Mono';

  letter-spacing: 1.4px;

  text-transform: uppercase;

}

.dot {

  width: 7px;

  height: 7px;

  border-radius: 50%;

  background: #6dffbd;

  box-shadow: 0 0 14px #6dffbd;

}

h1 {

  font-family: Orbitron,sans-serif;

  font-size: clamp(42px,9vw,100px);

  line-height: 1.12;

  letter-spacing: -3px;

  margin: 28px 0 17px;

  text-shadow: 0 0 22px #a879ff55, 0 0 60px #00d9ff22;

}

.gradient {

  background: linear-gradient(100deg,#fff 8%,#c8a7ff 38%,#67eaff 72%,#fff);

  background-size: 220% auto;

  color: transparent;

  background-clip: text;

  -webkit-background-clip: text;

  animation: shine 7s linear infinite;

}

@keyframes shine {

  to {

    background-position: 220% center;

  }

}

.subtitle {

  font-size: clamp(16px,2vw,21px);

  color: #d7cde8;

  letter-spacing: 2px;

}

.type-line {

  margin: 18px auto 0;

  color: var(--cyan);

  font: 500 13px 'DM Mono';

  min-height: 22px;

}

.hero p.lead {

  max-width: 650px;

  margin: 25px auto 30px;

  color: var(--muted);

  line-height: 1.9;

  font-size: 15px;

}

.actions {

  display: flex;

  justify-content: center;

  gap: 13px;

  flex-wrap: wrap;

}

.btn {

  padding: 13px 20px;

  border-radius: 11px;

  font-size: 12px;

  font-weight: 800;

  letter-spacing: .5px;

  border: 1px solid var(--line);

  transition: .25s;

}

.btn.primary {

  background: linear-gradient(110deg,#8d4dff,#4a9dff);

  border: 0;

  box-shadow: 0 8px 30px #824cff44;

}

.btn:hover {

  transform: translateY(-4px);

  box-shadow: 0 10px 35px #8e5bff55;

}

.scroll {

  position: absolute;

  bottom: 30px;

  color: #8c829f;

  font: 10px 'DM Mono';

  letter-spacing: 3px;

}

.scroll::after {

  content: "";

  display: block;

  width: 1px;

  height: 34px;

  margin: 12px auto;

  background: linear-gradient(var(--cyan),transparent);

}

/* COMMON SECTIONS */

section {

  padding: 100px 0;

  scroll-margin-top: 90px;

}

.section-kicker {

  font: 11px 'DM Mono';

  letter-spacing: 3px;

  color: var(--cyan);

  text-transform: uppercase;

  margin-bottom: 13px;

}

.section-title {

  font-family: Orbitron,sans-serif;

  font-size: clamp(25px,4vw,40px);

  letter-spacing: -1px;

  margin-bottom: 18px;

}

.section-desc {

  color: var(--muted);

  line-height: 1.85;

  max-width: 680px;

  font-size: 14px;

}

.about-grid {

  display: grid;

  grid-template-columns: 1.2fr .8fr;

  gap: 25px;

  align-items: stretch;

}

.glass {

  background: var(--panel);

  border: 1px solid var(--line);

  border-radius: 22px;

  padding: 30px;

  backdrop-filter: blur(14px);

  box-shadow: 0 20px 70px #0003;

  position: relative;

  overflow: hidden;

}

.glass::before {

  content: "";

  position: absolute;

  top: 0;

  left: 12%;

  width: 76%;

  height: 1px;

  background: linear-gradient(90deg,transparent,var(--cyan),var(--purple),transparent);

  opacity: .65;

}

.about-copy {

  color: #c2b8d2;

  line-height: 1.95;

  font-size: 14px;

  margin-top: 16px;

}

.fact {

  padding: 15px 0;

  border-bottom: 1px solid #ffffff12;

}

.fact:last-child {

  border: 0;

}

.fact small {

  display: block;

  color: #8f84a7;

  font: 10px 'DM Mono';

  letter-spacing: 2px;

  margin-bottom: 6px;

}

.fact strong {

  font-size: 14px;

}

/* SKILLS */

.skills {

  display: grid;

  grid-template-columns: repeat(4,1fr);

  gap: 14px;

  margin-top: 32px;

}

.skill {

  padding: 22px 15px;

  text-align: center;

  border: 1px solid var(--line);

  border-radius: 16px;

  background: #ffffff06;

  transition: .3s;

}

.skill:hover {

  transform: translateY(-7px);

  border-color: #8c69dc;

  box-shadow: 0 15px 35px #7b39cb22;

}

.skill .ico {

  font-size: 27px;

  margin-bottom: 12px;

}

.skill b {

  display: block;

  font-size: 13px;

}

.skill small {

  display: block;

  color: var(--muted);

  font-size: 10px;

  margin-top: 6px;

}

/* PROJECTS */

.projects {

  display: grid;

  grid-template-columns: repeat(2,1fr);

  gap: 18px;

  margin-top: 30px;

}

.project {

  min-height: 260px;

  display: flex;

  flex-direction: column;

  justify-content: space-between;

}

.project-top {

  display: flex;

  justify-content: space-between;

  align-items: center;

}

.project-icon {

  font-size: 28px;

}

.status {

  font: 10px 'DM Mono';

  color: #8df4c5;

  border: 1px solid #8df4c544;

  padding: 7px 9px;

  border-radius: 30px;

}

.project h3 {

  font-size: 20px;

  margin: 20px 0 10px;

}

.project p {

  color: var(--muted);

  font-size: 13px;

  line-height: 1.8;

}

.tags {

  display: flex;

  gap: 8px;

  flex-wrap: wrap;

  margin-top: 18px;

}

.tags span {

  font: 10px 'DM Mono';

  color: #c9b5ff;

  background: #9a65ff18;

  border: 1px solid #9a65ff33;

  padding: 7px 9px;

  border-radius: 7px;

}

/* LEARNING */

.focus-list {

  display: grid;

  grid-template-columns: repeat(2,1fr);

  gap: 12px;

  margin-top: 28px;

}

.focus-item {

  display: flex;

  align-items: center;

  gap: 14px;

  padding: 17px;

  border: 1px solid var(--line);

  border-radius: 14px;

  background: #ffffff05;

}

.focus-item span {

  font-size: 21px;

}

.focus-item b {

  font-size: 13px;

}

.focus-item small {

  display: block;

  color: var(--muted);

  font-size: 11px;

  margin-top: 4px;

}

/* CONTACT */

.contact {

  text-align: center;

}

.contact .glass {

  max-width: 760px;

  margin: 30px auto 0;

  padding: 45px 25px;

}

.contact .btn {

  display: inline-block;

  margin-top: 20px;

}

footer {

  text-align: center;

  padding: 30px 15px 45px;

  color: #827891;

  font: 10px 'DM Mono';

  letter-spacing: 1px;

}

/* SCROLL ANIMATION */

.reveal {

  opacity: 0;

  transform: translateY(25px);

  transition: opacity .8s ease,transform .8s ease;

}

.reveal.show {

  opacity: 1;

  transform: none;

}

/* MOBILE RESPONSIVE */

@media(max-width:760px) {

  .navlinks {

    display: none;

    position: absolute;

    top: 60px;

    left: 0;

    right: 0;

    flex-direction: column;

    background: #100a20;

    padding: 20px;

    border: 1px solid var(--line);

    border-radius: 14px;

  }

  .navlinks.open {

    display: flex;

  }

  .menu {

    display: block;

  }

  .about-grid,

  .projects {

    grid-template-columns: 1fr;

  }

  .skills {

    grid-template-columns: repeat(2,1fr);

  }

  .focus-list {

    grid-template-columns: 1fr;

  }

  section {

    padding: 75px 0;

  }

  nav {

    top: 10px;

  }

  .hero {

    min-height: 92vh;

  }

  h1 {

    letter-spacing: -2px;

  }

}

</style>

</head>

<body>

<canvas id="stars"></canvas>

<nav>

  <a class="logo" href="#home">M<span>R.</span></a>

  <button class="menu" id="menu">☰</button>

  <div class="navlinks" id="navlinks">

    <a href="#about">ABOUT</a>

    <a href="#skills">SKILLS</a>

    <a href="#projects">PROJECTS</a>

    <a href="#journey">JOURNEY</a>

    <a href="#contact">CONTACT</a>

  </div>

</nav>

<!-- HERO -->

<header class="hero wrap" id="home">

  <div>

    <div class="eyebrow">

      <span class="dot"></span>

      OPEN TO LEARNING & OPPORTUNITIES

    </div>

    <h1>

      <span class="gradient">MOUSHIGAN R</span>

    </h1>

    <div class="subtitle">

      ASPIRING PYTHON AI DEVELOPER

    </div>

    <div class="type-line" id="typed">

      Python · AI · Backend Development

    </div>

    <p class="lead">

      A curious Computer Science graduate exploring Python,

      Artificial Intelligence and backend development —

      turning new ideas into practical skills, one project at a time.

    </p>

    <div class="actions">

      <a class="btn primary" href="#projects">

        EXPLORE MY WORK ↗

      </a>

      <a class="btn"

         href="https://github.com/mmoushi82-sudo"

         target="_blank">

        VISIT GITHUB ↗

      </a>

    </div>

  </div>

  <div class="scroll">SCROLL TO EXPLORE</div>

</header>

<main class="wrap">

<!-- ABOUT -->

<section id="about" class="reveal">

  <div class="section-kicker">01 / ABOUT ME</div>

  <div class="about-grid">

    <div class="glass">

      <h2 class="section-title">

        Curiosity is my starting point.

      </h2>

      <p class="section-desc">

        I'm Moushigan R, a 2026 BSc Computer Science

        (AI & DS) graduate from Nandha Arts and Science

        College, Erode. I'm building my foundation in

        Python programming, backend development and

        data analytics. I enjoy learning by doing and

        growing through practical projects.

      </p>

      <p class="about-copy">

        My goal is to keep strengthening my fundamentals,

        create useful applications and grow into a

        confident developer. I believe steady progress

        matters more than pretending to know everything.

      </p>

    </div>

    <div class="glass">

      <div class="fact">

        <small>NAME</small>

        <strong>Moushigan R</strong>

      </div>

      <div class="fact">

        <small>EDUCATION</small>

        <strong>BSc Computer Science (AI & DS)</strong>

      </div>

      <div class="fact">

        <small>GRADUATION</small>

        <strong>2026</strong>

      </div>

      <div class="fact">

        <small>COLLEGE</small>

        <strong>Nandha Arts and Science College</strong>

      </div>

      <div class="fact">

        <small>BASED IN</small>

        <strong>Tamil Nadu, India</strong>

      </div>

    </div>

  </div>

</section>

<!-- SKILLS -->

<section id="skills" class="reveal">

  <div class="section-kicker">02 / TECH STACK</div>

  <h2 class="section-title">

    Tools I'm exploring.

  </h2>

  <p class="section-desc">

    A growing toolkit. These are learning areas,

    not claims of expert-level experience.

  </p>

  <div class="skills">

    <div class="skill">

      <div class="ico">🐍</div>

      <b>Python</b>

      <small>Programming basics</small>

    </div>

    <div class="skill">

      <div class="ico">⚡</div>

      <b>FastAPI</b>

      <small>Backend learning</small>

    </div>

    <div class="skill">

      <div class="ico">🗄️</div>

      <b>SQL</b>

      <small>Queries & databases</small>

    </div>

    <div class="skill">

      <div class="ico">📊</div>

      <b>Excel</b>

      <small>Data analysis</small>

    </div>

    <div class="skill">

      <div class="ico">🤖</div>

      <b>AI</b>

      <small>AI applications</small>

    </div>

    <div class="skill">

      <div class="ico">🔧</div>

      <b>Git</b>

      <small>Version control</small>

    </div>

    <div class="skill">

      <div class="ico">🐙</div>

      <b>GitHub</b>

      <small>Code collaboration</small>

    </div>

    <div class="skill">

      <div class="ico">💻</div>

      <b>VS Code</b>

      <small>Development tool</small>

    </div>

  </div>

</section>

<!-- PROJECTS -->

<section id="projects" class="reveal">

  <div class="section-kicker">03 / SELECTED WORK</div>

  <h2 class="section-title">

    Learning through building.

  </h2>

  <p class="section-desc">

    A look at the practical areas I'm currently exploring.

  </p>

  <div class="projects">

    <article class="glass project">

      <div>

        <div class="project-top">

          <div class="project-icon">🎙️</div>

          <span class="status">IN PROGRESS</span>

        </div>

        <h3>Python FastAPI Voice Assistant</h3>

        <p>

          A learning project exploring a voice assistant

          with a Python backend, voice interactions

          and AI API integration.

        </p>

      </div>

      <div class="tags">

        <span>PYTHON</span>

        <span>FASTAPI</span>

        <span>AI API</span>

      </div>

    </article>

    <article class="glass project">

      <div>

        <div class="project-top">

          <div class="project-icon">📈</div>

          <span class="status">LEARNING</span>

        </div>

        <h3>Data Analytics Practice</h3>

        <p>

          Building familiarity with spreadsheet analysis,

          SQL queries and data visualization concepts

          through practice.

        </p>

      </div>

      <div class="tags">

        <span>EXCEL</span>

        <span>SQL</span>

        <span>DATA</span>

      </div>

    </article>

  </div>

</section>

<!-- LEARNING JOURNEY -->

<section id="journey" class="reveal">

  <div class="section-kicker">04 / CURRENT FOCUS</div>

  <h2 class="section-title">

    The next level starts here.

  </h2>

  <div class="focus-list">

    <div class="focus-item">

      <span>🐍</span>

      <div>

        <b>Python programming</b>

        <small>Strengthen logic and fundamentals</small>

      </div>

    </div>

    <div class="focus-item">

      <span>⚡</span>

      <div>

        <b>Backend development</b>

        <small>Learn APIs with FastAPI</small>

      </div>

    </div>

    <div class="focus-item">

      <span>🗄️</span>

      <div>

        <b>SQL</b>

        <small>Practice queries and databases</small>

      </div>

    </div>

    <div class="focus-item">

      <span>📊</span>

      <div>

        <b>Data analytics</b>

        <small>Explore Excel and visualization</small>

      </div>

    </div>

  </div>

</section>

<!-- CONTACT -->

<section id="contact" class="contact reveal">

  <div class="section-kicker">05 / LET'S CONNECT</div>

  <h2 class="section-title">

    Every connection starts somewhere.

  </h2>

  <p class="section-desc" style="margin:auto">

    Thanks for exploring my portfolio.

    Follow my learning journey and projects on GitHub.

  </p>

  <div class="glass">

    <div style="font:12px 'DM Mono';color:var(--cyan);letter-spacing:2px">

      FIND ME ON GITHUB

    </div>

    <h2 style="font-family:Orbitron;margin:15px 0">

      MOUSHIGAN R

    </h2>

    <a class="btn primary"

       href="https://github.com/mmoushi82-sudo"

       target="_blank">

      OPEN GITHUB PROFILE ↗

    </a>

  </div>

</section>

</main>

<footer>

  DESIGNED WITH CURIOSITY · BUILT BY MOUSHIGAN R · 2026

</footer>

<script>

// ANIMATED GALAXY BACKGROUND

const canvas = document.getElementById('stars');

const ctx = canvas.getContext('2d');

let stars = [];

function resize() {

  canvas.width = innerWidth;

  canvas.height = innerHeight;

  stars = Array.from(

    {length: Math.min(150,Math.floor(innerWidth/8))},

    () => ({

      x: Math.random()*canvas.width,

      y: Math.random()*canvas.height,

      r: Math.random()*1.5+.2,

      s: Math.random()*.25+.04,

      a: Math.random()*.7+.2

    })

  );

}

function draw() {

  ctx.clearRect(0,0,canvas.width,canvas.height);

  for (const p of stars) {

    p.y -= p.s;

    if (p.y < 0) {

      p.y = canvas.height;

      p.x = Math.random()*canvas.width;

    }

    ctx.beginPath();

    ctx.arc(p.x,p.y,p.r,0,Math.PI*2);

    ctx.fillStyle = `rgba(205,190,255,${p.a})`;

    ctx.fill();

  }

  requestAnimationFrame(draw);

}

addEventListener('resize',resize);

resize();

draw();

// TYPING ANIMATION

const words = [

  'Python · AI · Backend Development',

  'Learning by building practical projects',

  'Curiosity → Code → Progress'

];

let wi = 0;

let ci = 0;

let del = false;

function type() {

  const el = document.getElementById('typed');

  const w = words[wi];

  el.textContent = w.slice(0,ci);

  if (!del) {

    ci++;

    if (ci > w.length) {

      del = true;

      setTimeout(type,1300);

      return;

    }

  } else {

    ci--;

    if (ci < 0) {

      ci = 0;

      del = false;

      wi = (wi+1)%words.length;

    }

  }

  setTimeout(type,del?35:65);

}

type();

// SCROLL REVEAL ANIMATION

const observer = new IntersectionObserver(

  entries => entries.forEach(e => {

    if (e.isIntersecting) {

      e.target.classList.add('show');

      observer.unobserve(e.target);

    }

  }),

  {threshold:.12}

);

document.querySelectorAll('.reveal').forEach(

  el => observer.observe(el)

);

// MOBILE MENU

const menu = document.getElementById('menu');

const links = document.getElementById('navlinks');

menu.addEventListener('click',() => {

  links.classList.toggle('open');

});

links.querySelectorAll('a').forEach(a => {

  a.addEventListener('click',() => {

    links.classList.remove('open');

  });

});

</script>

</body>

</html>
