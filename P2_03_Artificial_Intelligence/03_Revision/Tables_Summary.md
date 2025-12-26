# Tables Summary

## Chapter 01: Introduction and History
| Year | Milestone                | Description                                 |
|------|--------------------------|---------------------------------------------|
| 1950 | Turing Test              | Conversational test for machine intelligence |
| 1956 | Dartmouth Conference     | AI term coined; field established           |
| 1960s| Perceptron               | Early neural network; limitations found     |
| 1974 | First AI Winter          | Funding cuts; symbolic AI stalls            |
| 1997 | Deep Blue vs. Kasparov   | Search + heuristics beat chess champion     |
| 2012 | ImageNet (AlexNet)       | Deep learning breakthrough in vision        |
| 2016 | AlphaGo                  | Deep RL + MCTS defeats Go champion          |
| 2017 | Transformers             | Attention replaces recurrence in NLP        |

## Chapter 02: Intelligent Agents
| Agent Type         | Memory | Planning | Optimality | Typical Use           |
|--------------------|--------|---------|-----------|------------------------|
| Simple Reflex      | No     | No      | Low       | Reactive control      |
| Model-Based Reflex | Yes    | Limited | Medium    | Partially observable  |
| Goal-Based         | Yes    | Yes     | Medium    | Pathfinding/planning  |
| Utility-Based      | Yes    | Yes     | High      | Trade-offs decisions  |
| Learning           | Yes    | Possible| Improves  | Adaptive systems      |
| BDI                | Yes    | Yes     | High      | Dynamic environments  |

## Chapter 03: Computer Vision and NLP
| Task                  | Computer Vision                     | NLP                                  |
|-----------------------|-------------------------------------|--------------------------------------|
| Input                 | Images, videos                      | Text, speech                         |
| Core Models           | CNN, ViT, U-Net, Mask R-CNN         | RNN, LSTM, Transformer (BERT/GPT)    |
| Key Metrics           | mAP, IoU, accuracy                  | BLEU, ROUGE, perplexity, F1          |
| Typical Pipelines     | Augment → Train → Validate → Test   | Tokenize → Embed → Encode → Decode   |
| Robustness            | Domain shift, adversarial examples  | OOD inputs, hallucinations           |
| Efficiency            | Transfer learning, pruning          | Distillation, quantization, LoRA     |

## Chapter 04: Search Strategies
| Strategy         | Informed | Optimal | Complete | Memory  | Notes                          |
|------------------|----------|--------|----------|---------|--------------------------------|
| BFS              | No       | Yes*   | Yes      | High    | Optimal in unweighted graphs   |
| DFS              | No       | No     | No       | Low     | Finds deep solutions; not optimal|
| UCS              | No       | Yes    | Yes      | High    | Non-negative costs only        |
| IDDFS            | No       | Yes*   | Yes      | Low     | Combines BFS optimality with low mem |
| A*               | Yes      | Yes    | Yes      | Medium  | Needs admissible & consistent h |
| Greedy Best-First| Yes      | No     | No       | Medium  | Fast but myopic                |
| IDA*             | Yes      | Yes    | Yes      | Low     | Memory-bounded A*              |
| SMA*             | Yes      | Near   | Near     | Bounded | Limited memory, prunes         |
| Bidirectional    | No       | Yes*   | Yes*     | Medium  | Requires meeting criteria      |

### Heuristic Properties
| Property    | Condition                                    | Impact                    |
|-------------|----------------------------------------------|---------------------------|
| Admissible  | h(n) ≤ true remaining cost                   | Preserves optimality      |
| Consistent  | |h(n1)-h(n2)| ≤ cost(n1,n2)                  | Ensures monotone f(n)     |
| Dominating  | h1(n) ≥ h2(n), both admissible               | Better pruning            |

## Chapter 05: Knowledge Representation
| Method             | Pros                           | Cons                           | Common Uses                  |
|--------------------|-------------------------------|-------------------------------|------------------------------|
| Propositional/FOL  | Precise, formal reasoning      | Rigid, less scalable          | Theorem proving, planning    |
| Description Logics | Decidable, ontology-friendly   | Limited expressiveness        | OWL/RDF, semantic web        |
| Semantic Networks  | Intuitive graph structure      | Ambiguity without formalism   | Concept maps, KG basics      |
| Frames             | Structured, defaults           | Inheritance complexities      | Stereotyped objects          |
| Production Rules   | Modular IF-THEN                | Conflict resolution needed    | Expert systems               |
| Knowledge Graphs   | Entities + relations           | Data integration challenges   | Link prediction, search      |
| Probabilistic KR   | Handles uncertainty            | Inference cost                | Bayesian nets, Markov logic  |

## Chapter 06: Machine Learning and Pattern Recognition
| ML Type       | Data     | Typical Algorithms               | Strengths                     | Cautions                        |
|---------------|----------|----------------------------------|-------------------------------|---------------------------------|
| Supervised    | Labeled  | LR, SVM, Trees/Forests, DNNs     | Predictive accuracy           | Overfitting, class imbalance    |
| Unsupervised  | Unlabeled| k-Means, DBSCAN, PCA, UMAP       | Structure discovery           | Scaling, interpretability       |
| Semi-supervised| Mixed   | Pseudo-labeling, consistency     | Efficient use of limited labels| Drift, confirmation bias        |
| Reinforcement | Feedback | Q-Learning, DQN, Policy Gradients| Sequential decision-making    | Sample efficiency, stability    |

### Evaluation Metrics
| Metric      | Formula                         | Best For                     |
|-------------|---------------------------------|------------------------------|
| Accuracy    | (TP+TN)/(TP+FP+TN+FN)           | Balanced classes              |
| Precision   | TP/(TP+FP)                       | When FP costly                |
| Recall      | TP/(TP+FN)                       | When FN costly                |
| F1          | 2·(P·R)/(P+R)                    | Trade-off P/R                 |
| ROC-AUC     | Rank POS > NEG probability       | Threshold-free comparison      |
| PR-AUC      | Area under precision-recall curve| Imbalanced classification      |

### CV/NLP Model Comparison
| Domain | Classical           | Deep Modern             | When to Use                         |
|--------|---------------------|-------------------------|-------------------------------------|
| CV     | SIFT/SURF + SVM     | CNN, ViT, U-Net         | Vision tasks, segmentation/detection |
| NLP    | N-grams, CRF        | Transformer (BERT/GPT)  | Language understanding/generation    |
