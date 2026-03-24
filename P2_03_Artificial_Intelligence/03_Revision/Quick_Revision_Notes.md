# Quick Revision Notes: Artificial Intelligence

## 1. AI Fundamentals & History

### What is AI?
**Multiple Perspectives:**
| Perspective | Definition | Examples |
|-------------|------------|----------|
| **Think Humanly** | Cognitive modeling (think like humans) | Neural networks, cognitive architecture |
| **Think Rationally** | Laws of thought (logical reasoning) | Logic programming, theorem provers |
| **Act Humanly** | Turing Test (behave like humans) | Chatbots, virtual assistants |
| **Act Rationally** | Rational agents (optimal behavior) | Autonomous systems, robots |

### AI Categories
1. **By Capability:**
   - **Narrow (Weak) AI:** Specific task (chess, image recognition) — Current state
   - **General (Strong) AI:** Human-level intelligence across domains — Goal
   - **Super AI:** Surpasses human intelligence — Hypothetical

2. **By Approach:**
   - **Symbolic (GOFAI):** Logic, knowledge representation, rules
   - **Connectionist:** Neural networks, deep learning
   - **Evolutionary:** Genetic algorithms, evolutionary computation
   - **Hybrid:** Combine multiple approaches

### AI Foundations
| Discipline | Contribution |
|------------|--------------|
| **Philosophy** | Logic, rationality, mind-body problem |
| **Mathematics** | Formal logic, probability, algorithms |
| **Economics** | Decision theory, game theory |
| **Psychology** | Cognitive processes, perception |
| **Linguistics** | Grammar, syntax, semantics |
| **Computer Science** | Algorithms, data structures, complexity |
| **Neuroscience** | Brain structure, neural computation |
| **Control Theory** | Feedback systems, optimization |

### AI History (Milestones)
- **1943:** McCulloch-Pitts neuron model
- **1950:** Turing Test proposed
- **1956:** Dartmouth Conference (term "AI" coined)
- **1960s:** Early AI programs (ELIZA, SHRDLU)
- **1970s:** AI Winter (unfulfilled promises)
- **1980s:** Expert systems boom
- **1990s:** Machine learning resurgence
- **1997:** Deep Blue defeats Kasparov (chess)
- **2011:** IBM Watson wins Jeopardy
- **2012:** AlexNet wins ImageNet (deep learning breakthrough)
- **2016:** AlphaGo defeats Lee Sedol (Go)
- **2020s:** Large Language Models (GPT-3/4, ChatGPT), DALL-E

