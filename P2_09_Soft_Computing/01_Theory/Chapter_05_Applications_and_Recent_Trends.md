# Chapter 05: Applications and Recent Trends

## Objectives
- Master domain-specific applications of soft computing techniques with detailed case studies
- Understand practical implementation of control systems, pattern recognition, and decision support
- Learn hybrid systems architectures and their advantages (ANFIS, genetic-fuzzy, neuro-genetic)
- Comprehend recent trends in deep learning, NAS, and explainable AI
- Understand swarm intelligence algorithms (PSO, ACO) with mathematical formulations
- Explore edge AI, transfer learning, and quantum computing applications
- Learn industry adoption patterns and future research directions
- Apply soft computing to real-world problem design

---

## 1. Domain Applications

### 1.1 Control Systems

#### A. Fuzzy Logic Controllers (FLC)

**Fuzzy Washing Machine:**
- **Inputs:**
  - Dirt Level: {Low, Medium, High}
  - Cloth Type: {Delicate, Normal, Heavy}
  - Weight: {Light, Medium, Heavy}
- **Output:**
  - Wash Time: 10-60 minutes
  - Detergent Amount: 10-100 ml
  - Water Temperature: 20-80°C

**Rule Base Example:**
```
IF Dirt=High AND Weight=Heavy THEN WashTime=Long AND Detergent=High
IF Dirt=Low AND Type=Delicate THEN WashTime=Short AND Temp=Low
IF Dirt=Medium AND Weight=Medium THEN WashTime=Medium
```

**Advantages:**
- Adapts to varying conditions
- No precise mathematical model needed
- Mimics human decision making
- Energy efficient

**Fuzzy Air Conditioner:**
- **Inputs:**
  - Room Temperature: 15-40°C
  - Humidity: 0-100%
  - Number of People: 0-20
  - Time of Day: 0-24 hours

**Control Strategy:**
```
Temperature_Error = Desired_Temp - Current_Temp
Rate_of_Change = ΔTemp/Δt

IF Error=Large AND Rate=High THEN Compressor=Maximum
IF Error=Small AND Rate=Low THEN Compressor=Minimum
```

**Membership Functions:**
- Temperature Error: {NL, NS, ZE, PS, PL} (Negative Large, Small, Zero, Positive Small, Large)
- Output: Compressor Speed {Very Slow, Slow, Medium, Fast, Very Fast}

**Benefits:**
- 30-40% energy savings compared to conventional
- Maintains stable temperature
- Considers multiple factors simultaneously

**Fuzzy Automotive Control:**

**Anti-lock Braking System (ABS):**
- **Inputs:**
  - Wheel Speed: 0-200 km/h
  - Vehicle Speed: 0-200 km/h
  - Slip Ratio: 0-100%
- **Output:**
  - Brake Pressure: 0-100%

**Slip Ratio Calculation:**
$$\text{Slip} = \frac{V_{vehicle} - V_{wheel}}{V_{vehicle}} \times 100\%$$

**Control Rules:**
```
IF Slip=Low THEN Pressure=Increase
IF Slip=Optimal (15-20%) THEN Pressure=Maintain
IF Slip=High THEN Pressure=Decrease
```

**Cruise Control:**
- **Inputs:** Speed Error, Acceleration, Road Grade
- **Output:** Throttle Position
- **Advantages:** Smooth control, fuel efficiency

**Transmission Control:**
- Fuzzy logic determines optimal gear shifting
- Considers speed, throttle, road conditions
- Smoother transitions than conventional

#### B. Industrial Process Control

**Temperature Control in Furnace:**
- **Variables:** Temperature, Heating Rate, Material Type
- **Challenge:** Non-linear dynamics, time delays
- **Solution:** Fuzzy PID controller

**Cement Kiln Control:**
- Inputs: Temperature (multiple zones), Feed rate, Fuel flow
- Complex chemical reactions
- Fuzzy control handles uncertainties

**Chemical Reactor Control:**
- Multi-variable control (temperature, pressure, concentration)
- Safety-critical applications
- Fuzzy logic provides robust control

### 1.2 Pattern Recognition

#### A. Face Recognition System

**Architecture:**
```
Image Input → Preprocessing → Feature Extraction (CNN) → Classification
```

**Preprocessing:**
1. Face Detection (Haar Cascades/MTCNN)
2. Alignment (eye/nose/mouth landmarks)
3. Normalization (size, lighting)
4. Data Augmentation

**CNN Architecture (Example):**
```
Input (224×224×3)
↓
Conv1 (64 filters, 3×3) → ReLU → MaxPool
↓
Conv2 (128 filters, 3×3) → ReLU → MaxPool
↓
Conv3 (256 filters, 3×3) → ReLU → MaxPool
↓
Flatten → Dense (512) → Dropout (0.5)
↓
Output (N classes) → Softmax
```

**Loss Function:**
$$L = -\frac{1}{N}\sum_{i=1}^{N}\sum_{j=1}^{C} y_{ij} \log(\hat{y}_{ij})$$

**Applications:**
- Security/Access Control
- Photo Organization
- Social Media Tagging
- Law Enforcement

**Challenges:**
- Lighting variations
- Pose variations
- Occlusions (masks, sunglasses)
- Aging effects

**Solutions:**
- Deep learning (ResNet, VGGFace)
- Data augmentation
- Transfer learning
- Triplet loss for embeddings

#### B. Optical Character Recognition (OCR)

**Pipeline:**
```
Document Image → Binarization → Segmentation → Feature Extraction → Recognition → Post-processing
```

**Segmentation:**
- Page → Lines → Words → Characters
- Connected Component Analysis
- Projection Profiles

**Feature Extraction:**
- Zoning (divide character into zones)
- Stroke features (horizontal, vertical, diagonal)
- Structural features (loops, endpoints)
- Statistical features (moments)

**Recognition Methods:**
1. **Template Matching:** Compare with stored templates
2. **Neural Networks:** CNN for character classification
3. **SVM:** Feature-based classification
4. **HMM:** For cursive/handwritten text

**CNN for Digit Recognition (MNIST):**
```python
Model:
Conv2D(32, 3×3, ReLU) → MaxPool
Conv2D(64, 3×3, ReLU) → MaxPool
Flatten → Dense(128, ReLU) → Dropout
Dense(10, Softmax)

Accuracy: 99.2%
```

**Post-processing:**
- Spell checking
- Language models
- Context-based correction

**Applications:**
- Document digitization
- License plate recognition
- Bank check processing
- Historical document analysis

