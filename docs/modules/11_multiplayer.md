# 11 · Multiplayer Poker

| Level | Prerequisites | Status |
|---|---|---|
| Research | [07 Heads-Up No-Limit](07_nolimit.md), [09 Value Networks & Search](09_value_nets_search.md) | evaluation helpers implemented |

## Motivation

Two-player zero-sum poker has an unusually clean target. Every Nash equilibrium gives the same game value, equilibrium strategies from different solutions remain compatible, and a best response provides a meaningful exploitability measure. Add a third strategic player and the table can still be constant-sum, but those convenient consequences disappear.

One player’s action can transfer value between two others. A strategy that is harmless against one lineup can be poor in another. Self-play with no-regret learners may approach a correlated object without producing a product of independently deployable Nash strategies. In tournaments, chip payoffs are further transformed by a nonlinear prize structure.

This module explains what remains true, what breaks, and how to evaluate multiplayer agents without compressing all evidence into one misleading win rate.

## What you will learn

- the difference between zero-sum, constant-sum, and general-sum multiplayer games,
- why two-player equilibrium interchangeability and exploitability do not generalize directly,
- how unilateral deviation, NashConv, and coarse correlated equilibrium differ,
- how seat, lineup, and non-transitivity affect bot evaluation,
- how the Independent Chip Model converts tournament stacks into prize equity,
- what population-based training and evaluation can and cannot establish.

## What exactly breaks after two players?

For two-player zero-sum utility $u_1=-u_2$, minimax gives

\[
\max_{\sigma_1}\min_{\sigma_2}u_1
=\min_{\sigma_2}\max_{\sigma_1}u_1=v.
\]

Every equilibrium strategy for player 1 guarantees $v$; every equilibrium strategy for player 2 holds player 1 to $v$. Therefore components from different equilibria can be mixed safely.

With (n\ge3), even if terminal utilities sum to zero, a unilateral deviation changes multiple opponents’ payoffs. There is no single opposing player whose minimization defines your value. Different Nash equilibria can have different payoff vectors, and taking player components from different equilibria need not produce another equilibrium.

!!! note "Nash equilibrium still has a definition"
    It is too strong to say Nash equilibrium “loses meaning.” It still means no player can profit by deviating alone. What is lost is uniqueness of value, component interchangeability, efficient computation, and the simple two-player exploitability interpretation.

## Deviation measures

For strategy profile $\sigma=(\sigma_1,\ldots,\sigma_n)$, player $i$’s unilateral improvement is

\[
\delta_i(\sigma)=
\max_{\sigma_i'}u_i(\sigma_i',\sigma_{-i})-u_i(\sigma).
\]

The sum

\[
\operatorname{NashConv}(\sigma)=\sum_i\delta_i(\sigma)
\]

is zero exactly at a Nash equilibrium. It remains definable in multiplayer games, but computing a full best response can be hard, and dividing by two no longer gives the familiar heads-up exploitability number. A low local-best-response estimate is evidence only relative to the deviations the evaluator searched.

### No-regret learning and correlation

If every player has low external regret, the empirical **joint distribution** of play approaches a coarse correlated equilibrium (CCE). A distribution $q(a)$ over joint actions is a CCE when no player benefits by committing in advance to a fixed alternative action:

