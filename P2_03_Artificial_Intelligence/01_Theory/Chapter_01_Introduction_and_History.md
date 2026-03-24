# Chapter 1: Introduction, Foundations, and History of AI

## What is Artificial Intelligence?

AI is the branch of computer science concerned with building systems that perform tasks normally requiring human intelligence — reasoning, learning, perception, language understanding, and problem solving.

### Definitions Matrix

| Perspective | Human-Like | Rational |
|---|---|---|
| **Thinking** | "Machines that think like people" (Cognitive modelling) | "Machines that think rationally" (Laws of thought) |
| **Acting** | "Machines that act like people" (Turing Test) | "Machines that act rationally" (Rational agent) — **modern standard** |

---

## Foundations of AI

| Discipline | Contribution to AI |
|---|---|
| **Philosophy** | Logic, reasoning, mind-body problem, knowledge representation |
| **Mathematics** | Formal logic, probability, optimization, computability (Turing), NP-completeness |
| **Economics** | Decision theory, game theory, utility, rational agents |
| **Neuroscience** | Neural architecture, brain function mapping |
| **Psychology** | Cognitive science, behaviorism, perception models |
| **Computer Engineering** | Hardware to execute AI algorithms at scale |
| **Control Theory** | Feedback systems, stability, PID controllers |
| **Linguistics** | Formal grammars, NLP, syntax and semantics |
| **Statistics** | Bayesian inference, hypothesis testing, data analysis |

---

## History and Timeline

| Era | Period | Key Events |
|---|---|---|
| **Gestation** | 1943–1955 | McCulloch-Pitts neuron (1943), Turing Test proposal (1950), Shannon's chess program |
| **Birth** | 1956 | Dartmouth Conference — term "Artificial Intelligence" coined by McCarthy |
| **Early enthusiasm** | 1956–1969 | GPS (Newell & Simon), LISP (McCarthy 1958), Perceptron (Rosenblatt 1957), ELIZA (Weizenbaum 1966) |
| **First AI Winter** | 1969–1979 | Minsky & Papert's *Perceptrons* (1969) — XOR limitation; combinatorial explosion; reduced funding |
| **Expert Systems** | 1980–1987 | MYCIN, DENDRAL, R1/XCON; rule-based knowledge systems; Fifth Generation Project (Japan) |
| **Second AI Winter** | 1987–1993 | Expert system maintenance costs; Lisp machine market collapse |
| **Statistical AI** | 1993–2010 | Machine learning resurgence, HMMs for speech, probabilistic methods, SVM, data-driven approaches |
| **Deep Learning** | 2010–present | AlexNet (2012), AlphaGo (2016), GPT/Transformer models, reinforcement learning breakthroughs |

---

## AI Categories

### By Capability

| Type | Description | Status |
|---|---|---|
| **Narrow AI (Weak AI)** | Excels at one specific task | Current reality (chess, image recognition, translation) |
| **General AI (Strong AI)** | Human-level intelligence across all domains | Theoretical / research goal |
| **Super AI** | Surpasses human intelligence in all areas | Hypothetical |

### By Approach

```
AI Approaches
├── Symbolic AI (GOFAI)
│   ├── Logic-based
│   ├── Rule-based (Expert Systems)
│   └── Search-based
├── Statistical / Probabilistic
│   ├── Bayesian Networks
│   ├── Hidden Markov Models
│   └── Maximum Entropy
├── Connectionist (Neural Networks)
│   ├── Shallow networks
│   └── Deep learning (CNN, RNN, Transformers)
└── Evolutionary / Bio-inspired
    ├── Genetic Algorithms
    ├── Swarm Intelligence
    └── Artificial Life
```

---

## Applications of AI

| Domain | Applications | Techniques |
|---|---|---|
| **Healthcare** | Disease diagnosis, drug discovery, medical imaging | CNN, NLP, Expert systems |
| **Finance** | Fraud detection, algorithmic trading, credit scoring | ML classification, anomaly detection |
| **Transportation** | Autonomous vehicles, route optimization | Computer vision, reinforcement learning |
| **NLP** | Machine translation, chatbots, sentiment analysis | Transformers, RNN, attention mechanisms |
| **Gaming** | Game playing agents, procedural content | MCTS, minimax, RL |
| **Robotics** | Industrial automation, surgical robots | Sensor fusion, path planning, control |
| **Computer Vision** | Face recognition, object detection, OCR | CNN, YOLO, image segmentation |
| **Education** | Adaptive learning, automated grading | Recommendation systems, NLP |
| **Cybersecurity** | Intrusion detection, malware analysis | Anomaly detection, pattern matching |

---

## The Turing Test

Proposed by Alan Turing (1950) — the "Imitation Game":

```
  Interrogator (C) communicates via text with:
    - Human (B)
    - Machine (A)
  
  If C cannot reliably distinguish A from B,
  then A passes the Turing Test.
```

### Capabilities Required

| Capability | Why Needed |
|---|---|
| Natural language processing | To communicate in a human language |
| Knowledge representation | To store and recall information |
| Automated reasoning | To answer questions and draw conclusions |
| Machine learning | To adapt to new situations and detect patterns |

**Total Turing Test** additionally requires:
- **Computer vision** — to perceive objects
- **Robotics** — to manipulate objects and move

---

## Chinese Room Argument (Searle, 1980)

Challenges strong AI: a person in a room following rules to manipulate Chinese symbols can produce correct responses without understanding Chinese. Therefore, symbol manipulation (computation) alone does not constitute understanding or consciousness.

| Position | Claim |
|---|---|
| **Strong AI** | A correctly programmed computer literally has a mind and understands |
| **Weak AI** | A computer can simulate intelligence but does not truly understand |
| **Searle's conclusion** | Programs are syntactic; minds have semantics — syntax alone is insufficient for semantics |
