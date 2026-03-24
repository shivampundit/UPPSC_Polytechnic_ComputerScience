# Chapter 5: Knowledge Representation and Reasoning

## Why Knowledge Representation?

AI systems need to store facts about the world and reason over them to draw conclusions, make decisions, and answer queries.

### Requirements

| Requirement | Description |
|---|---|
| **Representational adequacy** | Ability to represent all required knowledge |
| **Inferential adequacy** | Ability to derive new knowledge from stored knowledge |
| **Inferential efficiency** | Ability to do so efficiently |
| **Acquisitional efficiency** | Ease of adding new knowledge |

---

## Propositional Logic

### Syntax

| Symbol | Meaning | Example |
|---|---|---|
| $P, Q, R$ | Propositional variables | "It is raining" |
| $\neg$ | NOT | $\neg P$ |
| $\wedge$ | AND | $P \wedge Q$ |
| $\vee$ | OR | $P \vee Q$ |
| $\Rightarrow$ | Implication | $P \Rightarrow Q$ |
| $\Leftrightarrow$ | Biconditional | $P \Leftrightarrow Q$ |

### Truth Table for Implication

| $P$ | $Q$ | $P \Rightarrow Q$ |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | T |
| F | F | T |

### Equivalences

| Name | Equivalence |
|---|---|
| De Morgan's | $\neg(P \wedge Q) \equiv \neg P \vee \neg Q$ |
| De Morgan's | $\neg(P \vee Q) \equiv \neg P \wedge \neg Q$ |
| Implication | $P \Rightarrow Q \equiv \neg P \vee Q$ |
| Contrapositive | $P \Rightarrow Q \equiv \neg Q \Rightarrow \neg P$ |
| Double negation | $\neg \neg P \equiv P$ |
| Distribution | $P \wedge (Q \vee R) \equiv (P \wedge Q) \vee (P \wedge R)$ |

### Inference Rules

| Rule | Schema |
|---|---|
| **Modus Ponens** | $P, \quad P \Rightarrow Q \quad \vdash \quad Q$ |
| **Modus Tollens** | $\neg Q, \quad P \Rightarrow Q \quad \vdash \quad \neg P$ |
| **Resolution** | $P \vee Q, \quad \neg P \vee R \quad \vdash \quad Q \vee R$ |
| **And-Elimination** | $P \wedge Q \quad \vdash \quad P$ |

### Limitations of Propositional Logic

- Cannot represent objects, properties, or relations
- Cannot express "for all" or "there exists"
- Requires separate proposition for each ground fact

---

## First-Order Logic (FOL)

Extends propositional logic with objects, predicates, functions, and quantifiers.

### Syntax Elements

| Element | Description | Example |
|---|---|---|
| **Constants** | Specific objects | `John`, `2`, `CSE101` |
| **Variables** | Range over objects | `x`, `y` |
| **Predicates** | Relations/properties | `Student(x)`, `Teaches(x, y)` |
| **Functions** | Mappings to objects | `father(x)`, `plus(x, y)` |
| **Connectives** | $\neg, \wedge, \vee, \Rightarrow, \Leftrightarrow$ | Same as propositional |
| **Quantifiers** | $\forall$ (universal), $\exists$ (existential) | $\forall x \; Student(x) \Rightarrow Smart(x)$ |

### Quantifier Semantics

| Statement | FOL | Meaning |
|---|---|---|
| All students are smart | $\forall x \; Student(x) \Rightarrow Smart(x)$ | For every x, if x is a student then x is smart |
| Some student likes math | $\exists x \; Student(x) \wedge Likes(x, Math)$ | There exists an x such that x is a student and x likes math |
| Everyone has a parent | $\forall x \; \exists y \; Parent(y, x)$ | For every x there is some y who is parent of x |

### Quantifier Equivalences

| Equivalence |
|---|
| $\neg \forall x \; P(x) \equiv \exists x \; \neg P(x)$ |
| $\neg \exists x \; P(x) \equiv \forall x \; \neg P(x)$ |
| $\forall x \; P(x) \wedge Q(x) \equiv \forall x \; P(x) \wedge \forall x \; Q(x)$ |
| $\exists x \; P(x) \vee Q(x) \equiv \exists x \; P(x) \vee \exists x \; Q(x)$ |

### Unification

Finding a substitution $\theta$ that makes two expressions identical:

