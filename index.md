---
title: Home
permalink: /
---

<section class="hero">
  <div class="hero-copy">
    <h1 class="hero-name">{{ site.name }}</h1>
    <p class="hero-role">{{ site.role }}, {{ site.affiliation_short }}</p>
    <p>
      I'm a Ph.D. student at the Hong Kong University of Science and Technology
      (2023–present). Previously, I received my bachelor's degree in Computer
      Science from Harbin Institute of Technology (2019–2023).
      I study how to build real-robot reinforcement learning systems that can
      be deployed quickly, generalize across tasks and environments, scale with
      data and interaction, and automate continual improvement on physical
      hardware.
    </p>
    <p class="hero-career">
      Expected Ph.D. completion in {{ site.expected_graduation }}.
      {{ site.career_note | strip }}
    </p>
    <p class="hero-links-inline">
      {% if site.email != "" %}
        <a href="mailto:{{ site.email }}">{{ site.email }}</a> |
      {% endif %}
      <a href="{{ site.scholar_url }}">{{ site.google_scholar_label }}</a> |
      <a href="https://github.com/{{ site.github_username }}">GitHub</a> |
      <a href="{{ '/publications/' | relative_url }}">Publications</a> |
      <a href="{{ '/news/' | relative_url }}">News</a>
    </p>
  </div>

  <aside class="hero-portrait">
    {% if site.profile_image != "" %}
      <img class="profile-image" src="{{ site.profile_image | relative_url }}" alt="Portrait of {{ site.name }}">
    {% else %}
      <div class="profile-avatar" aria-hidden="true">RY</div>
    {% endif %}
  </aside>
</section>

<section class="section">
  <h2>Research Highlights</h2>

  {% assign topics = site.data.research_topics | sort: "order" | reverse %}
  {% for topic in topics %}
    <article class="research-theme">
      <header class="research-theme-header">
        <div class="research-theme-heading">
          {% if topic.time_slot %}
            <span class="research-theme-slot">{{ topic.time_slot }}</span>
          {% endif %}
          <h3 class="research-theme-title">{{ topic.title }}</h3>
        </div>
        <p class="research-theme-summary">{{ topic.summary | strip }}</p>
      </header>

      <ul class="publication-list publication-featured">
        {% for paper_title in topic.papers %}
          {% for pub in site.data.publications %}
            {% if pub.title == paper_title %}
              {% include publication-item.html pub=pub badge=pub.year %}
            {% endif %}
          {% endfor %}
        {% endfor %}
      </ul>
    </article>
  {% endfor %}

  <p class="research-theme-footer">
    <a href="{{ '/publications/' | relative_url }}">View full publication list</a>
  </p>
</section>
