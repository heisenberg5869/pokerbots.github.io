# 10 · Pot-Limit Omaha

| Level | Prerequisites | Status |
|---|---|---|
| Advanced | [05 Limit Hold’em](05_limit_holdem.md), [09 Value Networks & Search](09_value_nets_search.md) | evaluator and equity lab implemented |

## Motivation

Pot-Limit Omaha (PLO) looks like Hold’em with two extra hole cards. That description hides the two changes that dominate both strategy and software:

1. every player receives four private cards, creating many more blockers and possible draws;
2. a showdown hand must use **exactly two** hole cards and **exactly three** board cards.

The extra cards expand the hidden state, while the exact-use rule makes familiar Hold’em shortcuts wrong. A board containing four hearts does not let a player make a flush with one heart in hand. A paired board does not automatically let pocket aces “play the board.” Evaluation, equity sampling, abstraction, and search must all encode the Omaha rule directly.

## What you will learn

- how to enumerate and rank every legal Omaha showdown hand,
- why four hole cards create six two-card components rather than one “hand,”
- how blockers, wraps, redraws, and nut potential affect equity,
- how to compute pot-limit raise bounds,
- how to build an auditable Monte Carlo equity estimator,
- why PLO abstractions need more than Hold’em-style current hand strength.

## The exact-use rule

With four hole cards $H$ and five board cards $B$, a legal showdown candidate is

\[
C=h\cup b,\qquad h\in {H\choose2},\quad b\in {B\choose3}.
\]

There are

\[
{4\choose2}{5\choose3}=6\times10=60
\]

five-card candidates on a complete board. Evaluate each with an ordinary five-card evaluator and take the maximum rank tuple.

```python
best = max(
    evaluate_five(hole_pair + board_triple)
    for hole_pair in combinations(hole, 2)
    for board_triple in combinations(board, 3)
)
```

This brute-force method is fast enough for teaching, tests, and moderate simulations. Production evaluators precompute or encode ranks more aggressively, but the legal candidate set must remain identical.

### Three common traps

**One-card flush.** Board: A♥ 8♥ 6♥ 3♥ K♣. Hole: Q♥ J♠ 9♦ 2♣. You cannot make a flush: using Q♥ plus any second hole card and exactly three board cards gives at most four hearts.

**Board straight.** Board: 5♣ 6♦ 7♠ 8♥ 9♣. Hole: A♠ A♦ K♣ K♦. You cannot simply play the five-card straight on the board because exactly two hole cards must be used. Your legal hand contains A-A plus three board cards.

**Three hole cards.** Hole: A♠ K♠ Q♠ J♠. Board: 10♠ 2♠ 3♦ 4♥ 5♣. A-K-Q-J-10 is not available: it uses four hole cards. The best candidate always contains two hole and three board cards.

## Four cards mean six components

A four-card holding contains ({4\choose2}=6) unordered hole-card pairs. A useful hand has components that cooperate: a pair plus nut-suit cards, connected ranks producing multiple straight draws, or a made hand with redraws. A “dangler” is a card that contributes little to those pairwise combinations.

This does **not** mean the hand has six independent Hold’em hands. All components share cards, face the same opponent range, and are correlated by the board. Adding their individual equities double-counts outcomes.

### Wraps and redraws

A wrap is a straight draw with more completing ranks than a Hold’em open-ended draw. Count **distinct unseen cards**, not verbal draw names: the same river card can complete several internal combinations but is still one out.

PLO equities often run closer because made hands face powerful redraws. A current straight may be behind a higher straight draw or vulnerable to a flush redraw. Consequently, a compact feature such as “made-hand rank” loses much more future information than it does in a simpler game.

### Nut potential and blockers

The nuts are the best legal hand possible on the current board. Nut potential matters because dominated flushes and low straights can lose large pots. Holding A♥ on a two-heart board blocks the nut-flush draw; holding two hearts is required to *make* a heart flush by showdown.

Blockers change both card availability and the credibility of betting ranges. A solver must capture card removal in the opponent range, not merely add a “blocker bonus” to hand strength.

## Pot-limit betting

“Pot limit” does not mean “the raise increment equals the pot before calling.” Let $P$ be the pot **including the opponent’s outstanding wager**, and let $C$ be the amount to call. After calling, the pot is $P+C$. The player may then raise by at most that amount, so their maximum total contribution on the action is

\[
C+(P+C)=P+2C.
\]

Example: 100 is in the pot before the opponent bets 50. The pot including that bet is now $P=150$, and $C=50$. Calling makes 200; the maximum additional raise is 200; the player may therefore put in 250 total, usually announced as “raise to 250.” If an engine stores the pot **before** the outstanding wager, add that wager before applying the formula. Different APIs store `pot` at different moments, so test a hand-worked sequence rather than copying a formula blindly.

!!! note "Engine rule"
    Define one invariant: whether `pot` includes outstanding wagers. Derive the bound from “call first, then raise up to the resulting pot” in that representation. Most pot-limit bugs are accounting bugs, not poker-theory bugs.

