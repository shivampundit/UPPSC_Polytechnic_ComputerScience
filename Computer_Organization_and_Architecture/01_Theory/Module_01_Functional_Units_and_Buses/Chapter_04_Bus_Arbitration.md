# Chapter 04: Bus Arbitration

## 1. Chapter Objective
To explain how the system decides which device gets to use the bus when multiple devices (masters) want it simultaneously.

## 2. Syllabus Coverage
*   **Topic:** Bus arbitration.
*   **Module:** 01 (Functional Units and Buses).

## 3. Conceptual Introduction
In a shared bus system, only one device can transmit at a time. If the CPU and a DMA controller both want to use the bus at the exact same moment, chaos would ensue (data collision).
*   **Bus Master:** A device capable of initiating a transfer (e.g., CPU, DMA).
*   **Bus Slave:** A device that just responds (e.g., Memory).
*   **Arbitration:** The decision-making process to grant the "Master" title to one device [web:36].

## 4. Core Theory Explanation
There are two main approaches to arbitration:

### A. Centralized Arbitration
A single hardware circuit (Bus Arbiter) determines priority.

#### 1. Daisy Chaining (Serial)
*   **Method:** A "Bus Grant" line snakes through all devices in series.
*   **Priority:** Determined by physical proximity to the Arbiter. Device 1 gets first dibs; if it doesn't need it, it passes the signal to Device 2.
*   **Pros:** Simple, few wires.
*   **Cons:** If Device 1 fails, the whole chain breaks. Device 1 has fixed highest priority (fairness issue) [web:23][web:28].

#### 2. Polling
*   **Method:** The Arbiter "asks" each device sequentially ("Do you need the bus?"). It sends a count/address on poll lines.
*   **Priority:** Flexible (software configurable).
*   **Pros:** No failure propagation (if dev 2 dies, dev 3 still works).
*   **Cons:** Slower (polling takes time), more control lines required [web:22].

#### 3. Independent Request
*   **Method:** Every device has its own dedicated "Bus Request" and "Bus Grant" line connected to the Arbiter.
*   **Priority:** The Arbiter decides instantly based on complex algorithms.
*   **Pros:** Fastest response.
*   **Cons:** Most expensive (lots of wires) [web:22][web:36].

### B. Distributed Arbitration
*   No central arbiter. All devices participate in a selection phase (often using collision detection or self-selection logic) to decide the winner [web:36].

## 5. Definitions & Key Terminology
| Term | Definition |
| :--- | :--- |
| **Bus Master** | The active unit that initiates bus transfers. |
| **Arbiter** | The hardware unit that resolves bus contention. |
| **Bus Grant (BG)** | The signal telling a device "You can use the bus now." |
| **Starvation** | When a low-priority device never gets the bus because high-priority devices keep hogging it. |

## 6. Visual Learning

**TABLE: Arbitration Methods Comparison**
| Feature | Daisy Chaining | Polling | Independent Request |
| :--- | :--- | :--- | :--- |
| **Speed** | Slow (Serial propagation) | Medium (Polling delay) | Fast (Parallel check) |
| **Wiring Cost** | Low (Shared line) | Medium (Address lines) | High (2 lines per device) |
| **Reliability** | Low (Chain sensitive) | High | High |
| **Priority** | Fixed (Hardwired) | Flexible (Prog. logic) | Flexible (Prog. logic) |

**FLOWCHART: Daisy Chain Arbitration**
Device Requests Bus → Arbiter sends Grant → Dev 1 checks? (No) → Dev 2 checks? (Yes) → Dev 2 blocks Grant & becomes Master

## 7. Working / Operation (Daisy Chain Example)
1.  Device 3 raises `Bus Request`.
2.  Arbiter sees the request and asserts `Bus Grant`.
3.  Signal reaches Device 1. Device 1 doesn't need bus, passes it.
4.  Signal reaches Device 2. Device 2 doesn't need bus, passes it.
5.  Signal reaches Device 3. Device 3 intercepts the signal, stops propagation, and starts transmitting.

## 8. Examples
*   **Daisy Chain:** Old SCSI device chains.
*   **Independent Request:** PCI Bus arbitration in desktops (usually).

## 9. Lecturer Notes
*   **Analogy:**
    *   **Daisy Chain:** Passing a "talking stick" around a circle. If you don't want to talk, pass it.
    *   **Polling:** Teacher asking "Student A, do you have a question? Student B? Student C?"
    *   **Independent:** Students raising hands; Teacher picks one immediately.

## 10. Exam-Oriented Highlights
*   **Q:** Which method is fastest? **A:** Independent Request.
*   **Q:** Which method uses the fewest lines? **A:** Daisy Chaining.
*   **Q:** Main disadvantage of Daisy Chaining? **A:** Propagation delay and reliability (if one link breaks, downstream devices are cut off) [web:22].

## 11. Summary
Bus Arbitration prevents data collisions. **Daisy Chaining** is cheap but fragile and unfair. **Polling** is flexible but slow. **Independent Request** is fast but expensive. The choice depends on the system's cost/performance constraints.
