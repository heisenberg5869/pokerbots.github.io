# 09 · Value Networks & Search

| Level | Prerequisites | Status |
|---|---|---|
| Advanced | [07 Heads-Up No-Limit](07_nolimit.md), [08 Deep CFR](08_deep_cfr.md) | educational implementation |

## Motivation

A blueprint strategy can cover the whole game coarsely, but a particular hand only visits a tiny part of that game. Search spends extra computation on the situation that actually occurred. In chess, a search node is a visible board. In poker, the public board and betting history do not determine the state: each player may hold many private hands with different probabilities.

The correct search state is therefore not “my hand plus the board.” It is a **public state plus a joint belief over private information**. Depth-limited search expands public actions for a few rounds, solves the resulting imperfect-information subgame, and asks a learned value function to summarize everything beyond the boundary.

This chapter develops that pipeline and, just as importantly, the safety conditions that prevent search from inventing information or becoming exploitable at the cutoff.

## What you will learn

- how a public belief state differs from a player’s private observation,
- how actions update hand ranges through Bayes’ rule,
- why a poker value function returns values for ranges rather than one scalar board evaluation,
- how depth-limited solving combines CFR with leaf values,
- why naive one-player lookahead leaks information and overfits the opponent,
- how to evaluate search depth, value error, and compute on the same axes.

## Public belief states

Let $S$ contain public information: board cards, pot, stacks, player to act, and public action history. Let $h=(h_1,h_2)$ be a compatible assignment of private hands. A public belief state is

\[
\beta=(S,\mu), \qquad \mu(h)=P(h\mid S).
\]

Impossible deals have probability zero because cards cannot be duplicated. The marginal range for player $i$ is obtained by summing the joint belief over the other player’s hand. A joint distribution is the safest conceptual object because card removal correlates the two ranges.

!!! warning "Public does not mean complete"
    Both players can reconstruct the public belief from the public action history and the common strategy model. A player’s actual hole cards are **not** appended to the shared belief state. Doing that before solving would let the search choose a different public strategy depending on hidden information that the opponent cannot observe.

### Bayesian range update

If player $i$ takes public action $a$, compatible hands are reweighted by the likelihood of that action:

