
# Chapter 02: Intelligent Agents

## What is an Intelligent Agent?
An intelligent agent is an autonomous system that perceives its environment through sensors, processes information, and acts upon the environment using actuators to achieve specific objectives. Agents can be physical (robots, drones) or virtual (software bots, recommendation engines). They are the building blocks of AI systems, capable of making decisions, adapting to changes, and learning from experience.

### Key Properties of Intelligent Agents
- **Autonomy:** Operate without direct human intervention.
- **Reactivity:** Respond to changes in the environment in real time.
- **Pro-activeness:** Take initiative to achieve goals, not just react.
- **Social Ability:** Interact and communicate with other agents or humans.

## Structure of Intelligent Agents
The architecture of an intelligent agent typically includes:
- **Sensors:** Devices or modules that gather data from the environment (e.g., cameras, microphones, temperature sensors, web APIs).
- **Percept Sequence:** The complete history of everything the agent has perceived.
- **Agent Function:** A mathematical mapping from percept sequences to actions. It defines what action the agent should take for any given percept sequence.
- **Agent Program:** The implementation (software or hardware) that realizes the agent function, often using algorithms, data structures, and models.
- **Actuators:** Components that perform actions in the environment (e.g., motors, displays, speakers, API calls).

### Example: Self-Driving Car as an Agent
- **Sensors:** Cameras, LIDAR, GPS, accelerometers
- **Agent Program:** Processes sensor data, plans routes, avoids obstacles
- **Actuators:** Steering, throttle, brakes, signals

## Types of Agents
1. **Simple Reflex Agents:**
	 - Act only on the current percept, ignoring history. Use condition-action rules (if-then statements).
	 - Example: Thermostat turns on heater if temperature < set point.
2. **Model-Based Reflex Agents:**
	 - Maintain an internal state (model) to keep track of aspects of the world not immediately observable.
	 - Example: Robot vacuum remembers locations of obstacles to avoid them in future.
3. **Goal-Based Agents:**
	 - Use goal information to choose among possible actions. Require search and planning to achieve goals.
	 - Example: Chess-playing program plans moves to checkmate the opponent.
4. **Utility-Based Agents:**
	 - Use a utility function to evaluate the desirability of different states, choosing actions that maximize expected utility.
	 - Example: Self-driving car balances safety, speed, and comfort.
5. **Learning Agents:**
	 - Can learn from experience and improve their performance over time. Consist of a learning element, performance element, critic, and problem generator.
	 - Example: Recommendation system improves suggestions based on user feedback.

### Agent Architectures
- **Reactive Architecture:** Direct mapping from perceptions to actions (used in simple reflex agents).
- **Deliberative Architecture:** Involves reasoning, planning, and decision-making (used in goal-based and utility-based agents).
- **Hybrid Architecture:** Combines reactive and deliberative approaches for flexibility and robustness.

## Agent Environments
The environment in which an agent operates can be described along several dimensions:
- **Fully Observable vs. Partially Observable:**
	- Fully observable: Agent’s sensors provide access to the complete state of the environment (e.g., chess).
	- Partially observable: Agent has limited or noisy perception (e.g., driving in fog).
- **Deterministic vs. Stochastic:**
	- Deterministic: Next state is completely determined by current state and action (e.g., puzzle games).
	- Stochastic: Outcomes are uncertain due to randomness (e.g., stock market).
- **Episodic vs. Sequential:**
	- Episodic: Agent’s experience is divided into atomic episodes, and actions in one episode do not affect the next (e.g., image classification).
	- Sequential: Current decisions affect future outcomes (e.g., chess, driving).
- **Static vs. Dynamic:**
	- Static: Environment does not change while the agent is deliberating (e.g., crossword puzzle).
	- Dynamic: Environment can change (e.g., real-time strategy games).
- **Discrete vs. Continuous:**
	- Discrete: Finite number of distinct states and actions (e.g., board games).
	- Continuous: Infinite states or actions (e.g., robotic arm movement).

### Real-World Examples
- **Autonomous Drones:** Navigate and avoid obstacles in real time (partially observable, dynamic, continuous).
- **Spam Filters:** Classify emails as spam or not (episodic, static, discrete).
- **Personal Assistants (Siri, Alexa):** Interact with users, schedule tasks, answer questions (partially observable, sequential, dynamic).

## Advanced Concepts
- **Multi-Agent Systems:** Multiple agents interact, cooperate, or compete (e.g., swarm robotics, online auctions).
- **Rationality:** An agent is rational if it selects actions that maximize its expected performance measure, given its knowledge and percepts.
- **Bounded Rationality:** Real-world agents have limited computational resources and must make satisfactory, not always optimal, decisions.

Understanding the structure, types, and environments of intelligent agents is fundamental to designing robust, adaptive, and effective AI systems for real-world applications.

## Advanced Topics
- **BDI Architecture:** Belief–Desire–Intention agents for deliberative reasoning.
- **Planning & RL:** Integrate model-based planning with reinforcement learning (model predictive control).
- **POMDPs:** Belief state updates via Bayes filtering; policies over distributions.
- **Multi-Agent RL:** Cooperation/competition, centralized training with decentralized execution.
- **Safety & Ethics:** Reward hacking, safe exploration, human-in-the-loop oversight.
