# Glossary

Game theory, machine learning, and GoT domain terms used throughout `got-oracle`.

---

## A

**Action (turning point)**
A discrete decision available to a player at a specific turning point. E.g. `execute`, `honour_deal_nights_watch`, `exile`. Actions are the inputs to CFR, MDP, and the causal DAG simulator.

**Adversary**
Any other significant actor who plays back against the protagonist. Unlike passive opponents in optimisation problems, GoT adversaries update their strategy in response to the player's action. Modelled as `AdversaryModel` with Prospect Theory parameters.

**Alliance snapshot**
`list[AllianceEdge]` capturing the alliance graph at a specific turning point. Contains strength, betrayal history, coalition membership, and trigger conditions for each relationship.

---

## B

**Baum-Welch**
Expectation-Maximisation algorithm for learning HMM parameters (A, B, π) from observation sequences. Each iteration: E-step computes posterior over hidden states using forward-backward; M-step re-estimates parameters from expected counts. Used in `optimisation/hmm.py` when character history is sufficient.

**Belief gap**
The difference between what a player assumed about an adversary's hidden state (`player_believed`) and what the HMM infers from observable evidence (`hmm_inferred`). Gap ∈ [0, 1]; gap > 0.5 is shown in red. Stored as `BeliefGap` dataclass.

**Betweenness centrality**
Fraction of shortest paths in the alliance graph that pass through a given actor: `C_B(v) = Σ σ(s,t|v)/σ(s,t)`. High betweenness = broker position (Littlefinger). Computed via NetworkX and contributes 40% of the threat score.

---

## C

**Causal DAG**
Directed Acyclic Graph where nodes are events and edges are causal relationships with Bernoulli probabilities. The `do`-operator on a causal DAG implements a causal intervention: `do(X=x)` forces X to fire regardless of its causes, answering counterfactual "what if" queries.

**CFR (Counterfactual Regret Minimisation)**
The algorithm behind superhuman poker AI (Libratus, Pluribus). Finds a Nash equilibrium by repeatedly updating a mixed strategy proportional to positive cumulative regret across information sets. Used in `strategy_node` when there are multiple high-threat adversaries.

**Characteristic function**
`v(S)` — the total value of coalition S. In got-oracle: sum of internal alliance edge strengths, discounted by betrayal history, with a coordination bonus for larger coalitions. Input to Shapley value computation.

**Community detection**
Identifies faction groupings in the alliance graph by maximising modularity Q. Implemented via NetworkX `greedy_modularity_communities`. The resulting `communities: list[list[str]]` shows which actors form structurally cohesive blocs.

**Conditional edge**
A LangGraph routing edge that calls a function on `OracleState` to determine the next node. `got-oracle` has two: adversary routing (single vs. fan-out) and strategy routing (MDP vs. CFR).

---

## D

**Death node**
A terminal node in the causal DAG indicating player death or regime collapse. The set `{joffrey_death, player_death, execution, assassinated}` is checked in each rollout. A rollout that reaches a death node counts as non-survived.

**Defection incentive**
How much an actor gains by switching from the player's coalition to the opposing coalition: `D(a) = [v(opposing ∪ {a}) − v(opposing)] − [v(current) − v(current \ {a})]`. Positive = incentive to defect. Computed by `shapley.defection_incentive()`.

**do-calculus**
Judea Pearl's framework for causal interventions. `P(Y | do(X=x))` is the interventional distribution — it cuts incoming edges to X and forces its value. Different from `P(Y | X=x)` (observational). Implemented in `simulator_node` by seeding `fired = {action}` unconditionally.

---

## E

**Eigenvector centrality**
A node's power derived from being connected to other powerful nodes: `x_v = (1/λ) Σ_u w_{uv} x_u`. Analogous to PageRank. Contributes 40% of the threat score. High eigenvector centrality = proximity to power (Tyrell family).

**Emission matrix (B)**
HMM parameter: `B[i,k] = P(observation k | hidden state i)`. Shape (n_states, n_obs). Rows must sum to 1.

