# Flowcharts Summary - Soft Computing

*Detailed flowcharts for key algorithms and processes*

---

## Flowchart 1: Mamdani Fuzzy Inference System

```
                    START
                      ↓
        ┌─────────────────────────────┐
        │ Input Crisp Values          │
        │ x₁, x₂, ..., xₙ            │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ FUZZIFICATION               │
        │ For each input variable:    │
        │   For each MF:              │
        │     Compute μ(xᵢ)           │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Initialize output MF to 0   │
        │ aggregated_output = 0       │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For each rule in rule base: │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ RULE EVALUATION             │
        │ Compute firing strength (w) │
        │ w = min(μ_A1, μ_A2, ...)   │
        │ (for AND operator)          │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ IMPLICATION                 │
        │ Clip consequent MF at w     │
        │ μ'_consequent = min(w, μ_C) │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ AGGREGATION                 │
        │ Combine with previous       │
        │ aggregated_output =         │
        │   max(aggregated, μ'_C)     │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ More rules?      │
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
        ┌─────────────────────────────┐
        │ DEFUZZIFICATION             │
        │ Method: Centroid            │
        │ z* = ∫z·μ(z)dz / ∫μ(z)dz   │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Output Crisp Value z*       │
        └─────────────────────────────┘
                      ↓
                    STOP

ALTERNATIVE METHODS:

Defuzzification (choose one):
├─ Centroid (default)
├─ Mean of Maximum
├─ Bisector
├─ Smallest of Maximum
└─ Largest of Maximum

AND Operation (choose one):
├─ min (default)
├─ product
└─ other t-norms

OR Operation (choose one):
├─ max (default)
├─ probabilistic sum
└─ other t-conorms
```

---

## Flowchart 2: Sugeno Fuzzy Inference System

```
                    START
                      ↓
        ┌─────────────────────────────┐
        │ Input Crisp Values x, y     │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ FUZZIFICATION               │
        │ Compute memberships:        │
        │   μ_A1(x), μ_A2(x), ...    │
        │   μ_B1(y), μ_B2(y), ...    │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Initialize:                 │
        │ numerator = 0               │
        │ denominator = 0             │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For each rule i:            │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ RULE EVALUATION             │
        │ Compute firing strength:    │
        │ wᵢ = min(μ_Aᵢ(x), μ_Bⱼ(y)) │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ CONSEQUENT CALCULATION      │
        │ Evaluate function:          │
        │ fᵢ = pᵢx + qᵢy + rᵢ        │
        │ (linear function)           │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ ACCUMULATION                │
        │ numerator += wᵢ × fᵢ        │
        │ denominator += wᵢ           │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ More rules?      │
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
        ┌─────────────────────────────┐
        │ WEIGHTED AVERAGE            │
        │ z* = numerator / denominator│
        │    = Σ(wᵢ·fᵢ) / Σwᵢ         │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Output Crisp Value z*       │
        └─────────────────────────────┘
                      ↓
                    STOP

KEY DIFFERENCES FROM MAMDANI:
- Consequent is a function (not fuzzy set)
- No implication step (no clipping)
- No aggregation of fuzzy sets
- Defuzzification is simple weighted average
- More computationally efficient
```

---

## Flowchart 3: Perceptron Learning Algorithm

```
                    START
                      ↓
        ┌─────────────────────────────┐
        │ INITIALIZE                  │
        │ - Weights: w = random       │
        │ - Bias: b = random          │
        │ - Learning rate: η          │
        │ - Max epochs: N             │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ epoch = 0                   │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ epoch = epoch + 1           │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ error_count = 0             │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For each training sample    │
        │ (x, target):                │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ FORWARD PASS                │
        │ Compute net input:          │
        │ z = w·x + b                 │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ ACTIVATION                  │
        │ output = sign(z)            │
        │ if z ≥ 0: output = +1       │
        │ if z < 0: output = -1       │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ output = target? │
            └──────────────────┘
              Yes ↓      ↓ No
                  ↓      ↓
                  ↓  ┌─────────────────────────────┐
                  ↓  │ UPDATE WEIGHTS               │
                  ↓  │ error = target - output     │
                  ↓  │ w = w + η × error × x       │
                  ↓  │ b = b + η × error           │
                  ↓  │ error_count++               │
                  ↓  └─────────────────────────────┘
                  ↓             ↓
                  └─────────────┘
                        ↓
            ┌──────────────────┐
            │ More samples?    │
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
            ┌──────────────────┐
            │ error_count = 0? │
            │ or epoch ≥ N?    │
            └──────────────────┘
              Yes ↓      ↓ No
                  ↓  (Loop to epoch++)
                  ↓
        ┌─────────────────────────────┐
        │ CONVERGENCE ACHIEVED        │
        │ (or max epochs reached)     │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Output: Final weights w, b  │
        └─────────────────────────────┘
                      ↓
                    STOP

NOTES:
- Converges if data is linearly separable
- Number of iterations: Finite (proven)
- If not separable (e.g., XOR), never converges
- Learning rate η typically 0.1 - 1.0
```

