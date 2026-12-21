---
layout: default
title: About
---
<div class="home">
{% include profile.html %}

<section class="home-body" markdown="1">

**Yongnam Jung** is an Assistant Professor at Soongsil University whose work sits at the intersection of **human-AI interaction, communication technology, and digital marketing**. Her research focuses on how people respond to AI-generated and AI-labeled content in online environments, and how their interactions with AI shape trust.

Before entering academia, she spent more than ten years at **Samsung Electronics** in roles spanning system software engineering, technology alliances, and marketing data science, leading projects in customer analytics and data-driven campaign evaluation across Korea and the United States. She received her Ph.D. in Mass Communication from **Pennsylvania State University**, advised by Dr. S. Shyam Sundar.

<h2 class="section">Research Interests</h2>

- Trust in AI-generated content and AI labeling
- Human-AI interaction and large language models
- Privacy, interactivity, and user experience
- Misinformation and digital media literacy
- Data-driven marketing and consumer psychology

<h2 class="section">Selected Publications</h2>

<ul class="pubs">
{% for p in site.data.publications.journals limit:3 %}{% include pub.html p=p %}{% endfor %}
{% for p in site.data.publications.proceedings limit:1 %}{% include pub.html p=p %}{% endfor %}
</ul>

[All publications →](/publications/){: .more}

</section>
</div>
