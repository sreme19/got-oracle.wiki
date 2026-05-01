# Architecture

System structure of `got-oracle`: layer stack, module dependency map, data flow, and graph topology. For algorithm internals see [Technical Reference](Technical-Reference). For agent contracts see [Multi-Agent System](Multi-Agent-System).

---

## Layer Stack

```
┌──────────────────────────────────────────────────┐
│               CLI  (cli.py)                       │
│  Typer — run / list-turning-points / show-strategy│
├──────────────────────────────────────────────────┤
│        LangGraph StateGraph  (graph.py)           │
│  Compiled oracle_graph — parallel fan-out,        │
│  conditional routing, shared OracleState          │
├──────────────────────────────────────────────────┤
│              Agent Layer  (agents/)               │
│  state_node · threat_node · coalition_node        │
│  belief_node · adversary_node · strategy_node     │
│  simulator_node · narrator_node                   │
├──────────────────────────────────────────────────┤
│        Optimisation Algorithms (optimisation/)    │
│  cfr · hmm · prospect · shapley · network        │
├──────────────────────────────────────────────────┤
│   Data Models + I/O  (schemas.py / io/loader.py) │
│  Pydantic contracts · JSON loading (LRU cached)   │
├──────────────────────────────────────────────────┤
│         Data Layer  (got_oracle/data/)            │
│  characters/ · turning_points/ · alliances/       │
│  outcomes/                                        │
└──────────────────────────────────────────────────┘
```

**Key distinction from ipl-oracle:** `got-oracle` uses **LangGraph** (`StateGraph`) for orchestration, not a plain sequential orchestrator. State flows through a shared `OracleState` TypedDict; nodes return only the keys they update. The graph has a parallel fan-out (`threat_node` ∥ `coalition_node`), a fan-in at `belief_node`, and two conditional routing edges.

---

## Module Dependency Map

```
cli.py
  └── graph.py (oracle_graph.invoke)
        ├── agents/state_node.py      (state_node)
        │     └── io/loader.py
        ├── agents/threat_node.py     (threat_node)
        │     └── optimisation/network.py
        ├── agents/coalition_node.py  (coalition_node)
        │     └── optimisation/shapley.py
        ├── agents/belief_node.py     (belief_node)
        │     └── optimisation/hmm.py
        ├── agents/adversary_node.py  (adversary_node)
        │     └── optimisation/prospect.py
        ├── agents/strategy_node.py   (strategy_node — dual mode)
        │     ├── optimisation/cfr.py        [multi-adversary]
        │     └── [mdp — ported from ipl]    [single-adversary]
        ├── agents/simulator_node.py  (simulator_node)
        │     └── [causal DAG rollouts — inline]
        └── agents/narrator_node.py   (narrator_node — Claude API)

state.py      ←  OracleState TypedDict + routing helper functions
schemas.py    ←  all Pydantic data contracts
io/loader.py  ←  JSON → Pydantic (LRU cached), turning_points / characters / outcomes
```

---

## Graph Topology

```
START
  │
  ▼
state_node
  ├──────────────────────┐
  ▼                      ▼
threat_node         coalition_node
(SNA centrality)    (Shapley values)
  └──────┬───────────────┘
         │  fan-in (both must complete)
         ▼
    belief_node
    (HMM per adversary)
         │
         ▼ (conditional: len(high_threat_actors) ≤ 1 → adversary_single; else → adversary_fanout)
    adversary_node
    (Prospect Theory best-response)
         │
         ▼ (conditional: len(adversary_responses) ≤ 1 → strategy_mdp; else → strategy_cfr)
    strategy_node
    (MDP fast path or CFR)
         │
         ▼
    simulator_node
    (causal DAG Monte Carlo)
         │
         ▼ (conditional: errors? → END; else → narrator)
    narrator_node
    (Claude brief)
         │
         ▼
        END
```

---

## Data Flow — Full Run

