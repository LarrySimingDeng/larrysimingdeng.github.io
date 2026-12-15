---
layout: page
permalink: /publications/index.html
title: Publications
description: "Publications – Siming Deng"
---

## Publications

<ul class="publication-archive" role="list">
  {% for paper in site.data.publications %}
  <li>
    <p class="paper-info">
      <a class="paper-title" href="{{ paper.url }}">
        {{ paper.title | escape }}
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M5 19 19 5M6 5h13v13"/>
        </svg>
      </a><br>
      <span class="paper-authors">{{ paper.authors | escape | replace: 'Siming Deng', '<strong>Siming Deng</strong>' }}</span><br>
      <em class="paper-venue">{{ paper.venue | escape }}, {{ paper.year }}.</em>
      <span class="paper-details">({{ paper.index }}{% if paper.quartile %}, <strong class="paper-quartile">JCR: {{ paper.quartile }}</strong>{% endif %}, {{ paper.authorship | escape }}{% if paper.award %}, <span class="paper-award">{{ paper.award | escape }}</span>{% endif %})</span>
    </p>
  </li>
  {% endfor %}
</ul>

---