#### C. Speech Recognition System

**Architecture:**
```
Audio Input → Preprocessing → Feature Extraction → Acoustic Model (DNN) → Language Model → Text Output
```

**Preprocessing:**
1. **Noise Reduction:** Spectral subtraction
2. **Voice Activity Detection:** Distinguish speech from silence
3. **Pre-emphasis:** Boost high frequencies

**Feature Extraction:**
- **MFCC (Mel-Frequency Cepstral Coefficients):**
  ```
  Audio → FFT → Mel Filter Bank → Log → DCT → MFCC
  ```
  - Typically 13 coefficients
  - Captures phonetic content

**Acoustic Model:**
- **Deep Neural Network (DNN):**
  - Input: MFCC features
  - Hidden Layers: 3-5 layers, 1024-2048 units
  - Output: Phoneme probabilities

- **Recurrent Neural Network (RNN/LSTM):**
  - Captures temporal dependencies
  - Better for continuous speech

**Language Model:**
- N-gram models: P(word | previous words)
- Neural language models (LSTM)
- Helps resolve ambiguities

**Training:**
- Large datasets (LibriSpeech, Common Voice)
- Connectionist Temporal Classification (CTC) loss
- Data augmentation (speed, pitch variations)

**Applications:**
- Virtual Assistants (Siri, Alexa)
- Transcription services
- Voice commands
- Accessibility tools

### 1.3 Medical Applications

#### A. Disease Diagnosis Systems

**Diabetes Diagnosis using ANN:**
- **Inputs (Pima Dataset):**
  1. Pregnancies
  2. Glucose level
  3. Blood pressure
  4. Skin thickness
  5. Insulin
  6. BMI
  7. Diabetes pedigree function
  8. Age

- **Architecture:**
  - Input Layer: 8 neurons
  - Hidden Layer 1: 12 neurons (ReLU)
  - Hidden Layer 2: 8 neurons (ReLU)
  - Output Layer: 1 neuron (Sigmoid)

- **Training:**
  - Optimizer: Adam
  - Loss: Binary Cross-Entropy
  - Accuracy: ~78%

**Cancer Detection (Breast Cancer):**
- **Features:** Cell characteristics from biopsy
- **Method:** SVM with RBF kernel or Deep CNN
- **Dataset:** Wisconsin Breast Cancer Dataset
- **Accuracy:** 95-97%

**Heart Disease Prediction:**
- **Inputs:** Age, sex, chest pain type, blood pressure, cholesterol, ECG, max heart rate
- **Methods:**
  - Neural Networks
  - Decision Trees
  - Ensemble methods (Random Forest)
- **Fuzzy System:** For risk assessment (Low/Medium/High)

**Hybrid Approach:**
```
Medical Data → Feature Selection (GA) → Classification (ANN) → Risk Assessment (Fuzzy)
```

#### B. Medical Image Analysis

**Brain Tumor Detection:**
- **Input:** MRI scans
- **Preprocessing:**
  - Skull stripping
  - Intensity normalization
  - Noise removal

- **Segmentation:**
  - U-Net Architecture (CNN)
  - Segments tumor from healthy tissue
  
**U-Net Architecture:**
```
Encoder (Downsampling):
Conv → Conv → MaxPool (4 times)

Bottleneck:
Conv → Conv

Decoder (Upsampling):
UpConv → Concat → Conv → Conv (4 times)

Output: Segmentation Mask
```

**Lung Nodule Detection (CT Scans):**
- **Challenge:** Small nodules, noise, artifacts
- **Solution:** 3D CNN
- **Post-processing:** False positive reduction using classifier

**Retinal Disease Detection:**
- **Input:** Fundus images
- **Diseases:** Diabetic retinopathy, glaucoma, AMD
- **Method:** Transfer learning (ResNet, VGG)
- **Classification:** 5 severity levels

**X-ray Analysis:**
- **Pneumonia Detection:** CNN on chest X-rays
- **Fracture Detection:** Object detection models (YOLO, Faster R-CNN)
- **COVID-19 Screening:** Deep learning models

#### C. Drug Discovery and Design

**Molecular Property Prediction:**
- **Input:** Molecular structure (SMILES notation)
- **Method:** Graph Neural Networks
- **Output:** Toxicity, solubility, activity

**Virtual Screening:**
- GA for molecule generation
- ANN for activity prediction
- Optimize drug-likeness properties

**Dosage Optimization:**
- Fuzzy logic for personalized dosing
- Considers patient factors (age, weight, kidney function)

### 1.4 Finance Applications

#### A. Stock Market Prediction

**Problem Formulation:**
- **Inputs:**
  - Historical prices (Open, High, Low, Close)
  - Volume
  - Technical indicators (MA, RSI, MACD)
  - Sentiment analysis from news
  
- **Output:**
  - Next day's price (regression)
  - Buy/Sell/Hold signal (classification)

**Technical Indicators:**
```
Moving Average (MA): MA = (P₁ + P₂ + ... + Pₙ)/n

Relative Strength Index (RSI):
RSI = 100 - (100/(1 + RS))
where RS = Average Gain / Average Loss

MACD = EMA₁₂ - EMA₂₆
```

**LSTM for Time Series:**
```
Architecture:
Input (sequence length: 60, features: 5)
↓
LSTM Layer 1 (50 units, return_sequences=True)
↓
Dropout (0.2)
↓
LSTM Layer 2 (50 units)
↓
Dropout (0.2)
↓
Dense (25)
↓
Output (1) - Price prediction
```

**Training:**
- Data: Historical 5 years
- Normalization: MinMaxScaler
- Loss: Mean Squared Error
- Validation: Time series split

**Fuzzy Trading Rules:**
```
IF RSI=Low AND MACD=Positive THEN Signal=Buy
IF RSI=High AND Volume=High THEN Signal=Sell
IF Price=Support_Level AND Trend=Up THEN Signal=Buy
```

#### B. Credit Scoring

**Problem:** Assess creditworthiness of loan applicants

**Input Features:**
1. Age
2. Income
3. Employment duration
4. Credit history
5. Loan amount
6. Existing debts
7. Number of dependents
8. Savings

**Neural Network Approach:**
- Architecture: MLP with 2-3 hidden layers
- Output: Probability of default (0-1)
- Threshold: e.g., if P(default) < 0.3, approve loan

