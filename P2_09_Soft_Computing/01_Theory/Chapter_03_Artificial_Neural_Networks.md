# Chapter 03: Artificial Neural Networks

## Objectives
- Understand biological inspiration and artificial neuron models in detail
- Master activation functions with mathematical formulations and derivatives
- Learn perceptron architecture, convergence theorem, and limitations
- Comprehend MLP architecture and universal approximation theorem
- Master backpropagation algorithm with complete mathematical derivation
- Understand gradient descent variants and optimization algorithms
- Apply regularization techniques to prevent overfitting
- Understand loss functions and their applications
- Learn advanced architectures (CNN, RNN) fundamentals
- Apply ANNs to real-world problems with practical insights

---

## 1. Introduction to Artificial Neural Networks

### 1.1 Biological Neural Networks
**Biological Neuron Structure:**
- **Dendrites**: Receive signals from other neurons
- **Soma (Cell Body)**: Processes incoming signals
- **Axon**: Transmits output signals to other neurons
- **Synapses**: Connection points between neurons with varying strengths
- **Neurotransmitters**: Chemical signals transmitted across synapses

**Neural Signal Processing:**
- Neurons receive electrical/chemical signals through dendrites
- Signals are summed in the soma
- If total exceeds threshold, neuron "fires" (action potential)
- Signal propagates down axon to other neurons
- Synaptic weights change with learning (synaptic plasticity)

### 1.2 Artificial Neuron Model (McCulloch-Pitts)
**Mathematical Model:**
```
Inputs: x₁, x₂, ..., xₙ
Weights: w₁, w₂, ..., wₙ
Bias: b

Net Input: z = Σ(wᵢxᵢ) + b = w·x + b
Output: y = φ(z)
```

**Components:**
1. **Input Layer**: Receives external data
2. **Weights**: Represent synaptic strengths (learnable parameters)
3. **Summation**: Weighted sum of inputs
4. **Bias**: Threshold adjustment parameter
5. **Activation Function**: Non-linear transformation
6. **Output**: Final result

**Comparison Table:**

| Aspect | Biological Neuron | Artificial Neuron |
|--------|------------------|-------------------|
| Input | Dendrites | Input values xᵢ |
| Processing | Soma | Summation function |
| Threshold | Firing threshold | Bias b |
| Connection | Synapse | Weight wᵢ |
| Output | Axon signal | Activation φ(z) |
| Learning | Synaptic plasticity | Weight updates |
| Speed | ~ms | ~ns (much faster) |
| Energy | Very efficient | High power consumption |
| Fault Tolerance | High | Low |
| Parallelism | Massive | Limited (hardware dependent) |

---

## 2. Activation Functions

### 2.1 Why Activation Functions?
- Introduce **non-linearity** into the network
- Without activation, multiple layers = single linear transformation
- Enable learning of complex patterns and decision boundaries
- Different functions suit different problems and layers

### 2.2 Common Activation Functions

#### A. Sigmoid (Logistic) Function
**Formula:**
$$\sigma(z) = \frac{1}{1 + e^{-z}}$$

**Derivative:**
$$\sigma'(z) = \sigma(z)(1 - \sigma(z))$$

**Properties:**
- **Range**: (0, 1)
- **Output Interpretation**: Probability for binary classification
- **Smooth**: Continuously differentiable
- **Monotonic**: Always increasing

**Advantages:**
- Smooth gradient
- Clear probabilistic interpretation
- Good for output layer in binary classification

**Disadvantages:**
- **Vanishing gradient**: For |z| > 3, gradient ≈ 0
- Outputs not zero-centered (always positive)
- Computationally expensive (exponential)

**Use Cases:**
- Binary classification output layer
- Gates in LSTM networks

#### B. Hyperbolic Tangent (tanh)
**Formula:**
$$\tanh(z) = \frac{e^z - e^{-z}}{e^z + e^{-z}} = \frac{2}{1 + e^{-2z}} - 1$$

**Derivative:**
$$\tanh'(z) = 1 - \tanh^2(z)$$

**Properties:**
- **Range**: (-1, 1)
- **Zero-centered**: Mean output ≈ 0
- Stronger gradient than sigmoid

**Advantages:**
- Zero-centered (better than sigmoid)
- Stronger gradients than sigmoid
- Symmetric around origin

**Disadvantages:**
- Still suffers from vanishing gradient
- Computationally expensive

**Use Cases:**
- Hidden layers in shallow networks
- RNN/LSTM internal activations

#### C. Rectified Linear Unit (ReLU)
**Formula:**
$$\text{ReLU}(z) = \max(0, z) = \begin{cases} z & \text{if } z > 0 \\ 0 & \text{if } z \leq 0 \end{cases}$$

**Derivative:**
$$\text{ReLU}'(z) = \begin{cases} 1 & \text{if } z > 0 \\ 0 & \text{if } z \leq 0 \end{cases}$$

**Properties:**
- **Range**: [0, ∞)
- **Sparse activation**: Many neurons output 0
- **Linear for positive values**: Easy gradient propagation

**Advantages:**
- **No vanishing gradient** for positive values
- Computationally efficient (simple max operation)
- Faster convergence than sigmoid/tanh
- Sparse representations (some neurons inactive)

**Disadvantages:**
- **Dying ReLU problem**: Neurons can permanently die (output 0)
- Not zero-centered
- Unbounded output (can lead to exploding activations)

**Use Cases:**
- Default choice for hidden layers in deep networks
- CNNs, ResNets, modern architectures

#### D. Leaky ReLU
**Formula:**
$$\text{Leaky ReLU}(z) = \max(\alpha z, z) = \begin{cases} z & \text{if } z > 0 \\ \alpha z & \text{if } z \leq 0 \end{cases}$$