### Turing Test
**Can machines think?** Replace with: "Can machines behave intelligently?"
- **Human interrogator** asks questions to machine and human
- **If interrogator can't distinguish** → Machine passes test
- **Capabilities needed:** NLP, KB, reasoning, learning
- **Criticism (Chinese Room):** Syntax ≠ Semantics (Searle's argument)

---

## 2. Intelligent Agents

### Agent Definition
**Agent = Perceive environment via sensors + Act via actuators**

### Agent Function vs Program
- **Agent Function:** Abstract mapping: Percept History → Action
- **Agent Program:** Concrete implementation running on physical architecture

### PEAS Description
| Component | Description | Example (Self-Driving Car) |
|-----------|-------------|----------------------------|
| **Performance** | Success criteria | Safety, speed, comfort, legality |
| **Environment** | What agent operates in | Roads, traffic, weather, pedestrians |
| **Actuators** | How agent acts | Steering, brake, accelerator |
| **Sensors** | How agent perceives | Cameras, GPS, lidar, speedometer |

### Environment Types
| Property | Values | Example |
|----------|--------|---------|
| **Observable** | Fully / Partially | Chess (fully), Poker (partially) |
| **Agents** | Single / Multi | Crossword (single), Soccer (multi) |
| **Deterministic** | Det / Stochastic | Chess (det), Dice games (stochastic) |
| **Episodic** | Episodic / Sequential | Spam filter (episodic), Chess (sequential) |
| **Static** | Static / Dynamic | Chess (static), Self-driving (dynamic) |
| **Discrete** | Discrete / Continuous | Chess (discrete), Robot movement (continuous) |
| **Known** | Known / Unknown | Chess (known rules), Exploration (unknown) |

### Agent Structures (Simple → Complex)

#### 1. Simple Reflex Agent
- **Condition-Action rules** (if-then)
- **No memory** of percept history
- **Works only in fully observable environments**

#### 2. Model-Based Reflex Agent
- **Internal state** (model of world)
- **Tracks environment changes** despite partial observability
- **Update state** based on: How world evolves + How actions affect world

#### 3. Goal-Based Agent
- **Goals** (desired states)
- **Search/Planning** to achieve goals
- **More flexible** than reflex (can change goals without reprogramming)

#### 4. Utility-Based Agent
- **Utility function:** Maps states to happiness measure
- **Rational choice:** Maximize expected utility
- **Handles trade-offs** (e.g., speed vs comfort)

#### 5. Learning Agent
- **Performance element:** Acts
- **Learning element:** Improves based on feedback
- **Critic:** Provides feedback (how well is agent doing?)
- **Problem generator:** Suggests exploratory actions

---

## 3. Computer Vision & NLP

### Computer Vision Pipeline
```
Image Acquisition → Preprocessing → Feature Extraction → 
Recognition/Classification → Understanding
```

### Vision Tasks
| Level | Task | Description | Example |
|-------|------|-------------|---------|
| **Low-Level** | Edge detection | Find boundaries | Sobel, Canny |
| | Noise reduction | Remove artifacts | Gaussian blur |
| **Mid-Level** | Segmentation | Partition into regions | K-means clustering |
| | Object detection | Locate objects (bounding boxes) | YOLO, R-CNN |
| **High-Level** | Recognition | Classify objects | ResNet, VGG |
| | Scene understanding | Interpret entire scene | Semantic segmentation |

### Convolutional Neural Networks (CNNs)
**Architecture for image processing:**
```
Input Image → Convolutional Layers (feature maps) → 
Pooling Layers (downsample) → Fully Connected Layers → Output (class)
```
- **Convolution:** Apply filters to detect features (edges, textures)
- **Pooling:** Max/average pooling to reduce dimensionality
- **ReLU:** Activation function (non-linearity)

### Natural Language Processing (NLP)

#### NLP Pipeline
```
Text → Tokenization → POS Tagging → Parsing → 
Semantic Analysis → Pragmatics
```

#### Language Analysis Levels
| Level | Focus | Example |
|-------|-------|---------|
| **Lexical** | Words, morphology | "running" → "run" + "-ing" |
| **Syntactic** | Grammar, structure | Parse tree for "The cat sat" |
| **Semantic** | Meaning | "bank" = financial institution or river edge? |
| **Pragmatic** | Context, intent | "Can you pass the salt?" = request, not question |
| **Discourse** | Multi-sentence | Coreference resolution ("John... he...") |

#### NLP Tasks
| Task | Description | Example |
|------|-------------|---------|
| **POS Tagging** | Label words (noun, verb, etc.) | "John/NNP runs/VBZ fast/RB" |
| **NER** | Identify entities (person, location) | "Apple [ORG] in Cupertino [LOC]" |
| **Parsing** | Build syntax tree | Constituency/dependency parse |
| **Sentiment Analysis** | Determine emotion | Positive/Negative/Neutral |
| **Machine Translation** | Translate languages | English → Hindi |
| **QA** | Answer questions | "Who is PM?" → "Narendra Modi" |
| **Summarization** | Generate summary | Extractive/Abstractive |

#### Word Representations
| Method | Description | Properties |
|--------|-------------|------------|
| **One-Hot** | Binary vector (1 at word index) | Sparse, no similarity |
| **Bag-of-Words** | Word frequency counts | Ignores order |
| **TF-IDF** | Term frequency × Inverse doc frequency | Weights importance |
| **Word2Vec** | Dense embeddings (CBOW/Skip-gram) | Captures semantics |
| **GloVe** | Global vectors (co-occurrence matrix) | Similar to Word2Vec |
| **BERT** | Contextual embeddings (transformer) | Context-dependent |

---

## 4. Search Strategies

### Problem Formulation
- **Initial State:** Starting configuration
- **Actions:** Available operations
- **Transition Model:** Result of applying action to state
- **Goal Test:** Is state a goal?
- **Path Cost:** Cost of sequence of actions

### Uninformed Search (Blind Search)

| Algorithm | Complete | Optimal | Time | Space | Strategy |
|-----------|----------|---------|------|-------|----------|
| **BFS** | Yes | Yes (unit cost) | $O(b^d)$ | $O(b^d)$ | Queue (FIFO) |
| **DFS** | No (infinite paths) | No | $O(b^m)$ | $O(bm)$ | Stack (LIFO) |
| **UCS** | Yes | Yes | $O(b^{C^*/\epsilon})$ | $O(b^{C^*/\epsilon})$ | Priority queue (cost) |
| **DLS** | No | No | $O(b^l)$ | $O(bl)$ | DFS with depth limit $l$ |
| **IDDFS** | Yes | Yes (unit cost) | $O(b^d)$ | $O(bd)$ | Iterative deepening |

**Legend:** $b$ = branching factor, $d$ = depth of solution, $m$ = max depth, $l$ = depth limit

### Informed Search (Heuristic Search)

#### Greedy Best-First Search
- **Expand node closest to goal** (by heuristic $h(n)$)
- **Incomplete, not optimal**
- **Fast** but can get stuck

#### A* Search
- **Evaluation function:** $f(n) = g(n) + h(n)$
  - $g(n)$ = cost from start to $n$
  - $h(n)$ = estimated cost from $n$ to goal
- **Optimal if $h$ is admissible** (never overestimates)
- **Optimally efficient** (no algorithm with same $h$ expands fewer nodes)

**Admissibility:** $h(n) \leq h^*(n)$ (true cost to goal)
**Consistency (Monotonicity):** $h(n) \leq c(n,a,n') + h(n')$ (triangle inequality)

**Example (8-Puzzle Heuristics):**
- $h_1$ = number of misplaced tiles (admissible)
- $h_2$ = Manhattan distance (admissible, dominates $h_1$)

### Local Search

#### Hill Climbing
- **Move to best neighbor** (steepest ascent)
- **Problems:** Local maxima, plateaus, ridges
- **Variants:** Random restart, stochastic hill climbing

#### Simulated Annealing
- **Allow worse moves with decreasing probability** (escape local maxima)
- **Temperature T:** High initially (explore), decrease over time (exploit)
- **Accept worse move:** $P = e^{\Delta E / T}$

#### Genetic Algorithms
1. **Initialize population** (random individuals)
2. **Fitness evaluation**
3. **Selection:** Choose parents (fitness-proportionate)
4. **Crossover:** Combine parents → offspring
5. **Mutation:** Random changes
6. **Repeat** until convergence

### Adversarial Search (Game Playing)

#### Minimax Algorithm
- **MAX player:** Maximize score
- **MIN player:** Minimize score
- **Recursively compute:** MAX chooses max child, MIN chooses min child
- **Complete, optimal (against optimal opponent)**
- **Time:** $O(b^m)$, Space: $O(bm)$

#### Alpha-Beta Pruning
- **Prune branches** that can't affect decision
- **Alpha (α):** Best MAX can achieve on path to root
- **Beta (β):** Best MIN can achieve on path to root
- **Prune if:** $\alpha \geq \beta$
- **Best case:** $O(b^{m/2})$ (vs $O(b^m)$ for minimax)

---

## 5. Knowledge Representation & Reasoning

### Propositional Logic
- **Syntax:** Atomic propositions (P, Q), connectives ($\land, \lor, \neg, \to, \leftrightarrow$)
- **Semantics:** Truth tables
- **Inference Rules:**
  - **Modus Ponens:** $\frac{P \to Q, \quad P}{Q}$
  - **Modus Tollens:** $\frac{P \to Q, \quad \neg Q}{\neg P}$
  - **Resolution:** $\frac{P \lor Q, \quad \neg P \lor R}{Q \lor R}$

**Limitations:** Cannot express objects, relations, quantification

### First-Order Logic (FOL)
- **Syntax:** Constants, variables, predicates, functions, quantifiers ($\forall, \exists$)
- **Example:** $\forall x \, \text{Human}(x) \to \text{Mortal}(x)$
- **More expressive** than propositional logic

#### Unification
- **Find substitution** $\theta$ such that $P\theta = Q\theta$
- **Example:** Unify $\text{Knows}(\text{John}, x)$ and $\text{Knows}(y, \text{Jane})$
  - $\theta = \{y/\text{John}, x/\text{Jane}\}$

#### Resolution in FOL
1. **Convert to CNF** (Conjunctive Normal Form)
2. **Skolemization:** Remove existential quantifiers
3. **Apply resolution** (with unification)
4. **Derive empty clause** → Proof by contradiction

### Semantic Networks
- **Graph:** Nodes (concepts), Edges (relationships)
- **IS-A hierarchy:** Inheritance
- **Example:** Tweety IS-A Canary, Canary IS-A Bird, Bird CAN-FLY

### Frames
- **Structured representation:** Slots (attributes) + Values
- **Inheritance:** Default values from parent frames
- **Example Frame: Car**
  - Type: Vehicle
  - Wheels: 4
  - Engine: Yes

### Bayesian Reasoning
- **Bayes' Theorem:** $P(A|B) = \frac{P(B|A) \times P(A)}{P(B)}$
- **Bayesian Networks:** DAG with CPTs (Conditional Probability Tables)
- **Inference:** Compute $P(\text{Query} | \text{Evidence})$

### Fuzzy Logic
- **Partial truth:** Values between 0 and 1
- **Fuzzy sets:** Membership function $\mu_A(x) \in [0, 1]$
- **Operations:**
  - AND: $\min(\mu_A(x), \mu_B(x))$
  - OR: $\max(\mu_A(x), \mu_B(x))$
  - NOT: $1 - \mu_A(x)$
- **Applications:** Control systems (washing machine, AC)

---

## 6. Machine Learning & Pattern Recognition

### ML Paradigms
| Type | Learning From | Examples |
|------|---------------|----------|
| **Supervised** | Labeled data (input-output pairs) | Classification, Regression |
| **Unsupervised** | Unlabeled data (find patterns) | Clustering, Dimensionality Reduction |
| **Reinforcement** | Rewards/penalties (trial-and-error) | Game playing, Robotics |
| **Semi-supervised** | Mix of labeled + unlabeled | Web page classification |

### Classification Algorithms

#### Decision Trees
- **Split data** based on attribute tests (maximize information gain)
- **Information Gain:** $IG = H(\text{parent}) - \sum \frac{|S_i|}{|S|} H(S_i)$
- **Entropy:** $H(S) = -\sum p_i \log_2 p_i$
- **Splitting Criteria:** ID3 (Information Gain), C4.5 (Gain Ratio), CART (Gini Index)

**Example (Play Tennis):**
```
Outlook = Sunny: No (high entropy)
Outlook = Overcast: Yes (pure)
Outlook = Rain: Check Wind → Yes/No
```

#### k-Nearest Neighbors (k-NN)
- **Instance-based learning** (lazy)
- **Classify** based on majority vote of k nearest neighbors
- **Distance:** Euclidean, Manhattan, Hamming
- **Pros:** Simple, no training
- **Cons:** Slow prediction, sensitive to k and distance metric

#### Support Vector Machines (SVM)
- **Find hyperplane** that maximizes margin between classes
- **Support vectors:** Training points on the margin
- **Kernel trick:** Map to higher dimension (linear → non-linear)
- **Kernels:** Linear, Polynomial, RBF (Radial Basis Function)

#### Naive Bayes
- **Probabilistic classifier:** $P(C|X) = \frac{P(X|C) P(C)}{P(X)}$
- **"Naive" assumption:** Features independent given class
- **Fast, works well with high-dimensional data** (text classification)

### Neural Networks

#### Perceptron (Single Neuron)
- **Output:** $y = f(\sum w_i x_i + b)$ where $f$ is activation function
- **Learning:** Adjust weights $w_i$ to minimize error

#### Activation Functions
| Function | Formula | Range | Use |
|----------|---------|-------|-----|
| **Sigmoid** | $\sigma(x) = \frac{1}{1+e^{-x}}$ | (0, 1) | Binary classification |
| **Tanh** | $\tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}$ | (-1, 1) | Hidden layers |
| **ReLU** | $\max(0, x)$ | $[0, \infty)$ | Deep networks (most popular) |
| **Softmax** | $\frac{e^{x_i}}{\sum e^{x_j}}$ | (0, 1), sum=1 | Multi-class classification |

