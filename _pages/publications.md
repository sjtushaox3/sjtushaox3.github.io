---
title: "Publications"
permalink: /publications/
author_profile: true
---

<style>
.publications-list {
  margin-top: 1.5rem;
}

.publications-list .pub-item {
  margin: 2rem 0;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid #e5e5e5;
}

.publications-list .pub-title {
  margin-top: 0;
  margin-bottom: 0.8rem;
  line-height: 1.25;
}

.publications-list .pub-card {
  display: grid;
  grid-template-columns: minmax(0, 1fr) clamp(160px, 32%, var(--fig-w, 24em));
  gap: 1.25rem;
  align-items: start;
}

.publications-list .pub-info {
  min-width: 0;
}

.publications-list .pub-line {
  display: block;
  margin: 0.25rem 0;
  line-height: 1.55;
}

.publications-list .pub-figure img {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 8px;
}

.publications-list .pub-card.no-figure {
  grid-template-columns: minmax(0, 1fr);
}

@media (max-width: 640px) {
  .publications-list .pub-card {
    grid-template-columns: minmax(0, 1fr);
  }
}
</style>

### Upcoming Next Paper ...

---

<div class="publications-list">

  <div class="pub-item">
    <h3 class="pub-title">
      <a href="https://dl.acm.org/doi/10.1145/3863954">
        RelFACT: Reliable and Fast Aging-Aware Cell-to-Path Timing Analysis with Fine-Grained Transistor Stress Modeling
      </a>
    </h3>

    <div class="pub-card no-figure">
      <div class="pub-info">
        <span class="pub-line"><strong>Authors:</strong> F. Hu, S. J. Babu, <strong>Y. Shao</strong>, J. Liu, Y. Pan, S. Singhal, and X. Guo</span>
        <span class="pub-line"><strong>Venue:</strong> ACM Transactions on Design Automation of Electronic Systems (TODAES)</span>
        <span class="pub-line"><strong>Status:</strong> Published</span>
        <span class="pub-line"><strong>Date:</strong> 2026-11-09</span>
      </div>
    </div>
  </div>

  <div class="pub-item">
    <h3 class="pub-title">
      Design of APSK Constellations Approaching the Communication-Sensing Pareto Boundary for ISAC
    </h3>

    <div class="pub-card" style="--fig-w: 24em;">
      <div class="pub-info">
        <span class="pub-line"><strong>Authors:</strong> <strong>Y. Shao</strong>, M. Qiu, M.-C. Lee, Y.-C. Huang, and J. Yuan</span>
        <span class="pub-line"><strong>Venue:</strong> 2026 IEEE Information Theory Workshop (ITW)</span>
        <span class="pub-line"><strong>Status:</strong> Accepted</span>
        <span class="pub-line"><strong>Date:</strong> 2026-07-21</span>
        <span class="pub-line"><strong>Link:</strong> <a href="https://arxiv.org/abs/2605.25047">arXiv</a> (extended version); <a href="/files/ITW2026Pre.pdf">Oral</a> (slides)</span>
        <span class="pub-line"><strong>Emo:</strong> 不管权衡(Tradeoff)的设计再怎么精心，始终不会留下最优(Optimal)的足迹</span>
      </div>

      <div class="pub-figure">
        <img src="{{ '/files/ITW2026.svg' | relative_url }}" alt="Proposed APSK performance">
      </div>
    </div>
  </div>

  <div class="pub-item">
    <h3 class="pub-title">
      <a href="https://doi.org/10.1109/ISIT62367.2026.11653840">
        On the Rate Region of I.I.D. Discrete Signaling and Treating Interference as Noise for the Gaussian Broadcast Channel
      </a>
    </h3>

    <div class="pub-card" style="--fig-w: 24em;">
      <div class="pub-info">
        <span class="pub-line"><strong>Authors:</strong> <strong>Y. Shao</strong> and M. Qiu</span>
        <span class="pub-line"><strong>Venue:</strong> 2026 IEEE International Symposium on Information Theory (ISIT)</span>
        <span class="pub-line"><strong>Status:</strong> Published</span>
        <span class="pub-line"><strong>Date:</strong> 2026-03-28</span>
        <span class="pub-line"><strong>Link:</strong> <a href="http://arxiv.org/abs/2604.04092">arXiv</a> (extended version); <a href="/files/ISIT2026Pre.pdf">Oral</a> (slides)</span>
        <span class="pub-line"><strong>Emo:</strong> 我们的交错(Superposition)即使千方百计，依然存在永恒的距离(Constant gap)</span>
      </div>

      <div class="pub-figure">
        <img src="{{ '/files/ISIT2026.svg' | relative_url }}" alt="Proposed Rate Region">
      </div>
    </div>
  </div>

</div>
