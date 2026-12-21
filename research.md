---
layout: default
title: Research Interest
permalink: /research/
---
<p class="lead research-question">How does AI reshape human behavior, information environments, and markets?</p>
<p>My research examines how artificial intelligence transforms human communication, information environments, and market dynamics. I investigate how people perceive and trust generative AI, how algorithmic systems reproduce and shape social biases, and how AI-mediated platforms influence information visibility, product recommendations, and consumer decision-making.</p>
<p>Bridging communication research, computational methods, and data-driven marketing, my work seeks to understand the societal and market implications of emerging AI technologies. Drawing on both academic inquiry and industry experience in data-driven marketing and customer analytics, I aim to connect theoretical insights with real-world challenges in the evolving AI ecosystem.</p>

{% for area in site.data.research %}
<section class="area" id="area-{{ area.number }}">
  <div class="area-head">
    <span class="area-num">0{{ area.number }}</span>
    <div>
      <h2 class="area-title">{{ area.title }}</h2>
      <p class="area-short">{{ area.short }}</p>
    </div>
  </div>
  <p>{{ area.description }}</p>
  <div class="chips">{% for t in area.topics %}<span class="chip">{{ t }}</span>{% endfor %}</div>
  <div class="area-cols">
    <div>
      <h4>Ongoing Projects</h4>
      <ul>{% for p in area.projects %}<li>{{ p.name }}{% if p.description %}: {{ p.description }}{% endif %}</li>{% endfor %}</ul>
    </div>
    <div>
      <h4>Selected Work</h4>
      <ul>{% for s in area.selected %}<li>{{ s | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>{% endfor %}</ul>
    </div>
  </div>
</section>
{% endfor %}
