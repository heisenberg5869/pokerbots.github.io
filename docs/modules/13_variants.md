# 13 · Custom Poker Variants

| Level | Prerequisites | Status |
|---|---|---|
| Research | Modules 00–12 | declarative skeleton implemented |

## Motivation

Poker is a family of games, not one ruleset. Change who sees a card, add an auction, alter the deck, allow a new bet, or reward a side objective and you change the game tree. A Hold’em policy cannot be assumed to transfer because legal histories, information sets, chance probabilities, and payoffs may all be different.

Custom variants are a useful engineering stress test. If the game implementation cleanly separates rules from solvers, CFR and evaluation code should operate on a shared game interface. If Hold’em assumptions are scattered through the solver, every new rule becomes a risky rewrite.

This module develops a disciplined path from a verbal rule to an executable extensive-form game.

## What you will learn

- how to translate a rules document into states, actions, chance events, observations, and utilities,
- why an information-set key is part of the mathematical specification,
- how reveal, peek, auction, wild-card, and payoff rules alter the tree in different ways,
- how to estimate growth before attempting to solve,
- how to test conservation, recall, and information invariants,
- how to choose between configuration, composition, and custom state logic.

## Start with the game tuple

An extensive-form game can be described by

\[
G=(N,H,Z,P,A,f_c,\mathcal I,u),
\]

where $N$ is the player set, $H$ histories, $Z$ terminal histories, $P(h)$ the actor, $A(h)$ legal actions, $f_c$ chance probabilities, $\mathcal I$ information partitions, and $u(z)$ terminal utilities.

A rules change should identify which components move. Examples:

| Rule change | Directly changes | Secondary effects |
|---|---|---|
| add one private card | chance outcomes, observations | more information sets and showdown combinations |
| reveal one opponent card | observations, information sets | beliefs and strategic action frequencies |
| add a pot auction | actions, histories, payoffs | continuous action abstraction and stack accounting |
| make deuces wild | showdown utility | equity, blockers, hand abstraction |
| award a bounty | terminal utility | incentives can become non-zero-sum by player pair |

“Use CFR on the new rules” is only meaningful after all of these objects are defined.

## State versus observation

The full state may contain every private card and random outcome because the engine needs them to advance play. An information-set key must contain only what the acting player remembers and is allowed to observe.

For player $i$, a robust key is a canonical encoding of

\[
I_i(h)=\big(\text{private observation}_i,
\text{public observation},
\text{remembered own actions}\big).
\]

Two histories belong to the same information set when player $i$ cannot distinguish them. Accidentally including the opponent’s card gives the solver illegal information. Accidentally omitting a public reveal forces distinct decisions to share one strategy.

### Perfect recall

CFR’s standard guarantees assume perfect recall: a player never forgets information previously observed or their own prior actions. A compact key that drops an earlier peek result violates this assumption even if the current public state looks identical. Include persistent private observations explicitly.

## Worked variant: Sneak Peek Hold’em

Consider heads-up Hold’em with one extra action: once per hand, at a designated decision point, a player may pay $c$ chips to see one randomly selected opponent hole card. A complete specification must answer:

1. When is peek legal—before betting, on any street, or exactly once at a fixed node?
2. Is the seen card selected by the player or by chance?
3. Does the opponent learn that a peek occurred? Do they learn which card was exposed?
4. Is the observation remembered for the rest of the hand?
5. Can both players peek? What if a stack cannot pay $c$?
6. Where do the paid chips go, and how do folds or ties settle them?

Assume the peek action is public, the revealed card identity is private to the peeker, chance chooses uniformly between the opponent’s two cards, and the fee enters the pot. Then a peek creates:

- a public action branch `peek`,
- a chance node with two nominal outcomes,
- two private observations for the peeker,
- a public “peek used” flag affecting future legality,
- updated pot and stack values,
- different information sets for the peeker but possibly the same public state for the opponent.

If both opponent cards have the same rank, canonicalization may merge strategically equivalent observations, but suit blockers can prevent a naive merge.

## A declarative rule schema

Configuration is appropriate for parameters whose semantics the engine already understands:

```yaml
name: Sneak Peek Holdem
players: 2
deck: standard-52
hole_cards: 2
community_streets: [0, 3, 1, 1]
betting: no-limit
special_actions:
  - name: peek
    timing: flop-before-action
    uses_per_player: 1
    cost: 1.0
    public_action: true
    private_observation: one_random_opponent_card
showdown: holdem
utility: net_chips
```

A config should be validated before tree generation. Counts must be non-negative, enough cards must exist, action timings must reference real phases, and the utility rule must return one payoff per player.

Configuration alone is not magic. A new observation mechanism still needs transition and information-key code. Treat unknown keys as errors rather than silently ignoring them.

## Tree-size estimation

A rough upper bound multiplies chance and action branching along a path:

\[
|Z|\lesssim
\left(\prod_{r\in\text{chance}}b_r\right)
\left(\prod_{t\in\text{decisions}}a_t\right).
\]