where α is a small constant (typically 0.01)

**Derivative:**
$$\text{Leaky ReLU}'(z) = \begin{cases} 1 & \text{if } z > 0 \\ \alpha & \text{if } z \leq 0 \end{cases}$$

**Advantages:**
- Solves dying ReLU problem
- Small gradient for negative values maintains learning
- All ReLU advantages retained

**Variants:**
- **Parametric ReLU (PReLU)**: α is learnable parameter
- **Randomized Leaky ReLU (RReLU)**: α sampled from uniform distribution

**Use Cases:**
- Deep networks where ReLU causes dying neurons
- Alternative to ReLU when training is unstable

#### E. Exponential Linear Unit (ELU)
**Formula:**
$$\text{ELU}(z) = \begin{cases} z & \text{if } z > 0 \\ \alpha(e^z - 1) & \text{if } z \leq 0 \end{cases}$$

**Derivative:**
$$\text{ELU}'(z) = \begin{cases} 1 & \text{if } z > 0 \\ \alpha e^z & \text{if } z \leq 0 \end{cases}$$

**Advantages:**
- Smooth everywhere (unlike ReLU)
- Negative values push mean activations closer to 0
- No dying ReLU problem
- Robust to noise

**Disadvantages:**
- Computationally expensive (exponential)
- Extra hyperparameter α

#### F. Softmax Function (Multi-class Output)
**Formula (for output vector z):**
$$\text{Softmax}(z_i) = \frac{e^{z_i}}{\sum_{j=1}^K e^{z_j}}$$

**Properties:**
- Converts logits to probability distribution
- Output sum = 1
- Each output ∈ (0, 1)

**Use Cases:**
- Multi-class classification output layer
- Attention mechanisms

### 2.3 Activation Function Selection Guide

| Layer Type | Recommended Activation | Reason |
|------------|----------------------|--------|
| Hidden layers (deep networks) | ReLU, Leaky ReLU | Fast, no vanishing gradient |
| Hidden layers (shallow) | tanh | Zero-centered, works well |
| Binary classification output | Sigmoid | Probability interpretation |
| Multi-class output | Softmax | Probability distribution |
| Regression output | Linear (no activation) | Direct value prediction |
| Specific architectures | Specialized (e.g., Swish) | Architecture-dependent |

---

## 3. Perceptron

### 3.1 Single Layer Perceptron (SLP)
**Architecture:**
- Input layer: n inputs
- No hidden layer
- Output layer: 1 or more neurons
- Fully connected from input to output

**Mathematical Model:**
$$y = \phi\left(\sum_{i=1}^n w_i x_i + b\right) = \phi(w^T x + b)$$

**For Binary Classification:**
$$y = \text{sign}(w^T x + b) = \begin{cases} +1 & \text{if } w^T x + b > 0 \\ -1 & \text{if } w^T x + b \leq 0 \end{cases}$$

**Decision Boundary:**
- Defined by: $w^T x + b = 0$
- This is a **hyperplane** in n-dimensional space
- **Linear classifier**: Can only separate linearly separable data

### 3.2 Perceptron Learning Algorithm
**Algorithm:**
```
Initialize weights w and bias b randomly (or to 0)
Repeat until convergence:
    For each training sample (x, y):
        1. Compute output: ŷ = sign(w^T x + b)
        2. If ŷ ≠ y (misclassification):
           Update: w ← w + η·y·x
                   b ← b + η·y
        3. Else: No update
```

**Update Rule Intuition:**
- If correct prediction: No change
- If y = +1 predicted as -1: w^T x + b too small → increase w, b
- If y = -1 predicted as +1: w^T x + b too large → decrease w, b
- Learning rate η controls step size

### 3.3 Perceptron Convergence Theorem
**Theorem Statement:**
If training data is **linearly separable**, the perceptron learning algorithm will converge to a solution in **finite iterations**.

**Proof Sketch:**
1. Assume optimal weight vector w* exists with ||w*|| = 1
2. Define margin: γ = min(y(w*^T x))
3. Each update increases alignment with w*: w^T w* increases by at least γ
4. But ||w||² increases bounded by max ||x||²
5. Eventually w^T w* / ||w|| approaches 1 → convergence

**Convergence Bound:**
$$\text{Number of updates} \leq \frac{R^2}{\gamma^2}$$

where R = max ||x|| and γ = margin

**Key Points:**
- **Guaranteed convergence** for linearly separable data
- **No guarantee** for non-separable data (may oscillate forever)
- Convergence time depends on margin and data scale

### 3.4 Limitations of Perceptron
**1. Linear Separability Requirement**
- Can only learn linearly separable functions
- Cannot solve non-linear problems

**2. XOR Problem (Classic Example)**
```
XOR Truth Table:
x₁  x₂  | y
0   0   | 0
0   1   | 1
1   0   | 1
1   1   | 0
```

**Why Perceptron Fails:**
- No single straight line can separate classes
- Decision boundary must be non-linear
- Requires at least one hidden layer

**Mathematical Proof:**
Assume perceptron can solve XOR: y = sign(w₁x₁ + w₂x₂ + b)
- For (0,0) → 0: b < 0
- For (0,1) → 1: w₂ + b > 0 → w₂ > -b > 0
- For (1,0) → 1: w₁ + b > 0 → w₁ > -b > 0
- For (1,1) → 0: w₁ + w₂ + b < 0

But from above: w₁ + w₂ > -2b > 0, contradicts w₁ + w₂ + b < 0
**Contradiction!** Perceptron cannot solve XOR.

