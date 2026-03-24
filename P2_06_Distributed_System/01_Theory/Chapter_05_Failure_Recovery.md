# Chapter 05: Failure Recovery in Distributed Systems

## 1. Introduction

Failures are the **norm**, not the exception, in distributed systems. Networks lose packets, disks corrupt data, processes crash, and entire data centers go offline. Designing for failure recovery is essential.

---

## 2. Types of Failures

| Failure Type | Description | Severity |
|:-------------|:-----------|:---------|
| **Crash failure** | Process stops and does not recover | Moderate |
| **Omission failure** | Process fails to send or receive messages | Moderate |
| **Timing failure** | Response outside acceptable time bounds | Mild |
| **Byzantine failure** | Process behaves arbitrarily (wrong results, lies) | Severe |
| **Network partition** | Network splits into disconnected groups | Severe |

### Failure Hierarchy

```
Byzantine (arbitrary behavior)
    ↑ (includes all below)
Timing failures (too slow/fast)
    ↑
Omission failures (lost messages)
    ↑
Crash failures (stop and don't restart)
    ↑
Fail-stop (crash + detectable)
```

---

## 3. Failure Detection

### 3.1 Heartbeat-Based Detection

```
Node A ──heartbeat──→ Node B
       ──heartbeat──→
       ──heartbeat──→
       ── (silence) ──→   B suspects A has failed after timeout T
```

| Parameter | Effect of Increase | Effect of Decrease |
|:----------|:------------------|:------------------|
| Timeout T | Fewer false positives | Faster detection |
| Heartbeat interval | Less network overhead | Slower detection |

### 3.2 Failure Detector Properties

| Property | Description |
|:---------|:-----------|
| **Completeness** | Every crashed process is eventually suspected by every correct process |
| **Accuracy** | No correct process is ever suspected |

> In asynchronous systems, **strong completeness + strong accuracy** is impossible (FLP). Practical systems relax accuracy (allow temporary false suspicions).

### 3.3 Gossip-Based Detection (SWIM Protocol)

Instead of all-to-all heartbeats, use **randomized probing**:

1. Each period, node A picks a random node B and sends PING
2. If no ACK within timeout, A asks k other nodes to probe B (indirect PING)
3. If still no response, B is declared suspected/failed

```
A ──PING──→ B (no reply)
A ──PING-REQ──→ C ──PING──→ B (no reply)
A ──PING-REQ──→ D ──PING──→ B (no reply)
→ B declared FAILED
```

| Feature | All-to-All Heartbeat | SWIM |
|:--------|:-------------------:|:----:|
| Messages per period | O(N²) | O(N) |
| Detection time | T | O(log N × T) |
| Scalability | Poor | Excellent |

---

## 4. Recovery Techniques

### 4.1 Backward Recovery (Rollback)

Restore the system to a **previous correct state** using checkpoints. Redo work from that point.

```
Timeline:
  ──●──────●──────●──────✗ (failure)
   CP1    CP2    CP3
                   ↑
              Roll back to CP3, redo from here
```

### 4.2 Forward Recovery

Transform the **current (possibly incorrect) state** into a new correct state using error correction and compensating actions.

| Strategy | Backward Recovery | Forward Recovery |
|:---------|:----------------:|:----------------:|
| Mechanism | Rollback to checkpoint | Fix current state |
| State saved? | Yes (checkpoints) | Not necessarily |
| Work lost? | Yes (since last checkpoint) | No |
| Complexity | Simpler | Problem-specific |
| Example | Database rollback | Error-correcting codes |

---

## 5. Checkpointing

### 5.1 Types of Checkpoints

| Type | Description | Coordination |
|:-----|:-----------|:-------------|
| **Uncoordinated** | Each process checkpoints independently | None (simple) |
| **Coordinated** | All processes checkpoint simultaneously | Required (consistent) |
| **Communication-induced** | Checkpoint triggered by message patterns | Partial |

### 5.2 The Domino Effect

With **uncoordinated** checkpointing, rolling back one process may force others to roll back, cascading potentially to the initial state.

```
Process P1:  ──●────────●──────────●──✗
              CP1       CP2       CP3
Process P2:  ───●──────────●──✗
               CP1        CP2
                   ↑msg      ↑msg
                   
If P2 rolls back to CP2, but a message sent after P1's CP2 was received
before P2's CP2, then P1 must also roll back to before that message...
potentially cascading back to CP1 → DOMINO EFFECT
```

### 5.3 Consistent Global Snapshot (Chandy-Lamport Algorithm)

Captures a **consistent cut** across all processes — no message appears received without being sent in the snapshot.

**Algorithm:**
1. Initiator saves its own state and sends **MARKER** on all outgoing channels
2. On receiving MARKER for the first time: save own state; record incoming channel state (messages received between own state save and marker receipt); send MARKER on all outgoing channels
3. Complete when all processes have saved state and all channel states recorded

```
P1: ──[save state]──MARKER──→────────────────────
                                  
P2: ──────────────[recv MARKER, save state]──MARKER──→
                  ↑ record channel P1→P2 state
                                  
P3: ──────────────────────[recv MARKER, save state]
                          ↑ record channel P2→P3 state
```

---

## 6. Message Logging

Combines checkpointing with logging of messages to reduce rollback distance.

### 6.1 Types

| Type | When Messages Logged | Guarantee |
|:-----|:--------------------|:----------|
| **Pessimistic** | Before delivery | No orphan messages; simple recovery |
| **Optimistic** | After delivery (async) | Better performance; complex recovery |
| **Causal** | Log sufficient to maintain causal dependencies | Balance of both |

### 6.2 Comparison

| Feature | Pessimistic | Optimistic | Causal |
|:--------|:----------:|:----------:|:------:|
| Logging overhead | High | Low | Medium |
| Recovery complexity | Simple | Complex | Medium |
| Rollback cascading | Never | Possible | Never |
| Output commit delay | Yes | No | Minimal |

---

## 7. Replication for Fault Tolerance

### 7.1 Active vs Passive Replication

```
Active Replication:              Passive (Primary-Backup):
 Client                          Client
   │                                │
   ├──→ Replica 1 (process)        └──→ Primary (process)
   ├──→ Replica 2 (process)                │
   └──→ Replica 3 (process)                ├──→ Backup 1 (state transfer)
                                           └──→ Backup 2 (state transfer)
All replicas process                Primary processes; backups
independently; majority vote       receive state updates
```

| Feature | Active Replication | Passive Replication |
|:--------|:-----------------:|:-------------------:|
| Processing | All replicas process request | Only primary processes |
| Determinism required | Yes (same input → same output) | No |
| Failover speed | Immediate (other replicas ready) | Requires promotion |
| Resource usage | High (N× processing) | Low (1× processing) |
| Consistency | Strong (voting) | Strong (if sync replication) |

### 7.2 Quorum-Based Voting

For N replicas with read quorum R and write quorum W:

- **R + W > N** guarantees overlap (reader sees latest write)
- **W + W > N** prevents concurrent conflicting writes

---

## 8. Fault Tolerance Summary

| Technique | Protects Against | Overhead |
|:----------|:----------------|:---------|
| Checkpointing | Process crashes | Storage for state |
| Message logging | Process + message loss | Logging I/O |
| Replication | Node failure, partition | N× resources |
| Failure detection | Silent failures | Network traffic |
| Consensus protocols | Coordination failures | Message rounds |
