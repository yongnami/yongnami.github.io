---
layout: default
title: Research
---
<p class="lead research-question">How does AI reshape human behavior, information environments, and markets?</p>
<p>My research sits at the intersection of <strong>human-centered AI, digital markets, and communication</strong>. Grounded in communication science and informed by years of industry practice in data-driven marketing, I study both how AI changes the way people make judgments and how it changes the way organizations reach people. My work is organized around three connected areas.</p>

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