**Fuzzy Logic Approach:**
```
Income: {Low, Medium, High}
Credit_History: {Poor, Fair, Good, Excellent}
Debt_Ratio: {Low, Medium, High}

Rules:
IF Income=High AND History=Excellent AND Debt=Low THEN Score=Excellent
IF Income=Low OR History=Poor THEN Score=Poor
```

**Advantages:**
- Handles uncertainty
- Interpretable decisions
- Complies with regulations

**Hybrid Approach:**
- ANN for feature learning and scoring
- Fuzzy system for rule-based adjustments
- GA for optimizing credit limits

#### C. Fraud Detection

**Credit Card Fraud:**
- **Imbalanced data:** Fraud << Normal transactions
- **Features:**
  - Transaction amount
  - Time of day
  - Location
  - Merchant category
  - Frequency patterns

**Anomaly Detection:**
- **Autoencoder:** Learn normal patterns, flag anomalies
```
Input → Encoder → Latent → Decoder → Reconstructed Input
Loss = ||Input - Reconstructed||²
Fraud if Loss > Threshold
```

**Classification:**
- Random Forest or Gradient Boosting
- Handle class imbalance: SMOTE, class weights
- Real-time scoring

**Neural Network:**
- Input: Transaction features
- Hidden layers: Learn complex patterns
- Output: Fraud probability
- Alert if probability > threshold

**Challenges:**
- Real-time processing
- Evolving fraud patterns
- False positives (customer inconvenience)

**Solutions:**
- Online learning (adapt to new patterns)
- Ensemble methods
- Multi-stage verification

### 1.5 Engineering Applications

#### A. Structural Optimization

**Problem:** Optimize structure (bridge, building) for:
- Minimum weight
- Maximum strength
- Cost constraints

**GA Approach:**
- **Chromosome:** Encodes dimensions (beams, columns)
- **Fitness:** Structural analysis (FEA) + weight + cost
- **Constraints:** Stress limits, deflection limits

**Example: Truss Optimization**
```
Variables: Cross-sectional areas of members
Objective: Minimize weight
Constraints: Stress < Allowable, Deflection < Limit
```

#### B. Power System Optimization

**Economic Load Dispatch:**
- **Problem:** Distribute load among generators to minimize fuel cost
- **Constraints:** Power balance, generator limits

**GA Solution:**
- Population: Different load distributions
- Fitness: Total cost + penalty for constraint violation
- Convergence: 50-100 generations

**ANN for Load Forecasting:**
- Predict demand for next day/week
- Inputs: Historical load, weather, day of week
- Helps in unit commitment planning

#### C. Manufacturing Optimization

**Job Shop Scheduling:**
- **Problem:** Schedule N jobs on M machines
- **Objective:** Minimize makespan (total time)
- **Complexity:** NP-hard

**GA Encoding:**
- Permutation chromosome: Job sequence
- Crossover: Order crossover (OX)
- Mutation: Swap mutation

**Quality Control:**
- ANN for defect detection (vision systems)
- Fuzzy logic for process control
- GA for parameter optimization

### 1.6 Robotics Applications

**Mobile Robot Navigation:**
- **Fuzzy Controller:**
  - Inputs: Distance to obstacles (front, left, right)
  - Outputs: Steering angle, speed
  - Rules: Avoid obstacles, move towards goal

**Robot Arm Control:**
- Inverse kinematics (complex, non-linear)
- ANN learns inverse mapping
- Fuzzy logic for trajectory smoothing

**Path Planning:**
- GA for optimal path search
- Considers obstacles, distance, energy

**Swarm Robotics:**
- PSO for coordinated movement
- Distributed decision making

---

## 2. Hybrid Systems

### 2.1 Adaptive Neuro-Fuzzy Inference System (ANFIS)

**Concept:**
ANFIS combines the learning capability of ANNs with the interpretability of fuzzy systems. It tunes fuzzy membership functions and rules using backpropagation.

**Architecture (5 Layers):**

**Layer 1: Fuzzification**
- Each node represents a membership function
- For 2 inputs (x, y) with 2 MFs each: 4 nodes
```
μ_Aᵢ(x), μ_Bⱼ(y)
```
- Typically Gaussian or Bell-shaped MFs

**Layer 2: Rule Layer**
- Each node represents a fuzzy rule (AND operation)
- For 2 inputs with 2 MFs each: 4 rules
```
wᵢ = μ_Aᵢ(x) × μ_Bⱼ(y)
```

**Layer 3: Normalization**
- Normalize firing strengths
```
w̄ᵢ = wᵢ / (w₁ + w₂ + w₃ + w₄)
```

**Layer 4: Consequent Parameters**
- Sugeno-type consequent (linear function)
```
w̄ᵢfᵢ where fᵢ = pᵢx + qᵢy + rᵢ
```

**Layer 5: Output**
- Sum all contributions
```
Output = Σ(w̄ᵢfᵢ)
```

**Complete ANFIS Structure:**
```
Input x → [μ_A₁] \
Input y → [μ_B₁] → [Rule 1] → [Normalize] → [f₁] → [Σ] → Output
Input x → [μ_A₂] /                ↓
Input y → [μ_B₂] → [Rule 2] → [Normalize] → [f₂] ↗
         ... (similar for other rules)
```

**Learning Algorithm:**

**Forward Pass:**
- Fixed premise parameters (MF parameters)
- Optimize consequent parameters (p, q, r) using LSE

**Backward Pass:**
- Fixed consequent parameters
- Optimize premise parameters using gradient descent

**Hybrid Learning:**
```
1. Forward: Update consequent (LSE)
   Minimize: E = Σ(output - target)²
   
2. Backward: Update premise (Gradient Descent)
   ∂E/∂a, ∂E/∂b, ∂E/∂c (MF parameters)
```

**Mathematical Details:**

Gaussian MF:
$$\mu(x) = e^{-\frac{(x-c)^2}{2\sigma^2}}$$

Parameter updates:
$$\sigma_{new} = \sigma_{old} - \eta \frac{\partial E}{\partial \sigma}$$

**Advantages:**
- Combines learning and interpretability
- Automatic rule extraction
- Fast convergence
- Handles non-linearity

**Applications:**
- Time series prediction (stock, weather)
- Non-linear system identification
- Control systems (inverted pendulum)
- Pattern recognition

**Example: ANFIS for Function Approximation**
```
Function: z = sin(x) + cos(y)
Input range: x, y ∈ [0, 2π]

ANFIS Structure:
- 3 MFs per input → 9 rules
- Training: 500 samples
- Epochs: 100
- RMSE: 0.001

Result: Accurate approximation with interpretable rules
```