#### Backpropagation
1. **Forward pass:** Compute outputs
2. **Compute error:** $E = \frac{1}{2} \sum (t - o)^2$
3. **Backward pass:** Propagate error, compute gradients
4. **Update weights:** $w_{new} = w_{old} - \eta \frac{\partial E}{\partial w}$

#### Deep Learning Architectures
| Architecture | Use Case |
|--------------|----------|
| **CNNs** | Image classification, object detection |
| **RNNs** | Sequential data (time series, NLP) |
| **LSTMs** | Long-term dependencies (speech, translation) |
| **GAN** | Image generation |
| **Transformers** | NLP (BERT, GPT), attention mechanism |
| **Autoencoders** | Dimensionality reduction, denoising |

### Clustering (Unsupervised)

#### K-Means
1. **Initialize k centroids** (random or k-means++)
2. **Assign** each point to nearest centroid
3. **Update** centroids (mean of assigned points)
4. **Repeat** until convergence
- **Pros:** Fast, simple
- **Cons:** Needs k, sensitive to initialization, spherical clusters

#### Hierarchical Clustering
- **Agglomerative (bottom-up):** Start with singletons, merge closest
- **Divisive (top-down):** Start with all, split recursively
- **Dendrogram:** Tree showing merging/splitting

### Ensemble Methods
| Method | Strategy |
|--------|----------|
| **Bagging** | Train on bootstrap samples, average (Random Forest) |
| **Boosting** | Train sequentially, focus on errors (AdaBoost, XGBoost) |
| **Stacking** | Combine predictions of multiple models (meta-learner) |

