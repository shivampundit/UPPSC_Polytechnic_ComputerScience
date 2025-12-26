# Tables Summary - Soft Computing

*Comprehensive comparative tables for quick reference*

---

## Table 1: Hard Computing vs Soft Computing

| Aspect | Hard Computing | Soft Computing |
|--------|----------------|----------------|
| **Precision** | Requires exact input and produces precise output | Tolerates imprecision, approximation |
| **Logic** | Binary logic (True/False, 0/1) | Fuzzy logic (Partial truth, [0,1]) |
| **Mathematical Model** | Requires exact mathematical model | Can work without precise model |
| **Uncertainty Handling** | Cannot handle uncertainty well | Designed to handle uncertainty |
| **Learning** | Rule-based, programmed | Learns from data/experience |
| **Robustness** | Sensitive to noise and errors | Robust to noise and incomplete data |
| **Computation** | Sequential, deterministic | Parallel, stochastic |
| **Human Reasoning** | Different from human thinking | Mimics human-like reasoning |
| **Speed** | Fast for well-defined problems | May be slower but handles complex problems |
| **Cost** | Can be expensive for complex problems | Cost-effective for ill-defined problems |
| **Examples** | Traditional algorithms, Boolean logic | Fuzzy logic, ANNs, GAs |
| **Applications** | Scientific calculations, database | Control systems, pattern recognition |
| **Adaptability** | Fixed, requires reprogramming | Adaptive, self-organizing |
| **Optimization** | Local optimization (gradient-based) | Global optimization capability |
| **Interpretability** | High (explicit rules) | Variable (depends on technique) |

---

## Table 2: Fuzzy Logic vs ANN vs Genetic Algorithms

| Feature | Fuzzy Logic | Artificial Neural Networks | Genetic Algorithms |
|---------|-------------|---------------------------|-------------------|
| **Inspiration** | Human reasoning and linguistic variables | Biological neural networks (brain) | Natural evolution and genetics |
| **Main Strength** | Handles uncertainty and imprecision | Learning patterns from data | Optimization and search |
| **Knowledge Representation** | IF-THEN rules with linguistic terms | Distributed in weights | Encoded in chromosomes |
| **Learning Mechanism** | Manual rule design or learning | Backpropagation, gradient descent | Evolutionary operators |
| **Transparency** | High (interpretable rules) | Low (black box) | Medium (can track evolution) |
| **Input Requirements** | Expert knowledge or data | Large training dataset | Fitness function |
| **Output Type** | Crisp values from fuzzy reasoning | Numerical or classification | Optimal/near-optimal solutions |
| **Computational Speed** | Fast (inference) | Fast (inference), slow (training) | Very slow (many evaluations) |
| **Handling Noisy Data** | Excellent | Good | Good |
| **Scalability** | Limited (rule explosion) | Good (deep networks) | Limited (population size) |
| **Gradient Requirement** | No | Yes (for BP) | No |
| **Best Applications** | Control systems, decision making | Pattern recognition, prediction | Combinatorial optimization |
| **Parameter Tuning** | MF parameters, rules | Weights, biases | Population size, operators |
| **Convergence** | Deterministic | May get stuck in local minima | Stochastic, global search |
| **Parallelization** | Limited | Moderate (batch processing) | High (evaluate population) |
| **Memory Requirements** | Low | High (for large networks) | Medium |
| **Typical Problem Size** | Low-medium dimensional | High dimensional | Variable |
| **Explainability** | Easy to explain | Difficult (XAI needed) | Can trace best solutions |

---

## Table 3: Mamdani vs Sugeno Fuzzy Inference Systems

| Aspect | Mamdani FIS | Sugeno FIS |
|--------|-------------|------------|
| **Consequent Type** | Fuzzy sets | Mathematical functions |
| **Rule Format** | IF x is A THEN y is B | IF x is A THEN y = f(x) |
| **Output Function** | Fuzzy membership functions | Linear or constant |
| **Defuzzification** | Required (centroid, MoM, etc.) | Not required (weighted average) |
| **Computational Cost** | Higher (aggregation + defuzzification) | Lower (direct computation) |
| **Interpretability** | Very high (linguistic output) | Moderate (functional output) |
| **Intuitive Nature** | More intuitive for humans | Less intuitive |
| **Mathematical Analysis** | Difficult | Easier (analytical) |
| **Optimization** | Harder to optimize | Easier (linear parameters) |
| **Adaptive Learning** | Complex | Simpler (ANFIS uses Sugeno) |
| **Rule Base** | Can be large | Usually smaller |
| **Smooth Output** | May have discontinuities | Smoother output surface |
| **Zero-Order Sugeno** | N/A | Output is constant (f = c) |
| **First-Order Sugeno** | N/A | Output is linear (f = ax + by + c) |
| **Applications** | Expert systems, decision support | Adaptive control, ANFIS |
| **Typical Use** | When interpretability is critical | When computational efficiency needed |
| **Example Output** | "Temperature is High" | Temperature = 2x + 3y + 10 |
| **Integration with ANN** | Difficult | Easy (ANFIS) |

