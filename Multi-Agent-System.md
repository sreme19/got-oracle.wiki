# Multi-Agent System

Documents the LangGraph `StateGraph` pipeline: each node's input/output contract, `OracleState` key ownership, routing logic, and the narrator integration. For algorithm internals see [Technical Reference](Technical-Reference). For the layer stack see [Architecture](Architecture).

---

## Overview

`got-oracle` uses **LangGraph** (`StateGraph`) with a shared `OracleState` TypedDict. All nodes read from and write to the same state object; each node returns only the keys it updates. Two parallel branches run concurrently; two conditional edges determine routing.

```
START → state_node → [threat_node ∥ coalition_node] → belief_node
      → adversary_node → strategy_node → simulator_node → narrator_node → END
```

---

## Graph Topology (Mermaid)

```mermaid
graph TD
    START --> state_node
    state_node --> threat_node
    state_node --> coalition_node
    threat_node --> belief_node
    coalition_node --> belief_node
    belief_node -->|single adversary| adversary_node
    belief_node -->|multiple adversaries| adversary_node
    adversary_node -->|1 response| strategy_mdp[strategy_node / MDP]
    adversary_node -->|N responses| strategy_cfr[strategy_node / CFR]
    strategy_mdp --> simulator_node
    strategy_cfr --> simulator_node
    simulator_node -->|no errors| narrator_node
    simulator_node -->|errors| END
    narrator_node --> END
```

---

## OracleState — Full Key Contract

```python
class OracleState(TypedDict, total=False):
    # ── Inputs (set by cli.py before graph.invoke) ──────────────────────────────
    player:          str           # e.g. "joffrey"
    turning_point:   str           # e.g. "ned-execution"
    action_override: Optional[str] # --action CLI flag; None = find optimal

    # ── state_node ────────────────────────────────────────────────────────────
    state_vector:      PlayerState       # 5-dim numeric state
    available_actions: list[str]         # actions available at this turning point
    causal_dag:        CausalDAG         # nodes + edges with Bernoulli strengths
    adversaries:       list[AdversaryModel]    # pass-through for downstream
    alliance_snapshot: list[AllianceEdge]      # pass-through for downstream

    # ── threat_node ───────────────────────────────────────────────────────────
    threat_graph_data:  dict             # serialised NetworkX adjacency dict
    centrality:         CentralityScores # betweenness, eigenvector, clustering, communities
    threat_scores:      list[ThreatScore] # sorted by score descending
    high_threat_actors: list[str]        # actors above threshold — drives adversary fan-out

    # ── coalition_node ────────────────────────────────────────────────────────
    shapley:           ShapleyResult     # {values: {actor: φ}, defection_incentives}

    # ── belief_node ───────────────────────────────────────────────────────────
    hmm_results:  list[HMMResult]        # per adversary: hidden state posterior
    belief_gaps:  list[BeliefGap]        # player_believed vs hmm_inferred, gap

    # ── adversary_node ────────────────────────────────────────────────────────
    adversary_responses: list[AdversaryResponse] # action, probability, timing, PT utility

    # ── strategy_node ─────────────────────────────────────────────────────────
    strategy: StrategyResult             # mode, mixed_strategy, exploitability, optimal_action

    # ── simulator_node ────────────────────────────────────────────────────────
    simulation_actual:  Optional[SimulationOutput]  # what player actually did
    simulation_optimal: Optional[SimulationOutput]  # what they should have done

    # ── narrator_node ─────────────────────────────────────────────────────────
    narrative: str                       # Claude brief or template

    # ── Pipeline bookkeeping (Annotated reducers for parallel writes) ─────────
    errors:   Annotated[list[str], operator.add]
    warnings: Annotated[list[str], operator.add]
```

### Annotated reducers

`errors` and `warnings` use `Annotated[list[str], operator.add]`. When `threat_node` and `coalition_node` run in parallel and both append errors, LangGraph merges the lists via `operator.add` instead of raising a concurrent-write conflict.

