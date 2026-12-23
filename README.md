# Final Punctuation and the Last Token in Decoder-Based Classification

**Zhihua Liang** · Independent Researcher<br>
23 December 2026 · Version 1.0.0 · Research preprint · No peer review

[Read the paper](final-punctuation.pdf) · [Download this version](https://github.com/magicknight/final-punctuation/releases/download/v1.0.0/final-punctuation.pdf) · [Citation](CITATION.cff)

## What happens when the last comma becomes a period?

We held every preceding token and the sequence length fixed. On 919 matched answers, substituting a period for a comma reduced mean cross-entropy by 0.5682 nats in a causal Ministral classifier. Replacing the two inputs to its frozen classification head in both possible orders assigned 99.72% of that aggregate change to the last hidden state. This describes the response of one classifier to this edit.

A separate experiment trained pairs of classifiers with and without an end-of-sequence token (EOS). Training and evaluating with EOS reduced the comma–period loss gap on both tasks.

| Task | Matched pairs | Mean reduction, nats | Paired 95% interval |
|---|---:|---:|---:|
| Model attribution | 919 | 0.3166 | [0.2139, 0.4141] |
| IMDb sentiment | 1,619 | 0.1758 | [0.1427, 0.2092] |

The paired reductions use direct TPU outputs. All four training runs missed the original numerical criterion for reconstructing logits from stored representations. Sections 4–6 and Appendix B discuss the protocol deviation, sensitivity analysis and single-seed limitation. The full-text results leave open the possibility of meaningful accuracy loss.

## Scope

This repository distributes the paper and citation metadata. The paper cites the upstream data and model sources. No training passages, held-out examples, per-example outputs, model weights or competition code are distributed.

The findings concern classification on fixed candidate sets. They cannot establish who wrote an individual document.

## Cite

Liang, Zhihua. 2026. *Final Punctuation and the Last Token in Decoder-Based Classification*. Research preprint, version 1.0.0. [Version record](https://github.com/magicknight/final-punctuation/releases/tag/v1.0.0).