**3. Other Limitations:**
- Cannot learn feature representations
- No hidden layers for abstraction
- Limited expressive power

---

## 4. Multilayer Perceptron (MLP)

### 4.1 MLP Architecture
**Structure:**
```
Input Layer → Hidden Layer(s) → Output Layer
```

**Components:**
- **Input Layer**: n₀ neurons (features)
- **Hidden Layers**: L layers with n₁, n₂, ..., n_L neurons
- **Output Layer**: n_out neurons (classes/values)
- **Connections**: Fully connected between adjacent layers
- **Total Parameters**: Σ(n_i × n_{i+1} + n_{i+1}) for all layers

**Example: 3-Layer Network (1 hidden layer)**
```
Input: 4 neurons
Hidden: 5 neurons (with ReLU)
Output: 3 neurons (with Softmax)

Parameters = (4×5 + 5) + (5×3 + 3) = 25 + 18 = 43
```

### 4.2 Forward Propagation
**Mathematical Formulation:**

For layer l:
$$z^{[l]} = W^{[l]} a^{[l-1]} + b^{[l]}$$
$$a^{[l]} = \phi^{[l]}(z^{[l]})$$

where:
- $a^{[l]}$ = activations of layer l
- $W^{[l]}$ = weight matrix for layer l
- $b^{[l]}$ = bias vector for layer l
- $\phi^{[l]}$ = activation function for layer l
- $a^{[0]} = x$ (input)

**Complete Forward Pass:**
```
Layer 1 (hidden): z⁽¹⁾ = W⁽¹⁾x + b⁽¹⁾,  a⁽¹⁾ = ReLU(z⁽¹⁾)
Layer 2 (output): z⁽²⁾ = W⁽²⁾a⁽¹⁾ + b⁽²⁾, a⁽²⁾ = Softmax(z⁽²⁾)
Output: ŷ = a⁽²⁾
```

### 4.3 Universal Approximation Theorem
**Theorem (Cybenko, 1989; Hornik, 1991):**
A feedforward network with:
- Single hidden layer
- Sufficient number of neurons
- Non-linear activation function

can approximate **any continuous function** on a compact subset of ℝⁿ to **arbitrary accuracy**.

**Mathematical Statement:**
For any continuous function f: [0,1]ⁿ → ℝ and ε > 0, there exists an MLP with one hidden layer:
$$F(x) = \sum_{j=1}^N v_j \phi(w_j^T x + b_j)$$

such that: $|F(x) - f(x)| < \varepsilon$ for all x.

**Implications:**
- MLPs are **universal function approximators**
- One hidden layer is theoretically sufficient
- In practice, deeper networks learn more efficiently

**Depth vs Width Trade-off:**
- **Shallow & Wide**: Many neurons in one hidden layer
  - More parameters
  - Harder to train
  - Less feature hierarchy
  
- **Deep & Narrow**: Multiple hidden layers with fewer neurons
  - Fewer parameters for same expressiveness
  - Better feature learning (hierarchical)
  - Preferred in modern deep learning

---

## 5. Backpropagation Algorithm

### 5.1 Intuition
**Problem:**
- Given loss function L(ŷ, y), need to find ∂L/∂W and ∂L/∂b for all layers
- Direct computation is complex in deep networks
- Backpropagation efficiently computes gradients using **chain rule**

**Key Idea:**
- Forward pass: Compute outputs and loss
- Backward pass: Propagate gradients from output to input
- Each layer uses chain rule to compute local gradients

### 5.2 Mathematical Derivation

**Setup:**
- Loss function: L(ŷ, y)
- Layer l: $z^{[l]} = W^{[l]} a^{[l-1]} + b^{[l]}$, $a^{[l]} = \phi(z^{[l]})$

**Define Error Term:**
$$\delta^{[l]} = \frac{\partial L}{\partial z^{[l]}}$$

**Output Layer Error (L = last layer):**
$$\delta^{[L]} = \frac{\partial L}{\partial a^{[L]}} \odot \phi'(z^{[L]})$$

For MSE loss and linear output:
$$\delta^{[L]} = a^{[L]} - y$$

For cross-entropy and softmax:
$$\delta^{[L]} = a^{[L]} - y$$ (simplified form)

**Hidden Layer Error (Backpropagation):**
$$\delta^{[l]} = (W^{[l+1]})^T \delta^{[l+1]} \odot \phi'(z^{[l]})$$

**Gradients:**
$$\frac{\partial L}{\partial W^{[l]}} = \delta^{[l]} (a^{[l-1]})^T$$
$$\frac{\partial L}{\partial b^{[l]}} = \delta^{[l]}$$

### 5.3 Backpropagation Algorithm (Step-by-Step)

**Algorithm:**
```
1. Forward Pass:
   For l = 1 to L:
       z⁽ˡ⁾ = W⁽ˡ⁾a⁽ˡ⁻¹⁾ + b⁽ˡ⁾
       a⁽ˡ⁾ = φ(z⁽ˡ⁾)
   Compute loss: L(a⁽ᴸ⁾, y)

2. Backward Pass:
   Compute output layer error:
       δ⁽ᴸ⁾ = ∂L/∂a⁽ᴸ⁾ ⊙ φ'(z⁽ᴸ⁾)
   
   For l = L-1 down to 1:
       δ⁽ˡ⁾ = (W⁽ˡ⁺¹⁾)ᵀδ⁽ˡ⁺¹⁾ ⊙ φ'(z⁽ˡ⁾)
   
   Compute gradients:
       ∂L/∂W⁽ˡ⁾ = δ⁽ˡ⁾(a⁽ˡ⁻¹⁾)ᵀ
       ∂L/∂b⁽ˡ⁾ = δ⁽ˡ⁾

3. Update Weights:
   W⁽ˡ⁾ ← W⁽ˡ⁾ - η·∂L/∂W⁽ˡ⁾
   b⁽ˡ⁾ ← b⁽ˡ⁾ - η·∂L/∂b⁽ˡ⁾
```

