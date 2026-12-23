# Is the Fed Paying Attention to AI?

**Measuring AI in the Federal Reserve's Beige Book, 2024–2026**

Harish Krishnan · University of Illinois Urbana-Champaign · December 2026

**Paper:** [Krishnan_Fed_AI_Beige_Book.pdf](Krishnan_Fed_AI_Beige_Book.pdf)

AI could pull the Federal Reserve's two goals in opposite directions: it may displace workers (maximum employment) or raise productivity (stable prices). This project measures how often the Beige Book, the Fed's eight-times-a-year survey of business conditions in its 12 districts, discusses AI, and what kind of AI effect businesses describe.

## Main findings

- **AI is a growing topic.** The share of Beige Book paragraphs mentioning AI rose from **1.3%** in 2024 to **3.3%** in 2025 and **7.2%** in 2026.
- **Demand from the AI build-out grew fastest:** from 24% of AI paragraphs in 2025 to **38%** in 2026. About a third of that increase comes from paragraphs about data centers (20% → 29% without them). The rise is **not** statistically significant as a share of AI paragraphs (p = 0.11), but it is as a share of all paragraphs (0.8% → 2.8%, p < 0.001).
- **Reports of AI reducing jobs or hiring rose about tenfold** as a share of all paragraphs, from **0.16%** in 2024 to **1.66%** in 2026 (2 → 21 paragraphs; two-proportion z-test, p < 0.001). The 2025 → 2026 rise (0.95% → 1.66%) is **not** statistically significant (p = 0.12).
- **The LLM labels are reliable for the employment measure:** on a blind test of 30 hand-labeled paragraphs, Cohen's κ was **0.86** for job replacement and 0.77 for AI-boom demand, but only 0.29 for sentiment. Exact match on all labels was 60% (18 of 30). This test was run on codebook v7.11. The v7.12 labels used for the results match the same blind labels on **53%** (16 of 30); κ is unchanged for job replacement, AI-boom demand and sentiment, but lower for productivity (0.44) and investment (0.37). v7.12 has not yet been tested on new blind labels.

## Method

1. **Data:** scraped all 24 Beige Books from January 2024 to November 2026 from federalreserve.gov (3,801 district paragraphs) and flagged the 148 that mention "AI" or "artificial intelligence".
2. **Codebook:** wrote a 9-label, 16-rule codebook (`codebook.md`) for the kind of effect each AI paragraph describes: job replacement, productivity, investment, prices, AI-boom demand, skills, limited effect, sentiment, other.
3. **LLM classification:** labeled every AI paragraph with Claude Opus 5.5 through the Anthropic API, with the codebook as the system prompt and a JSON schema restricting the output to the nine labels. The results above use the v7.12 re-run, which changed the labels of 14 of the 148 paragraphs.
4. **Validation:** hand-labeled a 40-paragraph development sample (used to refine the codebook) and a separate 30-paragraph test sample labeled blind, then measured agreement with exact match and Cohen's kappa.
5. **Robustness check:** recomputed results without labels that rest only on data-center sentences.
6. **Statistical tests:** 95% Wilson confidence intervals for the yearly job-replacement shares, two-proportion z-tests for changes between years, and a permutation test on whole reports for job replacement.

## Files

| File | Contents |
|---|---|
| `Krishnan_Fed_AI_Beige_Book.pdf` | The full paper |
| `FedAIProject.ipynb` | All code: scraping, sampling, LLM labeling, analysis, charts, kappa |
| `codebook.md` | The labeling codebook (v7.12) with rules, worked examples and change log |
| `beige_book_paragraphs.csv` | All 3,801 paragraphs, with report, district and an AI flag |
| `claude_labels_v712.csv` | LLM labels, notes and reasons for the 148 AI paragraphs (codebook v7.12; used for the results) |
| `claude_labels_all.csv` | Earlier LLM labels for the 148 AI paragraphs (codebook v7.11; used for the blind test) |
| `claude_labels.csv` | First LLM run on the 40-paragraph development sample |
| `labeled.csv` | Hand labels for the development sample (40 paragraphs) |
| `labeled_2.csv` | Blind hand labels for the test sample (30 paragraphs); `original_label` is the blind label, `revised_after_claude` marks later changes |
| `to_label.csv`, `to_label_2.csv` | The two samples as drawn, before labeling (`random_state` 1 and 2) |
| `label_shares_v712.png` | Share of AI paragraphs carrying each label, by year (codebook v7.12; Figure 2 in the paper) |
| `label_shares.png` | Earlier version of the same chart (codebook v7.11) |

## Reproduce

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a file named `.env` with your own Anthropic API key (`ANTHROPIC_API_KEY=...`), then run `FedAIProject.ipynb` from the top. Re-running the labeling step makes about 190 API calls (roughly $3) and can give slightly different labels, because LLM output varies between runs; the saved CSVs hold the labels used in the paper.

## Limitations

The Beige Book records what contacts say, not what they do, and the Fed's own questions shape the text. The validation samples are small and were labeled by one person, and the series starts in 2024, so there is no baseline from before ChatGPT. The significance tests treat paragraphs as independent, but paragraphs from the same district and report are related, so the true uncertainty is somewhat larger than the p-values suggest. A permutation test that swaps whole reports between years gives the same conclusions for job replacement (p = 0.004 for 2024 → 2026, p = 0.17 for 2025 → 2026). See the paper for details.
