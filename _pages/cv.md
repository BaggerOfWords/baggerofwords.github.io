---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download my CV (PDF)]({{ '/files/Matthieu_Dubois_CV.pdf' | relative_url }}){: .btn .btn--primary target="_blank" rel="noopener" }


Research experience
======
**PhD researcher, ISIR, Sorbonne Université & CNRS**, Paris — *2023 – 2026*<br/>
Supervised by [François Yvon](https://fyvo.github.io/) (CNRS) and [Pablo Piantanida](https://pablo-piantanida.org/) (CentraleSupélec). Thesis: *Identifying Artificial Texts*, defended 13 November 2026.

* **MOSAIC: detecting AI text with several models at once** ([Findings of ACL 2025]({{ '/publications/2025-07-30-MOSAIC' | relative_url }}) · [code](https://github.com/BaggerOfWords/MOSAIC))<br/>
  The performance of zero-shot detectors depends heavily on the fixed language models they use to score text. MOSAIC combines several models, reweighting them at every token, which makes detection robust across generators and domains.
* **How decoding choices affect detectors** ([Findings of EMNLP 2025]({{ '/publication/2025-11-04-Sampling-Detection' | relative_url }}) · [code](https://github.com/BaggerOfWords/Sampling-and-Detection))<br/>
  A systematic study of 37 decoding configurations (temperature, top-k, top-p, repetition penalty, typical and eta sampling). Small changes to these settings can drop detector AUROC from near-perfect to chance. I traced the failures to divergences between the generating and scoring distributions and released the dataset and code.
* **Self-Conditioning: how much was the model told?** ([AI for Meta-Science workshop @ NeurIPS 2026, non-archival]({{ '/publication/2026-09-23-How-Much-Were-You-Told' | relative_url }}) · [code](https://github.com/BaggerOfWords/Measuring-External-Information); extended version in preparation)<br/>
  This project moves from "who wrote it?" to "how much outside information does it carry?". Self-Conditioning is an unsupervised estimator that compares a text's likelihood with and without hints drawn from the text itself. On peer reviews it separates fully AI-delegated reviews from AI-polished ones with AUC up to 1.0. It is robust to rewording and also applies to student essays and reference letters.

**Research intern, Orange Labs** (Semantic Communications), Grenoble — *2023*<br/>
Supervised by Louis-Adrien Dufrene, Quentin Lampin and Stéphane Coutant.

* Tested whether sending sentence embeddings over a channel, instead of bits (the current paradigm), makes communication more efficient.
* Measured how robust embeddings are to channel noise.
* Quantized embeddings heavily to minimise their size while keeping their meaning.

Teaching
======
**Teaching assistant, [RITAL](https://mind.sorbonne-universite.fr/cours/m1/rital/)** (Information Retrieval and Natural Language Processing), Master MIND, M1, Sorbonne Université — *Spring 2026*

* Led practical sessions for this M1 course on text representations, classification and search engines.
* Graded students' projects and ran their oral examinations.

Education
======
* **Sorbonne Université & CNRS** — PhD in Computer Science, 2023 – 2026
* **Institut Polytechnique de Paris** — Master Year 2, Data Science, 2022 – 2023
  * *Relevant courses:* Natural Language Processing; Advanced Learning for Text and Graph Data; Deep Learning; Optimization for Data Science; Reinforcement Learning; Structured Data: Learning and Prediction; Computer Vision; Data Stream Processing; Law and Ethics of Artificial Intelligence
* **Télécom SudParis** — Diplôme d'ingénieur (French engineering degree), Statistics major, 2020 – 2023
  * *Relevant courses:* Machine Learning, Classification and Data Mining; Data Mining; Applied Statistics; Probability and Statistics; Stochastic Processes; Bayesian Estimation in Markovian Models; Statistics and Data Analysis; Optimization; Scientific Computing; Introduction to Signal Theory; Advanced Signal Processing; Algorithms and Programming Languages
* **Lycée Louis-le-Grand** — Classe préparatoire MPSI/MP\*, 2018 – 2020. Two-year intensive undergraduate programme in mathematics and physics that prepares for the competitive entrance exams of the French *Grandes Écoles*. The star marks the most selective, advanced track.
* **École Centrale de Pékin** (Beijing, China) — first two years of the general engineering cycle, a joint programme of the Centrale-Supélec group and Beihang University, 2016 – 2018

Earlier projects
======
* **2022: Cassiopée research project, Télécom SudParis** (supervisor: Prof. Jérôme Boudy). MCMC-based models for speech signal analysis, taken from choosing the topic through to a poster presentation.
* **2021: Summer internship, Lefebvre-Sarrut Services.** Acronym disambiguation with transformers.

Skills
======
* Spoken languages
  * French - Mother tongue
  * English - Fluent (C2), IELTS 8.5/9
  * Mandarin - Fluent (C1), HSK5 239/300
* Research
  * Machine-generated text detection, LLM evaluation, information theory applied to language models
  * Designing large-scale generation and evaluation experiments
* Tools
  * Python, PyTorch, Hugging Face Transformers
  * Large-scale experiments on a Slurm GPU cluster
  * Fine-tuning pre-trained models, coding transformers from scratch
* Miscellaneous
  * Rock Climbing, 7a+ boulderer (on a good day)
  * Head of Télécom SudParis' international student union from 2021 to 2022

Publications
======
  <ul>{% assign pubs = site.publications | sort: 'date' | reverse %}{% for post in pubs %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks
======
  <ul>{% assign talks = site.talks | sort: 'date' | reverse %}{% for post in talks %}
    {% include archive-single-talk-cv.html %}
  {% endfor %}</ul>