## Equity estimation

Against fixed hole cards and a partial board:

1. validate that no known card is duplicated;
2. remove all known cards from the deck;
3. sample enough unseen board cards to reach five;
4. evaluate both hands with the exact two-plus-three rule;
5. score a win as 1, tie as (1/2), and loss as 0;
6. average the scores.

If (X_k\in\{0,1/2,1\}), the estimator is

\[
\hat e=\frac1N\sum_{k=1}^N X_k.
\]

An approximate standard error is $s/\sqrt N$, where $s$ is the sample standard deviation. Reporting 53.27% from 2,000 samples without an uncertainty interval implies false precision. With binary-like variance near its maximum, 2,000 samples can still have a roughly one-percentage-point standard error.

For small remaining boards, enumerate every completion exactly. For opponent ranges, sample holdings with the correct weights **after** removing hero and board cards. Rejection sampling is simple but can waste work when ranges are narrow.

## Abstraction and solving consequences

Preflop PLO has ({52\choose4}=270{,}725) unordered four-card holdings, compared with ({52\choose2}=1{,}326) Hold’em holdings. Suit isomorphisms reduce both numbers, but PLO remains much larger and its strategically relevant relationships are richer.

A useful state representation may need:

- current made-hand rank,
- nut rank and distance from the nuts,
- flush-draw and nut-flush blockers,
- straight outs, nut outs, and redraws,
- board pairing and texture,
- equity distribution against a range, not just mean equity,
- stack-to-pot ratio and legal pot-limit actions.

Clustering only by present equity merges hands with very different future distributions. A bare top set and top set with nut-flush redraw may have similar current equity but should not share every continuation strategy.

## What this repository implements

`pokerbot/eval/omaha.py` contains:

- `evaluate_omaha(hole, board)`, which enumerates all 60 legal candidates on a complete board;
- `omaha_equity(hole0, hole1, board, n_sim, seed)`, which completes a partial board by Monte Carlo;
- `random_omaha_hand`, a small deal generator.

The evaluator delegates five-card ranking to the shared Hold’em evaluator, a good separation of concerns: Omaha chooses legal five-card subsets; the five-card evaluator ranks them.

!!! warning "Educational scope"
    This module implements showdown evaluation and fixed-hand equity, not a complete pot-limit game engine or PLO solver. The browser lab’s random-deal equity is a demonstration, not a preflop strategy chart. Multiway side pots, weighted ranges, action abstraction, and production-speed enumeration remain extensions.

## Interactive labs

- [Hand builder](../demos/plo-hand-builder.html): construct hole and board cards and see which legal two-plus-three candidate wins.
- [Combination counter](../demos/plo-combination-counter.html): connect the 6 hole pairs and 10 board triples to 60 candidates.
- [Equity lab](../demos/plo-equity-lab.html): run Monte Carlo samples and interpret sampling noise.
- [Hold’em failure lab](../demos/plo-failure-lab.html): test one-card flushes, board-only hands, and illegal hole-card counts.

## Verification

Run:

```bash
pytest tests/test_omaha.py tests/test_hand_eval.py
```

High-value tests include:

- rejecting hole or board arrays of the wrong length,
- a four-flush board with only one matching hole card does not make a flush,
- changing the third hole card used by a naive evaluator cannot affect the legal Omaha result,
- permuting hole or board order leaves the rank unchanged,
- equity is reproducible with a fixed seed,
- swapping hero and villain gives equities that sum to one, including split ties.

## Exercises

- **Recall:** Why are there 60 legal candidates on a complete board?
- **Calculate:** How many unordered four-card holdings are compatible with a fixed five-card board?
- **Implement:** Return not only the best rank but also the winning hole pair and board triple.
- **Test:** Write one example for each of the three common traps above.
- **Experiment:** Plot the same matchup’s estimated equity and confidence interval at 100, 1,000, and 10,000 samples.
- **Extend:** Accept a weighted opponent range and renormalize it after card removal.
- **Design:** Propose a feature vector that distinguishes a made straight with no redraw from the same straight with a nut-flush redraw.

## Where this breaks

Even a correct heads-up PLO evaluator says little about six-player incentives. With three or more strategic players, payoffs remain constant-sum at the table level but two-player zero-sum equilibrium guarantees no longer transfer cleanly. Tournament prizes add another nonlinearity. [Module 11](11_multiplayer.md) develops those multiplayer issues.

## Checkpoint — you are done when…

- you can reject illegal “play the board” and one-card-flush interpretations,
- you can enumerate the 60 legal showdown candidates,
- you can explain why six hole pairs are correlated rather than independent,
- you can estimate equity with an uncertainty statement,
- you can derive a pot-limit raise from the engine’s pot-accounting convention.

## Further reading

- The Poker TDA and cardroom rules for exact pot-limit raise procedures.
- Standard combinatorics and Monte Carlo references for range enumeration and confidence intervals.
- The source and tests in `pokerbot/eval/omaha.py` for this course’s executable specification.