### 5.4 Numerical Example: Backpropagation
**Network:**
- Input: 2 features
- Hidden: 2 neurons (sigmoid activation)
- Output: 1 neuron (sigmoid activation)
- Loss: MSE

**Weights:**
```
W⁽¹⁾ = [[0.15, 0.20],   b⁽¹⁾ = [0.35]
        [0.25, 0.30]]          [0.35]

W⁽²⁾ = [[0.40, 0.45]]   b⁽²⁾ = [0.60]
```

**Input:** x = [0.05, 0.10], **Target:** y = 0.01, **Learning rate:** η = 0.5

**Forward Pass:**
```
z⁽¹⁾₁ = 0.15×0.05 + 0.20×0.10 + 0.35 = 0.3775
a⁽¹⁾₁ = σ(0.3775) = 0.5933

z⁽¹⁾₂ = 0.25×0.05 + 0.30×0.10 + 0.35 = 0.3925
a⁽¹⁾₂ = σ(0.3925) = 0.5969

z⁽²⁾ = 0.40×0.5933 + 0.45×0.5969 + 0.60 = 1.1059
a⁽²⁾ = σ(1.1059) = 0.7514

Loss = ½(0.7514 - 0.01)² = 0.2748
```

**Backward Pass:**
```
Output layer error:
δ⁽²⁾ = (a⁽²⁾ - y)·a⁽²⁾·(1 - a⁽²⁾)
     = (0.7514 - 0.01)×0.7514×(1 - 0.7514) = 0.1385

Hidden layer errors:
δ⁽¹⁾₁ = δ⁽²⁾·W⁽²⁾₁₁·a⁽¹⁾₁·(1 - a⁽¹⁾₁)
      = 0.1385×0.40×0.5933×(1 - 0.5933) = 0.0134

δ⁽¹⁾₂ = 0.1385×0.45×0.5969×(1 - 0.5969) = 0.0150

Gradients:
∂L/∂W⁽²⁾₁₁ = δ⁽²⁾·a⁽¹⁾₁ = 0.1385×0.5933 = 0.0822
∂L/∂W⁽²⁾₁₂ = δ⁽²⁾·a⁽¹⁾₂ = 0.1385×0.5969 = 0.0827
∂L/∂b⁽²⁾ = δ⁽²⁾ = 0.1385

∂L/∂W⁽¹⁾₁₁ = δ⁽¹⁾₁·x₁ = 0.0134×0.05 = 0.0007
∂L/∂W⁽¹⁾₁₂ = δ⁽¹⁾₁·x₂ = 0.0134×0.10 = 0.0013
∂L/∂W⁽¹⁾₂₁ = δ⁽¹⁾₂·x₁ = 0.0150×0.05 = 0.0007
∂L/∂W⁽¹⁾₂₂ = δ⁽¹⁾₂·x₂ = 0.0150×0.10 = 0.0015
```

**Weight Updates:**
```
W⁽²⁾₁₁ = 0.40 - 0.5×0.0822 = 0.3589
W⁽²⁾₁₂ = 0.45 - 0.5×0.0827 = 0.4086
b⁽²⁾ = 0.60 - 0.5×0.1385 = 0.5308

W⁽¹⁾₁₁ = 0.15 - 0.5×0.0007 = 0.1496
W⁽¹⁾₁₂ = 0.20 - 0.5×0.0013 = 0.1993
W⁽¹⁾₂₁ = 0.25 - 0.5×0.0007 = 0.2496
W⁽¹⁾₂₂ = 0.30 - 0.5×0.0015 = 0.2993
```

---

## 6. Learning Algorithms and Optimization

### 6.1 Gradient Descent Variants

#### A. Batch Gradient Descent (BGD)
**Algorithm:**
```
Repeat until convergence:
    1. Compute gradients on entire dataset:
       ∇L = (1/m)Σᵢ₌₁ᵐ ∇L(ŷᵢ, yᵢ)
    2. Update weights: W ← W - η∇L
```

**Advantages:**
- Stable convergence
- Theoretical guarantees
- Optimal gradient estimate

**Disadvantages:**
- Slow for large datasets
- Memory intensive (entire dataset in memory)
- Cannot be used for online learning
- May get stuck in local minima

#### B. Stochastic Gradient Descent (SGD)
**Algorithm:**
```
Repeat until convergence:
    Shuffle dataset
    For each sample (xᵢ, yᵢ):
        1. Compute gradient: ∇L(ŷᵢ, yᵢ)
        2. Update: W ← W - η∇L(ŷᵢ, yᵢ)
```

**Advantages:**
- Fast updates (per sample)
- Can escape local minima (noise helps)
- Supports online learning
- Memory efficient

**Disadvantages:**
- Noisy convergence (high variance)
- May not converge to exact minimum
- Requires learning rate decay

#### C. Mini-Batch Gradient Descent
**Algorithm:**
```
Repeat until convergence:
    Shuffle dataset
    For each mini-batch B:
        1. Compute gradient: ∇L = (1/|B|)Σ_{i∈B} ∇L(ŷᵢ, yᵢ)
        2. Update: W ← W - η∇L
```

**Batch Size Selection:**
- Small (32-64): More noise, regularization effect, slower per epoch
- Medium (128-256): Good balance (most common)
- Large (512+): Stable, fast per epoch, may generalize worse

