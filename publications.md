---
title: Publications
---

# Publications

<div class="jump-nav">
  <a href="#conference">Conference</a>
  <a href="#journal">Journal</a>
</div>

<h2 id="conference">Conference Publications</h2>

{% assign conf = site.data.publications | where: 'type', 'conference' %}
{% assign years = conf | map: 'year' | uniq | sort | reverse %}
{% for y in years %}
<div class="year-group">
  <h3>{{ y }}</h3>
  {% assign pubs = conf | where: 'year', y %}
  {% for pub in pubs %}
  <div class="pub-card{% if pub.image %} has-image{% endif %}">
    {% if pub.image %}<img class="pub-figure" src="{{ pub.image | uri_escape | relative_url }}" alt="">{% endif %}
    <div class="pub-body">
      <div class="pub-title">{{ pub.title }}</div>
      <div class="pub-meta">{{ pub.authors }}</div>
      <div class="pub-meta">{{ pub.venue }}</div>
      {% if pub.pdf %}<div class="pub-links"><a href="{{ pub.pdf | uri_escape | relative_url }}">PDF</a></div>{% endif %}
    </div>
  </div>
  {% endfor %}
</div>
{% endfor %}

<h2 id="journal">Journal Publications</h2>

<p class="journal-metrics-note">IF refers to the 2025 Journal Impact Factor from official publisher sources, checked on December 4, 2026. MTAP papers instead show the latest JIF available on their online publication date, labeled with its reference year and "at publication". Only verified JCR Q1 status is shown; quartiles depend on the subject category. IF values of 10 or higher are highlighted.</p>

{% assign journal = site.data.publications | where: 'type', 'journal' %}
{% assign years = journal | map: 'year' | uniq | sort | reverse %}
{% for y in years %}
<div class="year-group">
  <h3>{{ y }}</h3>
  {% assign pubs = journal | where: 'year', y %}
  {% for pub in pubs %}
  <div class="pub-card{% if pub.image %} has-image{% endif %}">
    {% if pub.image %}<img class="pub-figure" src="{{ pub.image | uri_escape | relative_url }}" alt="">{% endif %}
    <div class="pub-body">
      <div class="pub-title">{{ pub.title }}</div>
      <div class="pub-meta">{{ pub.authors }}</div>
      <div class="pub-meta">{{ pub.venue }}</div>
      {% include journal-metrics.html journal=pub.journal publication=pub %}
      {% if pub.pdf %}<div class="pub-links"><a href="{{ pub.pdf | uri_escape | relative_url }}">PDF</a></div>{% endif %}
    </div>
  </div>
  {% endfor %}
</div>
{% endfor %}
