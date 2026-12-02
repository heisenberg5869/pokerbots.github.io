# 14 · Case Studies & Open Problems

| Level | Prerequisites | Status |
|---|---|---|
| Research | Modules 00–13 | synthesis chapter |

## Motivation

Poker AI headlines use phrases such as *solved*, *superhuman*, *unexploitable*, and *beat professionals*. These are not synonyms. One is a statement about a formal game and an error bound; another is a statistical result under a match protocol; another may be an informal description of a strong strategy.

This module compares five landmark systems—Cepheus, DeepStack, Libratus, Pluribus, and ReBeL—by the problem each attacked, the techniques it combined, and the evidence supporting its claim. The goal is not to memorize a leaderboard. It is to learn how to read a solver paper without promoting an empirical result into a theorem or dismissing a large engineering achievement because it did not solve the whole game.

## What you will learn

- the standard strong/weak/ultra-weak solution taxonomy and its limitations,
- how abstraction, regret minimization, value functions, and subgame solving recur across systems,
- what each landmark result established—and did not establish,
- how to compare compute, game size, match evidence, and formal guarantees,
- which open problems can be turned into measurable experiments.

## Three meanings of “solved”

The classic game-solving taxonomy is:

- **Ultra-weakly solved:** the game-theoretic value of the initial position is known.
- **Weakly solved:** a strategy is known that achieves the game-theoretic value from the initial position (and the states needed under relevant optimal play).
- **Strongly solved:** an optimal strategy/value is available from every legal state, including states reached after mistakes.

For imperfect-information games, papers often use an operational approximation: a strategy is “essentially solved” when its exploitability is below a threshold that is negligible for the intended match scale. Always look for the game definition, abstraction, error metric, and threshold.

### Other claims that are not solution levels

**Superhuman** means a system outperformed a specified human population under a specified experiment. It depends on opponent selection, match length, stakes, interfaces, and statistical analysis.

**Low exploitability** means a computed or bounded best-response gain is small in a two-player zero-sum game. If computed in an abstraction, the bound may apply only to that abstraction unless translation error is included.

**High win rate** means the system profited against tested opponents. It does not show safety against an untested best response.

**Equilibrium-like** is descriptive and should not substitute for a numerical deviation measure.

## A shared design pattern

The major systems differ, but most combine several layers:

```text
formal game model
    ↓
offline learning or blueprint
    ↓
compact state/action representation
    ↓
real-time or continual local reasoning
    ↓
statistical and/or game-theoretic evaluation
```

Abstraction controls size. CFR-family learning controls regret. Value functions summarize unresolved continuations. Subgame solving spends computation near the observed hand. Evaluation connects internal objectives to an external claim.

No row of a comparison table should reduce a system to one buzzword.

## Case study: Cepheus

**Game.** Heads-up limit Texas Hold’em, a two-player zero-sum game with fixed bet sizes.

**Core approach.** CFR+ with extensive offline computation, domain-specific storage and compression, and a strategy represented across the game.

**Result.** Bowling et al. described heads-up limit Hold’em as essentially weakly solved: the computed strategy’s exploitability was small enough that a human lifetime of play could not distinguish it from an exact solution with statistical reliability under their criterion.

**Why limit matters.** Fixed bet sizes sharply constrain action branching compared with no-limit poker. The game remains enormous, but it is much more amenable to a comprehensive offline strategy.

**What it did not show.** It did not strongly solve every legal state, solve no-limit Hold’em, or establish that CFR+ alone makes every large poker game tractable.

## Case study: DeepStack

**Game.** Heads-up no-limit Texas Hold’em.

**Core approach.** Continual re-solving. At each public decision, DeepStack solved a limited lookahead tree and used neural counterfactual value functions to estimate continuation values beyond the depth limit. It maintained ranges rather than assuming access to hidden cards.

**Result.** DeepStack defeated professional players in a large match with reported statistical significance.

**Conceptual contribution.** It showed how search and learned values could be combined in an imperfect-information game without storing a complete no-limit strategy. The value network was not merely a board evaluator; it approximated range-dependent continuation values needed by the solver.

**What it did not show.** It did not solve heads-up no-limit Hold’em. Match victory is empirical strength, and value approximation plus depth-limited re-solving introduces errors that are different from a full-game exploitability proof.

## Case study: Libratus

**Game.** Heads-up no-limit Texas Hold’em.

**Core approach.** A large offline blueprint, real-time nested subgame solving, and self-improvement that patched weaknesses discovered during play. Its action abstraction was refined locally rather than treating every off-tree action as a fixed nearest size.

