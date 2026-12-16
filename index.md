---
layout: default
---

<style>
  :root {
    --bg: #ffffff;
    --fg: #000000;
    --dim: #777777;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #000000;
      --fg: #ffffff;
      --dim: #888888;
    }
  }
  body {
    background: var(--bg) !important;
    color: var(--fg) !important;
  }
  .site-header {
    display: none !important;
  }
  .term {
    max-width: 680px;
    margin: 0 auto;
    padding: 1rem;
  }
  .term pre {
    background: none;
    border: none;
    padding: 0;
    color: var(--fg);
    font-family: "JetBrains Mono", "Fira Code", ui-monospace, Menlo, Consolas, monospace;
    font-size: clamp(12px, 1.6vw, 15px);
    line-height: 1.5;
    white-space: pre;
    overflow-x: auto;
  }
  .term pre a {
    color: var(--fg);
    border-bottom: 1px dashed currentColor;
    text-decoration: none;
  }
  .term pre a:hover {
    text-decoration: underline;
  }
  .term img {
    display: block;
    margin: 0 auto 1rem;
  }
.site-header,
.site-title {
  display: none !important;
}
  
</style>

<div class="term">

<a href="https://github.com/k1chuu">
  <img src="https://avatars.githubusercontent.com/u/181174598?v=4&s=240" alt="K1CHUU" width="120" style="border-radius: 50%; border: 1px solid var(--dim);">
</a>

<pre>
┌──┤ WHOAMI ├─────────▰▰▰
│
├─▣ Kishore (k1chuu)
├─▣ Cyber Detective
├─▣ Open Source Security Tool Developer
├─▣ <a href="/blog">Blog</a>
│
└───────────────────────────────▰▰▰

┌──┤ PROJECTS ├───────▰▰▰
│
├─◈ <a href="https://github.com/k1chuu/locator">Locator</a>
│  A social engineering tool
│  to get device info & location
├─◈ <a href="https://github.com/k1chuu/chatlog">chatlog</a>
│  Chat with logs
├─◈ <a href="https://github.com/k1chuu/evilesp">EvilESP</a>
│  A Wi-Fi deauther
├─◈ <a href="https://github.com/k1chuu/nmaprush">nmaprush</a>
│  Nmap strategies, 20+ commands
└───────────────────────────────▰▰▰

┌──┤ RESEARCH ├──▰▰▰
│
├─◈ <a href="https://k1chuu.github.io/post/jailbreaking-deepseek">Jailbreaking LLMs</a>
│
└───────────────────────────────▰▰▰

┌──┤ SOCIALS ├───────▰▰▰
│
├─◈ <a href="https://github.com/k1chuu/">GitHub</a>
├─◈ <a href="https://twitter.com/k1chuu">X</a>
├─◈ <a href="https://www.linkedin.com/in/kishore-vt">LinkedIn</a>
│
└───────────────────────────────▰▰▰
</pre>

</div>
