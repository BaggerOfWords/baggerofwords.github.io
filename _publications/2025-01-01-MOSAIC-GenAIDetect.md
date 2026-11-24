---
title: "MOSAIC at GenAI Detection Task 3: Zero-Shot Detection Using an Ensemble of Models"
collection: publications
permalink: /publication/2025-01-01-MOSAIC-GenAIDetect
date: 2025-01-01
venue: "GenAIDetect Workshop @ COLING 2025"
category: conferences   # conferences | manuscripts | books
authors: "Matthieu Dubois, François Yvon, Pablo Piantanida"
paperurl: https://aclanthology.org/2025.genaidetect-1.44/
code: https://github.com/BaggerOfWords/COLING-2025-Workshop-on-MGT-Detection-Task-3
bibtex: |
  @inproceedings{dubois-etal-2025-mosaic,
      title = "{MOSAIC} at {GENAI} Detection Task 3 : Zero-Shot Detection Using an Ensemble of Models",
      author = "Dubois, Matthieu  and
        Yvon, Fran{\c{c}}ois  and
        Piantanida, Pablo",
      editor = "Alam, Firoj  and
        Nakov, Preslav  and
        Habash, Nizar  and
        Gurevych, Iryna  and
        Chowdhury, Shammur  and
        Shelmanov, Artem  and
        Wang, Yuxia  and
        Artemova, Ekaterina  and
        Kutlu, Mucahid  and
        Mikros, George",
      booktitle = "Proceedings of the 1st {W}orkshop on {G}en{AI} Content Detection ({G}en{AID}etect)",
      month = jan,
      year = "2025",
      address = "Abu Dhabi, UAE",
      publisher = "International Conference on Computational Linguistics",
      url = "https://aclanthology.org/2025.genaidetect-1.44/",
      pages = "371--376"
  }
abstract: >
  MOSAIC introduces a new ensemble approach that combines several detector models to spot AI-generated texts. The method enhances the reliability of detection by integrating insights from multiple models, thus addressing the limitations of using a single detector model which often results in performance brittleness. This approach also involves using a theoretically grounded algorithm to minimize the worst-case expected encoding size across models, thereby optimizing the detection process. In this submission, we report evaluation results on the RAID benchmark, a comprehensive English-centric testbed for machine-generated texts. These results were obtained in the context of the “Cross-domain Machine-Generated Text Detection” shared task. We show that our model can be competitive for a variety of domains and generator models, but that it can be challenged by adversarial attacks and by changes in the text generation strategy.
---
