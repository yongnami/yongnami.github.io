---
layout: default
title: About
---
<div class="home">
{% include profile.html %}

<section class="home-body" markdown="1">

**Yongnam Jung** is an Assistant Professor at Soongsil University. A communication scholar working at the intersection of **human-centered AI, digital markets, and communication**, she studies how AI reshapes human behavior, information environments, and markets. Her research centers on how people perceive, trust, and respond to AI-generated and AI-labeled content, and extends to how algorithmic systems reproduce human biases and how generative AI is changing the way brands reach consumers.

Before entering academia, she spent more than ten years at **Samsung Electronics** in roles spanning system software engineering, technology alliances, big data, and marketing, leading projects in customer analytics and data-driven campaign evaluation across Korea and the United States. That experience shapes her research agenda: she aims to bridge the different ways industry and academia see emerging issues such as generative engine optimization (GEO). She received her Ph.D. in Mass Communication from **Pennsylvania State University**, advised by Dr. S. Shyam Sundar.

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