---

## Table 4: Membership Function Types

| MF Type | Formula | Shape | Parameters | Advantages | Disadvantages | Use Cases |
|---------|---------|-------|------------|------------|---------------|-----------|
| **Triangular** | max(0, min((x-a)/(b-a), (c-x)/(c-b))) | △ | a, b, c | Simple, fast computation | Not smooth | General purpose, quick prototyping |
| **Trapezoidal** | max(0, min((x-a)/(b-a), 1, (d-x)/(d-c))) | ⊓ | a, b, c, d | Flat top (plateau) | Less precise boundaries | Wide ranges, tolerant systems |
| **Gaussian** | exp(-(x-c)²/(2σ²)) | Bell | c (center), σ (width) | Smooth, differentiable | More computation | ANFIS, gradient-based learning |
| **Generalized Bell** | 1/(1+\|((x-c)/a)\|^(2b)) | Bell | a, b, c | Very smooth, flexible | Complex | Precise modeling |
| **Sigmoid** | 1/(1+exp(-a(x-c))) | S-curve | a (slope), c (center) | Monotonic, smooth | One-sided | Threshold-based decisions |
| **Z-shaped** | Decreasing sigmoid | Z | a, b | Smooth decrease | One direction | "Low" values |
| **S-shaped** | Increasing sigmoid | S | a, b | Smooth increase | One direction | "High" values |
| **Pi-shaped** | Combination of S and Z | ∩ | a, b, c, d | Smooth peak | Many parameters | Normal distributions |
| **Singleton** | 1 if x=a, else 0 | \| | a | Simplest | Not fuzzy | Sugeno consequents |

---

## Table 5: Defuzzification Methods

| Method | Formula | Description | Advantages | Disadvantages | When to Use |
|--------|---------|-------------|------------|---------------|-------------|
| **Centroid (CoG)** | z* = ∫z·μ(z)dz / ∫μ(z)dz | Center of area under aggregated MF | Most popular, intuitive | Computationally expensive | General purpose, accurate needed |
| **Bisector** | Area left of z* = Area right of z* | Divides area into two equal parts | Balanced | Computationally expensive | When symmetry matters |
| **Mean of Maximum (MoM)** | z* = (z₁ + z₂)/2 where μ(z₁)=μ(z₂)=max | Average of max membership points | Simple, fast | Ignores shape info | When max membership clear |
| **Smallest of Maximum (SoM)** | z* = min{z \| μ(z)=max} | Smallest z with max membership | Simple, conservative | May be too cautious | Conservative control |
| **Largest of Maximum (LoM)** | z* = max{z \| μ(z)=max} | Largest z with max membership | Simple, aggressive | May overshoot | Aggressive control |
| **Weighted Average** | z* = Σ(wᵢ·zᵢ) / Σwᵢ | For Sugeno (no aggregation) | Very fast, no aggregation | Only for Sugeno | Sugeno systems |
| **Center of Sums (CoS)** | z* = Σ(zᵢ·∫μᵢ(z)dz) / Σ∫μᵢ(z)dz | Sum individual consequents | Faster than CoG | Less accurate | Real-time systems |
| **Center of Largest Area** | Center of consequent with largest area | Pick most significant rule | Fast | May ignore other rules | When one rule dominates |

---

## Table 6: Activation Functions Comprehensive Comparison

