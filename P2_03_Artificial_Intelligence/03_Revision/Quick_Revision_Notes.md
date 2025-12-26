# Quick Revision Notes

## Chapter 01: Introduction and History
- AI aims to build systems that perceive, reason, learn, and act. Classic approaches (symbolic AI, expert systems) are complemented by modern data-driven AI (deep learning, foundation models).
- Key milestones: Dartmouth (1956), Perceptron (1957), AI winters (1974–80, 1987–93), Deep Blue (1997), ImageNet/Deep Learning boom (2012), AlphaGo (2016), Transformers (2017+).
- Turing Test checks human-like conversational behavior; modern evaluations use task-specific benchmarks (GLUE/SuperGLUE for NLP, COCO/ImageNet for vision).
- Data-centric AI: improving dataset quality (coverage, labels, balance) often yields larger gains than tweaking models.
- Foundation models: large pre-trained, adaptable (transfer learning, fine-tuning, prompting); beware hallucinations, bias, and robustness.
- Responsible AI: fairness, privacy, transparency (model cards, datasheets), safety and alignment; include monitoring and governance.

## Chapter 02: Intelligent Agents
- PEAS: Performance measure, Environment, Actuators, Sensors; define agent requirements.
- Agent types: simple reflex (reactive), model-based (internal state), goal-based (search/planning), utility-based (trade-offs), learning (improves via feedback).
- BDI agents: beliefs (knowledge), desires (goals), intentions (committed plans); practical in dynamic environments.
- Environments: fully/partially observable, deterministic/stochastic, episodic/sequential, static/dynamic, discrete/continuous, single/multi-agent.
- POMDPs: decision-making under partial observability; maintain belief states; use value iteration or policy search.
- Multi-agent systems: cooperation/competition; consider communication, equilibria, and emergent behaviors; MARL adds credit assignment challenges.

## Chapter 03: Computer Vision and NLP
- Vision: CNNs (local receptive fields, weight sharing), attention/ViT (global interaction), detection (YOLO/SSD/Faster R-CNN), segmentation (U-Net/Mask R-CNN), self-supervised (SimCLR, BYOL).
- Key CV practices: augmentation (flip/crop/color jitter), normalization, transfer learning (pre-trained backbones), evaluation (mAP, IoU), robustness (domain shift, adversarial).
- NLP: word embeddings (word2vec, GloVe), contextual encoders (BERT), generative models (GPT), seq2seq with attention, transformers dominate modern NLP.
- RAG: retrieval-augmented generation—ground LLM outputs in external knowledge for factuality and freshness.
- Efficiency: distillation, quantization, pruning, LoRA-adapters for fine-tuning; deploy with batching and token streaming.

## Chapter 04: Search Strategies
- Uninformed: BFS (complete, optimal in unweighted), DFS (low memory, not optimal), UCS (optimal with non-negative costs), IDDFS (DFS depth limits, complete), Bidirectional (reduces search space when feasible).
- Informed: A* with f(n)=g(n)+h(n); optimal if h is admissible and consistent (triangle inequality). Greedy best-first uses h(n) only (fast but not optimal). Local search: hill climbing, simulated annealing (escapes local minima), genetic algorithms.
- Heuristics: pattern databases, relaxed problems; dominance (h1(n) ≥ h2(n) improves pruning if both admissible).
- Memory-bounded search: IDA*, SMA*; keep low memory footprint while preserving near-optimality.
- CSPs: variables, domains, constraints; solve with backtracking, MRV/degree heuristics, AC-3 arc consistency; local search with min-conflicts.

## Chapter 05: Knowledge Representation
- Formalisms: propositional and predicate logic (FOL), description logics (DL/OWL), semantic networks/frames, production rules, knowledge graphs, probabilistic KR (Bayesian networks, Markov logic).
- Reasoning: forward/backward chaining, resolution; non-monotonic reasoning (defaults, circumscription); probabilistic inference (exact/approximate).
- Ontologies: define concepts/relations; enable interoperability (RDF/OWL, SPARQL queries). Alignment merges heterogeneous schemas.
- Knowledge graphs: nodes (entities) + edges (relations); tasks include link prediction and entity resolution.

## Chapter 06: Machine Learning and Pattern Recognition
- Supervised: classification/regression; avoid overfitting with regularization (L1/L2), early stopping, dropout; validate via cross-validation.
- Unsupervised: clustering (k-means, DBSCAN), dimensionality reduction (PCA, t-SNE, UMAP); use elbow/silhouette scores.
- SVMs: margin maximization; kernels (RBF/poly) map to higher-dimensional features.
- Neural networks: optimization with SGD/Adam; learning rate schedules (cosine, warm-up); batch norm vs layer norm.
- Evaluation: precision/recall/F1, accuracy, ROC-AUC, PR-AUC; confusion matrix clarifies error types.
- Pipelines: data → preprocess → split → train → validate → test → deploy; MLOps adds monitoring, drift detection, retraining, model registry.

## Exam Strategy & Pitfalls
- Verify definitions: admissible vs consistent heuristics; utility vs goal-based agents; bias vs variance; precision vs recall.
- When stuck: draw state-space diagrams, compute f(n) values, sketch confusion matrices, list KR assumptions.
- Typical mistakes: ignoring class imbalance, misusing metrics (accuracy on imbalanced data), non-admissible heuristics with A*, leaking test data, missing reproducibility (seeds, data versions).