\[
\mu'(h)=
\frac{\mu(h)\,\sigma_i(a\mid I_i(h))}
{\sum_{h'}\mu(h')\,\sigma_i(a\mid I_i(h'))}.
\]

Suppose a range is 40% strong and 60% weak. The model bets 75% of strong hands and 20% of weak hands. After observing a bet,

\[
P(\text{strong}\mid\text{bet})=
\frac{0.40(0.75)}{0.40(0.75)+0.60(0.20)}
=0.714.
\]

The action is evidence, not proof. If the strategy never bluffs, the update becomes nearly certain—and also brittle if that model is wrong.

## What value must a network predict?

At a search leaf, play is not over. The value function must summarize the continuation under some policy or equilibrium concept. In a heads-up zero-sum game, a useful public-state value maps the belief to a vector of counterfactual values, one for each possible private hand of each player:

\[
V_\theta(\beta)
=\big(v_1(h_1\mid\beta),v_2(h_2\mid\beta)\big).
\]

Returning only one scalar expected payoff discards the hand-by-hand incentives that the subgame solver needs. Two leaves can have the same average value but very different bluffing and calling incentives.

The value target also needs a clear meaning. It may estimate continuation value under the blueprint, under equilibrium continuation play, or under a particular resolving procedure. Mixing those meanings in one dataset produces a network that can fit numerically while being strategically incoherent.

## Depth-limited solving

Given root belief $\beta_0$ and depth $d$:

1. Generate legal public actions, chance outcomes, and information sets down to depth $d$.
2. Carry reach probabilities or beliefs along every branch.
3. At a terminal node, use the actual payoff.
4. At a depth boundary, query $V_\theta(\beta_{\text{leaf}})$.
5. Run several CFR iterations inside this truncated game.
6. Play the root action from the solved average strategy.
7. After observing the real action or card, update the belief and solve again.

If $d=0$, the agent trusts the value network completely. Increasing $d$ can correct local network errors because more consequences are represented explicitly, but it grows the tree and eventually becomes too slow.

### A numerical leaf example

At a decision node, suppose checking leads directly to a value-net estimate of $+0.10$. Betting creates two opponent responses: fold with model probability 0.45 for payoff $+1.0$, or call with probability 0.55 and leaf value $-0.35$:

\[
Q(\text{bet})=0.45(1)+0.55(-0.35)=0.2575.
\]

Naive one-ply search chooses bet. But if the opponent can respond optimally rather than according to the fixed model, that 0.45 is endogenous: your betting range changes their best response. An imperfect-information solver must solve both players’ mixed strategies together instead of maximizing each private hand independently.

## Safe re-solving

Re-solving a subgame in isolation can make the opponent worse off at its root than the original blueprint promised them. They may then exploit the discontinuity by steering into the subgame. Safe subgame solving constrains or augments the subgame so the opponent retains an option corresponding to their blueprint counterfactual value.

The intuition is a contract:

> Improve your play locally, but do not withdraw the continuation value the opponent could rely on before the re-solve.

This is why a poker search boundary needs **counterfactual values**, not just win probability or hand strength. Continual resolving repeats the process after each public transition while maintaining compatible beliefs and opponent-value guarantees.

## Training the value network

A self-play loop alternates between search and learning:

```text
initialize value network V
repeat:
    generate public belief states by self-play
    solve deeper or to terminal from sampled states
    store (belief features, counterfactual value targets)
    train V on a replay sample
    evaluate a frozen snapshot against prior snapshots and baselines
```

Useful features include public cards, normalized pot and stack sizes, legal-action context, and a representation of both ranges. The network must respect impossible-card masks. For variable-sized ranges, implementations often use permutation-aware encoders or a canonical hand ordering.

Training loss alone is weak evidence. A small error on a frequently reached, strategically sensitive leaf may matter more than a larger error on an irrelevant one. Evaluate root strategy error, exploitability on tractable games, and head-to-head performance against frozen policies.

## Failure modes

### Belief leakage

The opponent’s hidden card, a future board card, or a feature derived from them enters the network input. Validation can look excellent because the prediction task was made illegally easy. Audit features by asking whether the acting player and the public observer could compute each one.

### Off-tree actions

The live opponent chooses a bet size absent from the search tree. Rounding it to the nearest abstraction can distort pot odds and range likelihoods. Better responses include adding the observed action, translating it with an explicit value adjustment, or rebuilding a local tree.

### Value exploitation

Search finds leaves where the network is systematically overoptimistic and steers toward them. Deeper search may worsen this if it gives the solver more ways to select adversarial prediction errors. Test on out-of-distribution beliefs and compare network values with deeper solves.

### Belief collapse

Repeated updates with a model that assigns tiny likelihood to the observed action can concentrate almost all mass on a few hands. Probability floors make the arithmetic stable but change the model. Log the normalizing constant and effective range size.

### Compute mismatch

A deeper search appears stronger because it used more node evaluations and wall-clock time. Plot quality against both depth and compute. Search depth alone is not a fair budget.

## What this repository implements

`pokerbot/solvers/value_search.py` is a compact Kuhn value-agent demonstration. It creates features, generates rollout targets, trains `pokerbot/nn/value.py`, and performs one-ply action selection. The browser labs expose beliefs, leaf error, and depth tradeoffs.

!!! warning "Educational scope"
    The Python agent is **ReBeL-style in motivation, not a ReBeL reproduction**. Its rollout generator and terminal logic are deliberately approximate, its value is scalar, and `search_action` greedily compares one-ply network predictions. It does not implement public-belief CFR, safe resolving, or a poker-scale self-play system. The gap is made explicit so the code is not mistaken for a stronger result than it is.

The right use of this implementation is to trace data flow and then replace one simplification at a time while tests protect the surrounding interfaces.

## Interactive labs

- [Belief-state explorer](../demos/belief-state-explorer.html): change priors and action likelihoods, then inspect posterior ranges.
- [Search-tree lab](../demos/search-tree-lab.html): vary depth and leaf estimates; watch explicit search trade computation for network error.
- [Value-network lab](../demos/value-network-lab.html): fit a small approximator and probe interpolation and out-of-distribution behavior.

Try each lab in prediction-first order: state which range or action should move, change one control, and explain the result without referring only to the graph.

## Verification

Run:

```bash
pytest tests/test_value_search.py
```

For belief and search code, add invariants before optimizing:

- posterior probabilities are finite, non-negative, and sum to one,
- incompatible private hands remain at zero probability,
- a likelihood of one for every hand leaves the prior unchanged,
- terminal leaves use exact payoffs rather than the network,
- legal actions alone receive probability,
- deeper search matches a full tabular solve on a tiny game when leaf values are exact.

A strong experiment injects controlled leaf noise. Compare root decision error at depths 0, 1, and 2 using the same total number of evaluated leaves. This separates “search corrects error” from “more compute helps.”

## Exercises

- **Recall:** Why is the public board plus your own hand not a public belief state?
- **Calculate:** Recompute the worked Bayesian update after changing the weak-hand bet frequency from 20% to 40%.
- **Implement:** Represent all compatible Kuhn private deals as a normalized joint belief and update it after an action.
- **Inspect:** List every feature passed to `KuhnValueAgent.value`. Which strategic quantities are absent?
- **Experiment:** Add a constant bias to every leaf versus a hand-dependent bias. Which changes the root strategy more?
- **Extend:** Replace greedy one-ply selection with a small simultaneous-move solve at the boundary.
- **Audit:** Design a test that would fail if an opponent’s hidden card leaked into a public feature vector.

## Where this breaks

Belief-state search is already demanding in two-card Hold’em. Pot-Limit Omaha gives each player four private cards and requires exactly two of them at showdown. The number of compatible private holdings, draws, and blockers grows sharply, making both belief representation and leaf evaluation more expensive. [Module 10](10_plo.md) studies that combinatorial jump.

## Checkpoint — you are done when…

- you can write a public belief state and perform its Bayesian update,
- you can explain why useful poker leaf values are range-indexed counterfactual values,
- you can distinguish depth-limited solving from greedy one-ply lookahead,
- you can name the safety problem in isolated subgame re-solving,
- you can describe the exact limitations of the repository’s value-search demo.

## Further reading

- Brown et al., *Combining Deep Reinforcement Learning and Search for Imperfect-Information Games* (ReBeL, 2020).
- Moravčík et al., *DeepStack: Expert-Level Artificial Intelligence in Heads-Up No-Limit Poker* (2017).
- Brown and Sandholm, *Safe and Nested Subgame Solving for Imperfect-Information Games* (2017).