### 2.2 Genetic-Fuzzy Systems

**Motivation:**
- Manual design of fuzzy systems is tedious
- GA automates optimization of:
  1. Membership function parameters
  2. Rule base
  3. Number of MFs

**Approaches:**

#### A. Michigan Approach
- Each chromosome = one rule
- Population = rule base
- Rules compete and cooperate

#### B. Pittsburgh Approach
- Each chromosome = entire rule base
- Population = different rule bases
- More common in practice

**Chromosome Encoding for MF Optimization:**

**Example: Triangle MF**
```
MF parameters: [a, b, c] where a < b < c
Chromosome: [a₁,b₁,c₁, a₂,b₂,c₂, ..., aₙ,bₙ,cₙ]
```

For 2 inputs with 3 MFs each: 18 genes

**Fitness Function:**
$$F = w_1 \cdot Accuracy - w_2 \cdot Complexity$$

Where:
- Accuracy: Classification rate or RMSE
- Complexity: Number of rules, parameters

**Optimization Process:**
```
1. Initialize population of fuzzy systems
2. Evaluate each on training data
3. Selection (tournament, roulette)
4. Crossover (blend for real values)
5. Mutation (Gaussian noise)
6. Repeat until convergence
```

**Rule Base Optimization:**

**Encoding:**
```
For 2 inputs with 3 MFs each:
Rule matrix (3×3):
[1, 2, 0]
[3, 1, 2]
[2, 0, 1]

Where each number is output class/MF
0 = no rule (don't care)
```

**GA Operations:**
- **Crossover:** Two-point or uniform
- **Mutation:** Random rule change
- **Fitness:** Classification accuracy + rule count penalty

**Multi-Objective GA:**
- Objective 1: Maximize accuracy
- Objective 2: Minimize rules
- Use NSGA-II (Non-dominated Sorting GA)
- Result: Pareto front of solutions

**Applications:**
- Fuzzy classifier design
- Fuzzy controller tuning
- Rule base simplification

**Example: Iris Classification**
```
Problem: Classify iris flowers (3 classes)
Inputs: 4 features

GA-Optimized Fuzzy System:
- 3 MFs per input (12 MFs total)
- 15 rules (from 81 possible)
- Accuracy: 96% (vs 94% manual design)
- Training time: 50 generations
```

### 2.3 Neuro-Genetic Systems

**Goal:** Use GA to optimize neural network architecture and/or weights

**Optimization Targets:**

#### A. Architecture Search
- Number of hidden layers
- Neurons per layer
- Activation functions
- Connections (skip connections)

**Encoding:**
```
Chromosome: [L, N₁, A₁, N₂, A₂, ..., Nₗ, Aₗ]
L = number of hidden layers
Nᵢ = neurons in layer i
Aᵢ = activation function type (0=ReLU, 1=Tanh, 2=Sigmoid)
```

**Fitness:**
```
F = Accuracy - λ₁·Complexity - λ₂·Training_Time

Complexity = Total parameters / Max_allowed
```

**Example:**
```
Problem: MNIST digit recognition
Search space: 1-3 hidden layers, 50-500 neurons per layer
Population: 50
Generations: 100

Best found:
[2, 256, ReLU, 128, ReLU] → 98.5% accuracy
```

#### B. Weight Optimization

**Direct Encoding:**
- Chromosome = all network weights
- Infeasible for large networks (too many genes)

**Use Case:**
- Small networks (< 100 weights)
- Real-valued GA
- Crossover: Blend, SBX
- Mutation: Gaussian

**Advantages over Backpropagation:**
- No gradient needed
- Can escape local minima
- Suitable for non-differentiable objectives

**Disadvantages:**
- Very slow for large networks
- Many function evaluations

#### C. Hybrid Approach

**GA + Backpropagation:**
```
1. GA finds good initial weights
2. Backpropagation fine-tunes
```

**Benefits:**
- GA provides good starting point (avoid bad local minima)
- BP refines solution efficiently

**Process:**
```
Initialize population of networks
Repeat for G generations:
    For each network:
        Train for E epochs using BP
        Evaluate fitness
    Selection
    Crossover
    Mutation
Return best network
```

**Applications:**
- Neural architecture search (NAS)
- Ensemble learning (evolve diverse networks)
- Reinforcement learning (neuroevolution)

**Example: XOR Problem**
```
Network: 2-2-1 (8 weights + 3 biases = 11 genes)
Chromosome: [w₁, w₂, ..., w₈, b₁, b₂, b₃]

GA:
- Population: 50
- Generations: 200
- Fitness: -MSE
- Result: 100% accuracy

Compared to BP:
- GA: More robust, always converges
- BP: Faster but can get stuck
```

### 2.4 Other Hybrid Combinations

**Fuzzy-ANN:**
- Use ANN to learn fuzzy rules from data
- Fuzzify inputs, ANN processes, defuzzify output

**GA-ANN-Fuzzy:**
- GA selects features
- ANN for learning
- Fuzzy for decision making

**Swarm-Based Hybrids:**
- PSO for ANN training (alternative to BP)
- ACO for feature selection

---

## 3. Recent Trends

### 3.1 Deep Learning

**Evolution:**
```
Perceptron (1958) → MLP (1980s) → Deep Learning (2012+)
```

**Key Breakthroughs:**
- Large datasets (ImageNet)
- GPU computing
- Better architectures (skip connections)
- Improved optimization (Adam, BatchNorm)

#### A. Convolutional Neural Networks (CNN)

**Architecture Components:**

**1. Convolutional Layer:**
```
Operation: Feature_map = Input ⊗ Kernel + Bias
Kernel size: 3×3, 5×5, 7×7
Stride: 1, 2 (downsampling)
Padding: Same (preserve size) or Valid
```

**Parameters:**
```
For layer: C_out filters of size (C_in × K × K)
Parameters = C_out × (C_in × K × K + 1)
```

**2. Pooling Layer:**
- **Max Pooling:** Max value in window
- **Average Pooling:** Mean value
- **Purpose:** Downsampling, translation invariance

**3. Fully Connected Layer:**
- Standard dense layer
- Usually at the end

**Famous Architectures:**

**LeNet-5 (1998):**
```
Input (32×32) → Conv → Pool → Conv → Pool → FC → FC → Output
```

**AlexNet (2012):**
- 5 Conv + 3 FC layers
- ReLU activation
- Dropout regularization
- ImageNet winner: 15.3% error

**VGG-16 (2014):**
- 16 layers
- Small 3×3 filters throughout
- Simple and uniform architecture

