# Technical Reference

All algorithms used in `got-oracle`, with typed inputs/outputs, full mathematical formulations, and rationale for each choice. For pipeline wiring see [Multi-Agent System](Multi-Agent-System). For data schemas see [Schema Reference](Schema-Reference).

---

## Algorithm dependency chain

```
state_node
  │
  ├──► threat_node      ── Social Network Analysis (betweenness, eigenvector)
  │                                  │
  └──► coalition_node  ── Shapley Values (characteristic function)
                                     │
                               belief_node  ── HMM (Viterbi + Forward)
                                     │
                               adversary_node ── Prospect Theory (v(x), w(p))
                                     │
                          ┌──────────┴──────────┐
                    strategy_node            strategy_node
                    (MDP — 1 adversary)      (CFR — N adversaries)
                          │
                    simulator_node ── Causal DAG Monte Carlo (do-calculus)
                          │
                    narrator_node  ── Claude API
```

---

## 1. Social Network Analysis (SNA)

**Module:** `optimisation/network.py`  
**Node:** `threat_node`

### Purpose

Computes structural power and threat scores from the alliance graph. Graph position predicts threat better than raw military capability — Littlefinger has near-maximum betweenness but below-average military strength.

### Inputs

| Parameter | Type | Description |
|---|---|---|
| `alliance_edges` | `list[AllianceEdge]` | Directed weighted alliance graph |
| `adversary_capabilities` | `dict[str, float]` | Per-actor raw capability (0–10) |
| `threshold` | `float` | Default 0.35 — score above this is "high threat" |

### Outputs

| Output | Type | Description |
|---|---|---|
| `centrality` | `CentralityScores` | betweenness, eigenvector, clustering, communities per actor |
| `threat_scores` | `list[ThreatScore]` | Sorted by score descending |
| `high_threat_actors` | `list[str]` | Actors above threshold — drives adversary fan-out |

### Mathematics

**Betweenness centrality** — fraction of shortest paths passing through node v:

```
C_B(v) = Σ_{s≠v≠t} σ(s,t|v) / σ(s,t)
```

where σ(s,t) = number of shortest paths from s to t, σ(s,t|v) = those passing through v. Normalised by `(N−1)(N−2)` for directed graphs.

**Eigenvector centrality** — power from connections to powerful nodes:

```
x_v = (1/λ) Σ_{u∈neighbours(v)} w_{uv} · x_u
```

Solved as the leading eigenvector of the adjacency matrix. Implemented via power iteration (500 max iterations); falls back to degree centrality on convergence failure.

**Threat score formula:**

```
threat(v) = 0.4 × betweenness(v) + 0.4 × eigenvector(v) + 0.2 × (capability(v) / 10)
```

**Community detection:** NetworkX `greedy_modularity_communities` — maximises modularity Q:

```
Q = (1/2m) Σ_{ij} [A_{ij} − k_i k_j / 2m] δ(c_i, c_j)
```

### Why SNA not raw motive × capability

Graph position captures broker power. A character like Littlefinger who sits between factions that don't communicate directly can manipulate information flow — betweenness centrality quantifies exactly this. An ad-hoc `motive × capability` product misses structural advantage entirely.

---

## 2. Shapley Values

**Module:** `optimisation/shapley.py`  
**Node:** `coalition_node`

### Purpose

Assigns a fair marginal contribution value φᵢ to each alliance member. Also computes defection incentives — how much each actor gains by switching sides.

### Inputs

| Parameter | Type | Description |
|---|---|---|
| `alliance_edges` | `list[AllianceEdge]` | Alliance graph with strength and betrayal_history |
| `player` | `str` | The protagonist player ID |

### Outputs

| Output | Type | Description |
|---|---|---|
| `values` | `dict[str, float]` | φᵢ per actor |
| `defection_incentives` | `dict[str, float]` | Gain from switching; positive = incentive to defect |

### Mathematics

**Shapley value (exact, N ≤ 15):**

```
φᵢ(v) = Σ_{S ⊆ N\{i}} [|S|! (N − |S| − 1)! / N!] × [v(S ∪ {i}) − v(S)]
```

Complexity: O(N · 2^N). For N > 15, Monte Carlo approximation via random permutation sampling converges at O(1/√M) where M is the number of sampled permutations (default 1000).

**Characteristic function:**

```
v(S) = Σ_{(i,j)∈S×S, i≠j} strength(i,j) × (1 − 0.1 × betrayal_history(i,j)) × (1 + 0.05 × log|S|)
```

The log|S| coordination bonus captures the super-additive value of larger coalitions.

**Defection incentive for actor a:**

```
D(a) = [v(opposing ∪ {a}) − v(opposing)] − [v(current) − v(current \ {a})]
```

Positive D → actor gains more in the opposing coalition.

### Four Shapley axioms satisfied

1. **Efficiency:** Σφᵢ = v(N) — total coalition value is fully distributed
2. **Symmetry:** symmetric players (identical marginal contributions) receive equal φ
3. **Linearity:** φ(v+w) = φ(v) + φ(w)
4. **Null player:** if v(S∪{i}) = v(S) for all S, then φᵢ = 0

