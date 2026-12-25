---
title: "Tools"
permalink: /tools/
author_profile: true
---

<style>
.tools-list {
  margin-top: 1.5rem;
}

.tool-card {
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 1.2rem 1.35rem;
  margin: 1.25rem 0;
  background: #ffffff;
  box-shadow: 0 2px 10px rgba(15, 23, 42, 0.04);
}

.tool-card h3 {
  margin: 0 0 0.45rem;
  line-height: 1.3;
}

.tool-meta {
  font-size: 0.85rem;
  color: #0f766e;
  font-weight: 600;
  margin-bottom: 0.6rem;
}

.tool-desc {
  margin: 0 0 0.85rem;
  line-height: 1.6;
}

.tool-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  margin-bottom: 0.9rem;
}

.tool-btn {
  display: inline-block;
  padding: 0.38rem 0.85rem;
  border-radius: 7px;
  border: 1px solid #cbd5e1;
  font-size: 0.88rem;
  font-weight: 600;
  text-decoration: none !important;
  color: #0f172a !important;
  background: #f8fafc;
}

.tool-btn.primary {
  background: #0d9488;
  border-color: #0d9488;
  color: #ffffff !important;
}

.tool-btn:hover {
  opacity: 0.9;
}

.tool-cite {
  font-size: 0.85rem;
  color: #475569;
  border-top: 1px solid #eef2f7;
  padding-top: 0.7rem;
}
</style>

Open-source interactive tools for information theory, constellation shaping, and wireless communications research — **100% browser-side, zero upload**.

<div class="tools-list">

  <div class="tool-card">
    <h3><a href="https://sjtushaox3.github.io/constellation-lab/">Constellation &amp; Tradeoff Lab</a></h3>
    <div class="tool-meta">Interactive Web App · EN / 中文 · 100% Client-Side (Zero Upload) · MIT License</div>
    <p class="tool-desc">
      Explore <strong>M-PSK</strong>, <strong>M-QAM</strong>, <strong>Ring-APSK</strong>, <strong>PCS-QAM</strong>, the <strong>ITW'26 semi-analytical APSK family</strong>, the unconstrained circular complex <strong>Gaussian</strong> capacity ceiling, and your own uploaded CSV constellations. Includes Voronoi decision regions, AWGN noise clouds, normalized energy histograms, real-time <code>I(X;Y)</code> vs. <code>Var(|X|²)</code> / <code>PAPR</code> / <code>κ</code> / <code>SNR</code> tradeoff curves, pinned comparison points, and one-click export to <strong>SVG</strong>, <strong>LaTeX/TikZ</strong>, <strong>IEEE Matplotlib (.py)</strong>, and <strong>CSV</strong>.
    </p>
    <div class="tool-links">
      <a class="tool-btn primary" href="https://sjtushaox3.github.io/constellation-lab/" target="_blank" rel="noopener noreferrer">Launch Live Demo</a>
      <a class="tool-btn" href="https://github.com/sjtushaox3/constellation-lab" target="_blank" rel="noopener noreferrer">GitHub Repo</a>
      <a class="tool-btn" href="https://arxiv.org/abs/2605.25047" target="_blank" rel="noopener noreferrer">ITW'26 Paper (arXiv)</a>
      <a class="tool-btn" href="{{ '/files/ITW2026Pre.pdf' | relative_url }}">Slides</a>
    </div>
    <div class="tool-cite">
      <strong>Citation:</strong> If you use this tool or the <code>ITW'26 APSK</code> preset in your research or teaching, please cite:<br>
      Y. Shao, M. Qiu, M.-C. Lee, Y.-C. Huang, and J. Yuan, &ldquo;Design of APSK Constellations Approaching the Communication-Sensing Pareto Boundary for ISAC,&rdquo; <em>2026 IEEE Information Theory Workshop (ITW)</em> (<a href="https://arxiv.org/abs/2605.25047">arXiv:2605.25047</a>).
    </div>
  </div>

</div>
