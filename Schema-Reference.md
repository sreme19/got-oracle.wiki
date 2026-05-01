# Schema Reference

Every Pydantic data model in `got-oracle`, the JSON data file formats on disk, and how to add new turning points, characters, and outcomes. All models live in `schemas.py`.

---

## Core State Models

### `PlayerState`

5-dimensional numeric state for a player at a specific moment.

| Field | Type | Range | Description |
|---|---|---|---|
| `military_strength` | `float` | [0, 10] | Army size, loyalty, supply lines |
| `alliance_web` | `float` | [0, 10] | Weighted sum of allied actor edges |
| `legitimacy` | `float` | [0, 10] | Claim strength + popular + religious support |
| `resources` | `float` | [0, 10] | Gold, food, leverage (hostages, debts, secrets) |
| `threat_exposure` | `float` | [0, 10] | Aggregate motive × capability from adversaries |

---

## Causal Model

### `CausalEdge`

One directed edge in the causal DAG.

| Field | Type | Description |
|---|---|---|
| `cause` | `str` | Source node (e.g. `"ned_execution"`) |
| `effect` | `str` | Effect node (e.g. `"robb_raises_bannermen"`) |
| `strength` | `float` [0,1] | P(effect fires \| cause fires) |
| `known_confounders` | `list[str]` | Common causes that could confound identification |
| `identified` | `bool` | Whether do-calculus identification holds |

### `CausalDAG`

| Field | Type | Description |
|---|---|---|
| `nodes` | `list[str]` | All node labels in the DAG |
| `edges` | `list[CausalEdge]` | Directed weighted edges |

Methods: `successors(node)`, `predecessors(node)`, `get_edge(cause, effect)`.

---

## Alliance and Adversary Models

### `AllianceEdge`

One directed edge in the alliance graph.

| Field | Type | Default | Description |
|---|---|---|---|
| `source` | `str` | required | Actor ID |
| `target` | `str` | required | Actor ID |
| `strength` | `float` [0,1] | required | Bond strength |
| `betrayal_history` | `int` | `0` | Number of past betrayals (reduces coalition value) |
| `in_coalition` | `bool` | `True` | Currently on the player's side |
| `trigger_condition` | `str \| None` | `None` | Condition that activates this edge |

### `ProspectParams`

Prospect Theory parameters calibrated per character.

| Field | Type | Default | Description |
|---|---|---|---|
| `lam` | `float` | `2.25` | Loss aversion coefficient λ |
| `gamma` | `float` | `0.65` | Probability weighting γ |
| `alpha` | `float` | `0.88` | Gain curvature |
| `beta` | `float` | `0.88` | Loss curvature |
| `ref` | `float` | `0.0` | Reference point (current utility baseline) |

Defaults are Tversky-Kahneman empirical averages for humans.

### `AdversaryModel`

| Field | Type | Description |
|---|---|---|
| `actor` | `str` | Actor ID |
| `objective` | `str` | What this actor wants |
| `capability` | `float` [0,10] | Ability to execute optimal strategy |
| `trigger_threshold` | `float` [0,10] | Threat level at which actor activates |
| `information_set` | `list[str]` | What this actor knows about the player |
| `observable_actions` | `list[str]` | Action vocabulary this actor can take |
| `hidden_states` | `list[str]` | Hidden intention state vocabulary |
| `prospect_params` | `ProspectParams` | Behavioural parameters (defaults to Tversky averages) |

---

## Turning Point Model

### `TurningPoint`

Complete data for one turning point — the primary unit loaded from disk.

| Field | Type | Description |
|---|---|---|
| `id` | `str` | Unique ID (e.g. `"ned-execution"`) |
| `player` | `str` | Protagonist character ID |
| `season` | `int` | GoT season number |
| `episode` | `int` | Episode number |
| `description` | `str` | Human-readable description |
| `state_vector` | `PlayerState` | Player's state at this moment |
| `available_actions` | `list[str]` | Discrete actions available |
| `causal_dag` | `CausalDAG` | Causal graph for this turning point |
| `adversaries` | `list[AdversaryModel]` | Active adversaries |
| `alliance_snapshot` | `list[AllianceEdge]` | Alliance graph at this moment |

---

## Agent Output Models

### `CentralityScores`

Output of `threat_node`.

| Field | Type | Description |
|---|---|---|
| `betweenness` | `dict[str, float]` | Fraction of shortest paths through each actor |
| `eigenvector` | `dict[str, float]` | Power from being connected to powerful actors |
| `clustering` | `dict[str, float]` | Local clustering coefficient |
| `communities` | `list[list[str]]` | Faction groupings from modularity community detection |

### `ThreatScore`

