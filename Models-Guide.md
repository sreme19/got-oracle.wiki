# Models Guide

A plain-English explanation of every algorithm in `got-oracle` — what it does, why it was chosen, and how it fits into the GoT strategy problem. No prior maths required.

---

## The core problem

You give `got-oracle` a player and a moment in the story. It works backwards from the consequences of that moment and tells you: (1) what was the player's best move, (2) what did they actually do, and (3) why was the gap so large?

The system has to answer these questions without knowing for certain what other characters were planning — just like the characters themselves.

---

## 1. Social Network Analysis — who is actually dangerous?

**The intuition:** In GoT, military strength is not the best measure of threat. Littlefinger has almost no army, but he causes more damage than Gregor Clegane. Why? Because he sits between factions that don't talk to each other, which gives him information and leverage that raw capability can't buy.

**What the model does:** It builds a graph of all relationships at the turning point — who is allied with whom, how strong the bond is, and how many past betrayals have occurred. It then computes:

- **Betweenness centrality:** what fraction of information pathways between other actors run through this one? High betweenness = broker power.
- **Eigenvector centrality:** is this actor connected to other powerful actors? Being adjacent to the powerful amplifies your own power.

The threat score combines these graph measures (80% of the weight) with raw military capability (20%). This correctly ranks Littlefinger as a higher structural threat than most military commanders.

**Why this approach and not just motive × capability?** Motive × capability ignores structure. An actor who is irreplaceable as an information broker is dangerous even with low capability — they can cause cascades by defecting or leaking.

---

## 2. Shapley Values — who is actually valuable to the alliance?

**The intuition:** If Tyrion leaves the Lannister coalition, how much does the coalition lose? If he joined the Stark side, how much would they gain? These are different questions from "how powerful is Tyrion" — they're questions about *marginal contribution*.

**What the model does:** It asks, for every possible ordering in which allies could join the coalition, what does each actor add when they join? The Shapley value is the average of these marginal contributions across all possible orderings.

This answers three useful questions:
- Who is most replaceable? (low Shapley value → disposable)
- Who is most irreplaceable? (high Shapley value → protect at all costs)
- Who has the most to gain by defecting? (defection incentive → who might betray you)

**Why Shapley values and not simpler measures?** Any simpler measure fails at least one fairness axiom. If you just count connections, symmetric actors get different scores. If you just count contributions to the full coalition, you miss the structure of smaller sub-coalitions. Shapley is the unique method satisfying all four axioms.

---

## 3. Hidden Markov Models — what is an adversary actually planning?

**The intuition:** You can't see inside Littlefinger's head. But you can watch what he does: brokering marriages, leaking information, arranging private meetings. These observable actions are symptoms of hidden intentions.

A Hidden Markov Model assumes there is a hidden state (e.g. "monitoring", "consolidating", "probing", "executing") and that each hidden state produces certain observable actions with different probabilities. Littlefinger in "executing" mode is more likely to leak information and arrange meetings than Littlefinger in "monitoring" mode.

**What the model does:** Given Littlefinger's sequence of observable actions across seasons and episodes, it finds the most likely sequence of hidden states — was he already in "executing" mode at Ned's execution, or still "probing"?

The **belief gap** compares what the player assumed about the adversary's state against what the HMM infers. A gap of 0.82 means the player was significantly wrong about where the adversary was.

**Why HMMs and not just tracking intentions directly?** Because canon data only records what characters did, not what they were thinking. HMMs are designed precisely for this: learning hidden state dynamics from observable sequences.

---

## 4. Prospect Theory — why do characters make "irrational" decisions?

**The intuition:** Standard game theory assumes players maximise expected value. This predicts that Joffrey should not have executed Ned — the expected value of honouring the deal was much higher. But Joffrey clearly wasn't maximising expected value.

Prospect Theory (Kahneman & Tversky) says people don't evaluate outcomes in absolute terms. They evaluate them relative to a reference point, and losses hurt much more than equivalent gains. For Joffrey, letting Ned take the black *felt* like a loss of dominance — even though in expected value terms it was far better.

