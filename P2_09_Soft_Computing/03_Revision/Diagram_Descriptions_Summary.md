# Diagram Descriptions Summary - Soft Computing

*Detailed textual descriptions of key diagrams and architectures*

---

## 1. Fuzzy Inference System (FIS) Block Diagram

### Overall Architecture
```
Input (Crisp) → Fuzzification → Inference Engine → Defuzzification → Output (Crisp)
                     ↑                ↑
                     |                |
              Knowledge Base: [Rule Base] + [Database (MFs)]
```

### Detailed Components

**Component 1: Knowledge Base**
- **Database (Membership Function Base):**
  - Contains MF definitions for all linguistic variables
  - Example: Temperature = {Cold, Warm, Hot} with triangular MFs
  - Parameters: Centers, widths, shapes
  
- **Rule Base:**
  - Collection of IF-THEN rules
  - Format: IF (x is A) AND (y is B) THEN (z is C)
  - Can have 9 rules (3×3) for 2 inputs with 3 MFs each

**Component 2: Fuzzification**
- **Input:** Crisp numerical values (e.g., Temperature = 25°C)
- **Process:** 
  - Apply membership functions to input
  - Calculate degree of membership in each fuzzy set
- **Output:** Fuzzy values (e.g., μ_Cold=0, μ_Warm=0.7, μ_Hot=0.3)

**Component 3: Inference Engine**
- **Sub-process 3a: Rule Evaluation**
  - For each rule, compute firing strength (weight)
  - Use AND (min) or OR (max) for multiple antecedents
  - Example: IF Temp is Warm(0.7) AND Humidity is High(0.6) → w=min(0.7,0.6)=0.6
  
- **Sub-process 3b: Implication**
  - Apply firing strength to consequent MF
  - Mamdani: Clip or scale the consequent MF by weight
  - Sugeno: Compute functional output
  
- **Sub-process 3c: Aggregation**
  - Combine all rule consequents
  - Mamdani: Union (max) of all clipped consequents
  - Sugeno: Weighted sum of outputs

**Component 4: Defuzzification**
- **Input:** Aggregated fuzzy output set
- **Process:** Convert fuzzy set to single crisp value
- **Methods:**
  - Centroid: Center of area under curve
  - Mean of Maximum: Average of points with highest membership
  - Bisector: Divides area in half
- **Output:** Crisp control value (e.g., Fan Speed = 65%)

### Data Flow Example
```
Input: Temperature = 28°C, Humidity = 70%
  ↓
Fuzzification: 
  Temp: μ_Warm=0.4, μ_Hot=0.6
  Humidity: μ_Medium=0.3, μ_High=0.7
  ↓
Rule Evaluation (example rule):
  IF Temp is Hot(0.6) AND Humidity is High(0.7) THEN Fan is Fast
  Weight = min(0.6, 0.7) = 0.6
  ↓
Implication:
  Clip "Fan is Fast" MF at height 0.6
  ↓
Aggregation:
  Combine all clipped consequents with max
  ↓
Defuzzification (Centroid):
  Fan Speed = 72%
```

---

## 2. Mamdani Inference Process (Detailed Workflow)

### Step-by-Step Visualization

**Stage 1: Input and Fuzzification**
```
Crisp Input: x = 3.5, y = 6.2

MFs for x:                    MFs for y:
   ^                             ^
1.0|  /\    /\                1.0|  /\    /\
   | /  \  /  \                  | /  \  /  \
0.5|/____\/____\              0.5|/____\/____\
   |-----|-----|                 |-----|-----|
   0  A1  A2  x→                 0  B1  B2  y→

Result: μ_A1(3.5)=0.3, μ_A2(3.5)=0.7
        μ_B1(6.2)=0.6, μ_B2(6.2)=0.4
```

**Stage 2: Rule Evaluation (4 rules for 2 MFs each)**
```
Rule 1: IF x is A1 AND y is B1 THEN z is C1
   w1 = min(μ_A1(x), μ_B1(y)) = min(0.3, 0.6) = 0.3

Rule 2: IF x is A1 AND y is B2 THEN z is C2
   w2 = min(0.3, 0.4) = 0.3

Rule 3: IF x is A2 AND y is B1 THEN z is C2
   w3 = min(0.7, 0.6) = 0.6

Rule 4: IF x is A2 AND y is B2 THEN z is C3
   w4 = min(0.7, 0.4) = 0.4
```

