# 12 · Opponent Modelling & Exploitation

| Level | Prerequisites | Status |
|---|---|---|
| Advanced | [02 Regret Matching](02_regret_matching.md), [07 Heads-Up No-Limit](07_nolimit.md) | frequency model and policy mixer implemented |

## Motivation

An equilibrium strategy is designed for the worst case: it protects its value even when the opponent responds optimally. Real opponents are rarely optimal. They may fold too much in one line, under-bluff a river, or use a predictable bet size. A best response to those mistakes can earn more than an equilibrium policy.

The danger is symmetrical. A model learned from sparse or stale data may be wrong; an opponent may deliberately change; and the actions that exploit one tendency often expose a new weakness. Opponent modelling is therefore not just “estimate frequencies, then best respond.” It is decision-making under uncertainty with a risk budget.

## What you will learn

- how to condition observations on strategically meaningful contexts,
- how Dirichlet priors smooth action-frequency estimates,
- why posterior uncertainty matters in addition to posterior means,
- how full best response, restricted response, and equilibrium mixing differ,
- how to measure the profit–robustness frontier,
- how non-stationarity, selection bias, and opponent adaptation invalidate naive counts.

## What is the model predicting?

At context $I$, let the opponent have legal actions $A(I)$ and latent action probabilities

\[
p_I=(p_{I,a})_{a\in A(I)}.
\]

A context may include position, public cards or a board bucket, action history, stack-to-pot ratio, and bet size. If contexts are too broad, unlike situations are pooled and the estimate is biased. If they are too narrow, almost every context has too little data.

The model observes only actions from contexts that were reached. That introduces **selection bias**: changing your own policy changes which opponent decisions you get to observe. A passive strategy may never learn how the opponent responds to large bets because it rarely makes one.

## Bayesian frequency model

For $K$ actions, choose a Dirichlet prior

\[
p_I\sim\operatorname{Dirichlet}(\alpha_1,\ldots,\alpha_K).
\]

After counts (n_1,\ldots,n_K), conjugacy gives

\[
p_I\mid n\sim
\operatorname{Dirichlet}(\alpha_1+n_1,\ldots,\alpha_K+n_K).
\]

The posterior predictive probability of action $a$ is

\[
P(a\mid n)=
\frac{\alpha_a+n_a}{\sum_b(\alpha_b+n_b)}.
\]

### Worked update

Suppose fold/call/raise starts with prior $(2,2,1)$, expressing a weak prior that raises are rarer. You observe counts $(8,3,1)$. The posterior parameters are $(10,5,2)$, giving predictive probabilities

\[
(10/17,5/17,2/17)=(0.588,0.294,0.118).
\]

With only twelve observations, treating 0.588 as a known fold frequency is overconfident. Posterior samples show a range of plausible opponents. A robust agent can optimize average value across those samples or protect against a lower-confidence estimate.

### Prior strength

The sum $\alpha_0=\sum_a\alpha_a$ acts like a pseudo-count. A large $\alpha_0$ adapts slowly but resists noise; a small one adapts quickly but produces extreme estimates. Priors should be stated, not hidden inside “add-one smoothing.”

## From a model to an action

For candidate action $x$, opponent actions $a$, estimated probabilities $\hat p(a)$, and payoff $u(x,a)$, a one-step best response chooses

\[
x^*=\arg\max_x\sum_a\hat p(a)u(x,a).
\]

In a sequential poker game, the best response is a policy over all of your information sets, computed while integrating the opponent model through the tree. A locally profitable river action can be globally poor if earlier actions reach it with the wrong range.

### Full response, restricted response, and mixing

| Method | Idea | Main tradeoff |
|---|---|---|
| Full best response | maximize value against the estimated opponent | highest model-based profit, highest exposure to error |
| Equilibrium policy | ignore the model and play the robust baseline | strong protection, leaves predictable mistakes unexploited |
| Convex mix | play ((1-\lambda)\sigma^*+\lambda\sigma^{BR}) | simple continuous profit–risk control; no automatic exploitability bound |
| Restricted response | train against the model some of the time and a rational responder otherwise | integrates robustness into solving; more expensive |
| Constrained optimization | maximize model value subject to a deviation/exploitability constraint | interpretable budget when the constraint can be evaluated |

Be explicit about the parameter convention. If

\[
\sigma_\lambda=(1-\lambda)\sigma^*+\lambda\sigma^{BR},
\]

then $\lambda=0$ is fully robust and $\lambda=1$ is the pure model best response. Reversing the weights reverses the meaning.

## Profit versus exploitability

For each candidate policy, measure two axes:

- estimated or held-out profit against the target opponent population;
- worst-case loss or best-response gain against that policy in a tractable evaluation game.

Plotting the pairs produces a frontier. A dominated policy is worse on both axes. The “best” point depends on model confidence, match length, opponent adaptation, and how costly downside is.

!!! warning "Mixing is not automatically safe"
    Convexly mixing an equilibrium policy with a best response usually reduces exposure smoothly, but the mixture coefficient is not itself an exploitability guarantee. To call a policy $\epsilon$-safe, compute or prove the relevant worst-case bound.

