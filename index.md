---
layout: default
title: About
---
<div class="home">
{% include profile.html %}

<section class="home-body" markdown="1">

**Yongnam Jung** is an Assistant Professor at Soongsil University and a communication scholar whose research examines the evolving relationship between humans, artificial intelligence, and digital markets. Her work focuses on three interconnected areas: **Human-AI Interaction, Algorithmic Systems, and AI-Mediated Markets**. She investigates how people perceive and trust generative AI, how AI systems reproduce and amplify human biases, and how AI-driven information environments transform the visibility and recommendation of products and brands.

Before pursuing her academic career, she spent more than ten years at **Samsung Electronics** in roles spanning system software engineering, technology alliances, big data, and marketing, leading projects in customer analytics and data-driven campaign evaluation across Korea and the United States. She received her Ph.D. in Mass Communication from **Pennsylvania State University**, where she studied under Dr. S. Shyam Sundar, her M.A. in Advertising and Public Relations from the **University of Texas at Austin**, and her B.S. in Information Electronics Engineering from **Ewha Womans University**.

<h2 class="section">Research Areas</h2>

<div class="area-list">
{% for area in site.data.research %}
<a class="area-item" href="{{ '/research/' | relative_url }}#area-{{ area.number }}">
  <span class="area-num">0{{ area.number }}</span>
  <span><strong>{{ area.title }}</strong><br><span class="muted">{{ area.short }}</span></span>
</a>
{% endfor %}
</div>

<h2 class="section">Selected Publications</h2>

<ul class="pubs">
{% for p in site.data.publications.journals limit:3 %}{% include pub.html p=p %}{% endfor %}
{% for p in site.data.publications.proceedings limit:1 %}{% include pub.html p=p %}{% endfor %}
</ul>

[All publications →](/publications/){: .more}

</section>
</div>
