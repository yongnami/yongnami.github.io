---
layout: default
title: Research
---
<p class="lead research-question">How does AI reshape human behavior, information environments, and markets?</p>
<h2 class="section">Why This Research</h2>
<p>My interest in this field grew out of my own career. Before pursuing an academic path, I spent more than a decade at Samsung Electronics, moving from system software engineering into big data and data-driven marketing. There I gained firsthand experience in leveraging big data, customer insights, and analytics to inform marketing strategies and business decisions. I also saw how quickly new technologies change what consumers see and choose, and how differently industry and academia approach the same questions. That experience continues to drive my research, particularly my interest in how emerging technologies reshape consumer behavior, organizational strategies, and market competition.</p>
<p>My research is therefore shaped by an interdisciplinary perspective that combines academic inquiry in communication and media psychology with practical experience in data-driven marketing and customer analytics.</p>
<p>Ultimately, my research aims to advance a human-centered understanding of AI while connecting theoretical insights with real-world challenges. By bringing together communication theory, computational research methods, and industry-informed perspectives, I seek to understand not only how AI changes the way people communicate and make decisions, but also how it transforms the ways organizations compete, communicate, and engage with consumers. This work is organized around three connected areas.</p>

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