**Advantages:**
- Balance between BGD and SGD
- Efficient computation (vectorization)
- More stable than SGD
- Can leverage GPU parallelism

**Best Practice:** Mini-batch is the standard in modern deep learning

### 6.2 Advanced Optimization Algorithms

#### A. Momentum
**Concept:** Add "velocity" to gradient descent to smooth updates

**Algorithm:**
```
Initialize velocity: v = 0
Repeat:
    Compute gradient: ∇L
    Update velocity: v ← βv - η∇L
    Update weights: W ← W + v
```

**Parameter:** β (momentum coefficient, typically 0.9)

**Advantages:**
- Accelerates convergence in consistent directions
- Dampens oscillations
- Helps escape local minima

**Physical Analogy:** Rolling ball with inertia

#### B. Nesterov Accelerated Gradient (NAG)
**Modification:** "Look ahead" before computing gradient

**Algorithm:**
```
v ← βv - η∇L(W + βv)
W ← W + v
```

**Advantage:** More accurate "anticipation" of gradient

#### C. AdaGrad (Adaptive Gradient)
**Concept:** Adapt learning rate per parameter based on gradient history

**Algorithm:**
```
Initialize: G = 0 (accumulated squared gradients)
Repeat:
    g ← ∇L(W)
    G ← G + g²
    W ← W - η·g/(√G + ε)
```

**Advantages:**
- Automatically adapts learning rate
- Larger updates for infrequent parameters
- Good for sparse data

**Disadvantage:** Learning rate can become too small (monotonically decreasing)

#### D. RMSprop (Root Mean Square Propagation)
**Concept:** Use moving average of squared gradients

**Algorithm:**
```
Initialize: E[g²] = 0
Repeat:
    g ← ∇L(W)
    E[g²] ← βE[g²] + (1-β)g²
    W ← W - η·g/(√E[g²] + ε)
```

**Parameter:** β ≈ 0.9 (decay rate)

**Advantage:** Solves AdaGrad's diminishing learning rate problem

#### E. Adam (Adaptive Moment Estimation)
**Concept:** Combine momentum and RMSprop

**Algorithm:**
```
Initialize: m = 0, v = 0, t = 0
Repeat:
    t ← t + 1
    g ← ∇L(W)
    m ← β₁m + (1-β₁)g              # First moment (mean)
    v ← β₂v + (1-β₂)g²             # Second moment (variance)
    m̂ ← m/(1-β₁ᵗ)                 # Bias correction
    v̂ ← v/(1-β₂ᵗ)                 # Bias correction
    W ← W - η·m̂/(√v̂ + ε)
```

**Hyperparameters:**
- β₁ = 0.9 (momentum)
- β₂ = 0.999 (RMSprop decay)
- η = 0.001 (learning rate)
- ε = 10⁻⁸ (numerical stability)

**Advantages:**
- Works well in practice
- Combines benefits of momentum and RMSprop
- Adaptive per-parameter learning rates
- Bias correction for initial timesteps

**Current Status:** **Most popular optimizer** in deep learning

### 6.3 Optimization Algorithm Comparison

| Algorithm | Convergence Speed | Memory | Hyperparameters | Best Use Case |
|-----------|------------------|--------|-----------------|---------------|
| BGD | Slow | High | η | Small datasets |
| SGD | Fast (noisy) | Low | η | Online learning |
| Mini-batch | Medium | Medium | η, batch_size | General purpose |
| Momentum | Faster | Low | η, β | Deep networks |
| AdaGrad | Medium | Medium | η | Sparse data |
| RMSprop | Fast | Medium | η, β | RNNs |
| Adam | Fast | Medium | η, β₁, β₂ | **Default choice** |

---

## 7. Loss Functions

### 7.1 Mean Squared Error (MSE)
**Formula:**
$$L_{MSE} = \frac{1}{m}\sum_{i=1}^m (y_i - \hat{y}_i)^2$$

**Derivative:**
$$\frac{\partial L_{MSE}}{\partial \hat{y}} = -\frac{2}{m}(y - \hat{y})$$

**Use Cases:**
- Regression problems
- Continuous output values

**Characteristics:**
- Penalizes large errors more (quadratic)
- Sensitive to outliers

### 7.2 Mean Absolute Error (MAE)
**Formula:**
$$L_{MAE} = \frac{1}{m}\sum_{i=1}^m |y_i - \hat{y}_i|$$

**Use Cases:**
- Regression when outliers present
- More robust than MSE

### 7.3 Binary Cross-Entropy
**Formula:**
$$L_{BCE} = -\frac{1}{m}\sum_{i=1}^m [y_i \log(\hat{y}_i) + (1-y_i)\log(1-\hat{y}_i)]$$

**Use Cases:**
- Binary classification (y ∈ {0, 1})
- Sigmoid output layer

**Properties:**
- Convex loss function
- Well-suited for probabilistic outputs

### 7.4 Categorical Cross-Entropy
**Formula:**
$$L_{CCE} = -\frac{1}{m}\sum_{i=1}^m \sum_{j=1}^K y_{ij} \log(\hat{y}_{ij})$$

where K = number of classes

**Use Cases:**
- Multi-class classification
- Softmax output layer

**Properties:**
- Measures divergence between distributions
- Encourages correct class probability → 1

### 7.5 Hinge Loss (SVM Loss)
**Formula:**
$$L_{hinge} = \max(0, 1 - y \cdot \hat{y})$$

**Use Cases:**
- Support Vector Machines
- Margin-based classifiers

---

## 8. Regularization Techniques