| Field | Type | Description |
|---|---|---|
| `actor` | `str` | Actor ID |
| `score` | `float` | 0.4×betweenness + 0.4×eigenvector + 0.2×(capability/10) |
| `betweenness` | `float` | Raw betweenness centrality |
| `eigenvector` | `float` | Raw eigenvector centrality |
| `is_high` | `bool` | score ≥ threshold (default 0.35) |

### `ShapleyResult`

Output of `coalition_node`.

| Field | Type | Description |
|---|---|---|
| `values` | `dict[str, float]` | φᵢ per actor — average marginal contribution |
| `defection_incentives` | `dict[str, float]` | Gain from switching to opposing coalition (positive = defection incentive) |

### `HMMResult`

Output of `belief_node` per adversary.

| Field | Type | Description |
|---|---|---|
| `actor` | `str` | Actor ID |
| `hidden_states` | `list[str]` | Full state vocabulary |
| `most_likely_state` | `str` | Viterbi argmax at final timestep |
| `state_probs` | `dict[str, float]` | Forward algorithm posterior over all states |
| `viterbi_path` | `list[str]` | Full most-likely state sequence |

### `BeliefGap`

| Field | Type | Description |
|---|---|---|
| `actor` | `str` | Actor ID |
| `player_believed` | `str` | What the player assumed about this actor's state |
| `hmm_inferred` | `str` | What the HMM infers from observable evidence |
| `gap` | `float` [0,1] | 0 = correct; 1 = completely wrong |

### `AdversaryResponse`

Output of `adversary_node` per high-threat actor.

| Field | Type | Description |
|---|---|---|
| `actor` | `str` | Actor ID |
| `action` | `str` | Most likely response action |
| `probability` | `float` [0,1] | P(this action) |
| `timing` | `str` | `"immediate"` \| `"days"` \| `"weeks"` \| `"months"` |
| `utility` | `float` | Prospect Theory utility of this action for the actor |

### `StrategyResult`

Output of `strategy_node`.

| Field | Type | Description |
|---|---|---|
| `mode` | `str` | `"mdp"` \| `"cfr"` \| `"override"` |
| `mixed_strategy` | `dict[str, float]` | action → probability |
| `exploitability` | `float \| None` | CFR only — distance from Nash equilibrium |
| `optimal_action` | `str` | argmax of mixed_strategy |

### `SimulationOutput`

Output of `simulator_node`.

| Field | Type | Description |
|---|---|---|
| `action` | `str` | The action that was simulated |
| `p_survival` | `float` [0,1] | Fraction of rollouts without death |
| `p_throne` | `float` [0,1] | Fraction reaching throne-equivalent node |
| `ci_low` | `float` | Wilson 95% CI lower bound |
| `ci_high` | `float` | Wilson 95% CI upper bound |
| `n_rollouts` | `int` | Number of Monte Carlo rollouts |
| `mode_outcome` | `str` | Modal outcome label (e.g. `"death — regime collapse"`) |
| `key_lever` | `str \| None` | Causal edge from action with highest probability |

---

## Character and Outcome Models

### `CharacterData`

| Field | Type | Description |
|---|---|---|
| `id` | `str` | Character ID (e.g. `"joffrey"`) |
| `name` | `str` | Display name |
| `house` | `str` | House or faction |
| `seasons_active` | `list[int]` | Seasons the character appears in |
| `state_by_season` | `dict[str, PlayerState]` | Season string → state snapshot |
| `observable_history` | `list[ObservableActionEntry]` | Season/episode/action entries for HMM training |
| `adversary_model` | `AdversaryModel \| None` | How this character appears as an adversary |

### `ObservableActionEntry`

| Field | Type | Description |
|---|---|---|
| `season` | `int` | Season number |
| `episode` | `int` | Episode number |
| `action` | `str` | Must match the character's `observable_actions` vocabulary |

### `OutcomeEntry`

| Field | Type | Description |
|---|---|---|
| `turning_point_id` | `str` | Links back to the TurningPoint |
| `actual_action` | `str` | What the player actually did |
| `immediate_effects` | `list[str]` | Immediate consequences (narrative) |
| `terminal_state` | `str` | `"dead"` \| `"throne"` \| `"exiled"` \| `"imprisoned"` \| `"in_power"` |
| `years_elapsed` | `int` | Time to terminal state in in-universe years |

---

## JSON Data File Formats

### Turning point file — `data/turning_points/<turning_point_id>.json`

