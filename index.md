---
layout: default
title: About
---
<div class="home">
{% include profile.html %}

<section class="home-body" markdown="1">

**Yongnam Jung** is an Assistant Professor at Soongsil University and a communication scholar whose research examines the evolving relationship between humans, artificial intelligence, and digital markets. Her work focuses on three interconnected areas: **Human-AI Interaction, Algorithmic Systems, and AI-Mediated Markets**. She investigates how people perceive and trust generative AI, how AI systems reproduce and amplify human biases, and how AI-driven information environments transform the visibility and recommendation of products and brands.

Her research is shaped by an interdisciplinary perspective that combines academic inquiry in communication and media psychology with practical experience in data-driven marketing and customer analytics. Before pursuing her academic career, she spent more than ten years at **Samsung Electronics** in roles spanning system software engineering, technology alliances, big data, and marketing, where she gained firsthand experience in leveraging big data, customer insights, and analytics to inform marketing strategies and business decisions across Korea and the United States. This industry experience continues to inform her academic interests, particularly in understanding how emerging technologies reshape consumer behavior, organizational strategies, and market competition. She received her Ph.D. in Mass Communication from **Pennsylvania State University**, where she studied under Dr. S. Shyam Sundar.

Ultimately, her research aims to advance a human-centered understanding of AI while connecting theoretical insights with real-world challenges. By bringing together communication theory, computational research methods, and industry-informed perspectives, she seeks to understand not only how AI changes the way people communicate and make decisions, but also how it transforms the ways organizations compete, communicate, and engage with consumers.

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
