# Chapter 6: Machine Learning and Pattern Recognition

## Machine Learning Overview

Machine learning is the study of algorithms that improve their performance at a task through experience (data).

### Learning Paradigms

| Paradigm | Training Data | Goal | Examples |
|---|---|---|---|
| **Supervised** | Labeled (input-output pairs) | Learn mapping $f: X \to Y$ | Classification, regression |
| **Unsupervised** | Unlabeled | Discover structure | Clustering, dimensionality reduction |
| **Semi-supervised** | Few labeled + many unlabeled | Leverage both | Label propagation |
| **Reinforcement** | Rewards/penalties from environment | Maximize cumulative reward | Game playing, robotics |

---

## Supervised Learning

### Classification vs. Regression

| Aspect | Classification | Regression |
|---|---|---|
| Output | Discrete class label | Continuous value |
| Example | Spam / Not spam | House price prediction |
| Loss | Cross-entropy, 0-1 loss | MSE, MAE |

### Decision Trees

Build a tree by recursively splitting on the feature that best separates the classes.

```
              [Outlook?]
             /    |     \
        Sunny  Overcast  Rain
         |        |        |
    [Humidity?]  Yes   [Wind?]
      /    \            /    \
   High  Normal    Strong  Weak
    No    Yes       No     Yes
```

**Splitting Criteria:**

| Criterion | Formula |
|---|---|
| **Entropy** | $H(S) = -\sum_{i} p_i \log_2 p_i$ |
| **Information Gain** | $IG(S, A) = H(S) - \sum_{v \in Values(A)} \frac{|S_v|}{|S|} H(S_v)$ |
| **Gini Index** | $Gini(S) = 1 - \sum_{i} p_i^2$ |

**Worked Example (Entropy):**
Dataset: 9 positive, 5 negative (14 total)

$H(S) = -\frac{9}{14}\log_2\frac{9}{14} - \frac{5}{14}\log_2\frac{5}{14} = 0.940$ bits

### k-Nearest Neighbors (k-NN)

Classify by majority vote of $k$ closest training examples.

| Property | Value |
|---|---|
| Type | Instance-based (lazy) learning |
| Distance | Euclidean: $d = \sqrt{\sum(x_i - y_i)^2}$, Manhattan, Minkowski |
| k small | Sensitive to noise |
| k large | Smoother boundaries, may miss local patterns |
| Time | $O(n)$ per query (brute force) |

### Support Vector Machine (SVM)

Finds the hyperplane that maximizes the **margin** between classes.

```
                    Margin
                 ←────────→
    o  o         |         |        x  x
      o  o  o    | Support |    x  x
        o  o     | Vectors |  x  x  x
          o o    |  ●   ●  | x  x
            o    |         |x
                 Hyperplane
```

| Concept | Description |
|---|---|
| **Linear SVM** | Hyperplane $\mathbf{w} \cdot \mathbf{x} + b = 0$ |
| **Margin** | $\frac{2}{\|\mathbf{w}\|}$ — maximize this |
| **Soft margin** | Allow some misclassifications (slack variable $\xi$) |
| **Kernel trick** | Map to higher dimensions for non-linear separation |

| Kernel | Formula | Use |
|---|---|---|
| Linear | $K(x,y) = x \cdot y$ | Linearly separable |
| Polynomial | $K(x,y) = (x \cdot y + c)^d$ | Moderate non-linearity |
| RBF (Gaussian) | $K(x,y) = e^{-\gamma \|x-y\|^2}$ | General purpose |

### Naive Bayes Classifier

Applies Bayes theorem with **conditional independence** assumption:

$$P(C|x_1,...,x_n) \propto P(C) \prod_{i=1}^{n} P(x_i|C)$$

| Pros | Cons |
|---|---|
| Fast, simple | Independence assumption rarely true |
| Works well with small data | Cannot model feature interactions |
| Good for text classification | Poor probability estimates |

### Neural Networks

```
Input Layer      Hidden Layer(s)     Output Layer
  x₁ ──→ ○ ──┐
              ├──→ ○ ──┐
  x₂ ──→ ○ ──┤        ├──→ ○ ──→ ŷ
              ├──→ ○ ──┘
  x₃ ──→ ○ ──┘

Each connection has a weight w.
Each neuron computes: output = activation(Σ wᵢxᵢ + bias)
```

| Activation | Formula | Use |
|---|---|---|
| Sigmoid | $\sigma(z) = \frac{1}{1+e^{-z}}$ | Output layer (binary) |
| Tanh | $\tanh(z) = \frac{e^z - e^{-z}}{e^z + e^{-z}}$ | Hidden layers |
| ReLU | $f(z) = \max(0, z)$ | Hidden layers (most common) |
| Softmax | $\frac{e^{z_i}}{\sum e^{z_j}}$ | Output (multi-class) |

**Training:** Backpropagation with gradient descent

$$w_{new} = w_{old} - \eta \frac{\partial L}{\partial w}$$

where $\eta$ = learning rate, $L$ = loss function.

### Deep Learning Architectures

