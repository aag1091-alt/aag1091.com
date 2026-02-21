---
layout: default
title: All Experiments
permalink: /experiments/
---

<div class="blog-page">
  <h1>All Experiments</h1>
  <p class="page-lead">Each experiment is described here and runs on its own subdomain when deployed.</p>

  <div id="search" class="search-box" role="search">
    <label for="experiment-search" class="visually-hidden">Search experiments</label>
    <input type="search" id="experiment-search" placeholder="Search experiments…" aria-label="Search experiments">
  </div>

  <ul id="experiment-list" class="post-list blog-list">
    {% assign sorted = site.experiments | sort: 'date' | reverse %}
    {% for exp in sorted %}
    <li class="post-list-item blog-list-item" data-title="{{ exp.title | downcase }}" data-excerpt="{{ exp.excerpt | strip_html | downcase }}">
      <a href="{{ exp.url | relative_url }}">{{ exp.title }}</a>
      <div class="post-list-meta">
        {% if exp.subdomain %}
        <a href="https://{{ exp.subdomain }}.{{ site.subdomain_base }}" class="experiment-link" target="_blank" rel="noopener">→ {{ exp.subdomain }}.{{ site.subdomain_base }}</a>
        {% endif %}
        <time datetime="{{ exp.date | date_to_xmlschema }}">{{ exp.date | date: "%b %d, %Y" }}</time>
      </div>
      <p class="post-list-excerpt">{{ exp.excerpt | strip_html | truncate: 200 }}</p>
    </li>
    {% endfor %}
  </ul>

  <p id="no-results" class="no-results" hidden>No experiments match your search.</p>
</div>

<script>
(function() {
  var input = document.getElementById('experiment-search');
  var list = document.getElementById('experiment-list');
  var items = list ? list.querySelectorAll('.blog-list-item') : [];
  var noResults = document.getElementById('no-results');
  if (!input || !list) return;

  input.addEventListener('input', function() {
    var q = (this.value || '').trim().toLowerCase();
    var visible = 0;
    items.forEach(function(item) {
      var title = (item.getAttribute('data-title') || '');
      var excerpt = (item.getAttribute('data-excerpt') || '');
      var show = !q || title.indexOf(q) !== -1 || excerpt.indexOf(q) !== -1;
      item.style.display = show ? '' : 'none';
      if (show) visible++;
    });
    if (noResults) noResults.hidden = visible > 0;
  });
})();
</script>