**Stage 3: Implication (Clip Consequents)**
```
Consequent C1:         Consequent C2:         Consequent C3:
     ^                      ^                      ^
  1.0| /\               1.0| /\               1.0| /\
     |/  \                 |/  \                 |/  \
  0.3|▓▓▓▓ ← clip      0.6|▓▓▓▓▓▓          0.4|▓▓▓▓
     +----→ z             +------→ z            +----→ z
```

**Stage 4: Aggregation (Union with max)**
```
Combined Output:
     ^
  1.0|        
  0.6|   ▓▓▓▓▓▓  ← Overlapping regions take max
  0.4|  ▓▓▓▓▓▓▓▓▓▓
  0.3|▓▓▓▓▓▓▓▓▓▓▓▓▓
     +---------------→ z
     C1   C2    C3
```

**Stage 5: Defuzzification (Centroid)**
```
Calculate center of area:
z* = ∫ z·μ(z) dz / ∫ μ(z) dz
   = Σ(z_i · μ(z_i) · Δz) / Σ(μ(z_i) · Δz)
   
Result: z* = 5.8 (example)
```

---

## 3. Artificial Neuron Model Diagram

### Structure
```
         Inputs               Weights            Summation        Activation    Output
           x₁ ────────────────→ w₁ ─┐
                                     │
           x₂ ────────────────→ w₂ ─┤
                                     ├──→ Σ ──→ z = Σwᵢxᵢ + b ──→ φ(z) ──→ y
           x₃ ────────────────→ w₃ ─┤
                                     │
           xₙ ────────────────→ wₙ ─┘
                                     
           1 (bias) ───────────→ b ─┘
```

### Component Details

**Input Layer (Left):**
- Each circle represents an input feature
- x₁, x₂, ..., xₙ: Feature values
- Additional constant input of 1 for bias

**Weights (Connections):**
- Each line has an associated weight wᵢ
- Thicker lines can represent larger weights
- Weights are learnable parameters

**Summation Unit (Circle with Σ):**
- Computes weighted sum: z = w₁x₁ + w₂x₂ + ... + wₙxₙ + b
- Vector notation: z = w·x + b
- Also called "net input" or "pre-activation"

**Activation Function (φ box):**
- Non-linear transformation
- Common types:
  - Step function (original perceptron)
  - Sigmoid: 1/(1+e^(-z))
  - ReLU: max(0, z)
  - Tanh: (e^z - e^(-z))/(e^z + e^(-z))

**Output (Right):**
- Single value y = φ(z)
- Can be binary (classification) or continuous (regression)

### Biological Analogy Mapping
```
Biological Neuron          Artificial Neuron
─────────────────         ──────────────────
Dendrites          →      Input connections (x₁, x₂, ...)
Synaptic weights   →      Weight parameters (w₁, w₂, ...)
Cell body (soma)   →      Summation function (Σ)
Activation threshold →    Bias term (b) + activation function
Axon output        →      Output (y)
```

---

## 4. Perceptron Architecture

### Single-Layer Perceptron
```
Input Layer                    Output Layer
                              (Single Neuron)
   x₁ ──────w₁──────┐
                     │
   x₂ ──────w₂──────┤
                     ├───→ Σ ──→ sign(z) ──→ y
   x₃ ──────w₃──────┤           (Step)
                     │
   xₙ ──────wₙ──────┘
   
   1  ──────b───────┘
```

**Characteristics:**
- No hidden layers
- Binary output: y ∈ {-1, +1} or {0, 1}
- Activation: Step function (threshold)
- Can only learn linearly separable patterns

**Decision Boundary:**
```
2D Space (2 inputs):

  x₂ ^
     |     Class +1
     |    . . . . .
     |   . . . . . .
     |  ──────────────  ← Decision boundary: w₁x₁ + w₂x₂ + b = 0
     | . . . . . 
     |. . . . .
     +────────────→ x₁
       Class -1
```

### Learning Algorithm Visualization
```
Iteration 1:
  Input: (x, target=+1)
  Output: y = -1 (incorrect)
  Update: w ← w + η·(target - y)·x
          w ← w + η·(1 - (-1))·x
          w ← w + 2η·x
  
  Result: Boundary moves toward positive example
  
  Before:        After:
    |   +          |     +  ✓ (now correct)
    |  /           |    /
    | /            |   /
    |/ -           |  / -
```