### 8.1 Why Regularization?
**Problem:** Model learns training data too well (overfitting)
- High training accuracy, poor test accuracy
- Memorizes noise in training data
- Poor generalization

**Solution:** Add constraints to prevent overfitting

### 8.2 L2 Regularization (Weight Decay)
**Modified Loss:**
$$L_{total} = L_{data} + \frac{\lambda}{2m}\sum_{l} ||W^{[l]}||_F^2$$

where $||W||_F^2 = \sum_{ij} W_{ij}^2$ (Frobenius norm)

**Effect:**
- Penalizes large weights
- Encourages smaller, distributed weights
- Weight update: $W \leftarrow W(1 - \eta\lambda/m) - \eta\nabla L_{data}$
- **Weight decay** term: $(1 - \eta\lambda/m)$

**Hyperparameter:** λ (regularization strength, typically 0.01-0.0001)

### 8.3 L1 Regularization (Lasso)
**Modified Loss:**
$$L_{total} = L_{data} + \frac{\lambda}{m}\sum_{l} ||W^{[l]}||_1$$

where $||W||_1 = \sum_{ij} |W_{ij}|$

**Effect:**
- Encourages **sparse** weights (many zeros)
- Feature selection (some weights → 0)
- Less common in neural networks

### 8.4 Dropout
**Concept:** Randomly "drop" neurons during training

**Algorithm (Training):**
```
For each layer:
    1. Generate mask: m ~ Bernoulli(p)
    2. Apply mask: a ← a ⊙ m
    3. Scale: a ← a/p
```

**Parameter:** p = keep probability (typically 0.5-0.8)

**At Test Time:** Use all neurons, no dropout

**Why It Works:**
- Prevents co-adaptation of neurons
- Forces network to learn redundant representations
- Equivalent to ensemble learning
- Acts as **data augmentation** (different sub-networks see each sample)

**Benefits:**
- Very effective regularizer
- Reduces overfitting significantly
- Computationally efficient

**Where to Apply:**
- Fully connected layers (higher dropout rate: 0.5)
- Convolutional layers (lower rate: 0.2)
- **Not on output layer**

### 8.5 Early Stopping
**Concept:** Stop training when validation error starts increasing

**Algorithm:**
```
best_val_loss = ∞
patience_counter = 0

For each epoch:
    Train on training set
    Evaluate on validation set
    
    If val_loss < best_val_loss:
        best_val_loss = val_loss
        Save model weights
        patience_counter = 0
    Else:
        patience_counter += 1
        If patience_counter > patience_threshold:
            Stop training
            Restore best weights
```

**Hyperparameter:** Patience (typically 5-20 epochs)

**Advantages:**
- Simple and effective
- Automatic stopping criterion
- Saves computation time

### 8.6 Batch Normalization
**Concept:** Normalize layer inputs to stabilize learning

**Algorithm (for mini-batch B):**
```
1. Compute mean: μ_B = (1/|B|)Σx
2. Compute variance: σ²_B = (1/|B|)Σ(x - μ_B)²
3. Normalize: x̂ = (x - μ_B)/√(σ²_B + ε)
4. Scale and shift: y = γx̂ + β
```

**Learnable Parameters:** γ (scale), β (shift)

**Benefits:**
- Allows higher learning rates
- Reduces internal covariate shift
- Acts as regularizer (slight noise)
- Accelerates training

**Placement:** After linear layer, before activation

### 8.7 Data Augmentation
**Concept:** Artificially increase training data variety

**Techniques (for images):**
- Rotation, flipping, cropping
- Color jittering, brightness adjustment
- Gaussian noise addition
- Mixup, CutMix (advanced)

**Benefits:**
- Improves generalization
- Reduces overfitting
- Especially effective with limited data

---

## 9. Overfitting vs Underfitting

### 9.1 Bias-Variance Tradeoff
**Total Error = Bias² + Variance + Irreducible Error**

**Bias:**
- Error from incorrect assumptions
- High bias → **underfitting**
- Model too simple

**Variance:**
- Error from sensitivity to training data fluctuations
- High variance → **overfitting**
- Model too complex

### 9.2 Identifying Overfitting/Underfitting

| Condition | Training Error | Validation Error | Diagnosis |
|-----------|---------------|------------------|-----------|
| High | High | **Underfitting** (high bias) |
| Low | High | **Overfitting** (high variance) |
| Low | Low | **Good fit** |
| High | Low | Data issue (rare) |

### 9.3 Learning Curves
**Plot:** Training/Validation error vs training set size or epochs

**Underfitting Pattern:**
- Both errors high
- Converge to high value
- Gap between them small

**Overfitting Pattern:**
- Training error low and decreasing
- Validation error high or increasing
- Large gap between them

**Good Fit:**
- Both errors low
- Small gap
- Both converge

### 9.4 Solutions

**For Underfitting:**
- Add more features
- Increase model complexity (more layers/neurons)
- Reduce regularization
- Train longer

**For Overfitting:**
- Get more training data
- Apply regularization (L2, dropout)
- Reduce model complexity
- Early stopping
- Data augmentation

---

## 10. Advanced Architectures (Brief Overview)

### 10.1 Convolutional Neural Networks (CNN)
**Purpose:** Process grid-like data (images, videos)

**Key Layers:**
1. **Convolutional Layer:**
   - Apply filters/kernels to extract local features
   - Parameters shared across spatial locations
   - Detects edges, textures, patterns

2. **Pooling Layer:**
   - Downsample spatial dimensions
   - Max pooling: Take maximum in window
   - Provides translation invariance

3. **Fully Connected Layer:**
   - Final classification/regression