```
User: got-oracle run joffrey ned-execution
         │
         ▼
      cli.py: run()
         │  initial_state = {player, turning_point, action_override, errors=[], warnings=[]}
         ▼
   oracle_graph.invoke(initial_state)
         │
         ▼ state_node
   loader.load_turning_point("ned-execution")
   → state_vector (5-dim PlayerState)
   → available_actions (list[str])
   → causal_dag (CausalDAG)
   → adversaries (list[AdversaryModel]) — forwarded
   → alliance_snapshot (list[AllianceEdge]) — forwarded
         │
         ├──────────────────────────────────┐
         ▼                                  ▼
   threat_node                       coalition_node
   build_graph(alliance_snapshot)    compute_shapley(alliance_snapshot, player)
   compute_centrality(G)             → ShapleyResult {values, defection_incentives}
   compute_threat_scores(actors, …)
   → CentralityScores
   → list[ThreatScore]
   → high_threat_actors
         └──────────┬───────────────────────┘
                    │ (LangGraph fan-in — both complete)
                    ▼
             belief_node
             For each adversary in adversaries:
               build_default_hmm(hidden_states, obs_actions)
               load observable_history from CharacterData
               infer_current_state(hmm, obs_seq)
               → HMMResult {most_likely_state, state_probs, viterbi_path}
               compute belief_gap vs adversary_model.information_set
             → list[HMMResult]
             → list[BeliefGap]
                    │
                    ▼ (conditional on len(high_threat_actors))
             adversary_node
             For each high-threat adversary:
               build Prospect Theory outcome function from causal_dag
               best_response(available_actions, outcome_fn, prospect_params)
               → AdversaryResponse {actor, action, probability, timing, utility}
             → list[AdversaryResponse]
                    │
                    ▼ (conditional on len(adversary_responses))
             strategy_node
             [MDP path: 1 adversary]
               build 4-dim discretised state space
               value iteration with adversary transition probs
               → StrategyResult {mode="mdp", mixed_strategy, optimal_action}
             [CFR path: N adversaries]
               build_got_game_tree(available_actions, adversary_actions, payoff_fn)
               CFRSolver.train(game_tree, n_iterations=10_000)
               → StrategyResult {mode="cfr", mixed_strategy, exploitability, optimal_action}
                    │
                    ▼
             simulator_node
             load_outcome("ned-execution") → actual_action
             _simulate(actual_action, causal_dag, n_rollouts=2000)
             _simulate(optimal_action, causal_dag, n_rollouts=2000)
             → simulation_actual:  SimulationOutput
             → simulation_optimal: SimulationOutput
                    │
                    ▼ (conditional: errors → END)
             narrator_node
             If ANTHROPIC_API_KEY: _claude_narrative(state, api_key)
             Else: _template_narrative(state)
             → narrative (str)
                    │
                    ▼
   OracleState (complete — all keys populated)
         │
         ▼
   cli.py: _render_results(state)
   Renders 6 Rich tables: Oracle Analysis, Strategy, Monte Carlo Simulation,
   Threat Landscape, Adversary Responses, Belief Accuracy, Shapley Values
```

---

## Three Execution Modes

### `--action` override (what-if mode)

When `--action <action_id>` is passed, `action_override` is set in the initial state. `strategy_node` skips CFR/MDP and returns the forced action as optimal. `simulator_node` still runs both actual and "optimal" (= forced) simulations.

### Default mode (optimal action search)

`action_override = None`. Full pipeline runs: CFR or MDP finds the Nash-optimal action, simulator compares it against the historically-taken action.

### `show-strategy` mode

Runs the full pipeline but only renders the Strategy table. Useful for quickly checking the mixed strategy distribution without the full narrative.

---

## LangGraph vs ipl-oracle Sequential Orchestrator

| Aspect | ipl-oracle | got-oracle |
|---|---|---|
| Orchestration layer | Plain Python `Orchestrator` class | LangGraph `StateGraph` |
| State passing | Method arguments | Shared `OracleState` TypedDict |
| Parallelism | None — fully sequential | `threat_node ∥ coalition_node` via LangGraph fan-out |
| Conditional routing | None | Two `add_conditional_edges` calls |
| Parallel writes | N/A | `errors`/`warnings` use `Annotated[list, operator.add]` |
| Reducer pattern | N/A | `operator.add` on list fields prevents concurrent write conflicts |

---

## Anthropic API Integration

`narrator_node` (`agents/narrator_node.py`) is the only component that calls the Anthropic API.

- **Model:** `claude-opus-4-5` (hardcoded)
- **Max tokens:** 512
- **System prompt role:** Game of Thrones strategy analyst — war-room briefing style, 3 paragraphs, numbers-first, under 250 words
- **Input:** Compact data block: player, turning point, strategy mode, optimal action, simulation comparison, adversary responses, belief gaps
- **Fallback:** Rich-formatted template output when `ANTHROPIC_API_KEY` not set

---

## Data Directory Structure

```
got_oracle/data/
├── characters/
│   └── <character_id>.json    {id, name, house, seasons_active, state_by_season, observable_history}
├── turning_points/
│   └── <turning_point_id>.json {id, player, season, episode, state_vector, available_actions,
│                                causal_dag, adversaries, alliance_snapshot}
├── outcomes/
│   └── <turning_point_id>.json {turning_point_id, actual_action, immediate_effects, terminal_state}
└── alliances/
    (used within turning_point files as alliance_snapshot)
```