| Function | Formula | Derivative | Range | Zero-Centered | Computational Cost | Vanishing Gradient | Dead Neurons | Primary Use |
|----------|---------|------------|-------|---------------|-------------------|-------------------|--------------|-------------|
| **Sigmoid** | σ(z) = 1/(1+e^(-z)) | σ(z)(1-σ(z)) | (0, 1) | No | High (exp) | Yes (z > 3) | No | Binary classification output |
| **Tanh** | (e^z - e^(-z))/(e^z + e^(-z)) | 1 - tanh²(z) | (-1, 1) | Yes | High (exp) | Yes (z > 2) | No | Hidden layers (older nets) |
| **ReLU** | max(0, z) | 1 if z>0, else 0 | [0, ∞) | No | Very Low | No | Yes (if z<0) | Hidden layers (default choice) |
| **Leaky ReLU** | max(αz, z), α≈0.01 | α if z<0, else 1 | (-∞, ∞) | No | Very Low | No | No | Hidden layers (prevent dead) |
| **Parametric ReLU (PReLU)** | max(αz, z), α learned | α if z<0, else 1 | (-∞, ∞) | No | Very Low | No | No | Hidden layers (learnable slope) |
| **ELU** | z if z>0, else α(e^z-1) | 1 if z>0, else α·e^z | (-α, ∞) | Nearly | Medium | No | No | Hidden layers (smoother) |
| **Softmax** | e^(zᵢ)/Σe^(zⱼ) | Complex (Jacobian) | (0, 1), Σ=1 | N/A | High | Can have | No | Multi-class output only |
| **Softplus** | log(1 + e^z) | σ(z) | (0, ∞) | No | High | Mild | No | Smooth alternative to ReLU |
| **Swish** | z·σ(z) | σ(z) + z·σ(z)(1-σ(z)) | (-∞, ∞) | No | High | No | No | Hidden (Google's, outperforms ReLU) |
| **GELU** | z·Φ(z) | Complex | (-∞, ∞) | No | High | No | No | Transformers (BERT, GPT) |
| **Maxout** | max(w₁·x+b₁, w₂·x+b₂) | - | (-∞, ∞) | Yes | High (multiple) | No | No | Any layer (very flexible) |
| **Linear** | z | 1 | (-∞, ∞) | Yes | Very Low | N/A | N/A | Regression output |

**Key:**
- **Vanishing Gradient:** Gradient becomes very small, slowing learning
- **Dead Neurons:** Neurons stuck at zero output, never activate
- **Zero-Centered:** Output has mean around zero (better for next layer)

**Recommendations:**
- **Hidden Layers:** Start with ReLU, try Leaky ReLU if dead neurons
- **Output - Regression:** Linear
- **Output - Binary:** Sigmoid
- **Output - Multi-class:** Softmax
- **Transformers:** GELU
- **When in doubt:** ReLU

---

## Table 7: Loss Functions

| Loss Function | Formula | Use Case | Advantages | Disadvantages | Robustness to Outliers |
|---------------|---------|----------|------------|---------------|----------------------|
| **Mean Squared Error (MSE)** | (1/n)Σ(yᵢ - tᵢ)² | Regression | Simple, smooth gradient | Sensitive to outliers | Low |
| **Mean Absolute Error (MAE)** | (1/n)Σ\|yᵢ - tᵢ\| | Regression | Robust to outliers | Non-smooth at zero | High |
| **Huber Loss** | ½(y-t)² if \|y-t\|<δ, else δ(\|y-t\| - ½δ) | Regression | Best of MSE and MAE | Extra hyperparameter δ | Medium-High |
| **Binary Cross-Entropy** | -[t·log(y) + (1-t)·log(1-y)] | Binary classification | Probabilistic interpretation | Undefined at y=0,1 | Medium |
| **Categorical Cross-Entropy** | -Σ(tᵢ·log(yᵢ)) | Multi-class classification | Works with softmax | Requires one-hot encoding | Medium |
| **Sparse Categorical CE** | -log(y_true_class) | Multi-class (integer labels) | No one-hot needed | Same as categorical | Medium |
| **Hinge Loss** | max(0, 1 - t·y) | SVM, classification | Margin-based | Not probabilistic | High |
| **Kullback-Leibler (KL) Divergence** | Σ(t·log(t/y)) | Distribution matching | Information theory based | Asymmetric | Low |
| **Focal Loss** | -(1-y)^γ·log(y) | Imbalanced classification | Focuses on hard examples | Extra hyperparameter γ | Medium |
| **Cosine Similarity** | 1 - (y·t)/(\\|y\\|\\|t\\|) | Embedding learning | Angle-based | Scale invariant issues | Medium |

---

## Table 8: Regularization Techniques

| Technique | Method | How It Works | Pros | Cons | Typical Values |
|-----------|--------|--------------|------|------|----------------|
| **L2 (Ridge)** | Add λ·Σw²/2 to loss | Penalizes large weights | Smooth, always differentiable | All weights shrink | λ = 0.01 - 0.0001 |
| **L1 (Lasso)** | Add λ·Σ\|w\| to loss | Penalizes weights | Induces sparsity (some weights → 0) | Non-smooth at zero | λ = 0.01 - 0.0001 |
| **Elastic Net** | L1 + L2 combined | Both penalties | Best of both | Two hyperparameters | α₁=α₂=0.001 |
| **Dropout** | Randomly drop neurons during training | Prevents co-adaptation | Very effective, easy | Slows training, not for RNN | p = 0.2 - 0.5 |
| **DropConnect** | Randomly drop connections | Similar to dropout | More fine-grained | More computation | p = 0.5 |
| **Early Stopping** | Stop training when validation error increases | Simple, effective | No hyperparameters | Need validation set | Patience = 5-10 epochs |
| **Batch Normalization** | Normalize layer inputs | Reduces internal covariate shift | Faster training, regularizing effect | Extra computation, batch size dependency | After conv/dense, before activation |
| **Layer Normalization** | Normalize across features | For RNNs/Transformers | Works with batch size 1 | Less effective for CNNs | In RNNs, Transformers |
| **Data Augmentation** | Generate more training samples | Increases effective dataset size | No overhead at inference | Needs domain knowledge | Image: flip, rotate, crop |
| **Weight Decay** | Directly multiply weights by λ | Equivalent to L2 in SGD | Simple | Same as L2 penalty | λ = 0.9999 per step |
| **Max-Norm Constraint** | Clip weight norms to max value | Hard constraint on weights | Prevents explosion | Extra hyperparameter | Max norm = 3-4 |
| **Noise Injection** | Add noise to inputs/weights | Makes model robust | Implicit regularization | Can slow convergence | Gaussian, σ=0.1 |

---

## Table 9: Gradient Descent Variants

| Algorithm | Update Rule | Memory | Convergence | Learning Rate | Best For | Hyperparameters |
|-----------|-------------|--------|-------------|---------------|----------|-----------------|
| **Batch GD** | w ← w - η·(1/n)·Σ∇E | O(d) | Smooth, can get stuck | Fixed | Small datasets, convex | η |
| **Stochastic GD (SGD)** | w ← w - η·∇Eᵢ | O(d) | Noisy, can escape local minima | Fixed or schedule | Large datasets, online | η, schedule |
| **Mini-batch GD** | w ← w - η·(1/m)·Σ∇Eᵢ | O(d) | Balance of above | Fixed or schedule | Most common, default | η, batch size |
| **Momentum** | v ← βv + η∇E, w ← w - v | O(2d) | Faster, dampens oscillations | Fixed | When gradients noisy | η, β=0.9 |
| **Nesterov Momentum** | v ← βv + η∇E(w-βv), w ← w - v | O(2d) | Better momentum | Fixed | Similar to momentum | η, β=0.9 |
| **Adagrad** | gᵢ ← gᵢ + (∇E)², w ← w - η·∇E/√(gᵢ+ε) | O(2d) | Adapts per parameter | Decays over time | Sparse features | η=0.01, ε=10⁻⁸ |
| **RMSprop** | gᵢ ← β·gᵢ + (1-β)(∇E)², w ← w - η·∇E/√(gᵢ+ε) | O(2d) | Fixes Adagrad decay | Adapts | RNNs | η=0.001, β=0.9 |
| **Adam** | m ← β₁m + (1-β₁)∇E, v ← β₂v + (1-β₂)(∇E)², w ← w - η·m̂/√(v̂+ε) | O(3d) | Fast, robust | Adapts | Most problems (default) | η=0.001, β₁=0.9, β₂=0.999 |
| **AdaMax** | Similar to Adam with ∞-norm | O(3d) | More stable than Adam | Adapts | When Adam unstable | Similar to Adam |
| **Nadam** | Nesterov + Adam | O(3d) | Combines benefits | Adapts | When Adam used | Similar to Adam |
| **AMSGrad** | Adam variant (keeps max v) | O(3d) | Fixes Adam convergence issue | Adapts | Long training | Similar to Adam |

**Recommendation Order:**
1. **Start with Adam** (works for most problems)
2. If unstable, try **RMSprop** or **AdaMax**
3. For RNNs, **RMSprop** or **Adam**
4. For fine-tuning, **SGD with momentum**

---

## Table 10: Selection Methods in Genetic Algorithms

| Method | Description | Formula | Selection Pressure | Diversity | Complexity | Pros | Cons |
|--------|-------------|---------|-------------------|-----------|------------|------|------|
| **Roulette Wheel** | Probability proportional to fitness | P(i) = fᵢ/Σfⱼ | Medium | Can lose diversity | O(n) | Simple, follows natural selection | Premature convergence possible |
| **Stochastic Universal Sampling (SUS)** | Single spin, multiple pointers | Similar to roulette with n pointers | Medium | Better than roulette | O(n) | Minimal spread, fair | Still fitness-proportional issues |
| **Tournament (k=2)** | Pick k random, select best | Random k, return max | Low-Medium | High | O(1) | Simple, parallelizable | May be slow to converge |
| **Tournament (k=5)** | Pick 5 random, select best | Random 5, return max | High | Low-Medium | O(1) | Strong pressure | Can lose diversity quickly |
| **Tournament (k=7+)** | Pick 7+ random, select best | Random k, return max | Very High | Low | O(1) | Very strong selection | High risk of premature convergence |
| **Rank-Based** | Probability based on rank, not raw fitness | P(i) ∝ rank(i) | Medium | Good | O(n log n) | Prevents domination by super-fit | Sorting overhead |
| **Truncation** | Select top k% | Take best k% | Very High | Very Low | O(n log n) | Fast convergence | Loss of diversity, premature convergence |
| **Boltzmann** | Temperature-based probability | P(i) ∝ e^(fᵢ/T) | Decreases over time | Starts high, decreases | O(n) | Simulated annealing effect | Requires temperature schedule |
| **Elitism** | Copy best n directly | Take top n | Very High (for elite) | Preserves best | O(n) | Never loses best solution | Can dominate population if too many |

**Recommendations:**
- **Default:** Tournament selection with k=3
- **High diversity needed:** Tournament k=2 or Rank-based
- **Fast convergence:** Tournament k=5 or Truncation (with caution)
- **Always use:** Elitism (keep 1-2 best)

---

## Table 11: Crossover and Mutation Operators

### Crossover Operators

| Type | Encoding | Description | Example | Exploration | Typical Rate |
|------|----------|-------------|---------|-------------|--------------|
| **Single-Point** | Binary | Cut at one point, swap tails | 110\|101 + 001\|011 → 110\|011, 001\|101 | Medium | 0.6-0.9 |
| **Two-Point** | Binary | Cut at two points, swap middle | 1\|10\|101 + 0\|01\|011 | Medium-High | 0.6-0.9 |
| **Uniform** | Binary | Each gene randomly from parent1 or parent2 | More mixing | High | 0.5-0.7 |
| **Arithmetic (Blend)** | Real-valued | child = α·p1 + (1-α)·p2 | [2.5, 3.1] + [1.8, 4.2] → [2.15, 3.65] | Medium | 0.7-0.9 |
| **Simulated Binary (SBX)** | Real-valued | Mimics binary crossover | Similar to blend but adjustable | Medium | 0.7-0.9 |
| **Order Crossover (OX)** | Permutation | Copy segment, fill from other parent in order | [3,1\|4,2\|5] + [5,4\|2,1\|3] → [5,3\|4,2\|1] | Good for order | 0.6-0.8 |
| **Partially Mapped (PMX)** | Permutation | Map between two segments | For TSP | Good for position | 0.6-0.8 |
| **Cycle Crossover (CX)** | Permutation | Follow cycles of elements | Preserves positions | Medium | 0.5-0.7 |

### Mutation Operators

| Type | Encoding | Description | Example | Impact | Typical Rate |
|------|----------|-------------|---------|--------|--------------|
| **Bit-Flip** | Binary | Flip 0↔1 | 1101 → 1001 | Local | 1/L (L=length) |
| **Gaussian** | Real-valued | Add Gaussian noise | x → x + N(0,σ) | Adjustable (σ) | 0.01-0.1 |
| **Uniform** | Real-valued | Random value in range | x → x + U(-δ,δ) | Medium | 0.01-0.1 |
| **Polynomial** | Real-valued | Polynomial distribution | Controlled spread | Medium | 0.01-0.1 |
| **Swap** | Permutation | Swap two positions | [1,2,3,4,5] → [1,4,3,2,5] | Local | 0.01-0.05 |
| **Inversion** | Permutation | Reverse a segment | [1,2,3,4,5] → [1,4,3,2,5] | Medium | 0.01-0.05 |
| **Insertion** | Permutation | Move element to new position | [1,2,3,4,5] → [1,3,4,2,5] | Local | 0.01-0.05 |
| **Scramble** | Permutation | Shuffle a segment | [1,2,3,4,5] → [1,4,2,3,5] | High | 0.01-0.05 |

**Key Principles:**
- **Crossover Rate:** High (0.6-0.9) - Main exploration mechanism
- **Mutation Rate:** Low (0.001-0.1 per gene) - Fine-tuning and diversity
- **Balance:** High crossover + low mutation = good performance
- **Adaptive:** Can decrease mutation rate over generations

---

## Table 12: Hybrid Soft Computing Systems

| Hybrid Type | Components | Architecture | Learning Mechanism | Advantages | Disadvantages | Applications |
|-------------|------------|--------------|-------------------|------------|---------------|--------------|
| **ANFIS** | Fuzzy + ANN | 5-layer network (Fuzzify-Rule-Normalize-Consequent-Sum) | Hybrid (forward LSE + backward GD) | Interpretable + Learning | Limited to Sugeno, setup complexity | Time series, control, system ID |
| **Genetic-Fuzzy** | GA + Fuzzy | GA evolves MFs/rules, fuzzy system for inference | Evolutionary (GA) | Automatic rule generation | Slow optimization | Classifier design, controller tuning |
| **Neuro-Fuzzy** | ANN + Fuzzy | ANN learns fuzzy rules | Backpropagation | Fast learning | Less interpretable than pure fuzzy | Pattern recognition, decision support |
| **Neuro-Genetic** | ANN + GA | GA optimizes architecture/weights, ANN for computation | Evolutionary (GA) + optional BP | Global optimization, no gradient needed | Very slow | Architecture search, weight init |
| **Fuzzy-ANN** | Fuzzy + ANN | Fuzzy preprocessing, ANN classification | ANN learning | Handles uncertainty | Complex pipeline | Diagnosis systems |
| **GA-ANN** | GA + ANN | GA for feature/architecture selection, ANN for learning | Combined | Feature optimization | Computational cost | Feature selection, model selection |
| **GA-Fuzzy-ANN** | All three | GA optimizes, Fuzzy reasons, ANN learns | Multi-stage | Comprehensive | Very complex | Advanced decision systems |
| **Swarm-ANN** | PSO/ACO + ANN | Swarm for training/selection | Swarm intelligence | No gradient, parallelizable | Many evaluations | When BP fails, multi-modal |
| **Evolutionary-Fuzzy** | ES + Fuzzy | Evolution strategies optimize fuzzy system | Evolutionary | Self-adaptive | Complex | Adaptive control |

**Design Guidelines:**
- **Need interpretability:** Fuzzy-based hybrids
- **Need learning:** ANN-based hybrids
- **Need optimization:** GA/PSO-based hybrids
- **Need all:** ANFIS or triple hybrids (complex but comprehensive)

---

## Table 13: Deep Learning Architectures

| Architecture | Key Components | Strengths | Typical Applications | Parameter Count | Training Time |
|--------------|---------------|-----------|---------------------|-----------------|---------------|
| **CNN** | Conv layers, Pooling, FC | Spatial hierarchy, translation invariance | Image classification, object detection | Millions (10M-100M) | Hours-Days |
| **RNN** | Recurrent connections | Sequential data, temporal dependencies | Text, time series, speech | Moderate (1M-10M) | Hours-Days |
| **LSTM** | Cell state, Gates (forget/input/output) | Long-term dependencies | Language modeling, translation | Moderate (1M-10M) | Days |
| **GRU** | Reset/Update gates | Simpler than LSTM, faster | Similar to LSTM | Moderate (1M-10M) | Days |
| **Transformer** | Self-attention, Multi-head attention | Parallel processing, long-range dependencies | NLP (BERT, GPT), Vision (ViT) | Huge (100M-175B) | Days-Weeks |
| **GAN** | Generator + Discriminator | Data generation, adversarial training | Image generation, style transfer | Large (10M-100M) | Days-Weeks |
| **Autoencoder** | Encoder + Decoder | Dimensionality reduction, reconstruction | Anomaly detection, denoising | Moderate (1M-10M) | Hours |
| **VAE** | Probabilistic encoder/decoder | Generative modeling | Image generation, semi-supervised | Moderate (1M-10M) | Days |
| **ResNet** | Skip connections | Very deep networks (50-152 layers) | Image classification | Large (25M-60M) | Days |
| **U-Net** | Encoder-decoder with skip connections | Segmentation | Medical image segmentation | Moderate (10M-30M) | Hours-Days |

---

## Table 14: XAI (Explainable AI) Methods

| Method | Type | How It Works | Pros | Cons | Best For |
|--------|------|--------------|------|------|----------|
| **LIME** | Model-agnostic | Local linear approximation | Works with any model, local fidelity | Unstable, sampling needed | Any model, local explanations |
| **SHAP** | Model-agnostic | Shapley values from game theory | Theoretically grounded, fair attribution | Computationally expensive | Feature importance, any model |
| **Grad-CAM** | CNN-specific | Gradient-weighted activation maps | Visual, intuitive for images | Only for CNNs | Image classification (CNN) |
| **Integrated Gradients** | Gradient-based | Path integral of gradients | Satisfies axioms, baseline-based | Requires baseline | Neural networks |
| **Attention Visualization** | Architecture-specific | Visualize attention weights | Built into model | Only for attention models | Transformers, attention networks |
| **Saliency Maps** | Gradient-based | Gradient of output w.r.t. input | Simple, fast | Noisy | Images, neural networks |
| **Layer-wise Relevance Propagation (LRP)** | Backpropagation | Redistribute prediction score | Layer-by-layer | Complex implementation | Neural networks |
| **Counterfactual Explanations** | Perturbation-based | Find minimal change to flip decision | Actionable | May be infeasible | Decision support |
| **Rule Extraction** | Post-hoc | Extract rules from trained model | Interpretable output | May not be faithful | Decision trees from NNs |

---

## Table 15: Transfer Learning Strategies

| Strategy | Description | Layers Modified | Training Data Needed | Training Time | When to Use |
|----------|-------------|-----------------|---------------------|---------------|-------------|
| **Feature Extraction** | Use pre-trained as fixed feature extractor | Only new top layers | Very little (100s) | Very fast (minutes) | Very different task, small data |
| **Fine-tuning (Top)** | Unfreeze and train only top few layers | Top 1-3 layers + new layers | Small (1000s) | Fast (hours) | Somewhat similar task, small data |
| **Fine-tuning (All)** | Unfreeze and train all layers with low LR | All layers | Medium (10,000s) | Medium (hours-day) | Similar task, medium data |
| **Progressive Unfreezing** | Gradually unfreeze layers from top to bottom | Incrementally more layers | Medium-Large | Medium-Long | Complex tasks, careful tuning |
| **Discriminative Fine-tuning** | Different learning rates per layer | All layers (different LRs) | Medium | Medium | When lower layers need less change |
| **Chain-Thaw** | Unfreeze one layer at a time, train, repeat | Sequential | Medium | Long | Very careful transfer |
| **Gradual Unfreezing** | Slowly increase number of trainable layers | Progressively | Medium | Medium | Balanced approach |

**General Guidelines:**
- **More similar tasks:** More fine-tuning
- **Less data:** More freezing
- **Very different tasks:** Fewer layers transferred
- **Learning rate:** 10-100× smaller for fine-tuning vs training from scratch

---

## Table 16: Model Compression Techniques (Edge AI)

| Technique | Method | Compression Ratio | Accuracy Impact | Speed Gain | Memory Reduction | Use Case |
|-----------|--------|------------------|-----------------|------------|------------------|----------|
| **Quantization (INT8)** | Reduce precision FP32→INT8 | 4× | < 1% | 2-4× | 4× | Mobile, IoT |
| **Quantization (INT4)** | FP32→INT4 | 8× | 1-3% | 4-8× | 8× | Very constrained devices |
| **Unstructured Pruning** | Remove individual weights | 2-10× | < 1% | Limited (sparse ops needed) | 2-10× | Research, specialized hardware |
| **Structured Pruning** | Remove neurons/filters | 2-5× | 1-3% | 2-5× | 2-5× | General mobile deployment |
| **Knowledge Distillation** | Train small model from large | 5-10× | 1-5% | 5-10× | 5-10× | When starting from scratch |
| **Low-Rank Factorization** | Decompose weight matrices | 2-3× | < 1% | 1.5-2× | 2-3× | Matrix-heavy layers (FC) |
| **Architecture Search** | Find efficient architectures | Variable | Minimal | Variable | Variable | Custom mobile models (MobileNet) |
| **Huffman Encoding** | Compress weight storage | 2-3× | 0% | 1× (storage only) | 2-3× | Model storage/transmission |

**Practical Workflow:**
1. Train full model (FP32)
2. Apply pruning (remove 50-70% weights)
3. Fine-tune pruned model
4. Apply quantization (FP32→INT8)
5. Fine-tune quantized model
6. Deploy

---

## Table 17: Swarm Intelligence Algorithms

| Algorithm | Inspiration | Key Operators | Parameters | Strengths | Weaknesses | Best For |
|-----------|-------------|---------------|------------|-----------|------------|----------|
| **PSO** | Bird flocking | Velocity update (personal/global best) | w, c₁, c₂ | Simple, fast convergence | Can get stuck | Continuous optimization |
| **ACO** | Ant foraging | Pheromone update, probability selection | α, β, ρ | Good for combinatorial | Slow convergence | TSP, routing |
| **ABC** | Bee foraging | Employed, onlooker, scout bees | limit | Balance exploration/exploitation | Many food sources needed | Function optimization |
| **FA** | Firefly flashing | Attraction based on brightness | α, β, γ | Multiple optima | Sensitive to parameters | Multi-modal optimization |
| **BA** | Bat echolocation | Frequency, loudness, pulse rate | A, r, Q | Fast, good local search | Complex | Continuous/discrete |
| **GSA** | Gravitational force | Mass, acceleration, velocity | G₀, α | Physics-inspired | Slow | Multi-objective |
| **CS** | Cuckoo breeding | Levy flights | pa (discovery rate) | Good global search | Can be slow | Function optimization |

**PSO vs GA:**
- **PSO:** Faster, fewer parameters, continuous optimization
- **GA:** More robust, better for discrete, more variations

---

## Table 18: Application Domain Mapping

| Domain | Problem Type | Fuzzy Logic | ANN | GA | Hybrid | Example |
|--------|--------------|-------------|-----|----|--------|---------|
| **Control Systems** | Real-time control | ✓✓✓ | ✓ | ✗ | ANFIS | Washing machine, AC, ABS |
| **Pattern Recognition** | Classification | ✓ | ✓✓✓ | ✗ | CNN | Face recognition, OCR |
| **Time Series Prediction** | Forecasting | ✓ | ✓✓✓ | ✗ | ANFIS, LSTM | Stock market, weather |
| **Optimization** | Search optimal solution | ✗ | ✗ | ✓✓✓ | GA+ANN | Job scheduling, TSP |
| **Medical Diagnosis** | Decision support | ✓✓ | ✓✓ | ✓ | Fuzzy-ANN | Disease prediction |
| **Image Analysis** | Segmentation, detection | ✗ | ✓✓✓ | ✗ | CNN, U-Net | Medical imaging |
| **Robotics** | Navigation, control | ✓✓ | ✓✓ | ✓ | Neuro-fuzzy | Mobile robots |
| **Finance** | Risk assessment | ✓✓ | ✓✓ | ✓ | Hybrid | Credit scoring, fraud |
| **NLP** | Language understanding | ✗ | ✓✓✓ | ✗ | Transformers | Translation, chatbots |
| **Game Playing** | Strategy learning | ✓ | ✓✓✓ | ✓ | Deep RL | AlphaGo |
| **Manufacturing** | Quality control | ✓✓ | ✓✓ | ✓✓ | All | Defect detection, scheduling |
| **Engineering Design** | Structural optimization | ✗ | ✓ | ✓✓✓ | GA+FEA | Bridge design |

**Legend:** ✓✓✓ = Excellent fit, ✓✓ = Good fit, ✓ = Can be used, ✗ = Not typical

---

## Table 19: Parameter Tuning Guidelines

### Fuzzy Systems

| Parameter | Typical Range | Impact | Tuning Strategy |
|-----------|---------------|--------|-----------------|
| Number of MFs per input | 3-7 | Granularity vs complexity | Start with 3-5, increase if needed |
| MF type | Triangular, Gaussian | Computation vs smoothness | Triangular for speed, Gaussian for learning |
| MF overlap | 25-75% | Smoothness of output | 50% overlap at midpoint |
| Number of rules | 3^n to 7^n (n inputs) | Completeness vs complexity | Cover critical regions, prune redundant |
| Defuzzification method | Centroid, MoM | Accuracy vs speed | Centroid for accuracy, MoM for speed |

### Neural Networks

| Parameter | Typical Range | Impact | Tuning Strategy |
|-----------|---------------|--------|-----------------|
| Learning rate | 0.0001-0.1 | Convergence speed vs stability | Start 0.001, decay over time |
| Batch size | 16-256 | Memory vs generalization | 32-64 for most, larger if GPU memory allows |
| Hidden layers | 1-5 | Capacity vs overfitting | Start with 1-2, add if underfit |
| Neurons per layer | 16-512 | Capacity vs overfitting | Start with 2× input size |
| Dropout rate | 0.2-0.5 | Regularization | 0.5 for FC layers, 0.2 for conv |
| L2 regularization | 0.0001-0.01 | Weight penalty | Start 0.001, increase if overfit |
| Epochs | 10-1000 | Training time vs convergence | Use early stopping |

### Genetic Algorithms

| Parameter | Typical Range | Impact | Tuning Strategy |
|-----------|---------------|--------|-----------------|
| Population size | 50-500 | Diversity vs speed | 10×chromosome_length |
| Crossover rate | 0.6-0.95 | Exploration | High (0.8-0.9) |
| Mutation rate | 0.001-0.1 (per gene) | Fine-tuning vs randomness | 1/chromosome_length |
| Selection pressure (k) | 2-5 | Convergence speed | k=3 balanced |
| Elitism count | 1-5 | Preserve best | 1-2 individuals |
| Generations | 50-500 | Termination | Until convergence |

---

## Summary: When to Use What

| Scenario | Recommended Technique | Rationale |
|----------|----------------------|-----------|
| **Uncertain, imprecise inputs** | Fuzzy Logic | Handles linguistic variables naturally |
| **Large labeled dataset available** | ANN (supervised) | Learning from examples |
| **Combinatorial optimization** | GA or PSO | Explore large search spaces |
| **Real-time control** | Fuzzy or lightweight ANN | Fast inference |
| **Need interpretability** | Fuzzy or decision trees | Transparent rules |
| **High-dimensional data** | Deep ANN (CNN/RNN) | Automatic feature learning |
| **Limited data** | Transfer learning | Leverage pre-trained models |
| **Non-differentiable objective** | GA or PSO | No gradient needed |
| **Sequential/temporal data** | RNN/LSTM | Captures dependencies |
| **Multi-objective optimization** | NSGA-II (multi-objective GA) | Pareto front |

---

*This comprehensive table summary provides quick reference for all major concepts, comparisons, and practical guidelines in Soft Computing.*