---

## Flowchart 4: Backpropagation Algorithm (MLP Training)

```
                    START
                      ↓
        ┌─────────────────────────────┐
        │ INITIALIZE                  │
        │ - Weights: W (random small) │
        │ - Biases: b (random)        │
        │ - Hyperparameters:          │
        │   * Learning rate η         │
        │   * Batch size              │
        │   * Max epochs              │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For epoch = 1 to max_epochs:│
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Shuffle training data       │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For each batch:             │
        └─────────────────────────────┘
                      ↓
        ╔═════════════════════════════╗
        ║ FORWARD PASS                ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ Layer 1 (Input):            │
        │ a⁽⁰⁾ = x                    │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For l = 1 to L (layers):    │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Compute pre-activation:     │
        │ z⁽ˡ⁾ = W⁽ˡ⁾·a⁽ˡ⁻¹⁾ + b⁽ˡ⁾   │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Apply activation:           │
        │ a⁽ˡ⁾ = φ(z⁽ˡ⁾)              │
        │ (ReLU for hidden, softmax/  │
        │  sigmoid for output)        │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ More layers?     │
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
        ┌─────────────────────────────┐
        │ Output: y = a⁽ᴸ⁾            │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ COMPUTE LOSS                │
        │ E = Loss(y, target)         │
        │ e.g., MSE or Cross-Entropy  │
        └─────────────────────────────┘
                      ↓
        ╔═════════════════════════════╗
        ║ BACKWARD PASS               ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ Output Layer L:             │
        │ Compute gradient:           │
        │ δ⁽ᴸ⁾ = ∂E/∂z⁽ᴸ⁾             │
        │     = (y - target) · φ'(z⁽ᴸ⁾)│
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For l = L-1 down to 1:      │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Backpropagate error:        │
        │ δ⁽ˡ⁾ = (W⁽ˡ⁺¹⁾ᵀ·δ⁽ˡ⁺¹⁾)·φ'(z⁽ˡ⁾)│
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Compute weight gradient:    │
        │ ∂E/∂W⁽ˡ⁾ = δ⁽ˡ⁾·(a⁽ˡ⁻¹⁾)ᵀ    │
        │ ∂E/∂b⁽ˡ⁾ = δ⁽ˡ⁾             │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ More layers?     │
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
        ╔═════════════════════════════╗
        ║ WEIGHT UPDATE               ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ For each layer l:           │
        │ W⁽ˡ⁾ = W⁽ˡ⁾ - η·∂E/∂W⁽ˡ⁾    │
        │ b⁽ˡ⁾ = b⁽ˡ⁾ - η·∂E/∂b⁽ˡ⁾    │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ More batches?    │
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
        ┌─────────────────────────────┐
        │ EVALUATE ON VALIDATION      │
        │ Compute validation loss     │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ Converged?       │
            │ (or max epochs?) │
            └──────────────────┘
              Yes ↓      ↓ No
                  ↓  (Next epoch)
                  ↓
        ┌─────────────────────────────┐
        │ TRAINING COMPLETE           │
        │ Return trained model        │
        └─────────────────────────────┘
                      ↓
                    STOP

CONVERGENCE CRITERIA:
- Validation loss stops decreasing (early stopping)
- Max epochs reached
- Training loss < threshold
- Gradient magnitude < threshold
```

---