**Convergence:**
- If data is linearly separable, perceptron converges in finite steps
- If not linearly separable (e.g., XOR), never converges

**XOR Problem (Not Linearly Separable):**
```
  x₂ ^
   1 | -    +    ← Cannot draw single line to separate + from -
     |
   0 | +    -
     +──────→ x₁
       0    1
```

---

## 5. Multi-Layer Perceptron (MLP) Architecture

### 3-Layer MLP (Input - Hidden - Output)
```
Input Layer      Hidden Layer         Output Layer
   (n units)     (h units)            (m units)

    x₁ ───────→ ○ ←─────────────→ y₁
              ╱  │  ╲
    x₂ ─────→ ○  ○   ○ ←────────→ y₂
            ╱ │  │  │  ╲
    x₃ ───→ ○  ○  ○   ○ ←───────→ y₃
          ╱ │  │  │  │  ╲
    xₙ ─→ ○  ○  ○  ○   ○ ←──────→ yₘ
    
    1 ──→ b   (biases not shown for clarity)
    
    Layer:  L0        L1              L2
    Size:   n         h               m
```

### Detailed Single Neuron in Hidden Layer
```
All inputs from previous layer:
         x₁ ──w₁──┐
         x₂ ──w₂──┤
         x₃ ──w₃──├──→ Σ ──→ z = Σwᵢxᵢ + b ──→ φ(z) ──→ h
         ...      │
         xₙ ──wₙ──┘
         1  ──b───┘

Then h goes to all neurons in next layer
```

### Deep MLP (Multiple Hidden Layers)
```
Input    Hidden 1    Hidden 2    Hidden 3    Output
 x₁        h₁₁         h₂₁         h₃₁         y₁
 x₂        h₁₂         h₂₂         h₃₂         y₂
 x₃  →→→→  h₁₃   →→→→  h₂₃   →→→→  h₃₃   →→→→  y₃
 ...       ...         ...         ...         ...
 xₙ        h₁ₕ         h₂ₕ         h₃ₕ         yₘ

Notation:
  h^(l)_j = j-th neuron in layer l
  W^(l) = weight matrix from layer l-1 to l
  
Forward propagation:
  h^(1) = φ(W^(1)·x + b^(1))
  h^(2) = φ(W^(2)·h^(1) + b^(2))
  h^(3) = φ(W^(3)·h^(2) + b^(3))
  y = φ(W^(4)·h^(3) + b^(4))
```

### Layer-wise Dimensions
```
For network: n → 128 → 64 → m

Layer      Neurons    Weights to next    Biases    Parameters
Input      n          -                  -         -
Hidden 1   128        n × 128            128       128n + 128
Hidden 2   64         128 × 64           64        8192 + 64
Output     m          64 × m             m         64m + m

Total parameters ≈ 128n + 8k + 64m
```

---

## 6. Backpropagation Flow Diagram

### Overall Flow (Top to Bottom)
```
FORWARD PASS (Compute outputs and error)
┌────────────────────────────────────────┐
│ Input: x                               │
│   ↓                                    │
│ Hidden Layer 1: h₁ = φ(W₁x + b₁)      │
│   ↓                                    │
│ Hidden Layer 2: h₂ = φ(W₂h₁ + b₂)     │
│   ↓                                    │
│ Output Layer: y = φ(W₃h₂ + b₃)        │
│   ↓                                    │
│ Loss: E = ½(y - t)²                    │
└────────────────────────────────────────┘
            ↓
BACKWARD PASS (Compute gradients)
┌────────────────────────────────────────┐
│ Output gradient: δ₃ = (y-t)·φ'(z₃)     │
│   ↓                                    │
│ Hidden 2 gradient:                     │
│   δ₂ = (W₃ᵀδ₃)·φ'(z₂)                 │
│   ↓                                    │
│ Hidden 1 gradient:                     │
│   δ₁ = (W₂ᵀδ₂)·φ'(z₁)                 │
└────────────────────────────────────────┘
            ↓
WEIGHT UPDATE
┌────────────────────────────────────────┐
│ W₃ ← W₃ - η·δ₃·h₂ᵀ                     │
│ W₂ ← W₂ - η·δ₂·h₁ᵀ                     │
│ W₁ ← W₁ - η·δ₁·xᵀ                      │
│ (Similarly for biases)                 │
└────────────────────────────────────────┘
```