## Non-stationary opponents

Static counts assume one fixed $p_I$. Real opponents learn, tilt, change tables, or switch strategies. Common adaptations include:

### Exponential decay

Before adding a new observation, multiply old counts by $\gamma\in(0,1)$. An event $k$ steps old receives weight $\gamma^k$. The effective memory scale is roughly $1/(1-\gamma)$. Fast decay adapts quickly but increases variance.

### Sliding window

Retain only the latest $W$ observations. It has an intuitive horizon but changes abruptly when an event leaves the window.

### Change-point detection

Compare recent action likelihood under the old model with a threshold. On a detected shift, reset or branch the posterior. This distinguishes gradual forgetting from explicit evidence of a regime change.

Time order matters when evaluating adaptive models. Randomly shuffling hands between train and test leaks future behavior into the past. Use rolling or forward-chaining evaluation.

## Data problems specific to poker

**Hidden cards.** You usually observe actions but not the private hand that generated them. The action model marginalizes over a range; showdown hands are a selected subset and are not representative of all folds.

**Unequal contexts.** Common preflop spots may have thousands of samples while rare river nodes have one. Pooling or hierarchical priors let related contexts share statistical strength.

**Your policy changes the sample.** Aggressive play creates different observations from passive play. Comparing raw frequencies across agents without controlling for reach is misleading.

**Multiple bet sizes.** Treating every numeric size as a separate action causes sparsity; merging them too aggressively hides important behavior. Bet-size buckets should be defined relative to the pot and validated for strategic similarity.

## What this repository implements

`pokerbot/eval/opponent.py` contains:

- `FrequencyOpponentModel`, which tracks context-action counts and returns additively smoothed frequencies;
- `SafeExploiter`, which computes a pure one-step best response and mixes it with a supplied Nash-like strategy.

The model’s `smoothing` value is equivalent to a symmetric Dirichlet pseudo-count for the posterior mean. Counts are stored separately by context.

!!! warning "Read the mixer literally"
    In the current code, `SafeExploiter.mix` returns `(1 - epsilon) * best_response + epsilon * nash`. Thus larger `epsilon` means **more baseline protection**, the reverse of a common exploitation-weight convention. The class name does not prove an exploitability bound, and `epsilon` is not verified as one. The implementation is a policy mixer for small payoff models, not safe subgame solving.

That distinction is an example of the course’s broader rule: document mathematical guarantees from behavior and tests, not from class names.

## Interactive labs

- [Opponent profile lab](../demos/opponent-profile-lab.html): turn action frequencies into a concrete counter-strategy and test context pooling.
- [Bayesian opponent lab](../demos/bayesian-opponent-lab.html): change priors and counts; compare the predictive mean with the amount of evidence.
- [Exploitability–profit frontier](../demos/exploitability-profit-frontier.html): move between a robust baseline and exploitative response, then locate dominated choices.

## Verification

Run:

```bash
pytest tests/test_opponent.py
```

Useful checks include:

- predicted probabilities sum to one for every non-empty action set,
- an unseen context returns the prior/smoothed distribution,
- one observation affects only its own context,
- posterior means match hand calculations,
- best-response choice maximizes the supplied expected payoff,
- mixer endpoints match the documented convention,
- out-of-range mixing parameters are either rejected or deliberately documented,
- a time-ordered evaluation detects an injected strategy switch.

## Exercises

- **Recall:** What does the total Dirichlet concentration control?
- **Calculate:** Starting with prior $(1,1,1)$ and counts $(30,10,5)$, compute the predictive fold/call/raise probabilities.
- **Inspect:** Evaluate `SafeExploiter` at `epsilon=0` and `epsilon=1`. Do the endpoints match your first intuition?
- **Implement:** Add credible intervals or posterior sampling to the Bayesian lab.
- **Experiment:** Simulate an opponent that switches after 500 hands. Compare cumulative counts, decay factors 0.99 and 0.95, and a 100-hand window.
- **Extend:** Build a hierarchical model that shares a prior across several related board buckets.
- **Audit:** Create an offline train/test split that avoids both showdown selection bias and future-to-past leakage.

## Where this breaks

Every model above assumes the rules and action space are fixed. Change the deck, reveal mechanism, betting options, or payoff rule and the old information sets may cease to exist. Robust solver architecture should treat rules as part of the game definition rather than scattering Hold’em assumptions through the code. That is the focus of [Module 13](13_variants.md).

## Checkpoint — you are done when…

- you can update a Dirichlet action model by hand,
- you can explain why a posterior mean without uncertainty is incomplete,
- you can distinguish a convex policy mix from a proven safe response,
- you can identify non-stationarity and selection bias in a hand-history dataset,
- you can describe the exact weight convention and limitations of `SafeExploiter`.

## Further reading

- Billings et al., work on opponent modelling in poker.
- Johanson, Zinkevich, and Bowling, *Computing Robust Counter-Strategies*.
- Ganzfried and Sandholm, work on safe and nested subgame solving.