---

## Node Contracts

### Node 1 — `state_node`

**File:** `agents/state_node.py`

**Question:** What is the player's state at this turning point?

| | |
|---|---|
| **Reads** | `player`, `turning_point` |
| **Calls** | `io.loader.load_turning_point(turning_point_id)` |
| **Writes** | `state_vector`, `available_actions`, `causal_dag`, `adversaries`, `alliance_snapshot` |
| **Error** | Appends to `errors` if turning point file not found or player mismatch |

`adversaries` and `alliance_snapshot` are loaded once here and forwarded to downstream nodes — no other node reads from disk.

---

### Node 2 — `threat_node` (parallel)

**File:** `agents/threat_node.py`

**Question:** Who are the structurally powerful actors, and what is each one's threat score?

| | |
|---|---|
| **Reads** | `alliance_snapshot`, `adversaries` |
| **Calls** | `network.build_graph()`, `network.compute_centrality()`, `network.compute_threat_scores()` |
| **Writes** | `threat_graph_data`, `centrality`, `threat_scores`, `high_threat_actors` |

`high_threat_actors` drives the adversary routing: actors above the 0.35 threshold become subjects of Prospect Theory modelling.

---

### Node 3 — `coalition_node` (parallel with threat_node)

**File:** `agents/coalition_node.py`

**Question:** What is each ally's marginal contribution to the coalition, and who has an incentive to defect?

| | |
|---|---|
| **Reads** | `alliance_snapshot`, `player` |
| **Calls** | `shapley.compute_shapley(alliance_edges, player)` |
| **Writes** | `shapley` |

Uses exact Shapley for N ≤ 15 allies; Monte Carlo permutation sampling for N > 15.

---

### Node 4 — `belief_node`

**File:** `agents/belief_node.py`

**Question:** What hidden intention state is each adversary in, and how wrong was the player's belief about them?

| | |
|---|---|
| **Reads** | `adversaries`, `high_threat_actors` |
| **Calls** | `hmm.build_default_hmm()`, `hmm.infer_current_state()`, `loader.load_character()` |
| **Writes** | `hmm_results`, `belief_gaps` |

For each adversary: loads the character's `observable_history`, builds an HMM from `hidden_states` and `observable_actions` vocabulary, runs Viterbi to infer the most likely current hidden state, then computes the belief gap against the player's recorded belief.

---

### Node 5 — `adversary_node`

**File:** `agents/adversary_node.py`

**Question:** What will each adversary most likely do, and why?

| | |
|---|---|
| **Reads** | `high_threat_actors`, `adversaries`, `causal_dag`, `available_actions` |
| **Calls** | `prospect.best_response()` per actor |
| **Writes** | `adversary_responses` |

Each adversary gets a `best_response` computed under their `ProspectParams` (λ, γ, α, β, ref). The causal DAG is used to estimate outcome distributions for each player action from the adversary's perspective.

---

### Node 6 — `strategy_node`

**File:** `agents/strategy_node.py`

**Question:** What is the optimal strategy — as a mixed strategy over available actions?

| | |
|---|---|
| **Reads** | `available_actions`, `adversary_responses`, `causal_dag`, `action_override` |
| **Calls** | CFR solver or MDP value iteration |
| **Writes** | `strategy` |

**Routing:**

| Condition | Path |
|---|---|
| `action_override` is set | Returns override as optimal, mode = "override" |
| `len(adversary_responses) ≤ 1` | MDP value iteration (fast path) |
| `len(adversary_responses) > 1` | CFR over extensive-form game tree |

---

### Node 7 — `simulator_node`

**File:** `agents/simulator_node.py`

**Question:** What were the actual survival odds, and how much better would optimal have been?

| | |
|---|---|
| **Reads** | `causal_dag`, `player`, `turning_point`, `strategy` |
| **Calls** | `loader.load_outcome()`, `_simulate()` × 2 |
| **Writes** | `simulation_actual`, `simulation_optimal` |