### Detailed Example (2-layer network)
```
Network: 2 → 2 → 1 (2 inputs, 2 hidden, 1 output)

FORWARD:
         Input          Hidden (h)        Output (y)
          x₁─┐                            
              ├→ w₁₁ →─┐                  
          x₂─┘          ├→ h₁─┐          
                        │      ├→ w₁ →─┐ 
              ┌→ w₂₁ →─┘      │         ├→ y
          x₁─┤                │         │
          x₂─┤          ┌→ h₂─┘         │
              └→ w₂₂ →─┘        ┌→ w₂ →┘

Equations:
  z₁ = w₁₁x₁ + w₁₂x₂ + b₁
  h₁ = σ(z₁)
  z₂ = w₂₁x₁ + w₂₂x₂ + b₂
  h₂ = σ(z₂)
  z_out = w₁h₁ + w₂h₂ + b_out
  y = σ(z_out)
  E = ½(y - t)²

BACKWARD (gradients):
  
  Output layer:
    ∂E/∂y = (y - t)
    ∂y/∂z_out = σ'(z_out) = y(1-y)
    δ_out = ∂E/∂z_out = (y-t)·y(1-y)
  
  Hidden layer:
    ∂E/∂h₁ = δ_out · w₁
    δ₁ = (δ_out · w₁) · σ'(z₁) = (δ_out · w₁) · h₁(1-h₁)
    
    ∂E/∂h₂ = δ_out · w₂
    δ₂ = (δ_out · w₂) · h₂(1-h₂)

  Weight gradients:
    ∂E/∂w₁ = δ_out · h₁
    ∂E/∂w₂ = δ_out · h₂
    ∂E/∂w₁₁ = δ₁ · x₁
    ∂E/∂w₁₂ = δ₁ · x₂
    ... (similarly for others)

UPDATE:
  w₁ ← w₁ - η · (δ_out · h₁)
  w₂ ← w₂ - η · (δ_out · h₂)
  w₁₁ ← w₁₁ - η · (δ₁ · x₁)
  ... (for all weights and biases)
```

### Chain Rule Visualization
```
For any weight w_ij from neuron i to neuron j:

∂E/∂w_ij = (∂E/∂output) · (∂output/∂z_j) · (∂z_j/∂w_ij)
             ───────────   ─────────────   ────────────
               Error       Activation       Local
              gradient     derivative       gradient
                            (δ_j)           (input_i)

Flow of gradients (right to left):
  
  Input → Hidden → Output → Error
    ←────────────────────────┘
       Gradient flow back
```

---

## 7. Genetic Algorithm Flowchart

### Main Loop Flowchart
```
┌─────────────────────────────────────┐
│ START                               │
└─────────────────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│ INITIALIZE                          │
│ - Generate random population        │
│ - Set parameters (pc, pm, max_gen)  │
└─────────────────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│ EVALUATE FITNESS                    │
│ - For each individual               │
│ - Decode chromosome                 │
│ - Compute fitness value             │
└─────────────────────────────────────┘
             ↓
         ┌───────┐
         │ Done? │───Yes───→ RETURN BEST SOLUTION
         └───────┘
             │ No
             ↓
┌─────────────────────────────────────┐
│ SELECTION                           │
│ - Select parents from population    │
│ - Methods: Tournament, Roulette     │
│ - Repeat until pop_size selected    │
└─────────────────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│ CROSSOVER                           │
│ - For each pair of parents          │
│ - If rand() < p_crossover:          │
│   - Apply crossover operator        │
│   - Create offspring                │
│ - Else: Copy parents as children    │
└─────────────────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│ MUTATION                            │
│ - For each offspring                │
│ - For each gene                     │
│   - If rand() < p_mutation:         │
│     - Mutate gene                   │
└─────────────────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│ ELITISM (Optional)                  │
│ - Copy best individual(s)           │
│   from old to new population        │
└─────────────────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│ REPLACE POPULATION                  │
│ - Old population = New population   │
│ - Increment generation counter      │
└─────────────────────────────────────┘
             ↓
    (Loop back to EVALUATE FITNESS)
```

