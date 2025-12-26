# At a Glance

## Exam-Ready One-Liners
- AI focus: shift from model-centric to data-centric for robust performance.
- Foundation models: pre-train once, adapt with fine-tuning or prompting.
- Agents: `PEAS` defines success; `BDI` balances goals with commitments.
- POMDP: act on belief states; solve via value/policy iteration.
- CV: CNNs local, ViT global; detection uses anchors/proposals; segmentation predicts masks.
- NLP: transformers with self-attention; `RAG` grounds outputs in retrieved facts.
- Search: `A*` optimal if `h` admissible & consistent; `IDA*` for low memory.
- CSP: prune early—`MRV`, `degree`, `least-constraining value`, `AC-3`.
- KR: `DL/OWL` for ontologies; `KG` for entities+relations; probabilistic KR for uncertainty.
- ML: mind `bias–variance`; pick metrics fitting class imbalance; track drift in production.

## Fast Formulas & Checks
- A*: `f(n)=g(n)+h(n)`; optimal if `0 ≤ h(n) ≤ true_cost` and `|h(n1)-h(n2)| ≤ cost(n1,n2)`.
- Hill climbing gets stuck; annealing escapes via temperature-controlled randomness.
- Precision: `TP/(TP+FP)`; Recall: `TP/(TP+FN)`; F1: `2PR/(P+R)`.
- ROC-AUC: probability a random positive ranks above a random negative.
- K-means objective: minimize within-cluster sum of squares; sensitive to scale/init.
- SVM margin: maximize separation; kernels map to higher dimensions.

## Quick Comparisons
- Heuristics: admissible (never overestimate), consistent (triangle inequality), dominating (larger but still admissible).
- Agents: reflex (fast), model-based (stateful), goal-based (plans), utility-based (trade-offs), learning (adapts).
- CV vs NLP: CNN/ViT vs Transformer; mAP/IoU vs BLEU/ROUGE/perplexity.
- KR: Logic (rigid, precise) vs Rules (flexible) vs Ontologies (interoperable) vs Probabilistic (uncertain).

## Pipeline Mnemonics
- ML: `DPP-TVD` → Data, Preprocess, Partition, Train, Validate, Deploy.
- MLOps: `LOG-MDR` → Logging, Observability, Governance, Monitoring, Drift, Retraining.

## Common Pitfalls
- Using accuracy on imbalanced data; prefer PR-AUC/F1.
- Non-admissible `h` in `A*` breaks optimality.
- Data leakage via preprocessing fitted on full dataset.
- Ignoring reproducibility: random seeds, dataset versions, environment.
