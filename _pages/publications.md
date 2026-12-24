---
layout: archive
title: "Publications"
permalink: /publications/
wide: true
description: "Peer-reviewed publications and preprints by Md Selim Sarowar across 3D computer vision, 6D pose estimation, vision-language-action models, and robot learning."
---

{% assign pubs = site.data.publications %}
{% assign total = pubs | size %}
{% comment %}"out" means published or accepted; preprints and patents never count as papers that are out.{% endcomment %}
{% assign prepcount = 0 %}{% assign patents = 0 %}{% assign out = 0 %}{% assign review = 0 %}
{% assign q1_out = 0 %}{% assign q1_review = 0 %}{% assign flag_out = 0 %}{% assign flag_review = 0 %}{% assign flag_ws = 0 %}
{% for pub in pubs %}
  {% assign is_q1 = false %}{% if pub.impact contains "SCIE-Q1" %}{% assign is_q1 = true %}{% endif %}
  {% if pub.type == "patent" %}{% assign patents = patents | plus: 1 %}
  {% elsif pub.status == "In Preparation" %}{% assign prepcount = prepcount | plus: 1 %}
  {% elsif pub.status == "Under Review" %}
    {% assign review = review | plus: 1 %}
    {% if is_q1 %}{% assign q1_review = q1_review | plus: 1 %}{% endif %}
    {% if pub.rank %}{% assign flag_review = flag_review | plus: 1 %}{% endif %}
  {% elsif pub.type != "preprint" %}
    {% assign out = out | plus: 1 %}
    {% if is_q1 %}{% assign q1_out = q1_out | plus: 1 %}{% endif %}
    {% if pub.rank and pub.type == "workshop" %}{% assign flag_ws = flag_ws | plus: 1 %}
    {% elsif pub.rank %}{% assign flag_out = flag_out | plus: 1 %}{% endif %}
  {% endif %}
{% endfor %}
{% assign years = pubs | map: "year" | uniq %}

<div class="stat-row reveal">
  <div class="stat"><div class="stat__num">{{ out }}</div><div class="stat__label">Published or Accepted</div></div>
  <div class="stat"><div class="stat__num">{{ review }}</div><div class="stat__label">Under Review</div></div>
  <div class="stat"><div class="stat__num">{{ flag_out }}</div><div class="stat__label">Flagship Conference (A* &amp; A Rank)</div><div class="stat__note">accepted, plus {{ flag_ws }} workshop paper and {{ flag_review }} under review</div></div>
  <div class="stat"><div class="stat__num">{{ q1_out }}</div><div class="stat__label">SCIE-Q1 Journals</div><div class="stat__note">published, plus {{ q1_review }} under review</div></div>
  <div class="stat"><div class="stat__num">{{ patents }}</div><div class="stat__label">Patents</div></div>
  {% if prepcount > 0 %}<div class="stat"><div class="stat__num">{{ prepcount }}</div><div class="stat__label">In Preparation</div></div>{% endif %}
</div>

<div class="pub-toolbar">
  <div class="pub-toolbar__top">
    <div class="pub-search">
      <i class="fas fa-search" aria-hidden="true"></i>
      <input id="pub-search" type="search" placeholder="Search title, author, or venue…" aria-label="Search publications">
    </div>
    <div class="pub-showing" aria-live="polite">Showing <strong id="pub-shown">{{ total }}</strong> / {{ total }}</div>
  </div>
  <div class="filter-chips" data-group="type" role="group" aria-label="Filter by type">
    <button class="filter-chip is-active" data-value="all" type="button">All Types</button>
    <button class="filter-chip" data-value="conference" type="button">Conference</button>
    <button class="filter-chip" data-value="journal" type="button">Journal</button>
    <button class="filter-chip" data-value="preprint" type="button">Preprint</button>
    <button class="filter-chip" data-value="workshop" type="button">Workshop</button>
    <button class="filter-chip" data-value="patent" type="button">Patent</button>
    <button class="filter-chip" data-value="lead" type="button"><i class="fas fa-star filter-chip__star" aria-hidden="true"></i> First / Lead Author</button>
    <button class="filter-chip" data-value="q1" type="button">Q1</button>
    <button class="filter-chip" data-value="toprank" type="button">A*/A</button>
  </div>
  <div class="pub-toolbar__row">
  <div class="filter-chips filter-chips--years" data-group="year" role="group" aria-label="Filter by year">
    <button class="filter-chip is-active" data-value="all" type="button">All Years</button>
    {% for y in years %}<button class="filter-chip" data-value="{{ y }}" type="button">{{ y }}</button>{% endfor %}
  </div>
  <div class="filter-chips filter-chips--status" data-group="status" role="group" aria-label="Filter by status">
    <button class="filter-chip is-active" data-value="all" type="button">Any Status</button>
    <button class="filter-chip" data-value="out" type="button">Published / Accepted</button>
    <button class="filter-chip" data-value="review" type="button">Under Review</button>
  </div>
  <div class="pub-actions">
    <button class="pub-action" id="pub-order" type="button" aria-pressed="false" title="Switch between newest-first and oldest-first">
      <i class="fas fa-sort-amount-down" aria-hidden="true"></i> <span class="pub-order__label">Newest first</span>
    </button>
    <button class="pub-action" id="pub-copy-all" type="button" title="Copy the BibTeX of every publication currently shown">
      <i class="fas fa-quote-right" aria-hidden="true"></i> <span class="js-copy-label">Copy BibTeX</span>
    </button>
    <button class="pub-action" id="pub-reset" type="button" disabled title="Clear the search box and every active filter">
      <i class="fas fa-undo" aria-hidden="true"></i> Reset
    </button>
  </div>
  </div>
</div>

<div id="pub-list">
{% for y in years %}
  {% assign y_total = pubs | where: "year", y | size %}
  <section class="pub-year-section" data-year="{{ y }}">
    <h2 class="pub-year">{{ y }} <span class="pub-year__count">{{ y_total }}</span></h2>
    <div class="pub-grid">
    {% for pub in pubs %}{% if pub.year == y %}{% include pub-card.html pub=pub %}{% endif %}{% endfor %}
    </div>
  </section>
{% endfor %}
</div>
<p class="pub-empty" id="pub-empty">No publications match your filters.</p>
<p class="pub-legend text-muted reveal">* Corresponding author &nbsp;·&nbsp; † Equal contribution</p>