### Termination Conditions Detail
```
       ┌──────────────┐
       │ Check Done?  │
       └──────────────┘
              ↓
     ╔════════════════════════╗
     ║ Any condition true?    ║
     ╚════════════════════════╝
       ↓     ↓     ↓      ↓
   ┌────┐ ┌────┐ ┌────┐ ┌────┐
   │Max │ │Best│ │Div │ │No  │
   │Gen │ │Fit │ │Low?│ │Imp?│
   └────┘ └────┘ └────┘ └────┘
     Yes→  Yes→   Yes→   Yes→  STOP
      ↓      ↓      ↓      ↓
              Otherwise
                  ↓
            CONTINUE
```

---

## 8. Chromosome Encoding Schemes

### Binary Encoding
```
Problem: Optimize x ∈ [0, 15], integer

Chromosome: [1 0 1 1 0 1 0 1]
             ↓ (decode)
Decimal: 1×2⁷ + 0×2⁶ + 1×2⁵ + 1×2⁴ + 0×2³ + 1×2² + 0×2¹ + 1×2⁰
       = 128 + 32 + 16 + 4 + 1 = 181

If 8 bits → range [0, 255]
Mapped to [0, 15]: x = 181 × (15/255) = 10.65

Example population:
Individual 1: [1 1 0 1 0 1 1 0] → x = 214/255 × 15 = 12.59
Individual 2: [0 0 1 1 1 0 0 1] → x = 57/255 × 15 = 3.35
Individual 3: [1 0 0 0 1 1 1 1] → x = 143/255 × 15 = 8.41
```

### Gray Code Encoding
```
Binary:  000 001 010 011 100 101 110 111
Gray:    000 001 011 010 110 111 101 100

Advantage: Adjacent values differ by 1 bit
  Binary: 011(3) → 100(4) differs in 3 bits (Hamming cliff)
  Gray:   010(3) → 110(4) differs in 1 bit (smooth)

Conversion (Binary → Gray):
  Gray[0] = Binary[0]
  Gray[i] = Binary[i-1] XOR Binary[i]
```

### Real-Valued Encoding
```
Problem: Optimize f(x, y) where x, y ∈ [-5, 5]

Chromosome: [x, y] = [2.35, -1.87]

Direct representation, no decoding needed

Example population:
Individual 1: [3.21, 1.05]
Individual 2: [-2.47, 4.18]
Individual 3: [0.83, -3.92]

Advantage: Natural for continuous optimization
Operators: Arithmetic crossover, Gaussian mutation
```

### Permutation Encoding (TSP)
```
Problem: Visit 5 cities, minimize distance

Cities: A B C D E (or 1 2 3 4 5)

Chromosome represents visit order:
Individual 1: [2, 4, 1, 5, 3] → B→D→A→E→C→(back to B)
Individual 2: [1, 3, 5, 2, 4] → A→C→E→B→D→(back to A)
Individual 3: [3, 1, 2, 4, 5] → C→A→B→D→E→(back to C)

Constraint: Each city exactly once (no repetition)
Operators: Order crossover (OX), swap mutation
```

### Multi-Variable Encoding
```
Problem: Optimize f(x, y, z) with constraints

Binary concatenation:
Chromosome: [x_bits | y_bits | z_bits]
           [1 0 1 1 | 0 1 1 0 | 1 1 0 1]
             4 bits   4 bits   4 bits
               ↓        ↓        ↓
             x=11     y=6      z=13

Real-valued vector:
Chromosome: [x, y, z] = [2.5, -1.3, 4.7]
```

---

## 9. ANFIS (Adaptive Neuro-Fuzzy Inference System) Architecture

### 5-Layer Architecture Diagram
```
           Layer 1         Layer 2        Layer 3        Layer 4         Layer 5
         (Fuzzify)       (Product)     (Normalize)    (Consequent)      (Sum)
           
Input x → [ μ_A1 ] ─┐                                              
                     ├→ [ Π ] → [ N ] → [f₁·w̄₁] ─┐
Input y → [ μ_B1 ] ─┘    ↓      ↓         ↓        │
                         w₁     w̄₁     (linear)    │
Input x → [ μ_A2 ] ─┐                              ├→ [ Σ ] → Output z
                     ├→ [ Π ] → [ N ] → [f₂·w̄₂] ─┤
Input y → [ μ_B2 ] ─┘    ↓      ↓         ↓        │
                         w₂     w̄₂     (linear)    │
                                                    │
        (Repeat for all rule combinations)         │
                                                    ↓
```

### Detailed Layer Functions

