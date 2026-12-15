---
title: K1CHUU
---

<style>
  :root {
    --bg: #05060d;
    --fg: #c8f7ff;
    --dim: #5a6b8a;
    --accent: #7dd3fc;
  }
  @media (prefers-color-scheme: light) {
    :root {
      --bg: #05060d;
      --fg: #c8f7ff;
      --dim: #5a6b8a;
      --accent: #7dd3fc;
    }
  }

  body {
    background: var(--bg) !important;
    color: var(--fg) !important;
    overflow-x: hidden;
  }

  /* ---------- Sky layer ---------- */
  .sky {
    position: fixed;
    inset: 0;
    z-index: -1;
    pointer-events: none;
    overflow: hidden;
    background:
      radial-gradient(ellipse at top, #0f1630 0%, transparent 60%),
      linear-gradient(to bottom, #05060d 0%, #0a0f24 100%);
  }

  /* Stars: multiple layers of tiny dots */
  .stars, .stars::after {
    position: absolute;
    inset: 0;
    background-repeat: repeat;
  }
  .stars {
    background-image:
      radial-gradient(1px 1px at 20px 30px, #fff, transparent),
      radial-gradient(1px 1px at 120px 80px, #cfe8ff, transparent),
      radial-gradient(1.5px 1.5px at 200px 150px, #fff, transparent),
      radial-gradient(1px 1px at 60px 180px, #9fd8ff, transparent);
    background-size: 240px 220px;
    animation: twinkle 6s ease-in-out infinite;
  }
  .stars::after {
    content: "";
    background-image:
      radial-gradient(1px 1px at 40px 60px, #fff, transparent),
      radial-gradient(2px 2px at 160px 120px, #bfe9ff, transparent),
      radial-gradient(1px 1px at 280px 200px, #fff, transparent);
    background-size: 320px 260px;
    animation: twinkle 9s ease-in-out infinite reverse;
  }
  @keyframes twinkle {
    0%, 100% { opacity: 0.5; }
    50% { opacity: 1; }
  }

  /* Meteors */
  .meteor {
    position: absolute;
    width: 120px;
    height: 1.5px;
    background: linear-gradient(to right, transparent, #e0f7ff 70%, #ffffff);
    border-radius: 999px;
    filter: drop-shadow(0 0 4px #7dd3fc);
    transform: rotate(-35deg);
    opacity: 0;
    animation: fall 4s linear infinite;
  }
  .meteor:nth-child(1) { top: -5%; left: 10%; animation-delay: 0s; }
  .meteor:nth-child(2) { top: 5%;  left: 60%; animation-delay: 1.8s; animation-duration: 5s; }
  .meteor:nth-child(3) { top: 0%;  left: 85%; animation-delay: 3.2s; animation-duration: 3.5s; }
  .meteor:nth-child(4) { top: 15%; left: 35%; animation-delay: 5.1s; animation-duration: 6s; }
  @keyframes fall {
    0%   { transform: translate(0, 0) rotate(-35deg); opacity: 0; }
    5%   { opacity: 1; }
    20%  { opacity: 0; transform: translate(-360px, 260px) rotate(-35deg); }
    100% { opacity: 0; transform: translate(-360px, 260px) rotate(-35deg); }
  }

  /* ---------- Content ---------- */
  .term {
    position: relative;
    max-width: 680px;
    margin: 0 auto;
    padding: 1.5rem 1rem;
    background: rgba(5, 6, 13, 0.55);
    backdrop-filter: blur(4px);
    border: 1px solid rgba(125, 211, 252, 0.15);
    border-radius: 6px;
  }
  .term a {
    color: var(--accent);
    text-decoration: none;
  }
  .term a:hover {
    text-decoration: underline;
  }
  .term h1, .term h2, .term h3 {
    color: var(--accent);
    text-shadow: 0 0 8px rgba(125, 211, 252, 0.6);
  }
  .term p, .term li {
    color: var(--fg);
  }
  .term hr {
    border: none;
    border-top: 1px dashed var(--dim);
  }
  .term img {
    border: 1px solid var(--dim) !important;
    box-shadow: 0 0 14px rgba(125, 211, 252, 0.35);
  }

  @media (prefers-reduced-motion: reduce) {
    .stars, .stars::after, .meteor { animation: none; }
    .meteor { display: none; }
  }
</style>

<div class="sky" aria-hidden="true">
  <div class="stars"></div>
  <div class="meteor"></div>
  <div class="meteor"></div>
  <div class="meteor"></div>
  <div class="meteor"></div>
</div>

<div class="term">

<div align="center">

[![K1CHUU](https://avatars.githubusercontent.com/u/181174598?v=4&s=120)](https://github.com/k1chuu)

# Kishore

Open Source Security Tool Developer

</div>

---

<div align="center">

[**GitHub**](https://github.com/k1chuu)

[**X**](https://x.com/k1chuu)

[**LinkedIn**](https://linkedin.com/in/k1chuu)

[**Blog**](/blog)

[**Jailbreaking LLMs**](https://k1chuu.github.io/post/jailbreaking-deepseek)

[**Email**](mailto:pingkishore@proton.me)

</div>

---

<div align="center">

<sub>k1chuu.github.io</sub>

</div>

</div>