**Exploitability**
CFR convergence metric — the average positive cumulative regret per information set. A value near 0 means the computed strategy is close to a Nash equilibrium. Stored in `StrategyResult.exploitability`.

**Extensive-form game**
A game represented as a tree of sequential decisions, accounting for information sets (what each player knows at each decision point). CFR is designed for extensive-form games with imperfect information. The `GameNode` tree in `cfr.py` represents the player-vs-adversary game.

---

## F

**Fan-in**
LangGraph pattern where multiple parallel branches converge at a single node. `belief_node` receives both `threat_node` and `coalition_node` outputs before running.

**Fan-out**
LangGraph pattern where one node triggers multiple parallel branches. `state_node` fans out to `threat_node` and `coalition_node` simultaneously.

**Forward algorithm**
Computes P(O₁…Oₜ | HMM) by propagating scaled forward variables αₜ(i) = P(o₁…oₜ, qₜ=i | HMM). Used to compute the posterior probability distribution over hidden states at the final timestep.

---

## H

**Hidden Markov Model (HMM)**
A probabilistic model where hidden states (intentions) generate observable outputs (actions). Parameters: transition matrix A, emission matrix B, initial distribution π. Three algorithms: Forward (sequence probability), Viterbi (most likely state path), Baum-Welch (parameter learning from observations).

**High-threat actor**
An adversary whose threat score ≥ 0.35 (configurable). These actors receive full Prospect Theory modelling in `adversary_node`. The list `high_threat_actors` also determines CFR vs. MDP routing.

---

## I

**Information set**
In game theory: a set of game states that the active player cannot distinguish. In CFR, regrets and strategies are tracked per information set rather than per individual node. The `AdversaryModel.information_set` field records what an adversary knows about the player.

---

## L

**LangGraph**
The agent orchestration library used in `got-oracle`. Provides `StateGraph`, conditional edges, parallel fan-out via `Send()`, and shared `TypedDict` state. Contrasts with `ipl-oracle`'s plain sequential Python orchestrator.

**Loss aversion (λ)**
Kahneman-Tversky parameter: losses hurt λ× more than equivalent gains. Default λ = 2.25 for average humans. Impulsive characters (Joffrey) have higher λ; rational manipulators (Littlefinger) have lower λ.

---

## M

**Mixed strategy**
A probability distribution over actions rather than a single deterministic choice. The output of CFR and MDP is a mixed strategy: `{"honour_deal": 0.87, "imprison": 0.11, "execute": 0.02}`. The `optimal_action` is the argmax.

**MDP (Markov Decision Process)**
Value iteration over a discretised state space. Used as the fast path in `strategy_node` when there is only one high-threat adversary. Directly ported from `ipl-oracle`'s `mdp.py` with a GoT state space.

**Modal outcome**
`SimulationOutput.mode_outcome` — the outcome label that applies to the simulated P(survival) range. Labels: `"death — regime collapse"` (< 0.3), `"crisis — severe instability"` (0.3–0.55), `"survival — weakened position"` (0.55–0.75), `"stable rule"` (≥ 0.75).

---

## N

**Nash equilibrium**
A strategy profile where no player can improve their outcome by unilaterally deviating. CFR finds a Nash equilibrium mixed strategy. The `exploitability` metric measures distance from Nash.

**Normal-Normal conjugate model**
Not used in got-oracle (this appears in ipl-oracle). Got-oracle uses HMMs for belief updating rather than Bayesian form estimation.

---

## O

**Observable action**
An action visible to other actors without knowing the actor's hidden intention. `AdversaryModel.observable_actions` defines the vocabulary. The HMM's emission matrix maps hidden states to observable action probabilities.

**OracleState**
The shared LangGraph `TypedDict` that all nodes read from and write to. Covers inputs (player, turning_point), all agent outputs (threat_scores, shapley, hmm_results, adversary_responses, strategy, simulation), and pipeline bookkeeping (errors, warnings with `Annotated[list, operator.add]` reducers).