```json
{
  "id": "ned-execution",
  "player": "joffrey",
  "season": 1,
  "episode": 9,
  "description": "Joffrey orders Ned Stark executed publicly despite the Night's Watch deal",
  "state_vector": {
    "military_strength": 7.5,
    "alliance_web": 4.2,
    "legitimacy": 6.1,
    "resources": 6.5,
    "threat_exposure": 7.8
  },
  "available_actions": [
    "execute",
    "honour_deal_nights_watch",
    "imprison",
    "exile"
  ],
  "causal_dag": {
    "nodes": ["execute", "robb_raises_bannermen", "northern_war", "joffrey_death"],
    "edges": [
      {"cause": "execute", "effect": "robb_raises_bannermen", "strength": 0.94,
       "known_confounders": [], "identified": true},
      {"cause": "robb_raises_bannermen", "effect": "northern_war", "strength": 0.88,
       "known_confounders": [], "identified": true},
      {"cause": "northern_war", "effect": "joffrey_death", "strength": 0.45,
       "known_confounders": ["tywin_intervention"], "identified": true}
    ]
  },
  "adversaries": [
    {
      "actor": "robb_stark",
      "objective": "avenge_ned_and_free_north",
      "capability": 7.2,
      "trigger_threshold": 5.0,
      "information_set": ["ned_imprisoned", "joffrey_erratic"],
      "observable_actions": ["mobilise", "negotiate", "retreat", "attack"],
      "hidden_states": ["waiting", "preparing", "mobilising", "committed"],
      "prospect_params": {"lam": 2.1, "gamma": 0.62, "alpha": 0.88, "beta": 0.88, "ref": 0.0}
    }
  ],
  "alliance_snapshot": [
    {"source": "joffrey", "target": "cersei", "strength": 0.85, "betrayal_history": 0,
     "in_coalition": true, "trigger_condition": null},
    {"source": "joffrey", "target": "littlefinger", "strength": 0.40, "betrayal_history": 1,
     "in_coalition": true, "trigger_condition": null}
  ]
}
```

### Character file — `data/characters/<character_id>.json`

```json
{
  "id": "littlefinger",
  "name": "Petyr Baelish",
  "house": "None",
  "seasons_active": [1, 2, 3, 4, 5, 6, 7],
  "state_by_season": {
    "1": {"military_strength": 1.0, "alliance_web": 8.2, "legitimacy": 3.1,
          "resources": 7.5, "threat_exposure": 2.0},
    "4": {"military_strength": 2.0, "alliance_web": 9.1, "legitimacy": 5.5,
          "resources": 8.8, "threat_exposure": 3.5}
  },
  "observable_history": [
    {"season": 1, "episode": 4, "action": "broker_alliance"},
    {"season": 1, "episode": 7, "action": "leak_info"},
    {"season": 2, "episode": 2, "action": "arrange_meeting"}
  ],
  "adversary_model": {
    "actor": "littlefinger",
    "objective": "chaos_as_ladder_to_power",
    "capability": 9.4,
    "trigger_threshold": 3.0,
    "information_set": ["ned_investigating_robert_sons", "cersei_secret"],
    "observable_actions": ["broker_alliance", "leak_info", "arrange_meeting", "threaten", "withdraw"],
    "hidden_states": ["monitoring", "consolidating", "probing", "executing"],
    "prospect_params": {"lam": 1.1, "gamma": 0.85, "alpha": 0.88, "beta": 0.88, "ref": 0.0}
  }
}
```

### Outcome file — `data/outcomes/<turning_point_id>.json`

```json
{
  "turning_point_id": "ned-execution",
  "actual_action": "execute",
  "immediate_effects": [
    "Robb Stark declared King in the North",
    "Northern bannermen mobilised within two weeks",
    "Stannis Baratheon accelerated fleet construction"
  ],
  "terminal_state": "dead",
  "years_elapsed": 2
}
```

---

## Extending the Dataset

### Adding a new turning point

1. Create `data/turning_points/<turning_point_id>.json` following the format above.
2. Set `player` to an existing character ID (must match `turning_points/<tp>.player`).
3. Build `causal_dag.edges` — each edge needs a `strength` between 0 and 1; set `identified: true` if there are no hidden confounders.
4. List all active adversaries in `adversaries`; set their `prospect_params` to Tversky defaults (`lam=2.25, gamma=0.65`) if character-specific calibration is not available.
5. Run `got-oracle list-turning-points <player>` to verify the file loads and validates.

### Adding a new character

1. Create `data/characters/<character_id>.json`.
2. Fill `observable_history` with at least 3 entries for HMM training to be meaningful.
3. Set `adversary_model.hidden_states` and `observable_actions` vocabularies — these must be consistent across all turning points that reference this character.
4. Set `prospect_params.lam` thoughtfully: impulsive characters should be > 2.5; rational manipulators < 1.5.

### Adding an outcome

1. Create `data/outcomes/<turning_point_id>.json` where `turning_point_id` matches the turning point file.
2. Set `actual_action` to one of the `available_actions` in the turning point.
3. Set `terminal_state` to one of: `"dead"`, `"throne"`, `"exiled"`, `"imprisoned"`, `"in_power"`.

If no outcome file exists, `simulator_node` skips `simulation_actual` and only computes `simulation_optimal`.
