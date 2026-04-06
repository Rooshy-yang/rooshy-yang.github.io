---
title: News
permalink: /news/
---

<h1 class="page-title">News</h1>
<p class="page-subtitle">
  Research updates, paper releases, and recent milestones.
</p>

<section class="section">
  <h2>Recent Updates</h2>
  <p class="section-intro">
    A lightweight timeline of recent papers, research directions, and project
    milestones.
  </p>
  <ul class="news-list card-list">
    {% for item in site.data.news %}
      <li>
        <strong>{{ item.date }}</strong><br>
        <span>{{ item.text }}</span>
      </li>
    {% endfor %}
  </ul>
</section>

<p class="muted">
  This page can be updated over time with new papers, project releases, invited
  talks, awards, internships, and other milestones.
</p>
