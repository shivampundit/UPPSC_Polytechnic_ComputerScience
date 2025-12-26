# Chapter 02: Intelligent Agents - MCQs

1. An intelligent agent perceives its environment through:
	a) Actuators
	b) Sensors
	c) Programs
	d) Functions
   
	**Answer:** b) Sensors
	**Explanation:** Sensors allow an agent to perceive its environment, while actuators are used to act upon it. For example, a robot uses cameras (sensors) to see and motors (actuators) to move.

2. Which of the following is NOT a type of agent?
	a) Simple reflex agent
	b) Model-based agent
	c) Utility-based agent
	d) Static agent
   
	**Answer:** d) Static agent
	**Explanation:** Static agent is not a recognized type; the others are standard agent types in AI. Agents are typically classified as simple reflex, model-based, goal-based, utility-based, or learning agents.

3. A goal-based agent is different from a simple reflex agent because it:
	a) Ignores the environment
	b) Acts randomly
	c) Considers future actions to achieve goals
	d) Has no sensors
   
	**Answer:** c) Considers future actions to achieve goals
	**Explanation:** Goal-based agents plan actions to achieve specific goals, unlike simple reflex agents, which only react to the current percept. For example, a chess-playing agent plans several moves ahead to win the game.

4. Which environment is the most challenging for an agent?
	a) Fully observable, deterministic
	b) Partially observable, stochastic
	c) Discrete, static
	d) Episodic, deterministic
   
	**Answer:** b) Partially observable, stochastic
	**Explanation:** Such environments are unpredictable and incomplete, making them challenging for agents. Real-world environments often have hidden information and random events.

5. Learning agents improve their performance by:
	a) Ignoring feedback
	b) Using fixed rules
	c) Learning from experience
	d) Avoiding new data
   
	**Answer:** c) Learning from experience
	**Explanation:** Learning agents adapt and improve by learning from their experiences. For example, a recommendation system gets better as it receives more user feedback.

6. Which of the following best describes a model-based agent?
	a) Uses only current percept
	b) Maintains an internal state to track the world
	c) Chooses actions randomly
	d) Ignores the environment
   
	**Answer:** b) Maintains an internal state to track the world
	**Explanation:** Model-based agents use an internal model to keep track of aspects of the environment that are not immediately observable, allowing for more informed decision-making.

7. In which type of environment does an agent’s current action not affect future actions?
	a) Sequential
	b) Episodic
	c) Dynamic
	d) Continuous
   
	**Answer:** b) Episodic
	**Explanation:** In episodic environments, each episode is independent, and the agent’s actions in one episode do not affect future episodes. Image classification is an example.

8. What is the main advantage of utility-based agents over goal-based agents?
	a) They ignore goals
	b) They can compare different desirable states and choose the best one
	c) They do not use sensors
	d) They act randomly
   
	**Answer:** b) They can compare different desirable states and choose the best one
	**Explanation:** Utility-based agents use a utility function to evaluate and compare the desirability of different states, allowing for more nuanced decision-making than simply achieving a goal.

9. A rational agent is one that:
	a) Always follows fixed rules only
	b) Chooses actions that maximize expected performance given the information
	c) Ignores uncertainty
	d) Never learns
   
	**Answer:** b) Chooses actions that maximize expected performance given the information
	**Explanation:** Rationality uses available knowledge and expected outcomes to select actions.

10. Fully observable environments mean:
	a) Agent perceives the complete state at each step
	b) Agent perceives random noise only
	c) Sensor data is never useful
	d) The environment is static
   
	**Answer:** a) Agent perceives the complete state at each step
	**Explanation:** Full observability simplifies decision-making; partial observability requires belief states.

11. PEAS stands for:
	a) Performance, Environment, Actuators, Sensors
	b) Program, Execution, AI, Systems
	c) Perception, Evaluation, Actions, States
	d) Planning, Exploration, Agents, Sensors
   
	**Answer:** a) Performance, Environment, Actuators, Sensors
	**Explanation:** PEAS defines agent task environments.

12. Stochastic environments:
	a) Are deterministic
	b) Include randomness in state transitions or outcomes
	c) Do not support learning
	d) Require only reflex policies
   
	**Answer:** b) Include randomness in state transitions or outcomes
	**Explanation:** Uncertainty requires probabilistic reasoning or robust policies.

13. A discrete environment has:
	a) A finite set of distinct states and actions
	b) Continuous state variables only
	c) No actions
	d) Infinite real-valued states only
   
	**Answer:** a) A finite set of distinct states and actions
	**Explanation:** Discrete vs continuous affects representation and algorithms.

14. Multi-agent environments introduce:
	a) No complexity
	b) Cooperation/competition dynamics among agents
	c) Only single-agent behavior
	d) Purely reflex actions
   
	**Answer:** b) Cooperation/competition dynamics among agents
	**Explanation:** Agents may coordinate or compete; game-theoretic reasoning may apply.

15. A learning agent contains a:
	a) Critic, learning element, performance element, problem generator
	b) Single fixed rule set only
	c) Sensor array only
	d) GUI
   
	**Answer:** a) Critic, learning element, performance element, problem generator
	**Explanation:** Components enable evaluation and improvement over time.

16. Real-time environments require:
	a) Batch decision-making
	b) Timely responses under time constraints
	c) No deadlines
	d) Infinite computation
   
	**Answer:** b) Timely responses under time constraints
	**Explanation:** Control systems and robotics demand bounded-latency decisions.

17. Utility functions map:
	a) States to real-valued desirability scores
	b) Actions to rules only
	c) Inputs to labels exclusively
	d) Sensors to actuators
   
	**Answer:** a) States to real-valued desirability scores
	**Explanation:** Utility quantifies preferences in uncertain settings.

18. A reflex policy based solely on current percept may fail when:
	a) Environment is fully observable
	b) Hidden state matters for correct action selection
	c) The agent has a perfect model
	d) There is no noise
   
	**Answer:** b) Hidden state matters for correct action selection
	**Explanation:** Without internal state, reflex agents cannot account for unobserved variables.

19. Goal-based planning often uses:
	a) State-space search with heuristics
	b) Random actions
	c) Static tables only
	d) No modeling
   
	**Answer:** a) State-space search with heuristics
	**Explanation:** Planning algorithms explore action sequences toward goals.

20. Partially observable environments often require:
	a) Belief state tracking (e.g., POMDPs)
	b) Only BFS
	c) Purely deterministic policies
	d) No sensors
   
	**Answer:** a) Belief state tracking (e.g., POMDPs)
	**Explanation:** Probabilistic beliefs over hidden states guide action selection.