| Expression 1 | Expression 2 | Unifier $\theta$ |
|---|---|---|
| `Knows(John, x)` | `Knows(John, Jane)` | `{x/Jane}` |
| `Knows(John, x)` | `Knows(y, Jane)` | `{x/Jane, y/John}` |
| `Knows(John, x)` | `Knows(x, Jane)` | Fail (x cannot be both John and Jane) |

### Resolution in FOL

1. Convert to **Clausal Normal Form** (CNF): Eliminate implications → Move NOT inward → Standardize variables → Skolemize (remove ∃) → Drop universal quantifiers → Distribute ∨ over ∧
2. Apply resolution rule to complementary literals
3. Derive empty clause to prove by refutation

---

## Other Knowledge Representation Schemes

### Semantic Networks

Graph-based: nodes = concepts, edges = relationships.

```
      ┌─────────┐  is-a   ┌──────────┐  is-a   ┌────────┐
      │  Tweety  │────────→│   Bird   │────────→│ Animal │
      └─────────┘         └──────────┘         └────────┘
           │                    │                    │
        color              has-part              has-part
           ↓                    ↓                    ↓
       ┌───────┐          ┌─────────┐          ┌──────┐
       │Yellow │          │  Wings  │          │ Skin │
       └───────┘          └─────────┘          └──────┘
```

**Inheritance**: Tweety inherits "has Wings" from Bird and "has Skin" from Animal.

### Frames

Structured representation inspired by Minsky (1975). A frame = collection of slots (attributes) with values and defaults.

```
Frame: Bird
  is-a: Animal
  has-part: Wings (default)
  can: Fly (default)
  coverage: Feathers

Frame: Penguin
  is-a: Bird
  can: Swim
  can: Fly → NO (override default)
  habitat: Antarctic
```

### Production Rules (Rule-Based Systems)

```
IF <condition> THEN <action>

Example:
  IF temperature > 100 AND pressure > 50 THEN alarm = ON
  IF patient has fever AND patient has spots THEN diagnose = measles
```

| Component | Role |
|---|---|
| **Working memory** | Current facts |
| **Rule base** | Set of IF-THEN rules |
| **Inference engine** | Matches rules to facts, resolves conflicts, fires rules |

**Conflict resolution:** Specificity, recency, priority, refractoriness (don't fire same rule on same data twice).

### Comparison of KR Schemes

| Scheme | Strengths | Weaknesses |
|---|---|---|
| Propositional logic | Simple, decidable | Cannot represent objects or quantify |
| First-order logic | Expressive, formal semantics | Semi-decidable, can be slow |
| Semantic networks | Intuitive visualization, inheritance | No standard semantics, limited inference |
| Frames | Structured, defaults, inheritance | No formal theory, frame problem |
| Production rules | Modular, easy to add rules | Hard to verify, no learning |
| Bayesian networks | Handle uncertainty, principled | Need probability data, scalability |

---

## Reasoning Under Uncertainty

### Probabilistic Reasoning

When knowledge is uncertain, use probability theory.

**Bayes' Theorem:**

$$P(H|E) = \frac{P(E|H) \cdot P(H)}{P(E)}$$

| Term | Meaning |
|---|---|
| $P(H)$ | Prior probability of hypothesis |
| $P(E \mid H)$ | Likelihood of evidence given hypothesis |
| $P(H \mid E)$ | Posterior probability (what we want) |
| $P(E)$ | Evidence probability (normalizing constant) |

### Bayesian Networks

Directed acyclic graph where:
- Nodes = random variables
- Edges = direct probabilistic dependencies
- Each node has a conditional probability table (CPT)

```
  Burglary   Earthquake
      \        /
       ↓      ↓
       Alarm
      /     \
     ↓       ↓
  JohnCalls  MaryCalls
```

Key property: A node is conditionally independent of its non-descendants given its parents.

### Fuzzy Logic

Handles degrees of truth (values between 0 and 1) rather than binary true/false.

| Concept | Description | Example |
|---|---|---|
| **Fuzzy set** | Membership function $\mu(x) \in [0, 1]$ | "tall": $\mu(180cm) = 0.8$ |
| **Fuzzy AND** | $\min(\mu_A, \mu_B)$ | |
| **Fuzzy OR** | $\max(\mu_A, \mu_B)$ | |
| **Fuzzy NOT** | $1 - \mu_A$ | |
| **Defuzzification** | Convert fuzzy output to crisp value | Centroid method |