**ResNet (2015):**
- **Skip Connections:** x + F(x)
- Solves vanishing gradient
- 50, 101, 152 layer variants
- ImageNet: 3.6% error

**Inception/GoogLeNet:**
- Multiple filter sizes in parallel
- 1×1 convolutions for dimensionality reduction

**Applications:**
- Image classification
- Object detection (YOLO, SSD, Faster R-CNN)
- Semantic segmentation (U-Net, FCN)
- Face recognition

#### B. Recurrent Neural Networks (RNN)

**Concept:**
- Process sequential data (text, time series, audio)
- Maintains hidden state (memory)

**Architecture:**
```
h_t = tanh(W_h · h_(t-1) + W_x · x_t + b)
y_t = W_y · h_t + b_y
```

**Problems:**
- **Vanishing Gradient:** Long sequences, gradient → 0
- **Exploding Gradient:** Gradient → ∞

**Solutions:**
- Gradient clipping
- Better architectures (LSTM, GRU)

**Long Short-Term Memory (LSTM):**

**Architecture:**
```
Forget Gate: f_t = σ(W_f · [h_(t-1), x_t] + b_f)
Input Gate:  i_t = σ(W_i · [h_(t-1), x_t] + b_i)
Cell State:  C̃_t = tanh(W_C · [h_(t-1), x_t] + b_C)
            C_t = f_t * C_(t-1) + i_t * C̃_t
Output Gate: o_t = σ(W_o · [h_(t-1), x_t] + b_o)
            h_t = o_t * tanh(C_t)
```

**Advantages:**
- Captures long-term dependencies
- Handles vanishing gradient

**Gated Recurrent Unit (GRU):**
- Simpler than LSTM (fewer parameters)
- Often performs similarly

**Applications:**
- Machine translation
- Text generation
- Speech recognition
- Video analysis
- Stock prediction

#### C. Transformers

**Motivation:**
- RNNs are sequential (slow to train)
- Transformers use attention (parallel processing)

**Self-Attention Mechanism:**
```
Query (Q) = X · W_Q
Key (K) = X · W_K
Value (V) = X · W_V

Attention(Q, K, V) = softmax(QK^T / √d_k) · V
```

**Multi-Head Attention:**
- Multiple attention mechanisms in parallel
- Captures different relationships

**Transformer Architecture:**
```
Encoder:
Input → Positional Encoding → Multi-Head Attention → Add & Norm → Feed Forward → Add & Norm

Decoder:
Similar with masked attention
```

**BERT (2018):**
- Bidirectional encoder
- Pre-trained on large text corpus
- Fine-tuned for specific tasks
- Revolutionary for NLP

**GPT (Generative Pre-trained Transformer):**
- Autoregressive model
- GPT-3: 175B parameters
- Few-shot learning

**Vision Transformer (ViT):**
- Apply transformers to images
- Divide image into patches
- Treats patches as tokens

**Applications:**
- Natural language processing
- Machine translation
- Question answering
- Image classification (ViT)
- Text generation

#### D. Generative Adversarial Networks (GANs)

**Concept:**
Two networks compete:
1. **Generator:** Creates fake data
2. **Discriminator:** Distinguishes real vs fake

**Architecture:**
```
Generator: z (noise) → G(z) → Fake image
Discriminator: Image → D(image) → Probability(real)
```

**Training:**
```
Discriminator loss:
L_D = -E[log D(x)] - E[log(1 - D(G(z)))]

Generator loss:
L_G = -E[log D(G(z))]
```

**Minimax Game:**
$$\min_G \max_D V(D, G) = E_{x}[\log D(x)] + E_z[\log(1 - D(G(z)))]$$

**Training Process:**
```
Repeat:
    1. Train D: Maximize discrimination
       - Sample real data
       - Generate fake data
       - Update D to better distinguish
    
    2. Train G: Fool D
       - Generate fake data
       - Update G to make D classify as real
```

**Challenges:**
- Mode collapse (G generates limited variety)
- Training instability
- Evaluation metrics

**Variants:**
- **DCGAN:** Deep Convolutional GAN
- **WGAN:** Wasserstein GAN (better training)
- **StyleGAN:** High-quality face generation
- **CycleGAN:** Image-to-image translation

**Applications:**
- Image generation
- Data augmentation
- Style transfer
- Super-resolution
- Text-to-image (DALL-E, Stable Diffusion)

### 3.2 Neural Architecture Search (NAS)

**Goal:** Automatically discover optimal neural network architectures

**Components:**

**1. Search Space:**
Define possible architectures:
- Number of layers: 1-20
- Layer types: Conv, Pool, FC, Skip
- Hyperparameters: filters, kernel size, activation

**2. Search Strategy:**
- **Random Search:** Sample architectures randomly
- **Reinforcement Learning:** RNN controller proposes architectures
- **Evolutionary Algorithms:** GA evolves architectures
- **Gradient-Based:** DARTS (differentiable)

**3. Performance Estimation:**
- **Full Training:** Train each candidate (expensive)
- **Early Stopping:** Train partially
- **Weight Sharing:** Reuse weights
- **Proxy Tasks:** Train on smaller dataset

**NAS with RL:**
```
Controller (RNN) → Proposes architecture
                ↓
    Train child network → Accuracy (Reward)
                ↓
    Update controller with policy gradient
```

**NAS with GA:**
```
Population of architectures
↓
Evaluate (train and test)
↓
Selection (tournament)
↓
Crossover (combine architectures)
↓
Mutation (add/remove layers)
```

**DARTS (Differentiable Architecture Search):**
- Continuous relaxation of search space
- Use gradient descent for search
- Much faster than RL/EA approaches

**Results:**
- NASNet: Matches human-designed on ImageNet
- EfficientNet: State-of-the-art efficiency
- AmoebaNet: Evolutionary approach

**Challenges:**
- Computational cost (thousands of GPU hours)
- Search space design
- Transferability across tasks

**Practical NAS:**
- AutoML tools (Google Cloud AutoML, Auto-Keras)
- Pre-searched architectures
- Transfer learning

### 3.3 Explainable AI (XAI)

**Motivation:**
- Deep learning = "black box"
- Need transparency for:
  - Trust (medical, legal)
  - Debugging
  - Regulatory compliance (GDPR)

**Interpretability vs Explainability:**
- **Interpretability:** How model works internally
- **Explainability:** Why model made specific prediction

**Methods:**

#### A. LIME (Local Interpretable Model-agnostic Explanations)