### Evaluation Metrics

#### Classification
- **Accuracy:** $\frac{TP + TN}{Total}$
- **Precision:** $\frac{TP}{TP + FP}$ (of predicted positives, how many correct?)
- **Recall:** $\frac{TP}{TP + FN}$ (of actual positives, how many found?)
- **F1-Score:** $\frac{2 \times Precision \times Recall}{Precision + Recall}$ (harmonic mean)
- **ROC-AUC:** Area under ROC curve (TPR vs FPR)

#### Regression
- **MAE (Mean Absolute Error):** $\frac{1}{n}\sum |y_i - \hat{y}_i|$
- **MSE (Mean Squared Error):** $\frac{1}{n}\sum (y_i - \hat{y}_i)^2$
- **RMSE:** $\sqrt{MSE}$
- **R² Score:** Proportion of variance explained

### Overfitting vs Underfitting
- **Overfitting:** Model too complex, fits training data perfectly but fails on new data
- **Underfitting:** Model too simple, poor performance on both training and test data
- **Solutions:** Regularization (L1/L2), cross-validation, early stopping, dropout

### Reinforcement Learning
- **Agent, Environment, State, Action, Reward**
- **Goal:** Maximize cumulative reward
- **Q-Learning:** Learn Q(s, a) = expected reward for action a in state s
- **SARSA:** On-policy (learn from actual actions taken)
- **DQN (Deep Q-Network):** Use neural network for Q-function

