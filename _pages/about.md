---
permalink: /
title: "Tengfei Ma (马腾飞)"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

**Assistant Professor of Biomedical Informatics, Stony Brook University**

I am an assistant professor in the Department of [Biomedical Informatics](https://bmi.stonybrookmedicine.edu/), with affiliations in [Computer Science](https://www.cs.stonybrook.edu/) and [AI Innovation Institute (AI3)](https://ai.stonybrook.edu/) at Stony Brook University.

Previously, I was a staff research scientist at IBM T. J. Watson Research Center (2016–2023) and a researcher at IBM Research–Tokyo (2015–2016). I received my Ph.D. from the University of Tokyo, M.S. from Peking University, and B.E. from Tsinghua University.

My research interests include machine learning, natural language processing and biomedical informatics, with a current focus on deep graph learning. 

Organizational Profiles: [BMI](https://bmi.stonybrookmedicine.edu/people/tengfei_ma) · [AI Institute](https://ai.stonybrook.edu/people/faculty/TengfeiMa) · [Google Scholar](https://scholar.google.com/citations?user=9OvNakkAAAAJ&hl=en)

**Email:** Tengfei.Ma (at) stonybrook (dot) edu &nbsp;or&nbsp; Tengfei.Ma (at) stonybrookmedicine (dot) edu

<p class="eyebrow">Research directions</p>
<div class="direction-grid direction-grid--compact">
{% assign directions = site.data.pub_topics | where_exp: "t", "t.direction != false" %}{% for t in directions %}
  <a class="direction-card" href="{{ '/research/' | relative_url }}#{{ t.id }}">
    <span class="direction-card__icon">{% include topic-icon.html icon=t.icon %}</span>
    <span class="direction-card__name">{{ t.name }}</span>
    <span class="direction-card__desc">{{ t.desc }}</span>
  </a>
{% endfor %}
</div>

[More about my research →]({{ '/research/' | relative_url }})

## News & updates

{% include news-list.html limit=6 %}

[All news →]({{ '/news/' | relative_url }})

<div class="connect" markdown="1">

<p class="eyebrow">Let's connect</p>

## Interested in working together?

I welcome collaborations with motivated students and researchers with strong backgrounds in machine learning and mathematics.

In SBU, I take students from CS, BMI and AMS. Students from any of these departments are welcome to contact me regarding collaboration opportunities or RA positions. For master students, unfortunately I do not have RA positions for you, but you are welcome to do an independent study (e.g. CSE593) in my lab for credits. 
</div>
