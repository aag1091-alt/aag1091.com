---
layout: default
title: All Experiments
permalink: /experiments/
---

<div class="blog-page">
  <h1>All Experiments</h1>
  <p class="page-lead">Select a title for project notes or a web address to open the live project.</p>

  <div id="search" class="search-box" role="search">
    <label for="experiment-search" class="visually-hidden">Search experiments</label>
    <input type="search" id="experiment-search" placeholder="Search experiments…" aria-label="Search experiments">
  </div>

  <ul id="experiment-list" class="post-list blog-list">
    {% include experiment-list.html %}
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
      var host = item.querySelector(".experiment-link");
      var show = !q || (host && host.hostname.indexOf(q) !== -1) || title.indexOf(q) !== -1 || excerpt.indexOf(q) !== -1;
      item.style.display = show ? '' : 'none';
      if (show) visible++;
    });
    if (noResults) noResults.hidden = visible > 0;
  });
})();
</script>