**Concept:**
- Approximate complex model locally with simple model
- Perturb input, observe changes

**Algorithm:**
```
1. Select instance to explain: x
2. Generate perturbed samples around x
3. Get model predictions for samples
4. Train simple model (linear) on samples weighted by proximity
5. Explain using simple model coefficients
```

**Example: Image Classification**
```
Image → Segment into superpixels
      → Turn superpixels on/off
      → Observe prediction changes
      → Highlight important superpixels
```

**Advantages:**
- Model-agnostic
- Local fidelity
- Human-interpretable

#### B. SHAP (SHapley Additive exPlanations)

**Concept:**
- Based on Shapley values from game theory
- Fair attribution of prediction to features

**Formula:**
$$\phi_i = \sum_{S \subseteq N \setminus \{i\}} \frac{|S|!(|N|-|S|-1)!}{|N|!} [f(S \cup \{i\}) - f(S)]$$

**Properties:**
- **Consistency:** If feature helps more, attribution increases
- **Missingness:** Missing features have zero attribution
- **Additivity:** Sum of attributions = prediction

**Implementations:**
- **KernelSHAP:** General approximation
- **TreeSHAP:** Fast for tree models
- **DeepSHAP:** For neural networks

**Visualization:**
- Feature importance plots
- Summary plots
- Dependence plots

#### C. Attention Mechanisms

**In Transformers:**
- Attention weights show which inputs are important
- Visualize attention maps

**In CNNs:**
- **Grad-CAM:** Gradient-weighted Class Activation Mapping
```
1. Get gradients of output w.r.t. feature maps
2. Weight feature maps by gradients
3. Sum weighted maps → heatmap
4. Overlay on image
```

**Saliency Maps:**
- Gradient of output w.r.t. input
- Shows important pixels

#### D. Rule Extraction from Neural Networks

**Methods:**
- **Decompositional:** Analyze neurons
- **Pedagogical:** Train rule-based model on ANN outputs
- **Eclectic:** Combine both

**Decision Trees from ANNs:**
```
Train ANN → Generate samples → Train decision tree on ANN outputs
Result: Interpretable approximation
```

**Applications:**
- Medical diagnosis (explain predictions)
- Credit scoring (regulatory compliance)
- Autonomous vehicles (safety)
- Fraud detection (investigate alerts)

### 3.4 Transfer Learning

**Concept:**
- Use knowledge from one task/domain for another
- Avoids training from scratch

**Why Transfer Learning?**
- Limited labeled data
- Reduce training time
- Leverage large pre-trained models

**Approaches:**

#### A. Feature Extraction
```
Pre-trained Model (frozen) → New classifier (trainable)
```
- Use ConvNet as feature extractor
- Train only final layers

**Example:**
```
ResNet-50 (ImageNet) → Remove top layer
                     → Add new FC layer for custom task
                     → Train only new layer
```

#### B. Fine-Tuning
```
Pre-trained Model → Unfreeze some layers → Train on new data
```

**Strategy:**
```
1. Freeze all layers
2. Train new top layers (few epochs)
3. Unfreeze top N layers
4. Train with low learning rate
```

**Layer Freezing:**
- Early layers: Generic features (edges, textures)
- Later layers: Task-specific features
- Freeze early, fine-tune later

#### C. Domain Adaptation
- Source and target domains differ
- Minimize domain discrepancy

**Applications:**

**Computer Vision:**
- ImageNet → Custom classification
- Detection models → New object classes

**NLP:**
- BERT → Sentiment analysis
- GPT-3 → Question answering

**Advantages:**
- Much less data needed (100s vs millions)
- Faster training
- Better performance (especially with limited data)

**Tips:**
- Smaller learning rate for fine-tuning
- Data augmentation
- Layer-wise learning rates

### 3.5 Edge AI

**Motivation:**
- Privacy (data stays on device)
- Latency (no cloud round-trip)
- Connectivity (offline operation)
- Bandwidth (reduce data transmission)

**Challenges:**
- Limited compute (mobile/embedded devices)
- Limited memory
- Power constraints

**Model Compression Techniques:**

#### A. Quantization
**Reduce precision of weights/activations**

**Methods:**
- **Post-Training Quantization:** After training
- **Quantization-Aware Training:** During training

**Precision:**
- FP32 (32-bit float) → Standard
- FP16 (16-bit) → 2× smaller, faster
- INT8 (8-bit integer) → 4× smaller, much faster

**Example:**
```
Original model: 100 MB (FP32)
Quantized (INT8): 25 MB
Speedup: 2-4× (hardware dependent)
Accuracy loss: < 1%
```

#### B. Pruning
**Remove unnecessary weights**

**Unstructured Pruning:**
- Remove individual weights (set to zero)
- Sparse networks
- Needs sparse computation support

**Structured Pruning:**
- Remove entire neurons/filters
- Dense networks (compatible with standard hardware)

**Process:**
```
1. Train full network
2. Identify unimportant weights (small magnitude)
3. Prune (set to zero or remove)
4. Fine-tune
5. Repeat iteratively
```

**Results:**
- 50-90% parameters removed
- Minimal accuracy loss

#### C. Knowledge Distillation
**Train small model (student) to mimic large model (teacher)**

**Process:**
```
Teacher (large) → Predictions (soft labels)
                    ↓
Student (small) ← Train to match teacher's outputs
```

**Loss:**
$$L = \alpha L_{hard} + (1-\alpha) L_{soft}$$
- $L_{hard}$: Cross-entropy with true labels
- $L_{soft}$: Match teacher's softmax outputs (with temperature)

**Temperature:**
$$p_i = \frac{e^{z_i/T}}{\sum_j e^{z_j/T}}$$
Higher T → Softer probability distribution → More information

**Advantages:**
- Student can be much smaller
- Often matches teacher performance

#### D. Neural Architecture Search for Efficiency
- Search for models optimized for mobile
- Constraints: Latency, model size, FLOPs
- Example: MobileNet, EfficientNet

**MobileNet:**
- Depthwise separable convolutions
- Width multiplier (scale channels)
- Resolution multiplier

**EfficientNet:**
- Compound scaling (depth, width, resolution)
- NAS for base architecture

**Applications:**
- Smartphones (on-device AI)
- IoT devices
- Autonomous vehicles (real-time)
- Drones

**Frameworks:**
- TensorFlow Lite
- PyTorch Mobile
- ONNX Runtime
- Core ML (Apple)

### 3.6 Swarm Intelligence

