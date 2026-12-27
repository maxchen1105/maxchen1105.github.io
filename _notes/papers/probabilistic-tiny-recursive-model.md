---
title: "Probabilistic Tiny Recursive Model"
study_order: 3
---

These are my notes on the paper with AI-assisted learning, not AI-generated notes. Please refer to the [original publication](https://arxiv.org/abs/2605.19943) for authoritative details.

## Quick summary

- Introduce Gaussian noise during deep recursion
- Maintain multiple independent reasoning trajectories for the same input
- Allow each trajectory to explore a different area
- Use the existing Q-head to select the most promising final answer

## What problem is solved?

- Original TRM is too deterministic
- If a model converges towards a wrong solution, more reasoning likely won’t help.
- PTRM introduces stochastic exploration in the latent reasoning workspace $$z$$
  - Allows the model to explore multiple different solutions

## Introduction

If you run the same TRM with the same conditions multiple times, it will give the same answer every time.

**Bad latent basin:** TRMs sometimes converge to regions of latent space associated with incorrect answers and fail to escape with additional deterministic recursion.

**Hypothesis:** The TRM has the capabilities to solve some of these problems, but its inference procedure is preventing it from accessing them.

### Depth scaling vs. width scaling

Normal TRMs scaled inference computation with depth (amount of recursion). PTRM introduces width.

- Multiple TRMs, then select the best answer
- Can explore more possibilities
- Multiple candidate trajectories
- Parallelizable computation

### Proposed solution

The authors make three changes to inference.

- Maintain $$K$$ independent TRMs
- Inject sampled Gaussian noise into their latent reasoning states before each deep recursion
- Rank the resulting answers using the pretrained TRM’s Q-head

No changes to the architecture or training procedure.

## Section 2: TRM background

Just a review of TRMs. Review using [my notes on TRMs](/notes/papers/tiny-recursive-models/).

### Q-head

Really important for PTRM.

An additional learnable linear head that takes the candidate answer embedding. Produces a scalar logit.

$$
\hat{q} = W_Q y + b_Q, \qquad W_Q \in \mathbb{R}^{1 \times d}
$$

Estimates whether the current answer is correct.

$$p_{\mathrm{correct}} = \sigma(\hat{q})$$

#### How is the Q-head trained?

$$
\begin{aligned}
\hat{y} &= \arg\max f_O(y) \\
c &= \mathbf{1}[\hat{y} = y_{\mathrm{true}}]
\end{aligned}
$$

$$
\begin{aligned}
\mathcal{L}_Q &= \operatorname{BCEWithLogits}(\hat{q}, c) \\
\mathcal{L}_{\mathrm{step}} &= \operatorname{CE}(f_O(y), y_{\mathrm{true}}) + \mathcal{L}_Q
\end{aligned}
$$

Binary correctness classifier, not a reinforcement learning Q-function.

### Candidate selection

Say, there are four candidate answer embeddings. Pass each candidate through the same trained Q-head:

$$q_i = f_Q(y_i)$$

PTRM can simply select

$$i^* = \underset{i}{\arg\max}\; q_i$$

- $$y_i$$ is from reasoning trajectory $$i$$

## When does TRM fail?

PTRM not introduced yet.

### Analysis of failures and successes

At every supervision step $$t$$, the authors record three things.

- $$y_t$$: current candidate answer embedding
- $$\hat{q}_t = f_Q(y_t)$$: Q-head logit
- $$a_t$$: actual fraction of correctly predicted puzzle cells

Since $$y_t$$ is high-dimensional, they use PCA to project it into two dimensions. Helps visualize how the candidate answer moves through latent space.

Three main types of reasoning trajectories are discovered.

- **Quick success**
  - Converges to 100% rapidly and stays there
- **Delayed success**
  - Takes more time, can oscillate
- **Failure**
  - Never converges to 100%
  - Repeatedly oscillates around incorrect solutions without escaping

### The Q-head tracks trajectory quality

The authors also investigated whether the Q-head can recognize these failures. Across 100 PPBench validation puzzles, they observe that the Q-head score generally increases alongside answer accuracy.

At convergence, the typical Q-head logits

- Converge toward $$6$$ for successful trajectories
- Converge toward $$-6$$ for failed trajectories

On these puzzles, the Q-head can distinguish successful reasoning trajectories from unsuccessful ones quite effectively.

Keep in mind that the Q-head was trained to predict answer correctness, not to identify latent basins.

### The reasoning behind PTRM

The pretrained model already possesses a mechanism for evaluating candidate answers.

So what if we introduce randomness to explore alternative reasoning trajectories, and then use the Q-head to choose a successful one?

## TTC scaling via stochastic rollouts

Main part of the paper. Simple modification to the original TRM.

### Step 1: Initialize independent trajectories

Suppose $$K = 4$$:

$$
\begin{gathered}
(y_0^{(1)}, z_0^{(1)}), \quad (y_0^{(2)}, z_0^{(2)}) \\
(y_0^{(3)}, z_0^{(3)}), \quad (y_0^{(4)}, z_0^{(4)})
\end{gathered}
$$

They all receive the same input $$x$$ and share the same network weights.

### Step 2: Add Gaussian noise

Before each deep recursion, add Gaussian noise to the latent reasoning workspace:

$$
\begin{aligned}
\epsilon &\sim \mathcal{N}(0,\sigma^2 I) \\
z_{t-1}^{(k)} &\leftarrow z_{t-1}^{(k)} + \epsilon
\end{aligned}
$$

Fundamental modification introduced by PTRM.

### Step 3: Perform a normal deep recursion

Run the original TRM after adding noise.

$$
(z_t^{(k)}, y_t^{(k)}) = \operatorname{rec}(x,z_{t-1}^{(k)},y_{t-1}^{(k)})
$$

The $$\operatorname{rec}$$ function is the entire deep recursion function from the original TRM.

### Step 4: Repeat independently across all TRMs/trajectories

Each trajectory receives different newly sampled noise per deep recursion cycle.

### Step 5: Select the best candidate

After all $$D$$ deep recursions, calculate the Q-head score for each trajectory:

$$\hat{q}^{(k)} = f_Q(y_D^{(k)})$$

Find the best trajectory:

$$k^* = \underset{k}{\arg\max}\; \hat{q}^{(k)}$$

Return its decoded answer:

$$\hat{y} = \arg\max f_O(y_D^{(k^*)})$$

The entire mechanism.

### Escaping bad basins

After adding more trajectories, it achieved more successful escapes. The significant finding is that it just needed a way to explore different reasoning paths.

### Width scaling

The probability

- Of an independent trajectory finding the correct answer is $$p$$.
- That it fails is $$1-p$$.
- That all $$K$$ independent trajectories fail is $$(1-p)^K$$.
- That at least one trajectory succeeds is $$1-(1-p)^K$$.

The model must also identify which answer is correct. The authors compare three selection **metrics**:

- **Pass@K:** At least one of the $$K$$ answers is correct
- **Best-Q@K:** The answer with the highest Q-head score is correct
- **Mode@K:** The most frequently generated answer is correct

Best-Q@K performs really similarly to Pass@K on the PPBench validation set, suggesting that the Q-head is an effective selector. Majority voting performs noticeably worse.

More depth is beneficial for some problems, not all.

## Experiments

Authors focusing on five questions:

- Does stochastic exploration actually improve accuracy?
- Is width scaling better than depth scaling at equal compute?
- Can the Q-head reliably identify correct answers?
- Can PTRM discover multiple distinct, valid solutions?
- Can early stopping reduce computational costs?

### Experimental setup

Four approaches

- **Direct prediction:** Transformer that predicts without recursion
- **TRM:** Deterministic TRM
- **PTRM:** Multiple stochastic reasoning trajectories
- **Frontier LLMs:** LLMs with reasoning capabilities

$$K$$ = number of trajectories  
$$D$$ = number of deep recursions per trajectory

Approximate recursive computational cost:

$$C = K \times D$$

### Pencil Puzzle Bench (PPBench)

PTRM is evaluated on 5 types of logic puzzles, and it beat the TRM.

For these puzzles, the PTRM, still 7M parameters, beat the frontier LLMs. Including an ensemble of 7 LLMs.

- TRM was specifically trained on/for these puzzles
- PTRM generated a lot of stochastic TRMs/trajectories

### Generalization

For Maze-Hard, the PTRM generates correct answers for nearly 96% of the puzzles. Its Q-head only selected correct answers for 84.5%.

New problem: Identifying good answers.

### N-Queens

Multiple valid answers. Placing $$N$$ queens on an $$N \times N$$ chessboard so that none can attack each other. Unlike Sudoku, there are multiple solutions.

The authors trained the TRM on inputs with only one solution.

The question: Can stochastic exploration discover different correct answers, even though the model was never trained for it?

| Model | Inference settings | Accuracy |
| --- | --- | ---: |
| TRM | $$D = 320$$ | 89.0% |
| PTRM | $$K = 20,\ D = 16$$ | 94.9% |

Majority vote failed and did even worse than the $$D = 16$$ TRM.

The model can discover multiple valid solutions without being explicitly trained to do so.

### Exploration and selection

**Finding 1: Early noise matters most**

- Suggests that early reasoning steps strongly influence later reasoning steps

**Finding 2: Early stopping is highly effective**

Stop computation whenever

$$\sigma_{\mathrm{sigmoid}}(\hat{q}) > \tau$$

- $$\tau$$ is the confidence threshold

## Related work

The authors divide previous research into three main directions. I will not be including the paper names here.

### Recursive computation

Papers that investigate how neural nets can improve their outputs by repeatedly applying recursive computation instead of increasing parameters.

### Latent-space reasoning

Papers that investigate reasoning directly through continuous representations rather than generating textual reasoning steps.

### Generative Recursive Reasoning Models (GRAM)

Will be useful for Lacuna.

### Recursive Reasoning as Attractor Landscape Search

Why recursive reasoning works.

Hypothesis: recursive reasoning behaves like searching through an attractor landscape.

## Conclusions and limitations

### Main contributions

- Deterministic reasoning is not fully utilizing learned capabilities.
- Width scaling can outperform depth scaling.
- The Q-head has capabilities beyond being used for ACT.

### Limitations

**Limited generalization ability**

The same approach might not work for

- Open-ended scientific reasoning
- Information retrieval
- Theorem proving
- Long-term planning

**Verification is still a bottleneck**

- Q-head struggles to verify solutions on more complex tasks
- Only looking at the Q-head is not the best way to determine answer/trajectory correctness

### Future research

Authors’ ideas

- Why certain problems benefit more from test-time scaling than others
- Stronger ways to verify answer correctness
- Better adaptive halting mechanisms
- Better candidate selection mechanisms

### My thoughts

Stochastic diversity ≠ meaningful diversity

What else could the Q-head be used for?

- The findings could be connected to Lacuna. But how would it be useful? Would it be useful?

The authors state that the same approach might not work for

- Open-ended scientific reasoning
  - Lacuna stage 2, maybe even stage 1
- Information retrieval
  - Lacuna stage 1
- Theorem proving
- Long-term planning
  - Lacuna stage 1

What I could work on

- More efficient exploration
  - Correlated Gaussian?
    - More memory, early stopping likely works better
    - Massive matrix dimensions, unfit

I think the noise contributes to the Q-head’s inaccuracy, but am not sure. The Q-head was trained on deterministic reasoning, not stochastic reasoning.

- Tradeoff: Optimal noise for exploration ≠ optimal noise for Q-head verification
- It seems like the authors knew and purposefully left it out

Two basic takeaways:

- Improve exploration
- Improve verification

## References

[1] A. Sghaier, A. Parviz, and A. Jolicoeur-Martineau, “Probabilistic Tiny Recursive Model,” arXiv:2605.19943, 2026. [Online]. Available: [https://arxiv.org/abs/2605.19943](https://arxiv.org/abs/2605.19943)
