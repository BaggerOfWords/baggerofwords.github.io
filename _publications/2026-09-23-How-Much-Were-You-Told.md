---
title: "How Much Were You Told? Measuring External Information in Peer Reviews"
collection: publications
permalink: /publication/2026-09-23-How-Much-Were-You-Told
date: 2026-09-23
venue: "AI for Meta-Science workshop @ NeurIPS 2026 (non-archival)"
category: manuscripts   # conferences | manuscripts | books
authors: "Matthieu Dubois, Pablo Piantanida, François Yvon"
paperurl: https://arxiv.org/abs/2609.28041
code: https://github.com/BaggerOfWords/Measuring-External-Information
bibtex: |
  @misc{dubois2026toldmeasuringexternalinformation,
        title={How Much Were You Told? Measuring External Information in Peer Reviews},
        author={Matthieu Dubois and Pablo Piantanida and François Yvon},
        year={2026},
        eprint={2609.28041},
        archivePrefix={arXiv},
        primaryClass={cs.CL},
        url={https://arxiv.org/abs/2609.28041},
  }
abstract: >
  Conference policies distinguish using Large Language Models (LLMs) to polish one's own review from delegating the critique, but current Artificial Text Detection (ATD) methods largely measure surface form rather than the origin of its content. We instead measure the external information carried by a review: information not explained by the reviewed paper and a generic reviewing instruction. We propose Self-Conditioning, an unsupervised information-theoretic estimator that compares the likelihood of a review under its production context with its likelihood when that context is augmented with hints extracted from the review itself. On the IntelLabs peer-review benchmark, Self-Conditioning separates fully-delegated from machine-polished reviews with AUC up to $1.0$ while remaining largely insensitive to surface rewriting. Moreover, as generators receive increasing amounts of externally-provided information, their scores move monotonically towards the human regime, unlike standard ATD baselines. High-temperature sampling can evade the estimator, but at the cost of output quality.
---

To appear at the [AI for Meta-Science workshop](https://ai4metascience.org/) at NeurIPS 2026 in Paris (13 December 2026). The workshop is non-archival. An extended version of this work is in preparation.
