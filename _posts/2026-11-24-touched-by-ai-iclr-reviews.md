---
title: "AI in ICLR reviews: more help, less delegation"
date: 2026-12-17
permalink: /posts/2026/12/ai-iclr-reviews-report/
og_image: blog/og_iclr-delegated-reviews_2027_selfcond-t90.png
excerpt: "As AI usage in scientific literature is becoming a serious issue, conferences now also have to deal with the presence of LLMs in peer review. We recently developed an unsupervised method to assess whether or not a review has been delegated to an LLM and report its results on about 10k public reviews from each of ICLR 2023, 2026 and 2027."
tags:
  - peer review
  - machine-generated text
  - ICLR 2027
---

## TL;DR
We introduce Self-Conditioning, a method designed to spot reviews delegated to AI systems. We found a clear decrease in reviews delegated to AI at ICLR 2027, going from 1 in 4 to 1 in 6 after ICLR tightened its policy. 

## Intro

Last year, Pangram announced that about one out of five reviews submitted to ICLR 2026 was fully AI-generated, while over half of them showed some form of AI involvement. Along with many complaints from the community, this led ICLR to [tighten its policy](https://iclr.cc/Conferences/2027/AIPolicyForReviewers) regarding such behaviour. In 2026, AI reviews were allowed as long as they were disclosed and if the confidentiality of the manuscript was protected, and the reviewer was to be held accountable for anything written down. 

{% include blog/figure.html n="1" src="https://pangram-public.s3.us-east-1.amazonaws.com/web/blog/69/editlens_distribution.jpeg" alt="Bar chart from Pangram: number of ICLR 2026 reviews per EditLens category. Fully AI-generated: 15,899 (21%). Then heavily, moderately and lightly AI-edited, and fully human-written, the largest group." caption="Pangram's EditLens predictions on ICLR 2026 reviews, in five categories from *fully AI-generated* (15,899 reviews, 21%) to *fully human-written*. Taken from [Pangram (B. Emi, 18 Nov 2025)](https://www.pangram.com/blog/pangram-predicts-21-of-iclr-reviews-are-ai-generated)." %}

The EditLens approach is centered around supervised methods, training a classifier to spot the amount of "AI-editing" of a text.  
However, conferences such as the \*ACL ones actually allow AI usage, as long as the arguments and ideas are the author’s. Let’s use a simple example: a reviewer writes down his review then asks an LLM to polish his wording and format it correctly. This is completely allowed, but the text now appears AI on the surface. On our calibration reviews, EditLens places 68% of such polished reviews in "some form of AI involvement", which is literally true but says nothing about whose ideas they contain, whereas our method flags only 8% of them, similar to the FPR on human data. Furthermore, while supervised systems may be extremely powerful, they need to be retrained every time a new model comes out. Self-Conditioning needs no training: it only uses an open LLM.

## Why develop a different method?
The issue with such labels is that they provide very little information about the nature of the edits applied by AI. As just stated, on our calibration data, human reviews later polished by an LLM reach an average EditLens score of 0.65, while reviews fully delegated to a model get 0.73. Even worse, reviews polished by gpt-5.6-sol average 0.72, way too close to the "fully-delegated" category. On the other hand, the goal of our method is precisely to identify the amount of "external information" that was given to the model relative to a defined context (here, the paper itself), and as such, polished versions score almost the same as fully-human ones, yet the fully-delegated ones are clearly separated.

| Calibration reviews | EditLens score (mean) | EditLens "any AI" (≥ 0.60) | Self-Conditioning score (mean) | Self-Conditioning flagged (≤ τ₉₀) |
|---|---|---|---|---|
| Human (381) | 0.24 | 1% | 0.41 | 8% |
| Machine-polished (300) | 0.65 | 68% | 0.39 | 8% |
| — polished by Claude Opus 5.5 | 0.64 | – | 0.39 | 8% |
| — polished by Claude Sonnet 5.5 | 0.59 | – | 0.39 | 8% |
| — polished by gpt-5.6-sol | 0.72 | – | 0.39 | 8% |
| Delegated (893) | 0.73 | 95% | 0.25 | 90% |

*EditLens (open model) scores go from 0 to 1, higher meaning more AI. Self-Conditioning scores are in nats per token, higher meaning more information from the reviewer. –: not computed per model.*

## Our method 

To deal with this, we (my PhD supervisors and I) introduced [Self-Conditioning](https://arxiv.org/abs/2609.28041). The idea is fairly simple: we measure how much giving hints to a model $P_\theta$ makes the review more likely. LLM texts are already likely, so giving the hints barely helps, while human ones get a more significant boost. Simply trusting perplexity would penalise the AI-polished versions, while our method keeps them scored similarly to human outputs. On an independent benchmark (Saha et al., ICML 2026), perplexity-based detectors such as Fast-DetectGPT and Binoculars separate polished reviews from human ones with an AUROC of about 0.8, while our score cannot (≈ 0.5), which is exactly what we want. For more details, see Appendix A or our arXiv paper linked above; we are preparing a second version, which will include these results along with additional experiments.

## Results for ICLR 2027

We scored public reviews from OpenReview: 10,669 for ICLR 2023 (2,828 papers), 9,729 for 2026 (2,500 papers) and 9,916 for 2027 (3,196 papers).

I generated a calibration set of 893 reviews written from the papers alone by gpt-5.6-sol, Claude Sonnet 5.5 and Claude Opus 5.5, and collected 381 human reviews of pre-ChatGPT papers, in order to see what ranges of scores those would obtain, and used those to set up a threshold. I fixed that threshold at 90%, i.e. the default $\tau$ is the score under which 90% of the AI-generated calibration reviews fall. 
Once corrected for detection errors (see the 2023 section), about one in six ICLR 2027 reviews (16.0%, 95% CI 12.1–19.5) was delegated, against about one in four (27.6%, 24.3–30.5) for ICLR 2026. Before correction, 20.1% of 2027 reviews fell under the threshold, against 30.8% in 2026 and 7.3% in 2023. The reviews submitted in 2023 could not have been touched by ChatGPT yet, and as such act as a sanity check. 

This coincides with the stricter rules introduced by the ICLR committee, and suggests that they deterred some reviewers from fully delegating their job to AI systems.

This drop in delegated reviews is still present when accounting for a 95% confidence interval (there are between 9.4 and 13.7 percentage points fewer fully-delegated reviews in 2027 compared to 2026). Furthermore, whatever threshold we use, 2026 still sees more reviews delegated to AI than 2027; you can check with the slider below. 

{% include blog/score-year.html year="2027" n="2" caption="Self-Conditioning scores of ICLR 2027 reviews (filled) and of our calibration reviews (dashed). Reviews scoring at or below the threshold τ are flagged as delegated. Drag the slider to move τ: the shares above the plot update live. Default: τ₉₀, the score under which 90% of AI-generated calibration reviews fall." %}

## Comparing to 2026

Running the exact same threshold on 2026 reviews flags 30.8% of them, i.e. 27.6% after correction, about one in four. The distribution of scores can be seen in Figure 3.

{% include blog/score-year.html year="2026" n="3" caption="Same as Figure 2, for ICLR 2026. Same axes and same default threshold." %}

## The 2023 sanity check

Back in a ChatGPT-free world, for ICLR 2023, only 7.3% of reviews fell under the threshold, almost exactly the 7.6% of our human calibration reviews that do: what we flag in 2023 is the expected rate of false positives. This also shows that some genuinely human reviews can look "LLM-like", at least to our score. 

{% include blog/score-year.html year="2023" n="4" caption="Same as Figure 2, for ICLR 2023, before ChatGPT. Same axes and same default threshold." %}

We use these error rates to correct the raw shares, leading to 0.0% [0.0–3.1] of delegated reviews for 2023, 27.6% [24.3–30.5] for 2026 and 16.0% [12.1–19.5] for 2027 (95% confidence intervals, from 2,000 bootstrap resamples of papers).

The correction removes the expected false positives and accounts for the delegated reviews we miss: corrected share = (observed − FPR) / (TPR − FPR). The false-positive rate (FPR, 7.6%) is the share of human calibration reviews, written for 2023 papers, that fall under the threshold. The true-positive rate (TPR) is the share of AI-generated calibration reviews under the threshold, measured on each year's papers: 93.0% for 2023, 91.6% for 2026 and 85.5% for 2027.

## Comparing to Pangram results

Pangram's production model and its thresholds are not public, so we used the open EditLens model. On our 2026 sample, a cut-off of 0.89 reproduces their 21% of fully AI-generated reviews, and a cut-off of 0.60 their "some form of AI involvement" (lightly, moderately or heavily AI-edited, or fully AI-generated; 56% on our sample).

Both detectors agree that reviews written mostly by AI dropped: EditLens "fully AI" goes from 21.6% in 2026 to 14.9% in 2027. But EditLens "any AI" went up, from 56.2% to 59.8%. Reviewers kept using LLMs to help, but they did it in a different way.

If you want to see the distributions of EditLens scores for the same reviews I tested, they are available right below (Figure 5), along with the scores of our calibration reviews (Figure 6).

{% include blog/editlens-year.html n="5" caption="EditLens scores (open model) of the same ICLR reviews. Pick a year with the buttons. Dashed lines: the two cut-offs that reproduce Pangram's 2026 numbers on our data (any AI ≥ 0.60, fully AI ≥ 0.89). Above the plot: share of the year's reviews past each cut-off." %}

{% include blog/figure.html n="6" name="editlens_references_llama3.2-3b_pangram-matched-cuts_ymax6" alt="EditLens score distributions of three calibration sets. Human reviews sit mostly below 0.5. Machine-polished reviews peak around 0.6 and delegated reviews around 0.7, both largely past the any-AI cut-off at 0.60; few reach the fully-AI cut-off at 0.89." caption="EditLens scores (open model) of our calibration reviews. Polished reviews, whose ideas are entirely human, land close to delegated ones. Dashed lines: the two cut-offs that reproduce Pangram's 2026 numbers. Same axes as Figure 5." %}

## Limitations

- About 8% of human reviews fall under the threshold, so this measures rates across thousands of reviews and must not be used to accuse individual reviewers.
- A little information only moves the score a little: a review an LLM wrote from one or two of the reviewer's bullet points still scores close to a delegated one, unlike polishing (see Appendix B).
- Comparing years assumes human reviews are flagged equally often each year and that reviewing formats stay similar enough to not lead to score changes.
- We only tested three generators and our own prompts; reviewers using others may be caught less often, so the shares are likely underestimates.
- The method needs the paper's full text and a large open model: we used Qwen3.6-35B-A3B.

## Conclusion

AI in reviewing isn't going away, but at least conferences are taking action: delegated reviews fell from about one in four to one in six in a single year. To learn more, read our paper, [How Much Were You Told?](https://arxiv.org/abs/2609.28041), presented as an oral at the AI for Meta-Science workshop @ NeurIPS 2026. We are currently working on an upgraded version that has less overlap with human results and will release a new preprint soon.
The code is [on GitHub](https://github.com/BaggerOfWords/Measuring-External-Information). This is joint work with Pablo Piantanida and François Yvon realised during my PhD. 

I am currently looking for a research position (scientist or postdoc), and I’d love to run this again for ICLR 2028 (hopefully with upgraded methods!).
If you are a conference organiser, a meta-science researcher, or a potential employer, don’t hesitate to get in touch!

## Appendix A: additional information about our score

Self-Conditioning asks a simple question: if we give the model a few words of the review as hints, do they help it predict the rest?

$$
s_{\theta}(T \mid C) = \frac{1}{nN}\sum_{j=1}^{N}\sum_{t=1}^{n}
\Bigl[\underbrace{\log P_\theta(y_t \mid C \,\Vert\, x_j \,\Vert\, y_{<t})}_{\text{with hints}}
- \underbrace{\log P_\theta(y_t \mid C \,\Vert\, y_{<t})}_{\text{without hints}}\Bigr]
$$

Here, $$T = y_1 \dots y_n$$ is the review, $$n$$ tokens long. $$C$$ is the context, i.e. what the model is allowed to know: the paper (its title and the first ~25k tokens of its text) along with a generic ICLR reviewer instruction. $$x_j$$ is a set of hints: 30% of the review's words, picked at random and kept in order; we then average over $$N = 10$$ different draws. $$P_\theta$$ is an open-weights model; here we used Qwen3.6-35B-A3B. $$\Vert$$ stands for concatenation: we simply join the strings together. The score is in nats per token.

If a model wrote the review from the paper alone, it could already guess most of it from $$C$$: the hints then are of little help, and the score ends up low. If the review carries the reviewer's own ideas, the hints reveal unlikely information the model would not guess from just the paper, making the score go up. Polishing changes the words, not the ideas, so polished reviews keep a human-like score.

In short, a high score means the review carries information its context does not predict. No labelled data or training is needed, only a small calibration set, and the score is always relative to a declared context: here, the paper and a generic ICLR reviewer instruction.

## Appendix B: what about reviews written from bullet points?

A fair question is what happens in-between: what if the reviewer gives the model a few of their ideas, and lets it write the rest? To find out, we took 500 human reviews from ICLR 2019 (245 papers), had an LLM (Llama-3.1-8B-Instruct) summarise each of them into 8 bullet points, and asked three models (Qwen3.5-35B-A3B, Mistral-Small-3.2-24B and Gemma-4-E4B) to write a review from the paper and the first $$k$$ bullet points, for $$k$$ going from 1 to 8. Note that this experiment uses the setting of our paper (Llama-3.1-8B-Instruct as the scorer), not the one used for ICLR 2027 above.

The more bullet points the model gets, the higher the score, i.e. the closer the generated review gets to the human one (Figure 7). With a single bullet point, generated reviews are almost perfectly separated from human ones (an AUROC of 0.94 to 1.00 depending on the generator). With all 8, they get closer, but remain below human reviews (0.68 to 0.95). The trend is clear on average, but a single extra bullet point barely moves the score, and shuffling the order of the bullet points gives the same trend.

{% include blog/figure.html n="7" src="/images/blog/reviews-iclr2019_bullets-1-to-8_3-generators_mean-score-and-auroc-vs-k_r0.3_Llama-3.1-8B-scorer.png" alt="Two line charts against the number of bullet points given to the model, from 1 to 8, for three generators. Left: the mean score rises with more bullet points but stays below the human mean. Right: the AUROC between human and generated reviews falls from 0.94 to 1.00 at one bullet point to 0.68 to 0.95 at eight." caption="Reviews of ICLR 2019 papers written from the first $$k$$ bullet points of a human review, scored with the setting of our paper (Llama-3.1-8B-Instruct scorer). Left: mean score per generator (dashed line: human reviews). Right: AUROC between human and generated reviews; 0.5 means they cannot be told apart." %}

Other detectors miss this trend. With the Qwen3.5 generator:

| AUROC, human vs generated | 1 bullet | 4 bullets | 8 bullets |
|---|---|---|---|
| Self-Conditioning (ours) | 0.96 | 0.87 | 0.79 |
| EditLens | 1.00 | 1.00 | 1.00 |
| Fast-DetectGPT | 0.79 | 0.83 | 0.85 |
| Binoculars | 0.78 | 0.83 | 0.85 |

EditLens sees AI-written text at every step, no matter how much the reviewer gave the model. Perplexity-based detectors even go the wrong way: the more information the model was given, the easier the review is to flag.

The raw surprisal of the review follows a similar trend.