**Architecture Example:**
```
Input → Conv → ReLU → Pool → Conv → ReLU → Pool → FC → Softmax
```

**Advantages:**
- Parameter efficiency (weight sharing)
- Spatial hierarchy of features
- Translation invariance

**Applications:**
- Image classification, object detection
- Semantic segmentation
- Face recognition

### 10.2 Recurrent Neural Networks (RNN)
**Purpose:** Process sequential data

**Architecture:**
- Hidden state maintained across time steps
- $h_t = \tanh(W_{hh}h_{t-1} + W_{xh}x_t + b)$
- Output: $y_t = W_{hy}h_t$

**Problem:** Vanishing/exploding gradients in long sequences

**Solutions:**

#### LSTM (Long Short-Term Memory)
**Components:**
- **Forget gate:** What to forget from cell state
- **Input gate:** What new information to add
- **Output gate:** What to output

**Equations:**
```
f_t = σ(W_f[h_{t-1}, x_t] + b_f)     # Forget gate
i_t = σ(W_i[h_{t-1}, x_t] + b_i)     # Input gate
C̃_t = tanh(W_C[h_{t-1}, x_t] + b_C)  # Candidate
C_t = f_t ⊙ C_{t-1} + i_t ⊙ C̃_t      # Cell state
o_t = σ(W_o[h_{t-1}, x_t] + b_o)     # Output gate
h_t = o_t ⊙ tanh(C_t)                # Hidden state
```

#### GRU (Gated Recurrent Unit)
**Simplified LSTM:**
- Fewer parameters (2 gates vs 3)
- Often similar performance
- Faster training

**Applications:**
- Natural Language Processing (NLP)
- Time series prediction
- Speech recognition
- Machine translation

---

## 11. Training Best Practices

### 11.1 Weight Initialization

**Problem:** Poor initialization can lead to vanishing/exploding gradients

**Common Methods:**

#### A. Random Initialization
- Avoid all zeros (symmetry problem)
- Small random values: W ~ N(0, 0.01²)

#### B. Xavier/Glorot Initialization
**For tanh/sigmoid:**
$$W \sim \mathcal{N}(0, \sqrt{\frac{2}{n_{in} + n_{out}}})$$

**Keeps variance of activations constant across layers**

#### C. He Initialization
**For ReLU:**
$$W \sim \mathcal{N}(0, \sqrt{\frac{2}{n_{in}}})$$

**Accounts for ReLU zeroing half the activations**

**Rule of Thumb:**
- Use **He** initialization for ReLU networks
- Use **Xavier** for tanh/sigmoid networks

### 11.2 Learning Rate Scheduling

**Problem:** Fixed learning rate suboptimal

**Strategies:**

#### A. Step Decay
- Reduce by factor every N epochs
- η = η₀ × γ^⌊epoch/N⌋
- Example: Reduce by 0.5 every 10 epochs

#### B. Exponential Decay
- η = η₀ × e^(-λt)
- Smooth reduction

#### C. Cosine Annealing
- η = η_min + 0.5(η_max - η_min)(1 + cos(πt/T))
- Cyclical with restarts

#### D. Adaptive (with optimizer)
- Adam, RMSprop automatically adjust
- Still may benefit from overall schedule

### 11.3 Hyperparameter Tuning

**Key Hyperparameters:**
1. **Learning rate** (most important)
2. **Batch size**
3. **Number of layers and neurons**
4. **Regularization strength**
5. **Dropout rate**

**Tuning Strategies:**

#### A. Grid Search
- Define ranges for each parameter
- Try all combinations
- Expensive but thorough

#### B. Random Search
- Sample random combinations
- Often more efficient than grid search
- Can explore wider range

#### C. Bayesian Optimization
- Use previous results to guide search
- More efficient for expensive evaluations

**Best Practices:**
- Start with coarse search, then refine
- Use logarithmic scale for learning rate (0.0001, 0.001, 0.01, 0.1)
- Monitor validation performance
- Use cross-validation for robustness

---

## 12. Applications of ANNs

### 12.1 Image Classification
**Example: MNIST Digit Recognition**

**Dataset:**
- 60,000 training images, 10,000 test images
- 28×28 grayscale images
- 10 classes (digits 0-9)

**Network Architecture:**
```
Input: 784 neurons (28×28 flattened)
Hidden 1: 128 neurons, ReLU
Dropout: 0.2
Hidden 2: 64 neurons, ReLU
Dropout: 0.2
Output: 10 neurons, Softmax
```

**Training:**
- Loss: Categorical cross-entropy
- Optimizer: Adam (η = 0.001)
- Batch size: 128
- Epochs: 20

**Results:**
- Test accuracy: ~98%
- Training time: Minutes on GPU

### 12.2 Time Series Prediction
**Example: Stock Price Forecasting**

**Features:**
- Historical prices (open, close, high, low)
- Volume
- Technical indicators (moving averages, RSI)

**Architecture:**
```
Input: Sequence of past 60 days
LSTM 1: 50 units, return sequences
Dropout: 0.2
LSTM 2: 50 units
Dropout: 0.2
Dense: 25 units, ReLU
Output: 1 unit (next day price)
```

**Training:**
- Loss: MSE
- Optimizer: Adam
- Sequence length: 60
- Batch size: 32

### 12.3 Natural Language Processing
**Example: Sentiment Analysis**

**Task:** Classify movie reviews as positive/negative

**Architecture:**
```
Input: Sequence of word embeddings
Embedding: 128 dimensions
LSTM: 64 units
Dense: 32 units, ReLU
Dropout: 0.5
Output: 1 unit, Sigmoid
```

