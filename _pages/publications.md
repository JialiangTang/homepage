---
title: "Publications"
layout: gridlay
sitemap: false
permalink: /publications/
scholar:
  bibliography_list_attributes: {}
  sort_by: year, month, eprint
---

## Publications

<input type="text" class="pub-search" id="pubSearch" placeholder="Filter by title, author, or year...">

<div class="section-card" id="pubList">
<h3>Preprints</h3>

{% bibliography --query @misc %}

<h3>Refereed Journal Articles</h3>

{% bibliography --query @article %}

<h3>Refereed Conference Proceedings</h3>

{% bibliography --query @inproceedings %}
</div>