\[
\mathbb E_{a\sim q}[u_i(a)]
\ge
\mathbb E_{a\sim q}[u_i(a_i',a_{-i})]
\quad\text{for every }i,a_i'.
\]

The joint distribution may contain correlation across players or time. Independently averaging each player’s strategy destroys that correlation and need not yield a Nash equilibrium. This distinction is easy to miss because in two-player zero-sum games the average marginals are exactly what CFR needs.

## Kingmaking and coalition effects

Imagine three players near the end of a hand. Player A cannot win the pot, but can choose a call or fold that changes whether B or C wins. A’s action is rational according to A’s payoff, yet it “makes” one opponent richer. Across repeated hands, table composition and future incentives can make such effects persistent.

Standard Nash equilibrium protects only against **unilateral** deviations. It does not protect against two opponents coordinating their actions or sharing private information. Coalition resistance requires a stronger model and a precise definition of what coordination is allowed.

## Population evaluation

A single head-to-head score is inadequate for multiplayer bots. Use a matrix or tensor of results across:

- seats and blind positions,
- table sizes and stack depths,
- homogeneous lineups (one bot copied into every seat),
- heterogeneous lineups (one target among several baselines),
- repeated seeds or duplicate deals where possible,
- multiple opponent populations, including deliberately exploitative agents.

### Seat-balanced protocol

For each sampled deal and lineup, rotate agents through seats while holding the underlying randomness fixed. Aggregate per-hand utility with uncertainty intervals. Rotation reduces seat bias; paired randomness reduces variance. In poker, confidence intervals matter because outcome variance is much larger than many strategy differences.

### Ratings and non-transitivity

Elo and Bradley–Terry models assume a mostly one-dimensional latent strength. They are useful summaries, not complete evidence. If A beats B, B beats C, and C beats A, no scalar ranking preserves all three relationships.

Report the payoff matrix beside any rating. A **meta-game** treats each bot as an action and its empirical payoff against another bot as the matrix entry. Solving or analyzing that matrix can reveal cycles and robust mixtures that a leaderboard hides.

## Tournament payoffs and ICM

Cash-game chips are approximately linear utility: winning one chip is worth the same amount regardless of stack. Tournament prize equity is nonlinear because only final ranks receive prizes. The Independent Chip Model (ICM) assumes each player’s probability of finishing first equals their fraction of all chips. Conditional on a winner, remove that player and repeat proportionally for the remaining places.

For stacks $s_1,\ldots,s_n$, total $S$, and prizes $p_1\ge p_2\ge\cdots$, player $i$’s ICM equity can be computed by enumerating finish orders:

\[
\operatorname{ICM}_i
=\sum_{\pi:i\in\pi}
P(\pi\mid s)\,p_{\operatorname{place}_\pi(i)}.
\]

For three players with stacks 50, 30, 20 and prizes 60, 30, 10, player 1 receives first-place probability $0.5$. Their second-place probability is

\[
\frac{30}{100}\frac{50}{70}
+\frac{20}{100}\frac{50}{80}
=0.3393,
\]

and third-place probability $0.1607$. Their ICM equity is

\[
0.5(60)+0.3393(30)+0.1607(10)\approx41.79.
\]

This is less than the 50% prize-pool share suggested by chips because additional chips have diminishing tournament value.

!!! warning "ICM is a model"
    ICM ignores skill differences, position, blinds, future betting opportunities, and deal-making. It is a transparent baseline for prize conversion, not a complete tournament strategy.

## Blueprint plus search

Large multiplayer systems typically combine an offline blueprint with limited real-time search. The blueprint supplies a policy everywhere; search adapts locally to the observed public state. Compared with heads-up safe resolving, multiplayer search has weaker safety guarantees because opponents’ values and responses interact.

Pluribus demonstrated superhuman performance in six-player no-limit Hold’em using a blueprint and real-time search with abstractions and techniques designed for multiplayer scale. The important scientific claim is empirical strength under its evaluation protocol, not that six-player Hold’em was solved.

## What this repository implements

`pokerbot/games/multiplayer.py` supplies a small $n$-player rock-paper-scissors-like payoff function and population round-robin sampling. It is useful for demonstrating lineup effects and cyclic matchups. The browser labs cover payoff vectors, a toy $n$-player tree, ICM, and population ratings.

!!! warning "Educational scope"
    The repository does not implement multiplayer poker CFR, Pluribus, a coalition model, or a statistically complete rating service. The helper’s game is a small pairwise RPS construction; `population_round_robin` samples lineups with replacement and returns simple average scores. Use it to test evaluation ideas, not to make claims about multiplayer Hold’em strength.

## Interactive labs

- [Multiplayer payoffs](../demos/multiplayer-payoffs.html): compare chip shares with ICM prize equity and inspect how risk changes tournament value.
- [N-player game tree](../demos/nplayer-game-tree.html): follow payoff vectors and test why swapping strategy components can fail.
- [Population arena](../demos/population-arena.html): construct cyclic matchups and compare a scalar rating with the full payoff matrix.

## Verification

Run:

```bash
pytest tests/test_multiplayer.py
```

Key invariants and experiments:

- every terminal payoff vector has the intended sum,
- a symmetric strategy population has symmetric expected scores under seat rotation,
- changing the random seed changes samples but not systematic seat means,
- ICM equities sum to the prize pool,
- equal stacks produce equal ICM equities,
- scaling every stack by the same positive constant does not change ICM equity,
- a non-transitive payoff matrix is shown directly rather than forced into a total order.

## Exercises

- **Recall:** Which two-player equilibrium properties disappear in a three-player constant-sum game?
- **Calculate:** Compute all three ICM equities in the 50/30/20 example and verify they sum to 100.
- **Derive:** Show that scaling all stacks by 10 leaves every ICM finish-order probability unchanged.
- **Implement:** Add seat rotation to `population_round_robin` and report paired confidence intervals.
- **Experiment:** Build three deterministic RPS bots with cyclic dominance. Compare Elo ordering with the payoff matrix.
- **Extend:** Compute unilateral deviation gains for a small three-player normal-form game.
- **Critique:** Design an evaluation protocol that distinguishes “strong in a fixed lineup” from “robust across populations.”

## Where this breaks

Population robustness is not the same as maximum profit against the particular opponents at your table. If opponents make persistent mistakes, a fixed equilibrium-like strategy may leave value unclaimed. Modelling those mistakes creates a new tradeoff: exploitation versus exposure to model error and adaptation. That is [Module 12](12_opponent_modelling.md).

## Checkpoint — you are done when…

- you can state the multiplayer Nash definition without claiming Nash is meaningless,
- you can explain why no-regret joint play implies CCE rather than independent Nash strategies,
- you can compute a three-player ICM example,
- you can identify seat bias, lineup dependence, and non-transitivity in an evaluation,
- you can distinguish empirical superhuman play from solving the game.

## Further reading

- Brown and Sandholm, *Superhuman AI for Multiplayer Poker* (Pluribus, 2019).
- Daskalakis, Goldberg, and Papadimitriou, *The Complexity of Computing a Nash Equilibrium* (2009).
- Balduzzi et al., *Open-ended Learning in Symmetric Zero-sum Games* (2019) for population and non-transitive perspectives.