**Preprocessing:**
- Tokenization
- Padding sequences
- Word embeddings (Word2Vec, GloVe, or learned)

**Results:**
- Accuracy: ~85-90% on IMDB dataset

### 12.4 Other Applications
- **Medical Diagnosis:** Disease prediction from symptoms/images
- **Fraud Detection:** Identify fraudulent transactions
- **Speech Recognition:** Convert audio to text
- **Recommendation Systems:** Product/content recommendations
- **Game Playing:** AlphaGo, game AI
- **Autonomous Driving:** Object detection, path planning
- **Drug Discovery:** Molecular property prediction

---

## 13. Worked Example: Perceptron Learning

**Problem:** Train perceptron to learn AND function

**Truth Table:**
```
x₁  x₂  | y
-1  -1  | -1
-1   1  | -1
 1  -1  | -1
 1   1  |  1
```

**Initialization:**
- w = [0, 0]
- b = 0
- η = 0.1

**Training:**

**Epoch 1:**
```
Sample 1: x=[-1,-1], y=-1
  ŷ = sign(0×(-1) + 0×(-1) + 0) = sign(0) = 1
  ŷ ≠ y → Update:
    w ← [0,0] + 0.1×(-1)×[-1,-1] = [0.1, 0.1]
    b ← 0 + 0.1×(-1) = -0.1

Sample 2: x=[-1,1], y=-1
  ŷ = sign(0.1×(-1) + 0.1×1 - 0.1) = sign(-0.1) = -1
  ŷ = y → No update

Sample 3: x=[1,-1], y=-1
  ŷ = sign(0.1×1 + 0.1×(-1) - 0.1) = sign(-0.1) = -1
  ŷ = y → No update

Sample 4: x=[1,1], y=1
  ŷ = sign(0.1×1 + 0.1×1 - 0.1) = sign(0.1) = 1
  ŷ = y → No update
```

**Epoch 2:**
```
All samples classified correctly → Converged!
```

**Final Weights:** w = [0.1, 0.1], b = -0.1
**Decision Boundary:** 0.1x₁ + 0.1x₂ - 0.1 = 0 → x₁ + x₂ = 1

---

## Key Terms
- **Neuron Model**: Mathematical abstraction of biological neuron
- **Activation Function**: Non-linear transformation of weighted sum
- **Perceptron**: Single-layer neural network for binary classification
- **MLP**: Multi-layer perceptron with hidden layers
- **Backpropagation**: Algorithm to compute gradients via chain rule
- **Gradient Descent**: Optimization algorithm to minimize loss
- **Learning Rate**: Step size for weight updates
- **Regularization**: Techniques to prevent overfitting
- **Dropout**: Randomly deactivating neurons during training
- **Batch Normalization**: Normalizing layer inputs
- **Overfitting**: Model memorizes training data, poor generalization
- **Underfitting**: Model too simple, doesn't capture patterns
- **CNN**: Convolutional Neural Network for spatial data
- **RNN**: Recurrent Neural Network for sequential data
- **LSTM**: Long Short-Term Memory, variant of RNN

---

## Quick Revision

### Critical Concepts
1. **Activation Functions**: Sigmoid (0,1), tanh (-1,1), ReLU [0,∞), use ReLU for hidden layers
2. **Perceptron**: Linear classifier, fails on XOR, converges if linearly separable
3. **MLP**: Universal approximator with hidden layers, solves non-linear problems
4. **Backpropagation**: Chain rule to compute gradients, δ^[l] = (W^[l+1])^T δ^[l+1] ⊙ φ'(z^[l])
5. **Optimizers**: Adam is default choice, combines momentum + adaptive learning rates
6. **Regularization**: L2, dropout, early stopping, batch normalization
7. **Overfitting**: High variance, use regularization, more data, or simpler model
8. **Underfitting**: High bias, use complex model, more features, train longer

### Key Formulas
- Neuron output: y = φ(w^T x + b)
- MSE loss: L = (1/m)Σ(y - ŷ)²
- Cross-entropy: L = -Σy log(ŷ)
- Gradient descent: W ← W - η∇L
- L2 regularization: L_total = L_data + (λ/2m)||W||²
- Adam: Uses moving averages m (momentum) and v (variance)

---

## Exam Tips
1. **For derivations**: Show chain rule steps clearly in backpropagation
2. **For numerical examples**: Track values through forward and backward passes
3. **Perceptron**: Explain linear separability and XOR problem
4. **Activation function choice**: Match to problem type and layer position
5. **Optimizer comparison**: Know when to use SGD vs Adam
6. **Regularization**: Explain multiple techniques and when to apply
7. **Architecture design**: Justify layer sizes, activations, and regularization choices

---

## Practice Questions

1. **Derive backpropagation equations** for a 3-layer MLP with sigmoid activations and MSE loss.

2. **Train a perceptron** on OR function starting with w=[0,0], b=0, η=0.5. Show first 3 updates.

3. **Compare ReLU, sigmoid, and tanh** activations. When would you use each?

4. **Design an MLP** for MNIST digit classification. Specify architecture, activations, loss, and optimizer with justification.

5. **Explain overfitting** and propose three techniques to mitigate it in a deep network.

6. **Compute gradients manually** for a 2-input, 2-hidden, 1-output network given specific weights and input.

7. **Why does perceptron fail on XOR?** Prove mathematically and show how MLP solves it.

8. **Compare Adam vs SGD** optimizers. When might you prefer SGD with momentum?

9. **Explain dropout mechanism**. Why does it help prevent overfitting?

10. **Design a neural architecture** for time series prediction. Justify your choice of RNN/LSTM and architecture details.
