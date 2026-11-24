---
title: "MOSAIC : Mélange d'experts pour la détection de textes artificiels"
collection: publications
permalink: /publication/2025-06-30-MOSAIC-TALN
date: 2025-06-30
venue: "TALN 2025 (in French)"
category: conferences   # conferences | manuscripts | books
authors: "Matthieu Dubois, Pablo Piantanida, François Yvon"
paperurl: https://aclanthology.org/2025.jeptalnrecital-taln.31/
code: https://github.com/BaggerOfWords/MOSAIC
bibtex: |
  @inproceedings{dubois-etal-2025-mosaic-melange,
      title = "{MOSAIC} : M{\'e}lange d{'}experts pour la d{\'e}tection de textes artificiels",
      author = "Dubois, Matthieu  and
        Piantanida, Pablo  and
        Yvon, Fran{\c{c}}ois",
      editor = "Bechet, Fr{\'e}d{\'e}ric  and
        Chifu, Adrian-Gabriel  and
        Pinel-sauvagnat, Karen  and
        Favre, Benoit  and
        Maes, Eliot  and
        Nurbakova, Diana",
      booktitle = "Actes des 32{\`e}me Conf{\'e}rence sur le Traitement Automatique des Langues Naturelles ({TALN}), volume 1 : articles scientifiques originaux",
      month = "6",
      year = "2025",
      address = "Marseille, France",
      publisher = "ATALA {\&} ARIA",
      url = "https://aclanthology.org/2025.jeptalnrecital-taln.31/",
      pages = "502--525",
      language = "fra"
  }
abstract: >
  La diffusion auprès du grand public de grands modèles de langue facilite la production de contenus nuisibles, médisants, malhonnêtes ou falsifiés. En réponse, plusieurs solutions ont été proposées pour identifier les textes ainsi produits, en traitant le problème comme une tâche de classification binaire. Les premières approches reposent sur l’analyse d’un document par un modèle détecteur, avec l’hypothèse qu’un faible score de perplexité indique que le contenu est artificiel. Des méthodes plus récentes proposent de comparer les distributions de probabilité calculées par deux modèles. Cependant, s’appuyer sur une paire fixe de modèles peut fragiliser les performances. Nous étendons ces méthodes en combinant plusieurs modèles et en développant une approche théoriquement fondée pour exploiter au mieux chacun d’entre eux.
---

French version of [MOSAIC]({{ '/publications/2025-07-30-MOSAIC' | relative_url }}), presented as an oral at TALN 2025 in Marseille ([talk]({{ '/talks/2025-07-03-talk-TALN' | relative_url }})).