---

## 3. Hidden Markov Model (HMM)

**Module:** `optimisation/hmm.py`  
**Node:** `belief_node`

### Purpose

Infers each adversary's hidden intention state from their observable action history. Computes the gap between what the player assumed about an adversary and what the HMM infers from evidence.

### Inputs

| Parameter | Type | Description |
|---|---|---|
| `hmm` | `HMM` | Model with transition matrix A, emission matrix B, initial π |
| `obs_seq` | `list[int]` | Index sequence of observable actions |

### Outputs

| Output | Type | Description |
|---|---|---|
| `most_likely_state` | `str` | Viterbi argmax hidden state at final timestep |
| `state_probs` | `dict[str, float]` | Forward algorithm posterior over all states |
| `viterbi_path` | `list[str]` | Full most-likely state sequence |

### Three algorithms

**Forward algorithm (scaled)** — P(O₁…Oₜ | HMM):

```
α₀(i) = πᵢ × B(i, o₀)                                [initialise]
αₜ(j) = B(j, oₜ) × Σᵢ αₜ₋₁(i) × A(i,j)              [recurse]
log P(O | HMM) = Σₜ log(scaleₜ)                        [log-prob]
```

Scaling prevents numerical underflow for long sequences.

**Viterbi algorithm** — argmax P(q | O, HMM):

```
δ₀(i) = log πᵢ + log B(i, o₀)
δₜ(j) = max_i [δₜ₋₁(i) + log A(i,j)] + log B(j, oₜ)
q*ₜ = argmax_i δₜ(i)    [then backtrace]
```

**Baum-Welch EM** — learns A, B, π from observation sequences:

```
E-step:  γₜ(i) = P(qₜ=i | O, HMM)                     [forward-backward]
         ξₜ(i,j) = P(qₜ=i, qₜ₊₁=j | O, HMM)
M-step:  A(i,j) = Σₜ ξₜ(i,j) / Σₜ γₜ(i)
         B(i,k) = Σ_{t:oₜ=k} γₜ(i) / Σₜ γₜ(i)
         π(i) = γ₁(i)
```

### HMM parameters

| Parameter | Shape | Description |
|---|---|---|
| A | (n_states, n_states) | Transition probabilities P(qₜ₊₁=j \| qₜ=i) |
| B | (n_states, n_obs) | Emission probabilities P(oₜ=k \| qₜ=i) |
| π | (n_states,) | Initial state distribution |

---

## 4. Prospect Theory

**Module:** `optimisation/prospect.py`  
**Node:** `adversary_node`

### Purpose

Models each adversary's decision-making as bounded rational rather than expected utility maximising. Each character has calibrated loss-aversion (λ) and probability weighting (γ) parameters.

### Inputs

| Parameter | Type | Description |
|---|---|---|
| `outcomes` | `list[float]` | Payoff values for each lottery branch |
| `probabilities` | `list[float]` | Branch probabilities (must sum to 1) |
| `params` | `ProspectParams` | Per-character λ, γ, α, β, reference point |

### Outputs

| Output | Type | Description |
|---|---|---|
| `utility` | `float` | Cumulative Prospect Theory utility |
| `best_action` | `str` | argmax over actions |
| `failure_mode` | `str` | Why the player chose suboptimally (loss aversion / probability overweighting / reference-point bias) |

### Mathematics

**Value function v(x):**

```
v(x) = (x − ref)^α                         if x ≥ ref
v(x) = −λ × (ref − x)^β                    if x < ref
```

Properties: concave for gains (diminishing sensitivity), convex for losses, |v(−x)| > v(x) for λ > 1 (loss aversion).

**Probability weighting function w(p) — Tversky-Kahneman:**

```
w(p) = p^γ / (p^γ + (1−p)^γ)^(1/γ)
```

Properties: w(0) = 0, w(1) = 1, overweights small p, underweights large p (inverse-S shape).

**Cumulative Prospect Theory utility:**

```
V(prospect) = Σ_gains  w⁺(pᵢ) × v(xᵢ)  +  Σ_losses  w⁻(pᵢ) × v(xᵢ)
```

Rank-ordering applies: gains sorted ascending, losses sorted descending before applying decision weights.

### Character parameters

| Character | λ (loss aversion) | γ (prob weighting) | Behavioural profile |
|---|---|---|---|
| Default | 2.25 | 0.65 | Tversky-Kahneman average human |
| Joffrey | ~4.0 | ~0.5 | Extreme loss aversion, impulsive |
| Littlefinger | ~1.1 | ~0.85 | Near-rational; nearly maximises EV |
| Cersei | ~2.8 | ~0.60 | Strong reference-point dependence |

---

## 5. Counterfactual Regret Minimisation (CFR)

**Module:** `optimisation/cfr.py`  
**Node:** `strategy_node` (multi-adversary path)

### Purpose

Finds a Nash equilibrium mixed strategy in the extensive-form game between the player and all high-threat adversaries. Used when `len(high_threat_actors) > 1`.

### Inputs

