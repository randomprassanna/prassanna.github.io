---
layout: single
title: "Prassanna Langote"
description: "Prassanna Langote: world models, physical AI and deep-tech research."
permalink: /
---

<style>
  .section {
    margin-bottom: 2.5em;
  }
  .section h2 {
    margin-bottom: 0.6em;
    font-size: 1.4em;
    font-weight: 600;
    color: #2c3e50;
    border-bottom: 2px solid #ecf0f1;
    padding-bottom: 0.3em;
  }
  .experience-chart p {
    margin-bottom: 1.2em;
    color: #555;
  }
  .experience-chart .chart-row {
    margin-bottom: 16px;
    display: flex;
    align-items: center;
  }
  .experience-chart .chart-label {
    width: 160px;
    font-weight: 600;
    color: #34495e;
    flex-shrink: 0;
    font-size: 0.95em;
  }
  .experience-chart .chart-bar-wrap {
    flex-grow: 1;
    background: #ecf0f1;
    border-radius: 6px;
    height: 28px;
    overflow: hidden;
  }
  .experience-chart .chart-bar {
    height: 100%;
    border-radius: 6px;
    display: flex;
    align-items: center;
    justify-content: flex-end;
    padding-right: 10px;
    color: #fff;
    font-weight: 600;
    font-size: 0.85em;
    letter-spacing: 0.3px;
    box-shadow: inset 0 -2px 4px rgba(0,0,0,0.08);
    transition: width 0.8s ease-in-out;
  }
  .bar-vision { background: linear-gradient(90deg, #2980b9, #3498db); width: 92%; }
  .bar-medical { background: linear-gradient(90deg, #27ae60, #2ecc71); width: 80%; }
  .bar-realtime { background: linear-gradient(90deg, #d35400, #e67e22); width: 60%; }
  .bar-multimodal { background: linear-gradient(90deg, #8e44ad, #9b59b6); width: 40%; }
  .bar-ssl { background: linear-gradient(90deg, #c0392b, #e74c3c); width: 24%; }
  .bar-protein { background: linear-gradient(90deg, #16a085, #1abc9c); width: 14%; }
  
  .research-interests ul {
    list-style: none;
    padding-left: 0;
  }
  .research-interests li {
    padding: 0.4em 0;
    color: #444;
    line-height: 1.5;
  }
  .research-interests li strong {
    color: #2c3e50;
  }
  
  .recent-publications ul,
  .recent-posts ul,
  .current-directions ul {
    padding-left: 1.2em;
    margin: 0;
  }
  .recent-publications li,
  .recent-posts li,
  .current-directions li {
    margin-bottom: 0.5em;
    line-height: 1.5;
  }
  .recent-publications a,
  .recent-posts a {
    text-decoration: none;
    color: #2980b9;
    font-weight: 500;
  }
  .recent-publications a:hover,
  .recent-posts a:hover {
    text-decoration: underline;
  }
  .post-date {
    color: #7f8c8d;
    font-size: 0.9em;
    margin-left: 6px;
  }
  .view-all {
    display: inline-block;
    margin-top: 0.6em;
    font-size: 0.9em;
    color: #555;
    text-decoration: none;
    font-weight: 500;
  }
  .view-all:hover {
    color: #2980b9;
    text-decoration: underline;
  }

  html[data-theme="dark"] .section h2 {
    color: #ecf0f1;
    border-bottom-color: #34495e;
  }
  html[data-theme="dark"] .experience-chart p {
    color: #bdc3c7;
  }
  html[data-theme="dark"] .experience-chart .chart-label {
    color: #ecf0f1;
  }
  html[data-theme="dark"] .experience-chart .chart-bar-wrap {
    background: #2c3e50;
  }
  html[data-theme="dark"] .research-interests li {
    color: #bdc3c7;
  }
  html[data-theme="dark"] .research-interests li strong {
    color: #ecf0f1;
  }
  html[data-theme="dark"] .recent-publications li,
  html[data-theme="dark"] .recent-posts li,
  html[data-theme="dark"] .current-directions li {
    color: #bdc3c7;
  }
  html[data-theme="dark"] .recent-publications a,
  html[data-theme="dark"] .recent-posts a {
    color: #8ecdf0;
  }
  html[data-theme="dark"] .recent-publications a:hover,
  html[data-theme="dark"] .recent-posts a:hover {
    color: #b5dff5;
  }
  html[data-theme="dark"] .post-date {
    color: #bdc3c7;
  }
  html[data-theme="dark"] .view-all {
    color: #bdc3c7;
  }
  html[data-theme="dark"] .view-all:hover {
    color: #8ecdf0;
  }
</style>

<div markdown="1">
Lately I've been drawn to world models: AI that learns how the physical world behaves by watching it, and can predict what comes next. That leads to physical AI, where a model has to sense, predict and respond in real time.

My way in is self-supervised learning. I'm adapting [LeJEPA](https://arxiv.org/abs/2511.08544) to 3D images. It learns by predicting how different views of the same image relate, without rebuilding every pixel. The other half is speed: I spent almost three years making models keep up with live video.

I'm at mlHealth 360, where my team and I build models that read brain CT scans and chest X-rays. The live video work was at Endovision, on AI for endoscopy. My first AI work was in 2022 at Mirrorsize, on generative models for virtual try-on.

I came to AI by a longer route, through a degree in civil engineering and then one in business economics.
</div>

<div class="section" markdown="1">
<h2>Recently</h2>

* **2026:** We submitted a paper to MIDL 2027 on segmenting brain hemorrhages from few labels, and an abstract to SIIM 2027. Both are [under review](/publications/).
* **February 2026:** Our chapter on brain CT AI in India came out in the [Compendium on Real World Impact of AI in Health](/publication/2026-02-26-health-ai-compendium).
</div>

<div class="section current-directions">
  <h2>Working on Now</h2>
  <ul>
    <li>World models, and how JEPA-style prediction leads to them</li>
    <li>Adapting LeJEPA to 3D images</li>
    <li>Learning from few labels</li>
  </ul>
</div>

<div class="section experience-chart">
  <h2>What I've Worked On</h2>
  <p>Roughly how long I have spent in each area since 2022. They overlap.</p>

  <div class="chart-row">
    <div class="chart-label">Computer vision</div>
    <div class="chart-bar-wrap">
      <div class="chart-bar bar-vision">4+ yrs</div>
    </div>
  </div>

  <div class="chart-row">
    <div class="chart-label">Medical imaging</div>
    <div class="chart-bar-wrap">
      <div class="chart-bar bar-medical">4 yrs</div>
    </div>
  </div>

  <div class="chart-row">
    <div class="chart-label">Real-time video AI</div>
    <div class="chart-bar-wrap">
      <div class="chart-bar bar-realtime">3 yrs</div>
    </div>
  </div>

  <div class="chart-row">
    <div class="chart-label">Multimodal AI</div>
    <div class="chart-bar-wrap">
      <div class="chart-bar bar-multimodal">2 yrs</div>
    </div>
  </div>

  <div class="chart-row">
    <div class="chart-label">Self-supervised</div>
    <div class="chart-bar-wrap">
      <div class="chart-bar bar-ssl">1 yr</div>
    </div>
  </div>

  <div class="chart-row">
    <div class="chart-label">Protein / BioML</div>
    <div class="chart-bar-wrap">
      <div class="chart-bar bar-protein">&lt;1 yr</div>
    </div>
  </div>
</div>

<div class="section research-interests">
  <h2>Research Interests</h2>
  <ul>
    <li><strong>World Models</strong>: predicting how a scene changes, in a learned representation instead of in pixels</li>
    <li><strong>Physical AI</strong>: models that sense the real world through cameras and scanners, and respond in time</li>
    <li><strong>Representation Learning</strong>: self-supervised learning, JEPA and masked-image modelling</li>
    <li><strong>Multimodal Learning</strong>: combining vision, language and biological data</li>
    <li><strong>Deep Tech</strong>: long-horizon research where AI meets hardware, medicine and biology</li>
  </ul>
</div>

<div class="section recent-publications">
  <h2>Publications</h2>
  <ul>
    {% assign sorted_pubs = site.publications | sort: 'date' | reverse %}
    {% for publication in sorted_pubs limit:5 %}
      <li><a href="{{ publication.url }}">{{ publication.title }}</a></li>
    {% endfor %}
    {% if site.publications.size == 0 %}
      <li><em>No publications found.</em></li>
    {% endif %}
  </ul>
  <a href="/publications/" class="view-all">View All Publications →</a>
</div>

<div class="section recent-posts">
  <h2>Writing</h2>
  <ul>
    {% for post in site.posts limit:5 %}
      <li><a href="{{ post.url }}">{{ post.title }}</a><span class="post-date">({{ post.date | date: "%B %d, %Y" }})</span></li>
    {% endfor %}
    {% if site.posts.size == 0 %}
      <li><em>No blog posts found.</em></li>
    {% endif %}
  </ul>
  <a href="/year-archive/" class="view-all">View All Posts →</a>
</div>
