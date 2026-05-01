# got-oracle Documentation

Game of Thrones strategy oracle. You give it a player and a turning point; it tells you the optimal strategy, what they did wrong, and the single move that would have changed the outcome.

---

## Navigation

### For everyone

| Page | What it covers |
|---|---|
| [CLI Usage](CLI-Usage) | All commands, flags, and output formats |
| [Models Guide](Models-Guide) | Plain-English explanation of every algorithm — no maths required |
| [Glossary](Glossary) | Game theory, ML, and GoT domain terms |

### For data contributors

| Page | What it covers |
|---|---|
| [Schema Reference](Schema-Reference) | Every data model, JSON file format, and how to add turning points, characters, and outcomes |

### For engineers

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Layer stack, LangGraph topology, module dependency map, data flow |
| [Multi-Agent System](Multi-Agent-System) | All 8 nodes with input/output contracts, OracleState key ownership, routing logic |
| [Technical Reference](Technical-Reference) | All 7 algorithms — SNA, Shapley, HMM, Prospect Theory, CFR, MDP, Causal DAG Monte Carlo — with full mathematical formulations |

---

## How it works in three sentences

`got-oracle run joffrey ned-execution` loads the turning point from disk, builds the alliance network and causal DAG, and passes both through an 8-node LangGraph pipeline. Social network analysis and Shapley values rank threats and alliance value; HMMs infer adversary hidden intentions; Prospect Theory models bounded-rational adversary best-responses; CFR or MDP finds the Nash-optimal mixed strategy; causal DAG Monte Carlo compares P(survival) under the actual vs optimal action. The output is a Rich table suite covering strategy, simulation, threats, belief gaps, and an optional Claude-written war-room brief.

---

## Quick links

- **Source:** `github.com/sreme19/got-oracle`
- **API key:** `ANTHROPIC_API_KEY` env var (optional — narrative only)
- **Data:** `got_oracle/data/turning_points/`, `characters/`, `outcomes/`
- **Key distinction from ipl-oracle:** LangGraph `StateGraph` with parallel fan-out + conditional routing, not a sequential orchestrator; CFR for Nash equilibria, not MILP for single-agent selection
