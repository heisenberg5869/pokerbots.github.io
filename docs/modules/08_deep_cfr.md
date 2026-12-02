# 08 · Deep CFR

| Level | Prerequisites | Status |
|---|---|---|
| Advanced | [02 Regret Matching](02_regret_matching.md), [04 MCCFR](04_mccfr.md) | educational implementation |

## Motivation

Tabular CFR gives every information set its own regret vector. That is wonderfully transparent in Kuhn and Leduc, but it creates a hard limit: an information set that was never stored has no strategy, and a game with billions of decision points needs billions of table entries. Sampling the tree with MCCFR reduces the work per iteration; it does **not** remove the table.

Deep CFR changes the representation. It samples counterfactual advantages at visited information sets, stores examples in a fixed-size memory, and trains a neural network to predict those advantages from features. A second network learns the time-averaged strategy. The hope is that nearby poker situations share enough structure that one network can generalize across them.

This is not “CFR plus a large neural net.” Three separate approximations now interact:

- only a sampled part of the tree is visited,
- old training examples are compressed into a bounded reservoir,
- the networks fit rather than exactly store the targets.

Understanding those approximation boundaries is the main purpose of this module.

## What you will learn

- why the advantage network and average-strategy network have different jobs,
- how external-sampling traversals generate counterfactual advantage targets,
- why reservoir sampling represents the history better than a FIFO replay buffer,
- how legal-action masks and reach weights enter the losses,
- how feature aliasing, stale data, optimization error, and sampling variance show up in evaluation,
- what this repository implements faithfully and what it simplifies.

## From a regret table to a function

At information set $I$, tabular CFR stores cumulative regrets $R^T(I,a)$. Regret matching turns their positive part into the next strategy:

\[
\sigma^{T+1}(I,a)=
\frac{[R^T(I,a)]_+}{\sum_b[R^T(I,b)]_+},
\]

with a uniform strategy when the denominator is zero. Deep CFR replaces the lookup with an **advantage network** $D_\theta(I,a)$. Its input is a numeric encoding of the information set; its output has one value per action. Regret matching is then applied to the predicted values.

The word *advantage* matters. During a traversal by player $i$, the target for action $a$ is the difference between taking $a$ and following the current mixture at $I$:

\[
r_t(I,a)=v_i^{\sigma_t}(I,a)-v_i^{\sigma_t}(I).
\]

Depending on the sampling scheme, this difference also receives a reach-probability or importance correction. Positive values say “I wish I had taken this action more often”; negative values say the action underperformed the node mixture.

### Why a second network?

The advantage network describes the *current learner*. CFR’s convergence guarantee, however, concerns a reach-weighted **average strategy**. Current strategies can continue to oscillate even when their average is strong. Deep CFR therefore records strategy samples and trains a separate policy network $S_\phi(I)$ to imitate the average.

| Network | Learns | Used for |
|---|---|---|
| Advantage $D_\theta$ | sampled instantaneous/counterfactual advantages | produce the next traversal strategy through regret matching |
| Strategy $S_\phi$ | reach- and iteration-weighted action probabilities | the final policy evaluated or deployed |

Evaluating the advantage network as though it were the final policy is the neural version of evaluating CFR’s last iterate.

## One Deep CFR iteration

For each player in turn:

1. Start one or more traversals at the root.
2. Sample chance outcomes and opponents’ actions.
3. At the traverser’s information sets, evaluate every legal action.
4. Subtract the mixed node value from each action value to form advantage targets.
5. Add $(I,t,r_t)$ examples to that player’s advantage memory.
6. Add the current strategy, weighted by the player’s reach and iteration, to strategy memory.
7. Refit the relevant advantage network from its memory.

After many iterations, fit the strategy network and deploy its normalized, legal-action-masked output.

```text
for t = 1 ... T:
    for traverser i:
        repeat K traversals:
            externally_sample(root, i, advantage_memory, strategy_memory)
        train advantage_net[i] on samples from advantage_memory[i]

train average_strategy_net on strategy_memory
return average_strategy_net
```

External sampling expands all actions for the traverser but samples one action for the other player and chance. It is cheaper than a full traversal and gives unbiased estimates under the correct weighting. More traversals per iteration reduce target variance but increase data-generation cost.

## Reservoir sampling

Suppose the buffer can hold $M$ examples but has seen $n>M$. A reservoir keeps the next example with probability $M/n$; if kept, it replaces a uniformly chosen slot. The invariant is simple and powerful:

!!! success "Reservoir invariant"
    After seeing $n$ examples, every example has probability $M/n$ of being in the buffer.

Proof by induction: an old example survives the next arrival with probability

\[
\frac{M}{n}\left(1-\frac{M}{n+1}\frac1M\right)
=\frac{M}{n+1}.
\]

The new example is inserted with probability $M/(n+1)$, so all $n+1$ examples are equally represented.

A FIFO buffer instead overrepresents recent iterations. That may sound desirable, but the target is CFR’s historical mixture, not merely the most recent strategy. A FIFO memory silently changes the weighting and can amplify cycling. Reservoir sampling does not solve distribution shift or feature aliasing; it only makes bounded memory an unbiased sample of the stream supplied to it.

## Features, masks, and losses

The network cannot read an information-set string directly. A feature encoder must represent everything the acting player is allowed to know: private cards, public cards, betting history, pot or stack quantities, and whose turn it is. It must not encode the opponent’s hidden cards.

Two different information sets with the same feature vector are **aliased**. The network must assign them the same prediction even if their correct actions differ. No amount of training fixes missing information.

The advantage loss in this repository is masked mean squared error:

