<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Karthikeyan Suresh — UI/UX Designer</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <style>
    body {
      margin: 0;
      font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
      background: #0f172a;
      color: #e5e7eb;
    }
    header {
      padding: 80px 10%;
      background: linear-gradient(135deg, #020617, #0f172a);
    }
    h1 {
      font-size: 3rem;
      margin-bottom: 10px;
    }
    p {
      max-width: 600px;
      line-height: 1.6;
      color: #cbd5f5;
    }
    .btn {
      display: inline-block;
      margin-top: 20px;
      padding: 14px 28px;
      background: #6366f1;
      color: white;
      text-decoration: none;
      border-radius: 8px;
      transition: 0.3s;
    }
    .btn:hover {
      background: #4f46e5;
    }
    section {
      padding: 60px 10%;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 30px;
    }
    .card {
      background: #020617;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.4);
    }
    footer {
      padding: 40px 10%;
      text-align: center;
      color: #94a3b8;
    }
  </style>
</head>
<body>

<header>
  <h1>Karthikeyan Suresh</h1>
  <p>
    UI/UX Designer crafting high-conversion mobile & web experiences for fintech, SaaS, and startups worldwide.
  </p>
  <a href="#work" class="btn">View My Work</a>
</header>

<video width="100%" controls>
  <source src="demo.mp4" type="video/mp4">
  Your browser does not support video playback.
</video>

<section>
  <h2>🧠 What I Do</h2>
  <div class="grid">
    <div class="card">
      <h3>UX Research</h3>
      <p>User interviews, problem discovery, personas, journey mapping.</p>
    </div>
    <div class="card">
      <h3>UI Design</h3>
      <p>High-fidelity Figma designs, design systems, responsive layouts.</p>
    </div>
    <div class="card">
      <h3>Developer Handoff</h3>
      <p>Clean specs, tokens, documentation, and Figma inspect support.</p>
    </div>
  </div>
</section>

<section id="work">
  <h2>📂 Featured Projects</h2>
  <div class="grid">
    <div class="card">
      <h3>💳 Fintech Mobile App</h3>
      <p>Trust-focused onboarding & secure money transfer UX.</p>
      <a class="btn" href="YOUR_FIGMA_LINK" target="_blank">View Case Study</a>
    </div>
    <div class="card">
      <h3>🏋️ Fitness Web Platform</h3>
      <p>Subscription UX & performance tracking dashboard.</p>
      <a class="btn" href="YOUR_FIGMA_LINK" target="_blank">View Case Study</a>
    </div>
  </div>
</section>

<section>
  <h2>📬 Contact</h2>
  <p>
    Let’s build something impactful together.<br><br>
    📧 Email: yourmail@email.com <br>
    💼 LinkedIn: linkedin.com/in/yourname <br>
    🧑‍💻 GitHub: github.com/karthikuxstudio
  </p>
</section>

<footer>
  © 2026 Karthik UX Studio — Designed & Built with Passion
</footer>

</body>
</html>