Loads the historically-recorded actual action from `outcomes/<turning_point_id>.json`. Runs 2,000 causal DAG rollouts for both the actual and optimal actions. Computes Wilson 95% CI.

If no outcome file exists, `simulation_actual = None` and only `simulation_optimal` is computed.

---

### Node 8 — `narrator_node`

**File:** `agents/narrator_node.py`

**Question:** What is the plain-English war-room analysis?

| | |
|---|---|
| **Reads** | Full `OracleState` (player, turning_point, strategy, simulation_actual, simulation_optimal, adversary_responses, belief_gaps) |
| **Calls** | `anthropic.Anthropic.messages.create()` or template fallback |
| **Writes** | `narrative` |
| **Model** | `claude-opus-4-5` |

**Routing trigger:** Only reached if `route_after_simulator` returns `"narrator"` (i.e., `state.get("errors")` is empty or falsy).

**System prompt:** "Game of Thrones strategy analyst. War room briefing style. 3 paragraphs: (1) what happened and why suboptimal, (2) optimal play and quantitative case, (3) which adversaries posed the real threat and why the player misread them. Under 250 words."

---

## Routing Functions

**File:** `state.py`

| Function | Condition | Returns |
|---|---|---|
| `route_adversaries(state)` | `len(high_threat_actors) ≤ 1` | `"adversary_single"` |
| `route_adversaries(state)` | `len(high_threat_actors) > 1` | `"adversary_fanout"` |
| `route_strategy(state)` | `len(adversary_responses) ≤ 1` | `"strategy_mdp"` |
| `route_strategy(state)` | `len(adversary_responses) > 1` | `"strategy_cfr"` |
| `route_after_simulator(state)` | `state.get("errors")` is truthy | `"end"` |
| `route_after_simulator(state)` | no errors | `"narrator"` |

---

## Output Shape — Full OracleState after graph.invoke()

```python
{
    # Inputs (unchanged)
    "player":          "joffrey",
    "turning_point":   "ned-execution",
    "action_override": None,

    # State
    "state_vector":      PlayerState(military_strength=7.5, alliance_web=4.2, ...),
    "available_actions": ["execute", "honour_deal_nights_watch", "imprison", "exile"],
    "causal_dag":        CausalDAG(nodes=[...], edges=[...]),

    # Threat
    "centrality":         CentralityScores(betweenness={...}, eigenvector={...}, ...),
    "threat_scores":      [ThreatScore(actor="robb_stark", score=0.72, ...), ...],
    "high_threat_actors": ["robb_stark", "stannis"],

    # Coalition
    "shapley": ShapleyResult(
        values={"cersei": 0.42, "joffrey": 0.28, ...},
        defection_incentives={"littlefinger": 0.31, ...}
    ),

    # Belief
    "hmm_results":  [HMMResult(actor="littlefinger", most_likely_state="executing", ...)],
    "belief_gaps":  [BeliefGap(actor="littlefinger", player_believed="monitoring",
                               hmm_inferred="executing", gap=0.82)],

    # Adversary
    "adversary_responses": [
        AdversaryResponse(actor="robb_stark", action="raise_bannermen", probability=0.94, ...),
    ],

    # Strategy
    "strategy": StrategyResult(
        mode="cfr",
        mixed_strategy={"honour_deal_nights_watch": 0.87, "imprison": 0.11, "execute": 0.02},
        exploitability=0.000412,
        optimal_action="honour_deal_nights_watch"
    ),

    # Simulation
    "simulation_actual":  SimulationOutput(action="execute", p_survival=0.123, ...),
    "simulation_optimal": SimulationOutput(action="honour_deal_nights_watch", p_survival=0.714, ...),

    # Narrative
    "narrative": "Joffrey's decision to publicly execute Ned Stark...",

    "errors":   [],
    "warnings": [],
}
```