## Flowchart 5: Gradient Descent Optimization

```
                    START
                      ↓
        ┌─────────────────────────────┐
        │ INITIALIZE                  │
        │ - Parameters: θ = random    │
        │ - Learning rate: η          │
        │ - Convergence threshold: ε  │
        │ - Max iterations: N         │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ iteration = 0               │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ iteration = iteration + 1   │
        └─────────────────────────────┘
                      ↓
     ┌──────────────────────────────────┐
     │ CHOOSE GRADIENT DESCENT TYPE     │
     └──────────────────────────────────┘
          ↓           ↓           ↓
        Batch    Stochastic   Mini-batch
          ↓           ↓           ↓
    ┌─────────┐ ┌──────────┐ ┌──────────┐
    │ Use all │ │ Use one  │ │ Use small│
    │ samples │ │ sample   │ │ batch    │
    └─────────┘ └──────────┘ └──────────┘
          ↓           ↓           ↓
          └───────────┴───────────┘
                      ↓
        ┌─────────────────────────────┐
        │ COMPUTE GRADIENT            │
        │ ∇θE = ∂E/∂θ                 │
        │ (using selected samples)    │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ UPDATE PARAMETERS           │
        │ θ_new = θ_old - η · ∇θE     │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ COMPUTE NEW LOSS            │
        │ E_new = Loss(θ_new)         │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ convergence =               │
        │ |E_new - E_old| < ε         │
        │ or |∇θE| < ε                │
        │ or iteration ≥ N            │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ convergence?     │
            └──────────────────┘
              Yes ↓      ↓ No
                  ↓      ↓
                  ↓  ┌─────────────────┐
                  ↓  │ OPTIONAL:       │
                  ↓  │ Learning rate   │
                  ↓  │ decay:          │
                  ↓  │ η = η × decay   │
                  ↓  └─────────────────┘
                  ↓      ↓
                  ↓  (Loop to iteration++)
                  ↓
        ┌─────────────────────────────┐
        │ OPTIMIZATION COMPLETE       │
        │ Return optimal θ            │
        └─────────────────────────────┘
                      ↓
                    STOP

VARIANTS (can be incorporated):

1. MOMENTUM:
   v = β·v + η·∇θE
   θ = θ - v

2. ADAM:
   m = β₁·m + (1-β₁)·∇θE
   v = β₂·v + (1-β₂)·(∇θE)²
   θ = θ - η·m/√(v+ε)

3. LEARNING RATE SCHEDULE:
   η(t) = η₀ / (1 + decay·t)
   or step decay, exponential decay
```

---

## Flowchart 6: Genetic Algorithm Main Loop