This overcounts early folds, illegal actions, transpositions, and suit symmetries, but it is useful for rejecting impossible designs. A public binary option at $k$ distinct decision points can multiply the action-history count by as much as $2^k$. A private reveal may multiply information sets even when the public tree barely changes.

Estimate at least four quantities separately:

- terminal histories,
- decision nodes,
- information sets per player,
- maximum legal actions at one information set.

CFR memory scales with information sets times actions, while full-tree traversal time scales with nodes. Those are not interchangeable estimates.

## Implementation architecture

A reusable game layer should provide:

```text
is_terminal(state)
returns(state)
is_chance(state)
chance_outcomes(state)
current_player(state)
legal_actions(state)
child(state, action)
info_set_key(state, player)
```

Keep showdown evaluation, betting rules, observation construction, and utility calculation in separate components where possible. A wild-card variant should replace the evaluator without rewriting betting. A new betting structure should not alter card dealing.

### Canonicalization

Many deals are equivalent under suit permutation. Canonical keys can merge them, but only when the permutation preserves every relevant observation and rule. A suit matters when it was publicly named, privately revealed, or used by a suit-specific bonus. Canonicalization needs property tests, not intuition.

## Validation before solving

### Structural invariants

- every nonterminal state is exactly one of chance or player decision;
- every listed action has a valid child;
- chance probabilities are non-negative and sum to one;
- terminal states have no legal actions;
- play cannot continue forever unless the rules explicitly allow cycles.

### Accounting invariants

- cards are unique and the deck is conserved;
- stacks, pot, fees, and payouts reconcile;
- net-chip utilities sum to zero in a closed cash game;
- side rewards change the intended sum explicitly rather than accidentally.

### Information invariants

- changing an unobserved opponent card does not change the acting player’s key;
- changing a remembered peek result does change the peeker’s key;
- public action history is represented consistently;
- perfect recall holds for the chosen abstraction.

### Regression game

Disable every optional rule and compare generated behavior with the base game: legal action sequences, chance counts, terminal payoffs, and information-set keys. This is stronger than checking only that a config prints the same labels.

## What this repository implements

`pokerbot/games/variant.py` defines `VariantConfig`, a shared `VariantGame`/`VariantState` interface, and a `SneakPeekHoldem` configuration. `describe()` exposes normalized rule fields. The browser tools let you manipulate rules and estimate coarse growth.

!!! warning "Skeleton, not playable variant"
    The current `VariantState` is deliberately a stub: its start state has no legal actions, chance outcomes are empty, and `child` moves directly to a zero-payoff terminal. `SneakPeekHoldem` currently declares `peek_allowed=True`; it does **not** implement dealing, betting, peeking, or showdown. The module is an architectural starting point, and the tests verify that limited contract rather than a solved custom game.

Calling this out is essential: configuration metadata is not an extensive-form implementation until transitions, observations, and utilities exist.

## Interactive labs

- [Rules builder](../demos/variant-rules-builder.html): change one rule at a time and inspect which game components must change.
- [Variant card](../demos/variant-card.html): produce a compact, reviewable rules specification.
- [Tree estimator](../demos/variant-tree-estimator.html): test branching assumptions before building the game.

## Verification

Run:

```bash
pytest tests/test_variant.py
```

Then grow the tests with the implementation:

- invalid configs fail with specific messages,
- base configuration reproduces a known small game,
- peeking creates the intended private observation but no information leak,
- every chance distribution normalizes,
- card and chip conservation hold across randomly generated histories,
- isomorphic deals map to one key only when their legal continuations and payoffs match,
- CFR on a tiny variant produces a lower deviation measure as iterations increase.

Property-based generation is especially valuable: random legal histories find state-transition combinations that hand-written examples miss.

## Exercises

- **Recall:** Which game-tuple components change when one private card becomes public?
- **Specify:** Answer all six ambiguity questions for Sneak Peek Hold’em before writing code.
- **Inspect:** Explain why the current `SneakPeekHoldem` class is not yet a playable game.
- **Implement:** Add a complete chance deal and one public decision to a tiny custom-card game.
- **Test:** Write a no-information-leak property for an unobserved opponent card.
- **Estimate:** Compare the node and information-set growth caused by a public coin flip versus a private one.
- **Extend:** Implement a paid peek in Kuhn poker first, solve it, and measure how the fee changes game value.

## Where this breaks

A custom game can be internally correct without being tractable, strategically interesting, or solved. Conversely, a system can play strongly without establishing an equilibrium guarantee. The final module separates formal solution claims, empirical strength, engineering scale, and open research questions.

## Checkpoint — you are done when…

- you can translate a verbal rule into the affected extensive-form components,
- you can design an information-set key without leakage or forgetting,
- you can estimate nodes and information sets separately,
- you can list structural, accounting, and information invariants,
- you can distinguish a declarative config from a functioning game implementation.

## Further reading

- Osborne and Rubinstein, *A Course in Game Theory*, for extensive-form games and information sets.
- The OpenSpiel game interface and game-definition documentation for examples of reusable game APIs.
- Mechanism-design texts for reasoning about how rule changes alter incentives, not merely tree size.