**Layer 1: Fuzzification (Adaptive nodes)**
```
Node function: μ_Aᵢ(x) = exp(-(x-cᵢ)²/(2σᵢ²))

Parameters: cᵢ (center), σᵢ (width) - learnable

For 2 inputs (x, y) with 2 MFs each → 4 nodes total

  x=3 → μ_A1(3) = 0.7
     → μ_A2(3) = 0.3
     
  y=5 → μ_B1(5) = 0.8
     → μ_B2(5) = 0.2
```

**Layer 2: Rule Layer (Fixed nodes)**
```
Node function: wᵢ = μ_Aᵢ(x) × μ_Bⱼ(y)

Represents fuzzy AND operation (product T-norm)

Rule 1: w₁ = μ_A1(x) × μ_B1(y) = 0.7 × 0.8 = 0.56
Rule 2: w₂ = μ_A1(x) × μ_B2(y) = 0.7 × 0.2 = 0.14
Rule 3: w₃ = μ_A2(x) × μ_B1(y) = 0.3 × 0.8 = 0.24
Rule 4: w₄ = μ_A2(x) × μ_B2(y) = 0.3 × 0.2 = 0.06

Total = 1.00
```

**Layer 3: Normalization (Fixed nodes)**
```
Node function: w̄ᵢ = wᵢ / Σwⱼ

Normalized firing strengths (sum to 1)

w̄₁ = 0.56 / 1.00 = 0.56
w̄₂ = 0.14 / 1.00 = 0.14
w̄₃ = 0.24 / 1.00 = 0.24
w̄₄ = 0.06 / 1.00 = 0.06
```

**Layer 4: Consequent Parameters (Adaptive nodes)**
```
Node function: output = w̄ᵢ · fᵢ
where fᵢ = pᵢx + qᵢy + rᵢ (Sugeno consequent)

Parameters: pᵢ, qᵢ, rᵢ - learnable

Example:
f₁ = p₁x + q₁y + r₁ = 2×3 + 1×5 + (-3) = 8
f₂ = p₂x + q₂y + r₂ = 1×3 + 2×5 + 1 = 14
f₃ = p₃x + q₃y + r₃ = 0×3 + 1×5 + 2 = 7
f₄ = p₄x + q₄y + r₄ = 1×3 + 0×5 + 1 = 4

Weighted outputs:
w̄₁f₁ = 0.56 × 8 = 4.48
w̄₂f₂ = 0.14 × 14 = 1.96
w̄₃f₃ = 0.24 × 7 = 1.68
w̄₄f₄ = 0.06 × 4 = 0.24
```

**Layer 5: Summation (Fixed node)**
```
Node function: z = Σ(w̄ᵢ · fᵢ)

Final output:
z = 4.48 + 1.96 + 1.68 + 0.24 = 8.36
```

### Learning Process Diagram
```
┌─────────────────────────────────────────────┐
│ HYBRID LEARNING ALGORITHM                   │
└─────────────────────────────────────────────┘
                    ↓
        ┌──────────────────────┐
        │ FORWARD PASS         │
        │ (Fix premise params) │
        └──────────────────────┘
                    ↓
        ┌──────────────────────┐
        │ Update consequent    │
        │ parameters using LSE │
        │ (p, q, r)            │
        └──────────────────────┘
                    ↓
        ┌──────────────────────┐
        │ BACKWARD PASS        │
        │ (Fix consequent)     │
        └──────────────────────┘
                    ↓
        ┌──────────────────────┐
        │ Update premise       │
        │ parameters using GD  │
        │ (c, σ)               │
        └──────────────────────┘
                    ↓
        ┌──────────────────────┐
        │ Converged?           │
        │ (Error < threshold)  │
        └──────────────────────┘
             ↓No        Yes↓
          (Repeat)    (Done)
```

---

## 10. CNN (Convolutional Neural Network) Basics

### Overall CNN Architecture
```
Input Image → Conv → ReLU → Pool → Conv → ReLU → Pool → Flatten → FC → Output
(28×28×1)     (24×24×32)    (12×12×32)    (8×8×64)     (4×4×64)    (1024)  (128)  (10)
```