**What the model does:** Each adversary gets a personalised value function with:
- **λ (loss aversion):** Joffrey has λ ≈ 4.0 (losses hurt 4× more than gains); Littlefinger has λ ≈ 1.1 (nearly rational)
- **γ (probability weighting):** small probabilities are overweighted, large ones underweighted — this explains why people fear unlikely catastrophes and underestimate common risks

The model uses these parameters to predict what each adversary will do next — not what a rational actor would do, but what *this character* would do.

**Why Prospect Theory and not rational utility?** Because rational-agent models produce systematically wrong predictions for GoT. The point of the system is to explain why characters made the choices they made. Prospect Theory gives you the failure mode label: "loss aversion", "probability overweighting", or "reference-point bias".

---

## 5. CFR — what is the optimal strategy when adversaries play back?

**The intuition:** If you know Robb Stark will raise bannermen with 94% probability if you execute Ned, you can just pick the action with the best expected outcome against that fixed response. But if you don't know Stannis's plan, and Cersei is also playing adaptively, you need a strategy that can't be exploited by *any* combination of adversary choices — a Nash equilibrium.

**What the model does:** CFR builds a game tree of all possible sequences of player and adversary actions. It then runs thousands of iterations, each time asking: "if I had played action X instead of what I actually played, how much better would I have done?" Actions with high positive regret get played more; actions with high negative regret get played less. Eventually the strategy converges to a point where no adversary can exploit it — a Nash equilibrium mixed strategy.

**When is it used?** CFR is used when there are multiple high-threat adversaries (> 1). For a single adversary, MDP value iteration is used instead — it's much faster when the opponent model is known.

**Why CFR and not MDP for multiple adversaries?** MDP assumes the opponent's strategy is fixed and known. With two or more adaptive adversaries who both have hidden information, you need a solution concept that handles *joint* imperfect information — that's what CFR was built for.

---

## 6. Causal DAG Monte Carlo — what would have happened?

**The intuition:** "What if Joffrey had spared Ned?" is not a prediction question — it's a *counterfactual*. To answer it properly, you can't just condition on "Ned lives" in the historical data. You need to cut the causal chain that led to Ned's death and ask what cascades through from a different starting point.

**What the model does:** The causal DAG records every major causal relationship at the turning point. The `do`-operator from Pearl's causal calculus implements the intervention: it forces the chosen action to fire and removes all incoming edges to it, so we're asking "what happens when I actively *make* this choice" rather than "what happens when this choice happens to be observed."

The Monte Carlo simulation then runs 2,000 random rollouts through the DAG from that intervention point. Each edge fires with probability equal to its strength. The fraction of rollouts that don't reach a death node is P(survival).

**Output:** Two simulation results are compared:
- `simulation_actual`: what happened under the historical action
- `simulation_optimal`: what would have happened under the CFR/MDP optimal action

The survival gain (`Δ = optimal − actual`) shows the cost of the suboptimal decision.

---

## 7. Claude Narrator — what does it all mean?

After all the models run, the full analysis is passed to Claude (`claude-opus-4-5`) with a system prompt that asks it to write a 3-paragraph war-room briefing:

1. What actually happened and why it was suboptimal (numbers included)
2. What the optimal play was and the quantitative case for it
3. Which adversaries posed the real threat and why the player misread them

If no API key is set, a structured template is rendered instead.

---

## Comparison to ipl-oracle

| Aspect | ipl-oracle | got-oracle |
|---|---|---|
| Problem | Pick the best 11 from a squad | Find the optimal action under adversarial uncertainty |
| Adversaries | Partially known, don't adapt mid-game | Fully adaptive, playing back with hidden information |
| Decision model | Expected utility (rational) | Prospect Theory (bounded rational) |
| Strategy algorithm | MILP (single agent) | CFR (Nash equilibrium) or MDP (single adversary) |
| Uncertainty | Form variance, venue conditions | Hidden adversary intentions (HMM) |
| Alliance value | Not modelled | Shapley values |
| Causal reasoning | Not modelled | do-calculus interventions |
| Graph usage | Bipartite batter-bowler matching | Full social network (betweenness, eigenvector) |