```
                    START
                      ↓
        ┌─────────────────────────────┐
        │ SET PARAMETERS              │
        │ - Population size: N        │
        │ - Crossover rate: p_c       │
        │ - Mutation rate: p_m        │
        │ - Max generations: G        │
        │ - Elitism count: e          │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ INITIALIZE POPULATION       │
        │ For i = 1 to N:             │
        │   chromosome[i] = random    │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ generation = 0              │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ generation = generation + 1 │
        └─────────────────────────────┘
                      ↓
        ╔═════════════════════════════╗
        ║ EVALUATION                  ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ For each individual i:      │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Decode chromosome[i]        │
        │ (if binary/Gray encoding)   │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Evaluate fitness:           │
        │ fitness[i] = f(chromosome[i])│
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ More individuals?│
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
        ┌─────────────────────────────┐
        │ Find best individual        │
        │ best = max(fitness)         │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Record best fitness         │
        │ history[generation] = best  │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Check termination:          │
        │ - generation ≥ G?           │
        │ - fitness plateau?          │
        │ - diversity too low?        │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ Terminate?       │
            └──────────────────┘
              Yes ↓      ↓ No
                  ↓      ↓
                  ↓  ╔═════════════════════════════╗
                  ↓  ║ SELECTION                   ║
                  ↓  ╚═════════════════════════════╝
                  ↓      ↓
                  ↓  ┌─────────────────────────────┐
                  ↓  │ new_population = []         │
                  ↓  └─────────────────────────────┘
                  ↓      ↓
                  ↓  ┌─────────────────────────────┐
                  ↓  │ For i = 1 to N:             │
                  ↓  └─────────────────────────────┘
                  ↓      ↓
                  ↓  ┌─────────────────────────────┐
                  ↓  │ Select parent using:        │
                  ↓  │ - Tournament selection, or  │
                  ↓  │ - Roulette wheel, or        │
                  ↓  │ - Rank-based                │
                  ↓  └─────────────────────────────┘
                  ↓      ↓
                  ↓      ┌──────────────────┐
                  ↓      │ More to select?  │
                  ↓      └──────────────────┘
                  ↓        Yes ↓      ↓ No
                  ↓    (Loop back)    ↓
                  ↓                   ↓
                  ↓  ╔═════════════════════════════╗
                  ↓  ║ CROSSOVER                   ║
                  ↓  ╚═════════════════════════════╝
                  ↓      ↓
                  ↓  ┌─────────────────────────────┐
                  ↓  │ For i = 1 to N step 2:      │
                  ↓  │   Select pair: (p1, p2)     │
                  ↓  └─────────────────────────────┘
                  ↓      ↓
                  ↓      ┌──────────────────┐
                  ↓      │ rand() < p_c?    │
                  ↓      └──────────────────┘
                  ↓        Yes ↓      ↓ No
                  ↓            ↓      ↓
                  ↓  ┌──────────────┐ ┌──────────┐
                  ↓  │ Apply        │ │ Copy as  │
                  ↓  │ crossover:   │ │ is:      │
                  ↓  │ (c1,c2) =    │ │ c1 = p1  │
                  ↓  │ crossover    │ │ c2 = p2  │
                  ↓  │ (p1,p2)      │ │          │
                  ↓  └──────────────┘ └──────────┘
                  ↓      ↓              ↓
                  ↓      └──────────────┘
                  ↓             ↓
                  ↓      ┌──────────────────┐
                  ↓      │ More pairs?      │
                  ↓      └──────────────────┘
                  ↓        Yes ↓      ↓ No
                  ↓    (Loop back)    ↓
                  ↓                   ↓
                  ↓  ╔═════════════════════════════╗
                  ↓  ║ MUTATION                    ║
                  ↓  ╚═════════════════════════════╝
                  ↓      ↓
                  ↓  ┌─────────────────────────────┐
                  ↓  │ For each offspring:         │
                  ↓  └─────────────────────────────┘
                  ↓      ↓
                  ↓  ┌─────────────────────────────┐
                  ↓  │ For each gene:              │
                  ↓  └─────────────────────────────┘
                  ↓      ↓
                  ↓      ┌──────────────────┐
                  ↓      │ rand() < p_m?    │
                  ↓      └──────────────────┘
                  ↓        Yes ↓      ↓ No
                  ↓            ↓      ↓
                  ↓  ┌──────────────┐ │
                  ↓  │ Mutate gene: │ │
                  ↓  │ - Bit flip   │ │
                  ↓  │ - Gaussian   │ │
                  ↓  │ - etc.       │ │
                  ↓  └──────────────┘ │
                  ↓      ↓             ↓
                  ↓      └─────────────┘
                  ↓             ↓
                  ↓      ┌──────────────────┐
                  ↓      │ More genes?      │
                  ↓      └──────────────────┘
                  ↓        Yes ↓      ↓ No
                  ↓    (Loop back)    ↓
                  ↓                   ↓
                  ↓      ┌──────────────────┐
                  ↓      │ More offspring?  │
                  ↓      └──────────────────┘
                  ↓        Yes ↓      ↓ No
                  ↓    (Loop back)    ↓
                  ↓                   ↓
                  ↓  ╔═════════════════════════════╗
                  ↓  ║ ELITISM                     ║
                  ↓  ╚═════════════════════════════╝
                  ↓      ↓
                  ↓  ┌─────────────────────────────┐
                  ↓  │ Sort old pop by fitness     │
                  ↓  │ Copy top 'e' individuals to │
                  ↓  │ new population              │
                  ↓  └─────────────────────────────┘
                  ↓      ↓
                  ↓  ┌─────────────────────────────┐
                  ↓  │ population = new_population │
                  ↓  └─────────────────────────────┘
                  ↓      ↓
                  ↓  (Loop to generation++)
                  ↓
        ┌─────────────────────────────┐
        │ RETURN RESULT               │
        │ - Best individual           │
        │ - Best fitness              │
        │ - Generation reached        │
        └─────────────────────────────┘
                      ↓
                    STOP
```