\[
L_D(\theta)=\frac{\sum_{(I,y)}\sum_a m(I,a)
\big(D_\theta(I,a)-y_a\big)^2}{\sum_{(I,y)}\sum_a m(I,a)},
\]

where $m(I,a)$ is 1 only for legal actions. The strategy network uses masked softmax cross-entropy against normalized strategy targets. Masking is not cosmetic: an impossible raise should neither affect the gradient nor receive probability at inference.

## Worked diagnostic

Assume a node has legal actions fold, call, raise with sampled action values $(-1.0, 0.4, 1.0)$, and the current mixture is $(0.2,0.5,0.3)$. Its mixed value is

\[
v(I)=0.2(-1)+0.5(0.4)+0.3(1)=0.3.
\]

The advantage target is $(-1.3,0.1,0.7)$. Regret matching on the positive part produces

\[
\sigma'(I)=(0,0.125,0.875).
\]

Now suppose the network predicts $(-0.5,0.3,0.4)$. Its squared error may look modest, yet regret matching produces $(0,0.429,0.571)$, a large strategic change. Prediction error near zero is especially consequential because zero is the clipping boundary.

## What this repository implements

`pokerbot/solvers/deep_cfr.py` provides a compact two-network trainer for Leduc. `pokerbot/nn/` contains the advantage network, strategy network, feature encoder, and a fixed-capacity `ReservoirBuffer`. The code demonstrates:

- external-sampling-shaped traversal,
- legal-action masks,
- regret matching over predicted advantages,
- uniform reservoir replacement,
- masked MSE and masked strategy cross-entropy,
- extraction of a normalized average policy.

!!! warning "Educational scope"
    The trainer is intentionally small and is **not a paper-faithful, poker-scale Deep CFR implementation**. It uses a shared compact model, very few traversals, and simplified target and averaging logic. In particular, the traverser node value is formed with a uniform mixture in the current implementation. Treat it as an executable anatomy lesson and test bed, not evidence that full Deep CFR has solved Leduc or Hold’em.

`pokerbot/solvers/single_deep_cfr.py` explores the lower-memory Single Deep CFR idea. Read the source alongside the tests: a class name tells you the intended technique; the test tells you which behavior is actually guaranteed here.

## Interactive labs

- [Training loop](../demos/deep-cfr-training-lab.html): change network capacity, traversal count, and learning behavior; separate training loss from exploitability.
- [Reservoir sampling](../demos/deep-cfr-reservoir-lab.html): compare reservoir and FIFO retention across an evolving stream.
- [Strategy comparison](../demos/deep-cfr-strategy-compare.html): inspect tabular, current-network, and average-network policies information set by information set.

The curves are explanatory simulations, not benchmark output from a long training job. Use them to form predictions, then verify real claims with the Python implementation.

## How to diagnose a plateau

| Observation | Likely cause | Next experiment |
|---|---|---|
| training loss falls, exploitability does not | feature aliasing or wrong targets | compare predictions for strategically distinct states with similar features |
| both losses are noisy | too few traversals or too-small batches | increase traversal count while holding network size fixed |
| recent states improve, old states collapse | forgetting or biased replay | compare FIFO with reservoir; inspect state-age distribution |
| illegal actions receive mass | missing mask at inference | assert probabilities are zero outside `legal_actions()` |
| current policy swings but average improves | expected CFR last-iterate behavior | evaluate the strategy network, not one advantage snapshot |
| larger model performs worse | data/optimization bottleneck | increase data first; plot train versus held-out loss |

## Verification

Run:

```bash
pytest tests/test_deep_cfr.py tests/test_mccfr.py
```

The useful invariants are more basic than a single final exploitability number:

- reservoir capacity is never exceeded and `total_seen` is correct,
- sampled strategies are normalized over legal actions,
- network parameters change after enough examples fill a batch,
- output contains only finite values,
- fixed seeds make small educational runs repeatable.

For a serious comparison, use the same game, evaluation code, and wall-clock or node-visit budget for tabular MCCFR and Deep CFR. Reporting “iterations” alone is misleading because one iteration can contain very different amounts of work.

## Exercises

- **Recall:** Why can the advantage network not replace the average-strategy network at evaluation time?
- **Derive:** Prove the reservoir invariant for a buffer of size one, then generalize it to size $M$.
- **Inspect:** Find the legal-action mask in both network losses. What bad gradient appears if it is removed?
- **Implement:** Add a held-out validation sample and report advantage error separately for rare and common information sets.
- **Experiment:** Replace the reservoir with FIFO memory of the same size. Compare state age, prediction loss, and policy stability.
- **Extend:** Weight strategy samples by iteration as in the Deep CFR formulation. Explain what distribution the strategy network is then approximating.
- **Audit:** Identify every simplification in `DeepCFRTrainer._traverse` relative to the pseudocode above and predict its effect before changing it.

## Where this breaks

Function approximation lets the learner cover more information sets, but it does not make full-game search cheap and it does not tell the network how to respond safely to an unseen action. Depth-limited solving uses a learned value at the boundary rather than attempting to represent the entire continuation. That requires public belief states and is the subject of [Module 09](09_value_nets_search.md).

## Checkpoint — you are done when…

- you can distinguish instantaneous advantage, cumulative regret, current strategy, and average strategy,
- you can explain why a reservoir is appropriate for a historical strategy mixture,
- you can compute a three-action advantage target by hand,
- you can name at least four sources of approximation error,
- you can state exactly what the repository’s trainer does and does not demonstrate.

## Further reading

- Brown et al., *Deep Counterfactual Regret Minimization* (2019).
- Steinberger, *Single Deep Counterfactual Regret Minimization* (2019).
- Lanctot et al., *Monte Carlo Sampling for Regret Minimization in Extensive Games* (2009).