### Convolutional Layer Operation
```
Input Feature Map (5×5):        Kernel/Filter (3×3):
┌─────────────────┐             ┌─────────┐
│ 1  2  3  4  5  │             │ 1  0 -1 │
│ 6  7  8  9  10 │             │ 1  0 -1 │
│ 11 12 13 14 15 │    ⊗        │ 1  0 -1 │
│ 16 17 18 19 20 │             └─────────┘
│ 21 22 23 24 25 │           (Edge detector)
└─────────────────┘

Convolution (sliding window):
Position (0,0):
┌─────────┐
│ 1  2  3 │
│ 6  7  8 │ × Kernel
│ 11 12 13│
└─────────┘
= 1×1 + 2×0 + 3×(-1) + 6×1 + 7×0 + 8×(-1) + 11×1 + 12×0 + 13×(-1)
= 1 - 3 + 6 - 8 + 11 - 13 = -6

Output Feature Map (3×3):
┌─────────┐
│ -6 -6 -6│
│ -6 -6 -6│
│ -6 -6 -6│
└─────────┘
```

### Pooling Layer Operation
```
Max Pooling (2×2 window, stride 2):

Input (4×4):                Output (2×2):
┌───────────────┐           ┌───────┐
│ 1   3  │ 2   4│           │ 7 │ 9 │
│ 5   7  │ 6   8│    →      ├───┼───┤
├────────┼──────┤           │ 15│ 17│
│ 9   11 │ 10  12│           └───────┘
│ 13  15 │ 14  16│
└───────────────┘

Each 2×2 region → max value
Top-left: max(1,3,5,7) = 7
Top-right: max(2,4,6,8) = 8
...
```

### Complete CNN Example (MNIST Digit Recognition)
```
Input: 28×28 grayscale image of digit

Layer 1: Conv(32 filters, 5×5) → ReLU
  Output: 24×24×32
  Learns edges, curves

Layer 2: MaxPool(2×2)
  Output: 12×12×32
  Downsampling

Layer 3: Conv(64 filters, 5×5) → ReLU
  Output: 8×8×64
  Learns higher-level features

Layer 4: MaxPool(2×2)
  Output: 4×4×64
  Further downsampling

Layer 5: Flatten
  Output: 1024 (4×4×64)
  Converts to vector

Layer 6: Dense(128) → ReLU
  Output: 128
  Fully connected

Layer 7: Dropout(0.5)
  Regularization

Layer 8: Dense(10) → Softmax
  Output: 10 (digit probabilities)
  [0.01, 0.05, 0.70, 0.02, ...] → Predicted: 2
```

---

## 11. RNN and LSTM Structure

### Simple RNN Unrolled in Time
```
Time:    t-1          t           t+1
         
Input:   x_{t-1}     x_t         x_{t+1}
          ↓           ↓            ↓
         ┌─┐         ┌─┐          ┌─┐
    →───→│h│────→────│h│────→─────│h│────→
         └─┘         └─┘          └─┘
          ↓           ↓            ↓
Output:  y_{t-1}     y_t         y_{t+1}

Equations at time t:
  h_t = tanh(W_h·h_{t-1} + W_x·x_t + b)
  y_t = W_y·h_t + b_y
```

### LSTM Cell Structure (Detailed)
```
                    Previous Hidden State
                           h_{t-1}
                              ↓
                    ┌─────────────────────┐
                    │     LSTM Cell       │
                    │                     │
    x_t ────────────┤ ┌─────────────────┐│
     Input          │ │  Forget Gate    ││───┐
                    │ │  f_t = σ(...)   ││   │
                    │ └─────────────────┘│   │
                    │                     │   │
                    │ ┌─────────────────┐│   │
                    │ │  Input Gate     ││   │
                    │ │  i_t = σ(...)   ││   │ Multiply
                    │ │  C̃_t = tanh(...) ││   │ & Add
                    │ └─────────────────┘│   │
                    │          │          │   │
    C_{t-1}─────────┤──────────┴──────────┤───┤──→ C_t
   Cell State       │    (Cell Update)    │   │  (New Cell)
                    │                     │   │
                    │ ┌─────────────────┐│   │
                    │ │  Output Gate    ││───┘
                    │ │  o_t = σ(...)   ││
                    │ │  h_t = o_t·tanh(C_t)
                    │ └─────────────────┘│
                    └─────────────────────┘
                              ↓
                          h_t (Output)
```

### LSTM Gates Explained

**Forget Gate (what to forget from cell state):**
```
f_t = σ(W_f · [h_{t-1}, x_t] + b_f)

Example: [0.1, 0.9, 0.3, ...]
         ↑   ↑   ↑
      Forget Keep Mostly
            info  forget
```