---

## Flowchart 7: Tournament Selection (Detail)

```
                    START
                      ↓
        ┌─────────────────────────────┐
        │ INPUT:                      │
        │ - Population                │
        │ - Fitness values            │
        │ - Tournament size: k        │
        │ - Number to select: n       │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ selected = []               │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For i = 1 to n:             │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ tournament_pool = []        │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For j = 1 to k:             │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Randomly select individual  │
        │ from population             │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Add to tournament_pool      │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ j < k?           │
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
        ┌─────────────────────────────┐
        │ Find best in tournament:    │
        │ winner = individual with    │
        │   max fitness in pool       │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Add winner to selected      │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ i < n?           │
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
        ┌─────────────────────────────┐
        │ RETURN selected             │
        └─────────────────────────────┘
                      ↓
                    STOP

TOURNAMENT SIZE EFFECTS:
k = 2:  Low selection pressure
k = 3:  Medium (balanced, common)
k = 5:  High selection pressure
k = N:  Maximum (always selects best)
```

---

## Flowchart 8: Single-Point Crossover

```
                    START
                      ↓
        ┌─────────────────────────────┐
        │ INPUT:                      │
        │ - Parent1 (chromosome)      │
        │ - Parent2 (chromosome)      │
        │ - Length: L                 │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Choose random crossover     │
        │ point: point = rand(1, L-1) │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Initialize:                 │
        │ child1 = []                 │
        │ child2 = []                 │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For i = 0 to point-1:       │
        │   child1[i] = parent1[i]    │
        │   child2[i] = parent2[i]    │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For i = point to L-1:       │
        │   child1[i] = parent2[i]    │
        │   child2[i] = parent1[i]    │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ RETURN child1, child2       │
        └─────────────────────────────┘
                      ↓
                    STOP

EXAMPLE:
Parent1:  [1 1 0 | 1 0 1 1 0]
Parent2:  [0 1 1 | 0 1 0 0 1]
          --------+----------
            Keep  |  Swap
          
Child1:   [1 1 0 | 0 1 0 0 1]
Child2:   [0 1 1 | 1 0 1 1 0]
```

---

## Flowchart 9: Bit-Flip Mutation

```
                    START
                      ↓
        ┌─────────────────────────────┐
        │ INPUT:                      │
        │ - Chromosome (binary)       │
        │ - Mutation rate: p_m        │
        │ - Length: L                 │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ For each gene i = 0 to L-1: │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Generate random: r = rand() │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ r < p_m?         │
            └──────────────────┘
              Yes ↓      ↓ No
                  ↓      ↓
        ┌──────────────┐ │
        │ Flip bit:    │ │
        │ if bit=0:    │ │
        │   bit=1      │ │
        │ else:        │ │
        │   bit=0      │ │
        └──────────────┘ │
              ↓          ↓
              └──────────┘
                  ↓
            ┌──────────────────┐
            │ More genes?      │
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
        ┌─────────────────────────────┐
        │ RETURN mutated chromosome   │
        └─────────────────────────────┘
                      ↓
                    STOP

EXAMPLE (p_m = 0.2):
Original:  [1 0 1 1 0 1 0 1]
Random:    [0.3 0.1 0.5 0.15 0.8 0.4 0.05 0.6]
Mutate?    [No Yes No Yes No No Yes No]
Result:    [1 1 1 0 0 1 1 1]
              ↑     ↑       ↑
           Flipped bits
```

---

## Flowchart 10: ANFIS Training (Hybrid Learning)

