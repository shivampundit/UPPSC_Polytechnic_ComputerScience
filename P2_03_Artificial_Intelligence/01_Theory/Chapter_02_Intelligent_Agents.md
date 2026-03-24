# Chapter 2: Intelligent Agents

## Agent Definition

An **agent** is anything that perceives its environment through **sensors** and acts upon it through **actuators**.

```
  ┌───────────────────────────────────┐
  │            AGENT                  │
  │                                   │
  │  Sensors ──→ [Agent Function] ──→ Actuators
  │              (maps percept        │
  │               sequences to        │
  │               actions)            │
  └───────────────────────────────────┘
          ↑                     │
     Percepts               Actions
          │                     ↓
  ┌───────────────────────────────────┐
  │          ENVIRONMENT              │
  └───────────────────────────────────┘
```

| Concept | Definition |
|---|---|
| **Percept** | Agent's input at a given instant |
| **Percept sequence** | Complete history of all percepts received |
| **Agent function** | Maps percept sequence → action (abstract) |
| **Agent program** | Concrete implementation of agent function |

---

## Rationality

A **rational agent** selects the action expected to maximize its **performance measure**, given its percept sequence and built-in knowledge.

### PEAS Description

For designing agents, specify: **P**erformance, **E**nvironment, **A**ctuators, **S**ensors.

| Agent | Performance | Environment | Actuators | Sensors |
|---|---|---|---|---|
| **Self-driving car** | Safety, time, comfort, law compliance | Roads, traffic, pedestrians, weather | Steering, brakes, throttle, signals | Cameras, LIDAR, GPS, speedometer |
| **Medical diagnosis** | Correct diagnosis, cost | Patient, hospital, tests | Display, prescriptions | Keyboard input, test results |
| **Vacuum cleaner** | Cleanliness, efficiency, battery | Room, floor, dirt | Suction, wheels | Dirt sensor, position sensor |
| **Chess agent** | Win rate | Chessboard, opponent, clock | Move piece | Board state |

---

## Environment Types (Task Environment Properties)

| Property | Options | Description |
|---|---|---|
| **Observable** | Fully / Partially | Full: agent sees entire state. Partial: limited/noisy sensors |
| **Agents** | Single / Multi | Multi-agent: competitive or cooperative |
| **Deterministic** | Deterministic / Stochastic | Next state fully determined by current state + action? |
| **Episodic** | Episodic / Sequential | Episodic: each episode independent. Sequential: current action affects future |
| **Static** | Static / Dynamic | Static: environment unchanged while agent deliberates |
| **Discrete** | Discrete / Continuous | Finite vs. infinite number of states/actions/percepts |
| **Known** | Known / Unknown | Agent knows the rules/physics of the environment? |

### Classification Examples

| Environment | Observable | Agents | Deterministic | Episodic | Static | Discrete |
|---|---|---|---|---|---|---|
| Chess | Fully | Multi | Deterministic | Sequential | Semi-static | Discrete |
| Poker | Partially | Multi | Stochastic | Sequential | Static | Discrete |
| Self-driving car | Partially | Multi | Stochastic | Sequential | Dynamic | Continuous |
| Image classification | Fully | Single | Deterministic | Episodic | Static | Discrete |

---

## Agent Structures

### 1. Simple Reflex Agent

Acts only on current percept using **condition-action rules**.

```
function SIMPLE-REFLEX-AGENT(percept):
    state = INTERPRET-INPUT(percept)
    rule = RULE-MATCH(state, rules)
    action = rule.ACTION
    return action
```

| Pros | Cons |
|---|---|
| Simple, fast | No memory — fails in partially observable environments |

### 2. Model-Based Reflex Agent

Maintains an **internal state** (model of the world) updated using percepts and knowledge of how the world evolves.

```
function MODEL-BASED-AGENT(percept):
    state = UPDATE-STATE(state, action, percept, model)
    rule = RULE-MATCH(state, rules)
    action = rule.ACTION
    return action
```

### 3. Goal-Based Agent

Has explicit **goals**. Considers future consequences of actions (uses search and planning).

```
Agent considers: "Will action A bring me closer to goal G?"
Uses: search, planning algorithms
```

### 4. Utility-Based Agent

Has a **utility function** that maps states to real numbers (degree of happiness). Selects actions that maximize expected utility.

```
When multiple action sequences reach the goal:
  → Choose the one with highest expected utility
  → Handles trade-offs (speed vs. safety)
```

### 5. Learning Agent

Has four conceptual components:

```
┌─────────────────────────────────────────────┐
│              LEARNING AGENT                  │
│                                              │
│  ┌──────────┐    ┌──────────────────┐       │
│  │ Critic   │───→│ Learning Element │       │
│  │(feedback)│    │(improves agent)  │       │
│  └──────────┘    └────────┬─────────┘       │
│                           │                  │
│                    ┌──────↓─────────┐       │
│  ┌──────────┐     │ Performance    │       │
│  │ Problem  │←────│ Element        │       │
│  │ Generator│     │(selects actions)│       │
│  └──────────┘     └────────────────┘       │
│                                              │
│  Problem Generator: suggests exploratory     │
│  actions to learn new things                 │
└─────────────────────────────────────────────┘
```

### Agent Type Comparison

| Agent Type | State | Decision | Deals With |
|---|---|---|---|
| Simple reflex | None | Condition-action rules | Fully observable, deterministic |
| Model-based reflex | Internal model | Rules + model | Partially observable |
| Goal-based | Model + goals | Search / planning | Complex tasks requiring planning |
| Utility-based | Model + utility function | Maximize expected utility | Trade-offs, uncertainty |
| Learning | All of above + learning | Improves over time | Unknown environments |

---

## Agent Environment Interaction Cycle

```
repeat:
    1. Perceive environment → percept
    2. Update internal state (if model-based)
    3. Select action using agent function
    4. Execute action via actuators
    5. Environment transitions to new state
```

---

## Representation Types

| Representation | Description | Example |
|---|---|---|
| **Atomic** | State is a black box, no internal structure | State-space search nodes |
| **Factored** | State = set of attribute-value pairs | Bayesian networks, CSPs |
| **Structured** | State = objects with attributes and relationships | First-order logic, knowledge graphs |