---

## Quick Reference Formulas

### Information Gain
- $IG = H(\text{parent}) - \sum \frac{|S_i|}{|S|} H(S_i)$
- $H(S) = -\sum_{i} p_i \log_2 p_i$

### Bayes' Theorem
- $P(A|B) = \frac{P(B|A) \times P(A)}{P(B)}$

### A* Evaluation
- $f(n) = g(n) + h(n)$

### Neural Network Update
- $w_{new} = w_{old} - \eta \frac{\partial E}{\partial w}$

---

## Exam Tips
- ✅ **Agent Types:** Know structure and when to use each (reflex, model, goal, utility, learning)
- ✅ **Search:** BFS (optimal, complete, high space), DFS (low space, incomplete), A* (optimal if admissible h)
- ✅ **Minimax/Alpha-Beta:** Practice game tree traversal, pruning conditions
- ✅ **FOL:** Practice unification, resolution, convert to CNF
- ✅ **Decision Trees:** Calculate entropy, information gain (ID3 splitting)
- ✅ **SVM:** Maximize margin, kernel trick for non-linear
- ✅ **Neural Networks:** Backpropagation steps, activation functions
- ✅ **Clustering:** K-means algorithm steps, hierarchical dendrogram
- ✅ **Evaluation Metrics:** Precision vs Recall trade-off, when to use F1

---

**Key Takeaway:** AI = **Search + Knowledge + Learning + Reasoning**
- Search: Find solutions (uninformed, informed, adversarial)
- Knowledge: Represent and reason (logic, Bayes, fuzzy)
- Learning: Improve from data (supervised, unsupervised, RL)
- Reasoning: Draw conclusions (inference, planning)