#### A. Particle Swarm Optimization (PSO)

**Inspiration:** Bird flocking, fish schooling

**Concept:**
- Population of particles move through search space
- Each particle has position and velocity
- Influenced by personal best and global best

**Algorithm:**
```
Initialize particles with random positions x and velocities v
Repeat:
    For each particle i:
        Evaluate fitness f(x_i)
        Update personal best p_i
    Update global best g
    For each particle i:
        Update velocity: v_i = w·v_i + c₁·r₁·(p_i - x_i) + c₂·r₂·(g - x_i)
        Update position: x_i = x_i + v_i
Until convergence
```

**Parameters:**
- **w:** Inertia weight (balance exploration/exploitation)
- **c₁:** Cognitive coefficient (personal best influence)
- **c₂:** Social coefficient (global best influence)
- **r₁, r₂:** Random numbers [0,1]

**Velocity Update:**
$$v_i^{t+1} = w \cdot v_i^t + c_1 r_1 (p_i - x_i^t) + c_2 r_2 (g - x_i^t)$$

**Position Update:**
$$x_i^{t+1} = x_i^t + v_i^{t+1}$$

**Typical Values:**
- w = 0.7-0.9
- c₁ = c₂ = 2.0
- Population: 20-50 particles

**Advantages:**
- Simple implementation
- Few parameters
- Fast convergence
- Good for continuous optimization

**Applications:**
- Function optimization
- Neural network training
- Feature selection
- Engineering design

**Variants:**
- **Inertia Weight Variants:** Linearly decreasing w
- **Constriction PSO:** Different parameter control
- **Binary PSO:** For discrete problems

#### B. Ant Colony Optimization (ACO)

**Inspiration:** Ant foraging behavior

**Concept:**
- Ants deposit pheromones on paths
- Shorter paths accumulate more pheromone (more frequent traversal)
- Positive feedback leads to optimal path

**Algorithm (TSP example):**
```
Initialize pheromone trails τ
Repeat:
    For each ant k:
        Construct solution (tour):
            While not all cities visited:
                Choose next city based on:
                    P(i→j) ∝ τ_ij^α · η_ij^β
                where η_ij = 1/distance_ij (heuristic)
        Calculate tour length L_k
    Update pheromones:
        τ_ij = (1-ρ)·τ_ij + Σ Δτ_ij^k
        where Δτ_ij^k = Q/L_k if ant k used edge (i,j)
Until convergence
```

**Probability Formula:**
$$P_{ij}^k = \frac{\tau_{ij}^\alpha \cdot \eta_{ij}^\beta}{\sum_{l \in allowed} \tau_{il}^\alpha \cdot \eta_{il}^\beta}$$

**Parameters:**
- **α:** Pheromone importance (typically 1)
- **β:** Heuristic importance (typically 2-5)
- **ρ:** Evaporation rate (0.1-0.5)
- **Q:** Pheromone deposit constant

**Pheromone Update:**
$$\tau_{ij} = (1-\rho) \tau_{ij} + \sum_{k=1}^{m} \Delta \tau_{ij}^k$$

**Advantages:**
- Effective for combinatorial optimization
- Distributed computation
- Positive feedback

**Applications:**
- Traveling Salesman Problem
- Vehicle routing
- Job shop scheduling
- Network routing

**Variants:**
- **Ant System (AS):** Original
- **Ant Colony System (ACS):** Local pheromone update
- **Max-Min Ant System (MMAS):** Pheromone bounds

### 3.7 Quantum Computing

**Quantum Machine Learning:**
- Quantum computers leverage superposition and entanglement
- Potential exponential speedup for certain problems

**Concepts:**
- **Qubit:** Quantum bit (superposition of 0 and 1)
- **Quantum Gates:** Unitary operations
- **Measurement:** Collapses superposition

**Quantum Algorithms for ML:**

**1. Quantum Neural Networks:**
- Parameterized quantum circuits
- Variational quantum eigensolver (VQE)

**2. Quantum Support Vector Machines:**
- Quantum kernel methods
- Potential speedup in high-dimensional spaces

**3. Quantum Optimization:**
- Quantum annealing (D-Wave)
- QAOA (Quantum Approximate Optimization Algorithm)

**Current Status:**
- NISQ era (Noisy Intermediate-Scale Quantum)
- Limited qubits (~50-100)
- High error rates
- Research stage

**Challenges:**
- Decoherence
- Error correction
- Scalability

**Future Potential:**
- Drug discovery
- Optimization problems
- Cryptography

### 3.8 Neuromorphic Computing

**Concept:**
- Hardware mimics biological neural networks
- Spiking neural networks (SNNs)
- Event-driven, asynchronous processing

**Advantages:**
- Ultra-low power consumption
- Real-time processing
- Parallel computation

**Hardware:**
- **Intel Loihi:** Neuromorphic research chip
- **IBM TrueNorth:** 1 million neurons, 256 million synapses
- **BrainScaleS:** European project

**Applications:**
- Edge AI
- Robotics (sensorimotor)
- Pattern recognition

---

## 4. Industry Adoption and Challenges

### 4.1 Industry Adoption

**IT Industry:**
- Chatbots (customer service)
- Recommendation systems (Netflix, Amazon)
- Search engines (Google)

**Healthcare:**
- Diagnostic assistants
- Drug discovery
- Personalized medicine

**Finance:**
- Algorithmic trading
- Risk assessment
- Fraud detection

**Manufacturing:**
- Quality control
- Predictive maintenance
- Process optimization

**Automotive:**
- Autonomous driving
- Driver assistance systems
- Predictive maintenance

**Retail:**
- Demand forecasting
- Dynamic pricing
- Personalized marketing

### 4.2 Challenges

**Technical:**
- Data requirements (quality, quantity)
- Computational resources
- Interpretability
- Robustness (adversarial attacks)

**Ethical:**
- Bias and fairness
- Privacy concerns
- Job displacement
- Accountability

**Regulatory:**
- Data protection (GDPR)
- Algorithm transparency
- Safety standards (autonomous vehicles)

---

## 5. Complete Application Design Example

### Problem: Smart Agriculture - Irrigation System

**Objective:** Optimize irrigation to save water while maintaining crop health

**System Architecture:**

**Inputs:**
1. Soil Moisture (0-100%)
2. Temperature (15-45°C)
3. Humidity (20-90%)
4. Crop Type (categorical)
5. Weather Forecast (sunny/cloudy/rainy)