| Architecture | Description | Application |
|---|---|---|
| **CNN** | Convolutional layers for spatial features | Image recognition |
| **RNN** | Recurrent connections for sequences | Time series, text |
| **LSTM** | Gated RNN, handles long dependencies | Machine translation |
| **Transformer** | Self-attention, parallel processing | NLP (BERT, GPT), vision |
| **GAN** | Generator vs. discriminator | Image synthesis |
| **Autoencoder** | Encode-decode for representation learning | Dimensionality reduction |

---

## Unsupervised Learning

### K-Means Clustering

```
Algorithm:
1. Initialize k centroids randomly
2. Assign each point to nearest centroid
3. Recompute centroids as mean of assigned points
4. Repeat 2-3 until convergence
```

| Property | Value |
|---|---|
| Objective | Minimize $\sum_{i=1}^{k} \sum_{x \in C_i} \|x - \mu_i\|^2$ |
| Time | $O(nkt)$ per iteration |
| Limitation | Must specify $k$; sensitive to initialization; assumes spherical clusters |

### Hierarchical Clustering

| Type | Approach | Result |
|---|---|---|
| **Agglomerative** (bottom-up) | Start with each point as cluster, merge closest | Dendrogram |
| **Divisive** (top-down) | Start with one cluster, recursively split | Dendrogram |

Linkage criteria: Single (min), Complete (max), Average, Ward's (minimize variance).

---

## Ensemble Methods

| Method | Description | Reduces |
|---|---|---|
| **Bagging** | Train on bootstrap samples, aggregate (vote/average) | Variance |
| **Random Forest** | Bagging + random feature subsets for trees | Variance |
| **Boosting** | Sequentially train on misclassified examples | Bias |
| **AdaBoost** | Weight misclassified examples higher each round | Bias |
| **Gradient Boosting** | Fit new model to residual errors | Bias |

---

## Pattern Recognition

### Pipeline

```
Data → Preprocessing → Feature Extraction → Feature Selection → Classification → Decision
```

### Statistical Pattern Recognition

| Method | Decision Rule |
|---|---|
| **Minimum distance** | Assign to class with nearest mean: $\text{argmin}_k \| x - \mu_k \|$ |
| **Bayes optimal** | Assign to class maximizing $P(C_k | x)$ using Bayes theorem |
| **Linear discriminant** | Decision boundary: $w^T x + w_0 = 0$ |
| **Fisher's LDA** | Maximize between-class / within-class variance ratio |

### Confusion Matrix

|  | Predicted Positive | Predicted Negative |
|---|---|---|
| **Actual Positive** | TP (True Positive) | FN (False Negative) |
| **Actual Negative** | FP (False Positive) | TN (True Negative) |

### Evaluation Metrics

| Metric | Formula | Meaning |
|---|---|---|
| **Accuracy** | $\frac{TP + TN}{TP + TN + FP + FN}$ | Overall correctness |
| **Precision** | $\frac{TP}{TP + FP}$ | Of predicted positive, how many correct |
| **Recall (Sensitivity)** | $\frac{TP}{TP + FN}$ | Of actual positive, how many found |
| **F1 Score** | $\frac{2 \cdot Precision \cdot Recall}{Precision + Recall}$ | Harmonic mean of precision and recall |
| **Specificity** | $\frac{TN}{TN + FP}$ | True negative rate |

### Overfitting vs. Underfitting

| Issue | Cause | Training Error | Test Error | Solution |
|---|---|---|---|---|
| **Underfitting** | Model too simple | High | High | Increase complexity, more features |
| **Good fit** | Balanced | Low | Low | — |
| **Overfitting** | Model too complex | Very low | High | Regularization, more data, dropout, pruning |

### Cross-Validation

| Method | Description |
|---|---|
| **k-Fold CV** | Split data into k folds; train on k-1, test on 1; rotate |
| **Leave-One-Out** | k = n (one sample as test each time) |
| **Stratified k-Fold** | Preserve class proportions in each fold |

---

## Reinforcement Learning

| Concept | Description |
|---|---|
| **Agent** | Learner/decision maker |
| **Environment** | What agent interacts with |
| **State** $s$ | Current situation |
| **Action** $a$ | Choice available to agent |
| **Reward** $r$ | Immediate feedback signal |
| **Policy** $\pi(s)$ | Mapping from states to actions |
| **Value function** $V(s)$ | Expected cumulative reward from state s |
| **Q-function** $Q(s,a)$ | Expected cumulative reward for action a in state s |

### Key Algorithms

| Algorithm | Type | Description |
|---|---|---|
| **Q-Learning** | Model-free, off-policy | Update: $Q(s,a) \leftarrow Q(s,a) + \alpha[r + \gamma \max_{a'} Q(s',a') - Q(s,a)]$ |
| **SARSA** | Model-free, on-policy | Update: $Q(s,a) \leftarrow Q(s,a) + \alpha[r + \gamma Q(s',a') - Q(s,a)]$ |
| **Deep Q-Network** | Uses neural network for Q-function | Handles large/continuous state spaces |
| **Policy Gradient** | Directly optimize policy | REINFORCE, Actor-Critic |

**Exploration vs. Exploitation:** $\epsilon$-greedy — with probability $\epsilon$ explore random action, otherwise exploit best known action.