**Result.** Libratus decisively defeated elite heads-up no-limit professionals over a long duplicate-style match.

**Conceptual contribution.** It demonstrated that a blueprint need not be the final strategy: local solving can repair and specialize the policy at runtime while respecting opponent counterfactual values.

**What it did not show.** It did not provide a strong solution of no-limit Hold’em, and its success should not be attributed to one component in isolation. Blueprint quality, subgame construction, compute, abstraction, and evaluation design worked together.

## Case study: Pluribus

**Game.** Six-player no-limit Texas Hold’em.

**Core approach.** A multiplayer blueprint produced by self-play plus real-time search designed to fit a much smaller runtime budget than prior heads-up systems.

**Result.** Pluribus achieved superhuman empirical performance against elite professionals in both one-human-plus-five-AI and five-humans-plus-one-AI settings.

**Conceptual contribution.** It showed that strong multiplayer poker did not require reducing every hand to a heads-up problem, and that a compact blueprint plus local search could work despite the loss of two-player zero-sum guarantees.

**What it did not show.** Six-player no-limit Hold’em was not solved. There is no simple heads-up-style exploitability certificate, equilibrium values need not be unique, and tested lineups are part of the claim.

## Case study: ReBeL

**Games.** Two-player zero-sum imperfect-information games, demonstrated on games including heads-up no-limit poker settings and benchmark games.

**Core approach.** Self-play reinforcement learning over **public belief states**, combining search with a learned value function. ReBeL generalized the search-plus-value recipe beyond perfect-information settings by making belief state the input to both reasoning and learning.

**Result.** Strong empirical play and a general algorithmic framework for combining learning and search in imperfect-information games.

**Conceptual contribution.** Public belief states made explicit the common object connecting range updates, search, and value prediction. This is the conceptual bridge developed in Module 09.

**What it did not show.** It was not a universal solver for arbitrary multiplayer or general-sum hidden-information games. Its clean theoretical setting relies on two-player zero-sum structure and a tractable public-belief representation.

## Comparison

| System | Game | Offline backbone | Online reasoning | Primary evidence | Correct headline |
|---|---|---|---|---|---|
| Cepheus | heads-up limit | CFR+ full-game strategy | strategy lookup | exploitability bound/estimate | essentially weakly solved HULHE |
| DeepStack | heads-up no-limit | trained counterfactual value nets | continual depth-limited re-solving | pro match + analysis | superhuman empirical play |
| Libratus | heads-up no-limit | abstract blueprint | nested subgame solving and repair | long pro match | superhuman empirical play |
| Pluribus | six-player no-limit | multiplayer self-play blueprint | limited real-time search | elite multiplayer matches | superhuman empirical play |
| ReBeL | two-player zero-sum IIGs | self-play value learning | public-belief search | benchmarks and poker results | general search-learning framework |

The systems are not points on one scalar axis. Cepheus makes the strongest formal solution claim in a more structured betting game. Pluribus tackles a harder player-count setting with necessarily different evidence. DeepStack, Libratus, and ReBeL make different choices about what is stored offline and recomputed online.

## How to read a claim critically

Ask these questions in order:

1. **What exact game?** Player count, betting rules, stack sizes, rake, deck, and payoff structure.
2. **What target?** Equilibrium approximation, match profit, human comparison, or compute efficiency.
3. **What is exact?** Terminal evaluation, chance model, legal actions, or only an abstraction.
4. **What is learned?** Regrets, average policy, leaf values, beliefs, or opponent behavior.
5. **Where is search used?** Never, only at selected subgames, or after every public transition.
6. **What is the budget?** Training nodes, memory, accelerators, runtime latency, and energy if available.
7. **What is the evidence?** A bound, exact best response, local best response, duplicate match, confidence interval, or anecdote.
8. **What does not transfer?** Two-player guarantees to multiplayer, abstract-game bounds to the full game, or fixed opponents to adaptive ones.

## Compute comparisons without theatre

Raw hardware names or total core-hours are rarely comparable across years and implementations. A useful report separates:

- training compute and runtime compute,
- peak memory and persistent strategy storage,
- traversed nodes or generated samples,
- latency per live decision,
- size of the action and card abstractions,
- evaluation compute used to produce the claim.

Normalize by the question. For algorithmic sample efficiency, compare quality per generated state. For deployment, compare strength under the same latency and memory budget. For reproducibility, report seeds, code, game definitions, and stopping rules.

## Open problems as experiments

### Multiplayer safety

**Question:** Can a local multiplayer search improve empirical payoff without creating large unilateral deviations?

