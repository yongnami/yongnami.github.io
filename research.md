---
layout: default
title: Research
---
<p class="lead">My research examines how people come to trust, or doubt, information produced and mediated by AI, and what that means for platform design, persuasion, and consumer decision making.</p>

{% for group in site.data.research %}
<h2 class="section">{{ group.theme }}</h2>
<p class="muted">{{ group.summary }}</p>
<div class="cards">
  {% for proj in group.projects %}
  <div class="card">
    <h3>{{ proj.name }}</h3>
    {% if proj.description %}<p>{{ proj.description }}</p>{% endif %}
    {% if proj.collaborators %}<p class="muted small">With {{ proj.collaborators }}</p>{% endif %}
  </div>
  {% endfor %}
</div>
{% endfor %}
