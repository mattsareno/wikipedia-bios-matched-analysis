# Investigating Racial Bias in Wikipedia Biographies: A Matched-Corpus Analysis

**Angel Hu and Matt Sareno**
LING 2270 (Language and Computation), Fall 2026, Yale University

We investigate whether English Wikipedia biographies of African Americans are written differently from biographies of comparable Americans. Following Field et al. (2022), each African-American biography is matched to a comparison biography with the same occupation and gender and the most similar Wikipedia categories. We then compare the matched groups with a classifier and ablations, word embeddings, sentiment (VADER), a valence/dominance lexicon (NRC VAD), and connotation frames of agency and power (Sap et al., 2017).

**[Read the paper (PDF)](hu-sareno_ling2270_paper.pdf)** or [open the notebook](wiki_bias_final.ipynb).

## What we found

- **The two groups are easy to tell apart.** Across 2,275 matched pairs, with names and race words masked, our classifier identified the right group 81% of the time (guessing would be 50%).
- **The difference is mostly in topics, not tone.** Capitalized words alone, which are mostly names, places, and organizations, gave 80% accuracy. Ordinary words alone gave 71%.
- **It isn't down to a few words.** After removing the 2,000 most heavily weighted words, the classifier was still right 71% of the time.
- **Differences in framing are small and mixed.** The opening sentences of African Americans' biographies were slightly more positive and dominant, but verbs across the full articles gave them slightly less agency and power.

**What this doesn't show:** these results can neither confirm nor rule out racial bias. The differences may reflect real differences in people's lives, the sources editors draw on, or the editing itself. The matching also isn't perfect: 13 of the 50 pairs we checked by hand were weak matches.

---

## Files

```
├── hu-sareno_ling2270_paper.pdf     # final paper
├── README.md                        # this file
├── wiki_bias_final.ipynb            # the code (with outputs from our final run)
└── manual_checks/                   # manual checks we did alongside the analysis
    ├── pair_quality_ratings.csv     # 50 matched pairs rated good / okay / bad
    └── leads_close_reading.csv      # 20 pairs of leads read side by side
```

## Data needed

| File | Where to get it |
|---|---|
| `living_people_data.jsonl` | Not included in this repo. It is a preprocessed subset of the Field et al. (2022) data, shared by Anjalie Field for a course assignment. Contact the authors of Field et al. (2022) for access. |
| `NRC-VAD-Lexicon-v2.1.txt` | Not included, because the lexicon's terms ask users to download it from its official page: https://saifmohammad.com/WebPages/nrc-vad.html (free for non-commercial research and education). Use the main single-word file from the zip. Step 9 is skipped if it's missing. |

Put both files in the same Google Drive folder.

## Dependencies

- Python 3.10+
- pandas, numpy, scipy, scikit-learn, statsmodels, matplotlib, requests
- gensim (word2vec)
- nltk (VADER)
- spaCy with `en_core_web_sm` (dependency parsing for Step 10)

Colab has everything except gensim, which the first cell of the notebook installs.

## How to run

1. Upload `wiki_bias_final.ipynb` to Google Colab.
2. In the **Setup** cell, set `OUT` to the Drive folder holding the data files.
3. In the **Config** cell, set `CONTACT_EMAIL` (Wikipedia asks API users to identify themselves).
4. Run all cells (**Runtime → Run all**). If Colab blocks "Run all" on a shared notebook, use **File → Save a copy in Drive** and run the copy.