**Experiment:** In a tractable three-player game, compare blueprint, unconstrained local search, and a constrained variant. Measure payoff across lineups and exact unilateral deviation gains.

### Value-network exploitation

**Question:** Does deeper search correct value error or seek it out?

**Experiment:** Train value nets with controlled held-out error, search at several depths under equal node budgets, and compare root strategy deviation against an exact small-game solve.

### Action translation

**Question:** How much does mapping an unseen bet to an abstract size cost?

**Experiment:** Generate off-tree actions in a small no-limit game. Compare nearest-size translation, stochastic translation, and local tree insertion using best-response value.

### PLO representation

**Question:** Which features preserve future equity distributions for four-card hands?

**Experiment:** Cluster hands by mean equity alone versus equity histograms plus blocker features. Compare within-bucket continuation-value variance.

### Non-stationary exploitation

**Question:** How quickly should an agent forget opponent data?

**Experiment:** Inject strategy switches at unknown times. Measure profit, worst-case exposure, and detection delay for fixed counts, exponential decay, and change-point models.

### Reproducible evaluation

**Question:** Can two implementations produce compatible strength claims under one open protocol?

**Experiment:** Publish a versioned game definition, duplicate deals, seat rotations, frozen baselines, and confidence-interval code; run blinded submissions.

## What this repository can honestly claim

The repository is a teaching ladder. It contains exact small-game logic, regret-minimization implementations, evaluators, interactive explanations, and compact neural/search demonstrations. It does not reproduce the scale or formal results of the landmark systems.

| Area | Demonstrated here | Not established here |
|---|---|---|
| Kuhn/Leduc | executable games and CFR-family experiments | industrial solver performance |
| no-limit | compact trees, push/fold, evaluation concepts | full HUNL equilibrium strategy |
| Deep CFR | network/buffer/traversal anatomy | paper-faithful convergence at poker scale |
| value search | toy features, rollouts, one-ply selection | ReBeL or safe continual resolving |
| PLO | exact showdown enumeration and fixed-hand equity | PLO strategy solver |
| multiplayer | payoff/population/ICM demonstrations | Pluribus reproduction or equilibrium certificate |
| variants | declarative interface skeleton | playable Sneak Peek Hold’em |

That boundary is not a weakness in documentation. It is what makes the implemented parts trustworthy.

## Interactive labs

- [Solved ladder](../demos/solved-ladder.html): classify claims by formal strength and catch category errors.
- [Technique selector](../demos/technique-selector.html): choose methods from game structure, compute, and evidence needs.
- [Compute comparison](../demos/compute-comparison.html): compare offline/online tradeoffs rather than one undifferentiated compute number.

## Verification

This synthesis chapter has no single solver test. Verify it by building an evidence table:

1. select one landmark paper;
2. quote its exact game and evaluation target in your notes;
3. label every reported result as theorem, computed bound, benchmark, or match evidence;
4. list abstraction and approximation layers;
5. state one claim the paper does **not** make.

For the repository, run the complete suite:

```bash
pytest
mkdocs build --strict
```

Passing tests establishes the documented software invariants; it does not upgrade an educational implementation into a research result.

## Exercises

- **Recall:** Distinguish weak solution, low exploitability, and superhuman match performance.
- **Classify:** For each case study, write one formal claim, one empirical claim, and one non-claim.
- **Compare:** Explain why Cepheus’s stronger solution label does not make six-player Pluribus an easier achievement.
- **Audit:** Pick a poker-AI headline and rewrite it with the exact game, opponents, metric, and uncertainty.
- **Design:** Turn one open problem above into a preregistered experiment with a primary metric and stopping rule.
- **Reproduce:** Select the smallest repository module relevant to a landmark technique and document the gap between the teaching version and the research system.

## Checkpoint — you are done when…

- you no longer use “solved,” “superhuman,” and “low exploitability” interchangeably,
- you can explain the blueprint/search/value pattern across multiple systems,
- you can state what each landmark system did not prove,
- you can compare compute using a question-specific budget,
- you can turn an open research phrase into a falsifiable experiment.

## Further reading

- Bowling et al., *Heads-up Limit Hold’em Poker is Solved* (2015).
- Moravčík et al., *DeepStack: Expert-Level Artificial Intelligence in Heads-Up No-Limit Poker* (2017).
- Brown and Sandholm, *Superhuman AI for Heads-up No-Limit Poker: Libratus Beats Top Professionals* (2018).
- Brown and Sandholm, *Superhuman AI for Multiplayer Poker* (2019).
- Brown et al., *Combining Deep Reinforcement Learning and Search for Imperfect-Information Games* (2020).