```
                    START
                      ↓
        ┌─────────────────────────────┐
        │ INITIALIZE                  │
        │ - Premise params (c, σ)     │
        │ - Consequent params (p,q,r) │
        │ - Training data             │
        │ - Max epochs, threshold     │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ epoch = 0                   │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ epoch = epoch + 1           │
        └─────────────────────────────┘
                      ↓
        ╔═════════════════════════════╗
        ║ FORWARD PASS                ║
        ║ (Fix premise parameters)    ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ For each training sample:   │
        │ (x, y, target)              │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Layer 1: Fuzzification      │
        │ μ_Ai(x), μ_Bj(y)            │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Layer 2: Rule firing        │
        │ wi = μ_Ai(x) × μ_Bj(y)      │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Layer 3: Normalization      │
        │ w̄i = wi / Σwj               │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Layer 4: Consequent         │
        │ fi = pix + qiy + ri         │
        │ outputi = w̄i × fi           │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Layer 5: Summation          │
        │ output = Σ outputi          │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Store intermediate values:  │
        │ - w̄i for each rule          │
        │ - x, y values               │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ More samples?    │
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
        ╔═════════════════════════════╗
        ║ UPDATE CONSEQUENT           ║
        ║ (Least Squares Estimation)  ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ Formulate linear system:    │
        │ A · θ = b                   │
        │ where θ = [p1,q1,r1,p2,...] │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Solve using LSE:            │
        │ θ = (A^T A)^(-1) A^T b      │
        │ (pseudo-inverse)            │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Update consequent params:   │
        │ pi, qi, ri for all rules    │
        └─────────────────────────────┘
                      ↓
        ╔═════════════════════════════╗
        ║ BACKWARD PASS               ║
        ║ (Gradient Descent)          ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ For each training sample:   │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Compute error:              │
        │ error = output - target     │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Backpropagate to Layer 1:   │
        │ Compute ∂E/∂ci, ∂E/∂σi      │
        │ (chain rule through layers) │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ More samples?    │
            └──────────────────┘
              Yes ↓      ↓ No
          (Loop back)    ↓
                         ↓
        ╔═════════════════════════════╗
        ║ UPDATE PREMISE              ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ For each MF parameter:      │
        │ ci = ci - η · ∂E/∂ci        │
        │ σi = σi - η · ∂E/∂σi        │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Compute total error:        │
        │ RMSE = √(Σ(error²)/N)       │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ convergence =               │
        │ RMSE < threshold or         │
        │ epoch ≥ max_epochs          │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ convergence?     │
            └──────────────────┘
              Yes ↓      ↓ No
                  ↓  (Next epoch)
                  ↓
        ┌─────────────────────────────┐
        │ TRAINING COMPLETE           │
        │ Return tuned ANFIS          │
        └─────────────────────────────┘
                      ↓
                    STOP

KEY ADVANTAGES OF HYBRID LEARNING:
- Forward pass (LSE): Fast, optimal for linear params
- Backward pass (GD): Tunes nonlinear premise params
- Converges faster than pure gradient descent
- Maintains interpretability of fuzzy rules
```

---

## Flowchart 11: Neuro-Fuzzy System Design

