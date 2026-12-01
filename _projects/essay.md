---
layout: project
title: MAE 4300 Essay
published: true
essay_pdf: /assets/essay.pdf
---

{% assign essay_file = site.static_files | where: 'path', page.essay_pdf | first %}
{% if essay_file %}
{% assign essay_url = page.essay_pdf | relative_url %}
<p><<a
          class="pdf-link"
          href="{{ '/assets/MAE4300PortfolioEssay.pdf' | relative_url }}"
          target="_blank"
          rel="noopener noreferrer"
        >
          View / Download Report></p>
<iframe src="{{ essay_url }}" title="{{ page.title | escape }} (PDF)" style="width: 100%; height: 75vh; border: 1px solid #ccc;"></iframe>
{% else %}
<p>The essay PDF is at this link.</p>
{% endif %}
