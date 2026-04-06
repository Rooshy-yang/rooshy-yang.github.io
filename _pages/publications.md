---
title: Publications
permalink: /publications/
---

<h1 class="page-title">Publications</h1>
<p class="page-subtitle">
  Selected publications and recent work in reinforcement learning, embodied AI,
  and vision-language-action models.
</p>

<section class="section">
  <h2>Selected Publications</h2>
  <p class="section-intro">
    Representative papers that are most aligned with my current research
    direction.
  </p>
  <ul class="publication-list publication-featured">
    {% assign selected_publications = site.data.publications | where: "selected", true | sort: "year" | reverse %}
    {% for pub in selected_publications %}
      <li>
        <div class="publication-heading">
          <div class="publication-title">
            {% if pub.url %}
              <a href="{{ pub.url }}">{{ pub.title }}</a>
            {% else %}
              {{ pub.title }}
            {% endif %}
          </div>
          <span class="publication-badge">Selected</span>
        </div>
        <div>{{ pub.authors }}</div>
        <div class="publication-meta">{{ pub.venue }}, {{ pub.year }}</div>
      </li>
    {% endfor %}
  </ul>
</section>

<section class="section">
  <h2>Full List</h2>
  <p class="section-intro">
    A broader list of papers spanning reinforcement learning, embodied
    manipulation, and VLA-related research.
  </p>
  {% assign publications = site.data.publications | sort: "year" | reverse %}
  {% assign current_year = "" %}
  <div class="publication-year-groups">
    {% for pub in publications %}
      {% if pub.year != current_year %}
        {% assign current_year = pub.year %}
        <h3 class="publication-year">{{ current_year }}</h3>
      {% endif %}
      <div class="publication-entry">
        <div class="publication-heading">
          <div class="publication-title">
            {% if pub.url %}
              <a href="{{ pub.url }}">{{ pub.title }}</a>
            {% else %}
              {{ pub.title }}
            {% endif %}
          </div>
          {% if pub.selected %}
            <span class="publication-badge publication-badge-muted">Selected</span>
          {% endif %}
        </div>
        <div>{{ pub.authors }}</div>
        <div class="publication-meta">{{ pub.venue }}</div>
      </div>
    {% endfor %}
  </div>
</section>

<p class="muted">
  For the most up-to-date list, please also see my
  <a href="{{ site.scholar_url }}">Google Scholar profile</a>.
</p>