```
                    START
                      ↓
        ┌─────────────────────────────┐
        │ PROBLEM SPECIFICATION       │
        │ - Input variables           │
        │ - Output variables          │
        │ - Training data             │
        │ - Performance requirements  │
        └─────────────────────────────┘
                      ↓
        ╔═════════════════════════════╗
        ║ FUZZY SYSTEM DESIGN         ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ Define linguistic variables │
        │ for inputs and outputs      │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Choose number of MFs        │
        │ per variable (e.g., 3-7)    │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Initialize MF parameters:   │
        │ - Evenly distributed, or    │
        │ - Clustering (FCM), or      │
        │ - Expert knowledge          │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ Use Mamdani or   │
            │ Sugeno?          │
            └──────────────────┘
              Mamdani ↓  ↓ Sugeno
                      ↓  ↓
        ┌─────────────┐ ┌─────────────┐
        │ Fuzzy       │ │ Linear      │
        │ consequents │ │ consequents │
        └─────────────┘ └─────────────┘
                      ↓  ↓
                      └──┘
                        ↓
        ┌─────────────────────────────┐
        │ Initialize rule base:       │
        │ - Grid partition (all       │
        │   combinations), or         │
        │ - Clustering (subtractive), │
        │   or                        │
        │ - Expert rules              │
        └─────────────────────────────┘
                      ↓
        ╔═════════════════════════════╗
        ║ NEURAL NETWORK MAPPING      ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ Map fuzzy system to network:│
        │ - Layer 1: MFs              │
        │ - Layer 2: Rules            │
        │ - Layer 3: Aggregation      │
        │ - Layer 4: Defuzzification  │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Identify learnable params:  │
        │ - MF parameters (premise)   │
        │ - Consequent parameters     │
        └─────────────────────────────┘
                      ↓
        ╔═════════════════════════════╗
        ║ TRAINING                    ║
        ╚═════════════════════════════╝
                      ↓
            ┌──────────────────┐
            │ Choose learning  │
            │ method           │
            └──────────────────┘
          Hybrid ↓  ↓ Backprop ↓ GA
                 ↓  ↓          ↓
      ┌──────────┐ ┌────────┐ ┌────────┐
      │ LSE +    │ │ Pure   │ │ Evolve │
      │ Gradient │ │ Gradient│ │ Params │
      │ Descent  │ │ Descent│ │        │
      └──────────┘ └────────┘ └────────┘
                 ↓  ↓          ↓
                 └──┴──────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Train network on data       │
        │ (see ANFIS training flow)   │
        └─────────────────────────────┘
                      ↓
        ╔═════════════════════════════╗
        ║ VALIDATION                  ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ Test on validation set      │
        └─────────────────────────────┘
                      ↓
            ┌──────────────────┐
            │ Performance OK?  │
            └──────────────────┘
              Yes ↓      ↓ No
                  ↓      ↓
                  ↓  ┌─────────────────┐
                  ↓  │ REFINEMENT      │
                  ↓  │ - Add/remove MFs│
                  ↓  │ - Prune rules   │
                  ↓  │ - Adjust params │
                  ↓  │ - More training │
                  ↓  └─────────────────┘
                  ↓      ↓
                  ↓  (Back to training)
                  ↓
        ╔═════════════════════════════╗
        ║ RULE EXTRACTION/PRUNING     ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ Identify insignificant rules│
        │ (low firing strength)       │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Remove or merge similar MFs │
        └─────────────────────────────┘
                      ↓
        ┌─────────────────────────────┐
        │ Simplify consequents        │
        └─────────────────────────────┘
                      ↓
        ╔═════════════════════════════╗
        ║ DEPLOYMENT                  ║
        ╚═════════════════════════════╝
                      ↓
        ┌─────────────────────────────┐
        │ FINAL SYSTEM                │
        │ - Trained parameters        │
        │ - Simplified rule base      │
        │ - Ready for inference       │
        └─────────────────────────────┘
                      ↓
                    STOP

ADVANTAGES OF NEURO-FUZZY:
✓ Combines learning (neural) with interpretability (fuzzy)
✓ Can start with expert rules, refine with data
✓ Or learn rules entirely from data
✓ Handles uncertainty and imprecision
✓ Suitable for nonlinear systems
```

---

## Summary of Flowcharts

**Fuzzy Logic:**
1. Mamdani FIS - Complete inference with defuzzification
2. Sugeno FIS - Functional consequents, weighted average

**Neural Networks:**
3. Perceptron Learning - Simple weight update algorithm
4. Backpropagation - Multi-layer training with forward/backward passes
5. Gradient Descent - General optimization procedure

**Genetic Algorithms:**
6. GA Main Loop - Complete evolutionary cycle
7. Tournament Selection - Parent selection detail
8. Single-Point Crossover - Genetic operator detail
9. Bit-Flip Mutation - Variation operator detail

**Hybrid Systems:**
10. ANFIS Training - Hybrid learning (LSE + GD)
11. Neuro-Fuzzy Design - Complete system development process

**Key Characteristics:**
- **Fuzzy:** Rule-based, interpretable
- **Neural:** Learning-based, adaptive
- **GA:** Population-based, global search
- **Hybrid:** Combines strengths of multiple approaches

**Implementation Notes:**
- Always initialize parameters carefully
- Monitor convergence (loss, fitness, error)
- Use validation set to prevent overfitting
- Consider computational cost vs. accuracy trade-off
- Document hyperparameters for reproducibility

---

*These flowcharts provide step-by-step procedural understanding of key soft computing algorithms. They can be used for implementation, exam preparation, or teaching purposes.*
