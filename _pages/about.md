---
layout: archive
title: "Matthieu Dubois"
permalink: /
author_profile: true
description: "Matthieu Dubois — PhD in NLP (Sorbonne Université, ISIR). Research on detecting and evaluating LLM-generated text. Open to roles in LLM evaluation and text generation."
---

## About me

My research is about how we evaluate what language models write. During my PhD at ISIR (Sorbonne Université), supervised by [François Yvon](https://fyvo.github.io/) and [Pablo Piantanida](https://pablo-piantanida.org/), I worked on detecting machine-generated text and then on a question I find more useful: how much of a text's content comes from the model, and how much from the person who prompted it. I defended my thesis in November 2026.

**I'm looking for roles** in LLM evaluation, text generation, and understanding how AI was involved in producing a text, and I'm willing to relocate. Get in touch at duboism [at] isir.upmc.fr, or see my [CV]({{ '/cv/' | relative_url }}) ([PDF]({{ '/files/Matthieu_Dubois_CV.pdf' | relative_url }})).

### Research highlights
- **Robust detection with several models.** [MOSAIC]({{ '/publications/2025-07-30-MOSAIC' | relative_url }}) (Findings of ACL 2025) combines several LLMs into one information-theoretic detector, so detection no longer depends on picking the right scoring model.
- **How decoding affects detectors.** A [study of 37 decoding configurations]({{ '/publication/2025-11-04-Sampling-Detection' | relative_url }}) (Findings of EMNLP 2025) shows that small changes such as temperature or repetition penalty can drop detector AUROC from near-perfect to chance. The dataset and code are public.
- **From "who wrote it?" to "how much was the model told?"** [Self-Conditioning]({{ '/publication/2026-09-23-How-Much-Were-You-Told' | relative_url }}) (AI for Meta-Science workshop @ NeurIPS 2026) measures how much outside information a text carries. It separates fully AI-delegated peer reviews from AI-polished ones with AUC up to 1.0, without labelled data.

More broadly, I'm interested in anything related to text generation, such as output diversity and model idiosyncrasies.


## News
- **Dec 2026** — *How Much Were You Told?* will be presented at the [AI for Meta-Science workshop](https://ai4metascience.org/) at NeurIPS 2026 in Paris (13 Dec, non-archival). An extended version is in preparation.
- **Nov 2026** — Defended my PhD, *Identifying Artificial Texts*, at Sorbonne Université, supervised by François Yvon and Pablo Piantanida. Slides: [interactive]({{ '/files/defense-slides/' | relative_url }}) · [PDF]({{ '/files/Dubois_defense.pdf' | relative_url }})
- **Sep 2026** — New preprint: [How Much Were You Told? Measuring External Information in Peer Reviews]({{ '/publication/2026-09-23-How-Much-Were-You-Told' | relative_url }})

## Recent Publications
{% assign pubs = site.publications | sort: 'date' | reverse | slice: 0, 3 %}
{% if pubs.size > 0 %}
{% for pub in pubs %}
- [{{ pub.title }}]({{ pub.url | relative_url }}){% if pub.venue %} — *{{ pub.venue }}*{% endif %}{% if pub.date %} ({{ pub.date | date: "%Y" }}){% endif %}{% if pub.authors %}<br/><small>{{ pub.authors }}</small>{% endif %}
{% endfor %}
[View all publications →]({{ '/publications/' | relative_url }}){: .pf-more}
{% else %}
_No publications yet._
{% endif %}

## Recent Talks
{% assign talks = site.talks | sort: 'date' | reverse | slice: 0, 3 %}
{% if talks.size > 0 %}
{% for talk in talks %}
- [{{ talk.title }}]({{ talk.url | relative_url }}){% if talk.event or talk.venue %} — *{{ talk.event | default: talk.venue }}*{% endif %}{% if talk.date %} ({{ talk.date | date: "%b %Y" }}){% endif %}{% if talk.location %}<br/><small>{{ talk.location }}</small>{% endif %}
{% endfor %}
[View all talks →]({{ '/talks/' | relative_url }}){: .pf-more}
{% else %}
_No talks yet._
{% endif %}
