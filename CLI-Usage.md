# CLI Usage

All `got-oracle` commands, flags, and output format details.

---

## Installation

```bash
cd got-oracle
pip install -e .
got-oracle --help
```

Set `ANTHROPIC_API_KEY` for the Claude-powered narrative (optional — template fallback is used otherwise).

---

## Commands

### `run` — Full oracle pipeline

```bash
got-oracle run <player> <turning_point> [OPTIONS]
```

Runs the complete 8-node pipeline and renders all output tables.

**Arguments:**

| Argument | Description |
|---|---|
| `player` | Character ID (e.g. `joffrey`, `cersei`, `tyrion`) |
| `turning_point` | Turning point ID (e.g. `ned-execution`, `red-wedding-setup`) |

**Options:**

| Flag | Description |
|---|---|
| `--action TEXT`, `-a TEXT` | Force a specific action instead of finding the optimal |
| `--json` | Output raw JSON instead of Rich tables |

**Examples:**

```bash
# Full analysis — what should Joffrey have done?
got-oracle run joffrey ned-execution

# What-if — what happens if Joffrey spares Ned?
got-oracle run joffrey ned-execution --action honour_deal_nights_watch

# Raw JSON output for scripting
got-oracle run joffrey ned-execution --json | jq '.strategy.mixed_strategy'
```

**Output sections rendered:**

| Section | Description |
|---|---|
| Oracle Analysis panel | Claude narrative (or template) |
| Strategy table | Mixed strategy distribution, optimal action marked |
| Monte Carlo Simulation | Actual vs optimal: P(survival), 95% CI, P(throne), modal outcome |
| Threat Landscape | Top 6 actors by threat score, betweenness, eigenvector |
| Adversary Responses | Most likely action per adversary, probability, timing, Prospect Theory utility |
| Belief Accuracy | Player's assumption vs HMM inference, gap score |
| Shapley Values | Top 8 coalition members by φᵢ, defection incentives |

**Exit codes:**

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Fatal error (turning point not found, player mismatch, etc.) |

---

### `list-turning-points` — List available turning points

```bash
got-oracle list-turning-points [PLAYER]
```

**Arguments:**

| Argument | Default | Description |
|---|---|---|
| `player` | None | Filter by player ID; omit to list all |

**Examples:**

```bash
# All turning points
got-oracle list-turning-points

# Only Joffrey's turning points
got-oracle list-turning-points joffrey
```

**Output:** Rich table of turning point IDs.

---

### `show-strategy` — Strategy table only

```bash
got-oracle show-strategy <player> <turning_point>
```

Runs the full pipeline but only displays the strategy table and mode/optimal action summary. Faster to read than the full `run` output.

**Example:**

```bash
got-oracle show-strategy cersei purple-wedding
```

---

## Output Format Details

### Strategy table

Columns: `Action`, `Probability`, `Optimal?`

Rows sorted by probability descending. The `✓` in `Optimal?` marks the argmax.

If mode is `cfr`, the caption shows the exploitability value (distance from Nash equilibrium; 0 = exact Nash).

### Monte Carlo simulation table

Two rows: `Actual` (what the player did) and `Optimal` (what they should have done).

The caption shows the survival gain: `Δ survival if optimal: +59.1%`.

If no outcome file exists for the turning point, the `Actual` row is absent.

### Belief accuracy table

Color-coded gap column:
- Green: gap < 0.2 (player had an accurate read)
- Yellow: gap 0.2–0.5 (moderate miscalibration)
- Red: gap > 0.5 (significantly wrong belief)

### JSON output structure

`--json` flag serialises the full `OracleState` after the pipeline completes. All Pydantic models are converted via `.model_dump()`.

```bash
# Extract survival gain
got-oracle run joffrey ned-execution --json | jq '
  (.simulation_optimal.p_survival - .simulation_actual.p_survival) * 100
  | round
  | tostring + "pp survival gain"'

# Get the optimal action
got-oracle run joffrey ned-execution --json | jq '.strategy.optimal_action'

# List all adversary response probabilities
got-oracle run joffrey ned-execution --json | jq '.adversary_responses[] | {actor, action, probability}'

# Show Shapley values sorted
got-oracle run joffrey ned-execution --json | jq '.shapley.values | to_entries | sort_by(-.value)'
```

---

## Environment Variables

| Variable | Description |
|---|---|
| `ANTHROPIC_API_KEY` | Enables Claude narrative in `narrator_node`. If absent, template fallback is used. |

---

## Data file conventions

| Character ID format | Example |
|---|---|
| lowercase, hyphens | `joffrey`, `robb-stark`, `petyr-baelish` |

| Turning point ID format | Example |
|---|---|
| lowercase, hyphens, descriptive | `ned-execution`, `red-wedding-setup`, `purple-wedding` |

Action IDs within a turning point must be snake_case strings, consistent across the turning point JSON and any `--action` flags.