**Output:**
- Irrigation Amount (liters/hour)
- Irrigation Duration (minutes)

**Hybrid System Design:**

**Stage 1: Fuzzy Logic Controller**
```
Input MFs:
- Soil_Moisture: {Very_Dry, Dry, Moderate, Moist, Wet}
- Temperature: {Low, Medium, High, Very_High}
- Humidity: {Low, Medium, High}

Output MFs:
- Irrigation: {None, Low, Medium, High, Very_High}

Sample Rules:
IF Moisture=Very_Dry AND Temp=High THEN Irrigation=Very_High
IF Moisture=Wet OR Forecast=Rainy THEN Irrigation=None
IF Moisture=Moderate AND Temp=Medium THEN Irrigation=Low
```

**Stage 2: Neural Network (Prediction)**
- Predict soil moisture 24 hours ahead
- Inputs: Current moisture, temp, humidity, time series history
- Architecture: LSTM (2 layers, 50 units each)
- Helps in planning irrigation schedule

**Stage 3: Genetic Algorithm (Optimization)**
- Optimize irrigation schedule for a week
- Objectives:
  1. Minimize water usage
  2. Maintain soil moisture in optimal range
  3. Minimize energy cost (time-of-use pricing)
  
**Chromosome:**
```
[Day1_Amount, Day1_Time, Day2_Amount, Day2_Time, ..., Day7_Amount, Day7_Time]
```

**Fitness Function:**
$$F = -w_1 \cdot Water_{used} - w_2 \cdot Moisture_{deviation} - w_3 \cdot Energy_{cost}$$

**Implementation:**

**Hardware:**
- Soil moisture sensors
- Temperature/humidity sensors
- Weather API
- Microcontroller (Raspberry Pi)
- Irrigation valves

**Software:**
```python
# Pseudocode
while True:
    # Read sensors
    moisture, temp, humidity = read_sensors()
    
    # Get weather forecast
    forecast = get_weather_forecast()
    
    # Fuzzy logic for immediate decision
    irrigation_now = fuzzy_controller(moisture, temp, humidity, forecast)
    
    # ANN prediction for future
    future_moisture = lstm_model.predict(historical_data)
    
    # If end of day, optimize next week schedule
    if is_end_of_day():
        optimal_schedule = genetic_algorithm_optimize(
            current_state, 
            weather_forecast_week,
            crop_requirements
        )
        save_schedule(optimal_schedule)
    
    # Execute irrigation
    if irrigation_now > threshold:
        activate_irrigation(irrigation_now)
    
    sleep(30 minutes)
```

**Results:**
- 40% water savings compared to traditional irrigation
- Improved crop yield (15-20%)
- Reduced labor cost
- Adaptable to weather changes

**Extensions:**
- Multi-crop optimization
- Fertilizer scheduling
- Pest prediction (image-based with CNN)
- Yield prediction

---

## Summary

This chapter covered extensive applications of soft computing across domains:
- **Control Systems:** Fuzzy controllers in appliances, automotive, industrial
- **Pattern Recognition:** Face, OCR, speech recognition with ANNs and CNNs
- **Medical:** Disease diagnosis, image analysis, drug discovery
- **Finance:** Stock prediction, credit scoring, fraud detection
- **Engineering:** Structural optimization, power systems, manufacturing
- **Robotics:** Navigation, control, path planning

**Hybrid Systems:**
- **ANFIS:** 5-layer architecture combining ANN learning with fuzzy interpretability
- **Genetic-Fuzzy:** GA optimizes MF parameters and rule bases
- **Neuro-Genetic:** GA for architecture search and weight optimization

**Recent Trends:**
- **Deep Learning:** CNNs, RNNs, Transformers, GANs
- **NAS:** Automated architecture discovery using RL, EA, or gradients
- **Explainable AI:** LIME, SHAP for transparency
- **Transfer Learning:** Leverage pre-trained models
- **Edge AI:** Model compression (quantization, pruning, distillation)
- **Swarm Intelligence:** PSO and ACO for optimization
- **Quantum and Neuromorphic:** Future computing paradigms

**Key Takeaways:**
- Soft computing techniques are versatile and applicable across domains
- Hybrid systems combine strengths of multiple approaches
- Recent trends focus on scalability, efficiency, and interpretability
- Industry adoption is widespread but challenges remain
- Future involves quantum, neuromorphic, and more explainable systems

---

## Practice Problems

**1. Application Design:**
Design a fuzzy logic controller for a smart thermostat. Define inputs (temperature error, rate of change), outputs (heating/cooling level), membership functions, and 5-10 rules. Justify your design choices.

**2. ANFIS:**
Explain the training process of ANFIS for function approximation f(x, y) = x² + y². Draw the 5-layer architecture, specify the number of nodes per layer (assuming 3 MFs per input), and write the equations for each layer.

**3. Genetic-Fuzzy:**
Design a GA to optimize membership function parameters for the thermostat problem. Define chromosome encoding, fitness function, and genetic operators. How would you balance accuracy and complexity?

**4. Hybrid System:**
Propose a hybrid system for stock price prediction combining LSTM (time series prediction), fuzzy logic (risk assessment), and GA (portfolio optimization). Describe the flow and interaction between components.

**5. Recent Trends:**
Compare and contrast CNN, RNN, and Transformer architectures. For each, specify: key components, parameter count formula, computational complexity, typical applications, and advantages/disadvantages.

**6. Explainability:**
You have a neural network diagnosing pneumonia from chest X-rays with 95% accuracy. A doctor asks why the model classified a specific image as pneumonia. Explain how you would use Grad-CAM to provide visual explanation. Include the mathematical steps.

**7. Transfer Learning:**
You have a pre-trained ResNet-50 on ImageNet (1000 classes) and need to classify 10 types of flowers with only 500 training images. Describe your fine-tuning strategy: which layers to freeze, learning rates, training procedure.

**8. Edge AI:**
A mobile app needs to run face recognition on-device. Your model is 200 MB and too large. Propose a compression strategy using quantization and pruning. Estimate final model size and expected accuracy trade-off.

**9. PSO vs GA:**
Compare PSO and GA for optimizing a 10-dimensional continuous function. Discuss: encoding, operators, convergence behavior, parameter tuning, and when to prefer each.

**10. Complete System:**
Design an end-to-end system for predictive maintenance in manufacturing:
- Data collection (sensors)
- Feature engineering
- ANN for failure prediction
- Fuzzy logic for maintenance scheduling
- GA for resource allocation
Include architecture diagrams and justifications.
