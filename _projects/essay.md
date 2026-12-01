---
layout: project
title: Essay
published: false
essay_pdf: /assets/essay.pdf
---

{% assign essay_file = site.static_files | where: 'path', page.essay_pdf | first %}
{% if essay_file %}
{% assign essay_url = page.essay_pdf | relative_url %}
<p><a href="{{ essay_url }}">Open essay PDF</a> &middot; <a href="{{ essay_url }}" download>Download PDF</a></p>
<iframe src="{{ essay_url }}" title="{{ page.title | escape }} (PDF)" style="width: 100%; height: 75vh; border: 1px solid #ccc;"></iframe>
{% else %}
<p>The essay PDF is coming soon.</p>
{% endif %}