| Parameter | Type | Description |
|---|---|---|
| `game_tree` | `GameNode` | Root of the extensive-form tree |
| `n_iterations` | `int` | Default 10,000 |

### Outputs

| Output | Type | Description |
|---|---|---|
| `mixed_strategy` | `dict[str, float]` | action → probability for each information set |
| `exploitability` | `float` | Average residual regret — 0 = Nash equilibrium |
| `optimal_action` | `str` | argmax of mixed_strategy |

### Mathematics

**Regret matching** — at information set I, strategy σ at iteration T:

```
σᵀ(I, a) = max(rᵀ(I, a), 0) / Σ_{a'} max(rᵀ(I, a'), 0)
           = 1/|A(I)|   if all regrets ≤ 0 (uniform fallback)
```

**Regret update** — for player 0 at information set I:

```
rᵀ⁺¹(I, a) = rᵀ(I, a) + reach₁ × (v(I, a) − v(I))
```

where `reach₁` = opponent's reach probability to I, `v(I, a)` = counterfactual value of action a, `v(I)` = expected value under current strategy.

**Convergence:** average strategy (Σₜ σᵀ / T) converges to Nash equilibrium at O(1/√T).

**Game tree construction** for got-oracle: sequential move tree where the player moves first (selecting an action from `available_actions`) and each adversary responds in sequence. Terminal payoffs = SimulationOutput.p_survival for the player.

### CFR vs MDP routing

| Condition | Algorithm | Reason |
|---|---|---|
| `len(high_threat_actors) ≤ 1` | MDP value iteration | Single adversary, fast path |
| `len(high_threat_actors) > 1` | CFR | Multiple adversaries create imperfect information |

---

## 6. Causal DAG Monte Carlo

**Module:** `agents/simulator_node.py`  
**Node:** `simulator_node`

### Purpose

Estimates P(survival) and P(throne) for both the actual action taken and the optimal action, via causal interventions on the DAG followed by stochastic rollouts.

### Inputs

| Parameter | Type | Description |
|---|---|---|
| `action` | `str` | Starting action node in the DAG |
| `dag` | `CausalDAG` | Causal edges with Bernoulli probabilities |
| `n_rollouts` | `int` | Default 2,000 |

### Outputs

| Output | Type | Description |
|---|---|---|
| `p_survival` | `float` | Fraction of rollouts without reaching a death node |
| `p_throne` | `float` | Fraction reaching a throne-equivalent node |
| `ci_low, ci_high` | `float` | Wilson 95% CI for p_survival |
| `key_lever` | `str` | Causal edge from action with highest probability — biggest leverage point |

### Rollout algorithm

Each rollout:

1. Seed the fired set with the action node
2. For each node in the queue, traverse all outgoing DAG edges
3. For edge (cause → effect) with strength p: fire effect with probability p (Bernoulli sample)
4. Stop if a death node fires; increment `throned` if a throne node fires

**Wilson confidence interval** (same formula as ipl-oracle):

```
CI = [(p̂ + z²/2n ± z√(p̂(1−p̂)/n + z²/4n²)) / (1 + z²/n)]
```

where z = 1.96 for 95% CI.

### Causal intervention (do-calculus)

`do(action = a)` forces the action node to fire regardless of its causes — this is not P(outcome | action = a) (observational) but P(outcome | do(action = a)) (interventional). The rollout implements this by seeding `fired = {action}` unconditionally, cutting all incoming edges.

---

## 7. MDP Value Iteration (fast path)

**Module:** Ported from `ipl-oracle/optimization/mdp.py`  
**Node:** `strategy_node` (single adversary path)

### Purpose

When there is only one high-threat adversary, MDP value iteration solves the optimal strategy faster than CFR. State space = discretised PlayerState dimensions.

### State space

```
(legitimacy_tier, alliance_count, threat_level, resource_band)
```

Each dimension discretised into bands. Terminal states: 0 (dead/exiled), 0.6 (alive but not throne), 1.0 (on throne).

### Bellman recursion

```
V(s) = max_a Σ_{s'} P(s' | s, a, adversary_response) × [R(s, a) + γ V(s')]
```

Solved by backward induction. The adversary's best-response (from `adversary_node`) conditions the transition probabilities — the player optimises knowing the adversary plays rationally.

---

## Algorithm comparison table

| Algorithm | When used | Key output | Complexity |
|---|---|---|---|
| SNA — betweenness/eigenvector | Always | Threat scores, high-threat actors | O(VE) |
| Shapley values | Always | Alliance contribution, defection incentives | O(N·2^N) exact; O(NM) MC |
| HMM Viterbi | Per adversary | Most likely hidden intention state | O(T·N²) |
| Prospect Theory | Per adversary | Best-response action under bounded rationality | O(A) |
| CFR | Multi-adversary | Nash equilibrium mixed strategy | O(T·|I|·|A|) |
| MDP value iteration | Single adversary | Optimal strategy fast path | O(S²A) |
| Causal DAG MC | Always | P(survival), P(throne), 95% CI | O(R·E) rollouts |
| Claude (narrator) | Always | Natural language strategy brief | API call |