**Input Gate (what new info to add):**
```
i_t = σ(W_i · [h_{t-1}, x_t] + b_i)
C̃_t = tanh(W_C · [h_{t-1}, x_t] + b_C)

New info added: i_t ⊙ C̃_t
(⊙ = element-wise multiply)
```

**Cell State Update:**
```
C_t = f_t ⊙ C_{t-1} + i_t ⊙ C̃_t
      ──────────────   ────────────
      Forget old info  Add new info
```

**Output Gate (what to output):**
```
o_t = σ(W_o · [h_{t-1}, x_t] + b_o)
h_t = o_t ⊙ tanh(C_t)

Output is filtered cell state
```

### LSTM vs Simple RNN
```
Simple RNN:
  Single tanh operation
  Short-term memory only
  Vanishing gradient problem

LSTM:
  Three gates + cell state
  Long-term memory (cell state)
  Addresses vanishing gradient
  More parameters but more powerful
```

---

## 12. Transformer Architecture (Self-Attention)

### Self-Attention Mechanism
```
Input Sequence: [x₁, x₂, x₃]

Step 1: Create Q, K, V matrices
  Query (Q) = x · W_Q
  Key (K) = x · W_K
  Value (V) = x · W_V

Step 2: Compute attention scores
  Scores = Q · K^T / √d_k
  
  Example (3 tokens):
         K₁   K₂   K₃
    Q₁ │ 0.9  0.1  0.2 │
    Q₂ │ 0.1  0.8  0.3 │
    Q₃ │ 0.2  0.2  0.9 │

Step 3: Softmax (attention weights)
  Attention = softmax(Scores)
  
         K₁   K₂   K₃
    Q₁ │ 0.6  0.2  0.2 │  ← Token 1 attends mostly to self
    Q₂ │ 0.1  0.7  0.2 │  ← Token 2 attends mostly to self
    Q₃ │ 0.1  0.1  0.8 │  ← Token 3 attends mostly to self

Step 4: Weighted sum of values
  Output = Attention · V
  
  output₁ = 0.6·V₁ + 0.2·V₂ + 0.2·V₃
  output₂ = 0.1·V₁ + 0.7·V₂ + 0.2·V₃
  output₃ = 0.1·V₁ + 0.1·V₂ + 0.8·V₃
```

### Multi-Head Attention
```
Input → ┌─→ Head 1 (Q₁,K₁,V₁) → Attention₁ ┐
        ├─→ Head 2 (Q₂,K₂,V₂) → Attention₂ ├→ Concat → Linear → Output
        ├─→ Head 3 (Q₃,K₃,V₃) → Attention₃ │
        └─→ ...                            ┘

Benefits:
- Each head learns different relationships
- Parallel processing
- Richer representation
```

### Complete Transformer Block
```
Input Embedding + Positional Encoding
        ↓
┌───────────────────────────────┐
│ Multi-Head Self-Attention     │
└───────────────────────────────┘
        ↓ (+ skip connection)
┌───────────────────────────────┐
│ Layer Normalization           │
└───────────────────────────────┘
        ↓
┌───────────────────────────────┐
│ Feed-Forward Network          │
│ FFN(x) = max(0, xW₁+b₁)W₂+b₂│
└───────────────────────────────┘
        ↓ (+ skip connection)
┌───────────────────────────────┐
│ Layer Normalization           │
└───────────────────────────────┘
        ↓
      Output
```

---

## Summary of Diagram Types

**Control Flow Diagrams:**
- Fuzzy Inference System (data flow)
- Backpropagation (bidirectional)
- Genetic Algorithm (iterative loop)

**Architecture Diagrams:**
- Artificial Neuron (basic unit)
- Perceptron (single layer)
- MLP (multiple layers)
- CNN (specialized for images)
- RNN/LSTM (sequential data)
- ANFIS (hybrid system)
- Transformer (attention-based)

**Encoding Diagrams:**
- Chromosome representations (GA)
- Different encoding schemes

**Process Diagrams:**
- Mamdani inference (step-by-step)
- ANFIS learning (hybrid algorithm)
- Convolution operation (sliding window)

All diagrams show the flow of data, transformations applied, and interconnections between components. Understanding these visual representations is crucial for implementing and explaining soft computing systems.

---

*These textual descriptions can be used to recreate diagrams or understand the structure when visual diagrams are not available.*
