---
layout: default
title: Publications
---
<p class="lead">Bold indicates Yongnam Jung. + indicates equal contribution.</p>

<h2 class="section">Peer-Reviewed Journal Articles</h2>
<ol class="pubs numbered" reversed>
{% for p in site.data.publications.journals %}{% include pub.html p=p %}{% endfor %}
</ol>

<h2 class="section">Peer-Reviewed Conference Proceedings</h2>
<ol class="pubs numbered" reversed>
{% for p in site.data.publications.proceedings %}{% include pub.html p=p %}{% endfor %}
</ol>

<h2 class="section">Refereed Conference Presentations</h2>
<ul class="pubs">
{% for p in site.data.publications.presentations %}{% include pub.html p=p %}{% endfor %}
</ul>