---

## P

**PlayerState**
The 5-dimensional numeric state vector: military_strength, alliance_web, legitimacy, resources, threat_exposure. All values ∈ [0, 10]. Loaded from the turning point JSON.

**Prospect Theory**
Kahneman-Tversky model of bounded rational decision-making. Three departures from expected utility: (1) loss aversion, (2) probability weighting (inverse-S), (3) reference-point dependence. Models adversary best-responses in `adversary_node`.

---

## R

**Reference point**
`ProspectParams.ref` — the baseline from which gains and losses are measured. Outcomes above ref are gains; outcomes below are losses. Most characters default to ref = 0 (current utility).

**Regret (CFR)**
`regret(I, a) = v(I, a) − v(I)` — how much better the player could have done at information set I by always playing action a instead of the current strategy. CFR updates the strategy to play actions proportional to their positive regret.

**Rollout**
One Monte Carlo simulation through the causal DAG from a starting action node. Each edge fires with probability equal to its strength (Bernoulli). The rollout terminates when a death node fires or the queue empties. 2,000 rollouts per action in `simulator_node`.

---

## S

**Shapley value (φᵢ)**
The average marginal contribution of actor i across all possible orderings of coalition formation. Satisfies four axioms: efficiency, symmetry, linearity, null player. Exact computation for N ≤ 15 actors (O(N·2^N)); Monte Carlo approximation otherwise.

**Social Network Analysis (SNA)**
Graph-theoretic analysis of the alliance network: betweenness centrality, eigenvector centrality, clustering coefficients, and community detection. Used in `threat_node` to derive threat scores from structural position rather than ad-hoc attributes.

**Strategy mode**
`StrategyResult.mode` — `"mdp"` (single adversary fast path), `"cfr"` (multi-adversary Nash equilibrium), or `"override"` (`--action` flag set).

---

## T

**Terminal state**
In the causal DAG: a node that ends a rollout. Death nodes end with non-survival; throne nodes increment the throne counter. In outcome data: the final recorded status of the player (`"dead"`, `"throne"`, `"exiled"`, `"imprisoned"`, `"in_power"`).

**Threat exposure**
One of the 5 PlayerState dimensions. Aggregate threat from adversaries at the current moment. High threat_exposure increases the probability of death nodes firing in DAG rollouts.

**Transition matrix (A)**
HMM parameter: `A[i,j] = P(state j at t+1 | state i at t)`. Shape (n_states, n_states). Rows must sum to 1. The diagonal is biased toward self-transitions in the default HMM.

**Trigger threshold**
`AdversaryModel.trigger_threshold` — the threat level at which an adversary activates and begins their best-response strategy. Below this threshold they may be passive.

**Turning point**
A tagged moment in GoT canon where a player faced a discrete strategic choice with major consequences. The primary unit of analysis. Stored in `data/turning_points/<id>.json` as a `TurningPoint` schema.

---

## V

**Viterbi algorithm**
Finds the most likely hidden state sequence given an observation sequence: `argmax P(q₁…qT | o₁…oT, HMM)`. Uses dynamic programming (log-domain to avoid underflow) and a backtracking pointer array (ψ) to reconstruct the path.

**Value function v(x)**
Prospect Theory's replacement for linear utility: `v(x) = (x−ref)^α` for gains; `v(x) = −λ(ref−x)^β` for losses. The asymmetry at ref (with λ > 1) produces loss aversion.

---

## W

**Wilson confidence interval**
The confidence interval formula used for proportions in `simulator_node`. More accurate than the normal approximation near 0 and 1. Same formula as `ipl-oracle`:

```
CI = [(p̂ + z²/2n ± z√(p̂(1−p̂)/n + z²/4n²)) / (1 + z²/n)]
```

**Westeros network**
Informal term for the GoT alliance graph at a specific turning point. The `build_graph(alliance_edges)` function in `network.py` constructs a weighted directed NetworkX `DiGraph` from the snapshot.
