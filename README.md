# Automatic User Story Generation from Software Requirements via Prompt Engineering

Applied research on using open-source LLMs to turn natural-language software requirements into well-formed Agile user stories ("As a *who*, I want *what*, so that *why*"), and on measuring which prompting strategy and which model does it best.

## Problem

Converting requirements into user stories is a critical but manual step in Agile requirements engineering. Classic NLP/ML approaches often miss key elements (who / what / why), are computationally expensive, or produce output that is not directly usable. LLMs are promising, but prompt design and model choice are rarely compared systematically, and no public dataset pairs requirements with reference user stories.

## Research questions

1. **RQ1** – Which prompt engineering techniques work best for user story generation?
2. **RQ2** – Which LLM performs best on this task?
3. **RQ3** – Are LLMs a valid, promising approach compared with traditional methods?

## Approach

- **Data:** requirements from the public [PURE dataset](https://www.kaggle.com/datasets/computerscience3/public-requirementspure-dataset) (Kaggle copy). Projects were selected by size, completeness and public availability, which ended up as Electronic Health Record (EHR) projects. The data was cleaned (duplicates, nulls, encoding).
- **Reference:** since no gold-standard user stories exist, a ChatGPT-generated "oracle" list per project is the reference. Generated stories are compared against it.
- **Models:** LLaMA 3.1 8B and Mistral 7B. Both are open-source and small enough for Colab-class hardware.
- **Prompting techniques compared:** zero-shot, few-shot, chain-of-thought, self-consistency, generated knowledge, prompt chaining, directional stimulus, meta-prompting, reflection, prompt ensemble.
- **Evaluation:** BLEU, ROUGE, METEOR and BERTScore, plus a qualitative review of correct, borderline and wrong outputs. The thesis also discusses data-leakage risk and threats to validity.

## Key results

- **Few-shot is the strongest technique**: mean BLEU and METEOR above 0.55 and BERTScore above 0.70. Stories are coherent, complete and well-formed.
- **Zero-shot and sequential techniques** (e.g. chain-of-thought) score lower and vary more. They often omit the "why" or pick the wrong actor.
- **LLaMA 3.1 8B beats Mistral 7B by about 3%** on average across metrics. The gap is small, so both are viable. Mistral omits the "why" more often and is more ambiguous about actors.
- **Conclusion:** LLMs are a valid way to automate this step, and in-context examples matter more than prompt complexity.

## Contents

| File | Description |
|---|---|
| [`TesiMagistraleGiovanniBorrelliM-1.pdf`](TesiMagistraleGiovanniBorrelliM-1.pdf) | Full thesis (Italian) |
| [`pptTesiM-1.pdf`](pptTesiM-1.pdf) | Defense slides |

## Notes

- The thesis and slides are written in Italian. The research summary above is in English.
- MSc in Computer Science, University of Salerno, 2024–2025.
