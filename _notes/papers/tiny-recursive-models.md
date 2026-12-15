---
title: "Less is More: Recursive Reasoning with Tiny Networks"
---

These are my notes on the paper with AI-assisted learning, not AI-generated notes. Please refer to the original publication for authoritative details.

P.S.

- My notes do not follow the same order as the paper does. Reading my notes alongside the paper could be a bit annoying, sorry haha.
- Also, I highly recommend understanding at least the basic architecture of HRMs before moving on to TRMs.

## Original TRM

- Supervised puzzle solving
- Give them, for example, a fixed-size grid, and they output a grid of the same size. Not autoregressive.
- 7M parameters, 2 layers

### $$z$$

- Latent reasoning workspace
- Like the lower level of the HRM, $$z_L$$
- Reasoning

### $$y$$

- Current predicted answer
- Like the higher level of the HRM, $$z_H$$
- Answer refinement

A large difference between the original TRM and the original HRM are the weights; HRM has two sets of weights for the recursive portion while TRM has one set of weights shared between $$y$$ and $$z$$.

## HRM’s main novelties

- Deep supervision
- Recursive hierarchical reasoning

## Deep Supervision

- Applying a training loss to predictions during the reasoning process, not only to the final prediction of a model.
- In TRMs
  - Supervising the model every time it refines $$y$$, across successive supervision steps.
- $$L_t = \ell(y_t, y^*)$$
  - $$y_t$$: candidate answer at step $$t$$
- Basically: Loss at every step, not just the end.

## Importance of deep supervision

- Seems to be the main reason for the performance gains in HRMs
- Using deep supervision doubled accuracy over single-step supervision for ARC-AGI.
- Recursive hierarchical reasoning only slightly improved accuracy over a regular model with a single forward pass.
- Suggests that reasoning across different steps is worth it, not the recursion done in each supervision step.

## LLMs rely on CoT and TTC to emulate human reasoning

- CoT is really expensive
- Needs high-quality reasoning data(not much available)
- TTC only makes it worse
- CoT and TTC are not good solutions

## The benefit from recursive reasoning can be massively improved

- .

## Adaptive computational time (ACT) for HRMs

- Allows HRMs and TRMs to decide how much computation to spend on one problem.
- Introduced in the HRMs paper
- The model learns when to stop reasoning instead of having a fixed set of loops.
- Q-head
  - Additional prediction head
  - $$(q_{\mathrm{halt}}, q_{\mathrm{continue}}) = f_Q(z_H)$$
    - If $$q_{\mathrm{halt}} > q_{\mathrm{continue}}$$, the model moves on
    - $$f_Q$$ is learnt; $$q_{\mathrm{halt}}$$ and $$q_{\mathrm{continue}}$$ estimates the value of continuing and stopping

## How does TRM simplify ACT?

- $$q_{\mathrm{halt}} = f_Q(y)$$
- By removing the need to estimate the value of continuing to reason
- TRMs learn to predict whether the current answer is correct and uses that to decide when to stop

## ACT in TRMs

- Halt score
  - $$q_{\mathrm{halt}} = W_Q y + b_Q$$
- Halting probability
  - $$p_{\mathrm{halt}} = \sigma(q_{\mathrm{halt}})$$
- Target
  - $$t_{\mathrm{halt}} = \mathbf{1}[\hat y = y_{\mathrm{true}}]$$
    - $$\hat y = \arg\max(W_O y)$$, no bias
- Training objective
  - $$L = L_{\mathrm{prediction}} + L_{\mathrm{halt}}$$
  - $$
    \begin{aligned}
    L_{\mathrm{halt}} &= \mathrm{BCE}(p_{\mathrm{halt}}, t_{\mathrm{halt}}) \\
    &= -t_{\mathrm{halt}}\log(p_{\mathrm{halt}}) \\
    &\quad - (1-t_{\mathrm{halt}})\log(1-p_{\mathrm{halt}})
    \end{aligned}
    $$
- The stopping condition is $$q_{\mathrm{halt}} > 0$$
  - Since $$\sigma(0) = 0.5$$, this is also equivalent to $$p_{\mathrm{halt}} > 0.5$$
  - They give $$q_{\mathrm{halt}} > 0$$ since that way, the sigmoid does not need to be computed. It can simply check whether the logit is positive or negative.
- Basically:
  1. Get the predicted answer, $$\hat y = \arg\max(W_O y)$$
  2. Compare it with the actual answer $$y^*$$ to generate the halting target. If it is the same, $$t_{\mathrm{halt}} = 1$$, else $$t_{\mathrm{halt}} = 0$$.
  3. Calculate the predicted halting probability: $$p_{\mathrm{halt}} = \sigma(W_Q y + b_Q)$$
  4. Train the halting head using BCE: $$L_{\mathrm{halt}} = \mathrm{BCE}(p_{\mathrm{halt}}, t_{\mathrm{halt}})$$
  5. Decide whether to halt.
- Even if the answer is correct, the TRM may continue reasoning since its halting head has not yet learned how to recognize correctness.

## Gradient calculations in TRM

- HRM backpropagates only through the $$z_H$$ and most recent $$z_L$$ once, whereas TRM backpropagates through an entire recursive cycle
- HRM backprop problem:
  - HRM motivates its gradient approximation by assuming its latent states approach equilibrium, such as the current low-level state matching the previous low-level state (done reasoning).
  - However, there is no guarantee that the low-level state has reached an equilibrium before updating the high-level state.
- TRM backpropagates through the entire recursive cycle, which is safer than only backpropagating through the last two terms.

## Fewer layers and parameters

- Bypasses a lot of overfitting due to the scarcity of test data

## Does TRM even need self-attention (For Sudoku)?

- When the sequence length is small and fixed, an MLP that takes all tokens can be better than self-attention.
- Suppose the input $$x \in \mathbb{R}^{L \times D}$$
  - $$L$$ is the number of tokens
  - $$D$$ is the embedding dimension per token
- $$L \ll D$$ for the TRM’s chosen input method
- What would self-attention do?
  - .
- What would we use in place of a transformer?
- When will this be beneficial? How is it better?
  - When the input size is fixed, and the number of tokens is not too high
  - Less parameters
- Although my input embeddings for the TRM in Lacuna have size $$x \in \mathbb{R}^{1 \times 768}$$ or $$x \in \mathbb{R}^{5 \times 768}$$, self-attention would be more beneficial.
  - The identified importance of papers can change drastically during recursion
- TRM is not fundamentally dependent on transformers

## Downsides of removing attention

- MLP is less flexible, dimension-wise
- Although non-linear MLPs can learn input-dependent behaviour, they do not construct a new attention matrix for every input.
- The TRM performs a lot worse on Maze-Hard, ARC-AGI-1 and ARC-AGI-2 due to the drawbacks and lack of flexibility in the MLP method.

## Exponential Moving Average (EMA)

- HRM tends to overfit rapidly and experience instability for small datasets such as the ones in Sudoku-extreme and Maze-Hard
- Ordinary gradient descent uses $$\theta_{t+1} = \theta_t + \eta \nabla_\theta L$$
  - Every step modifies the weights
  - The weights can fluctuate because different batches produce different gradients
- Maintain two sets of weights, not just one
  - $$\theta_t$$: Actual weights being trained through backpropagation
  - $$\bar{\theta}_t$$: Exponentially averaged weights
- After each step, update the EMA weights:
  - $$\bar{\theta}_t = \beta \bar{\theta}_{t-1} + (1 - \beta)\theta_t$$
  - $$\beta$$ is the decay coefficient. The paper uses $$\beta = 0.999$$
    - They use a very high value for $$\beta$$, but it is justified because there are tens of thousands of runs.
  - Expand $$\bar{\theta}_t$$:
    - $$
      \begin{aligned}
      \bar{\theta}_t &= (1-\beta)\theta_t \\
      &\quad + \beta(1-\beta)\theta_{t-1} \\
      &\quad + \beta^2(1-\beta)\theta_{t-2} \\
      &\quad + \beta^3(1-\beta)\theta_{t-4} \\
      &\quad + \cdots
      \end{aligned}
      $$
    - $$
      \begin{aligned}
      \bar{\theta}_T &= (1-\beta) \sum_{t=1}^{T} \beta^{t-1}\theta_{T-t+1} \\
      &\quad + \beta^T \bar{\theta}_0
      \end{aligned}
      $$
    - It is like an exponential/recursive function
  - The contribution/impact of a past $$\theta$$ decreases exponentially with age
- EMA does not guarantee better generalization. It just stabilizes the model’s weights.

## Number of reasoning steps and performance

- Increasing the number of recursive reasoning steps does not always increase performance
- For Sudoku-Extreme, the best values of $$n$$ and $$T$$ according to the paper’s author is $$n = 6$$ and $$T = 3$$
  - $$n$$ is the number of updates of $$z$$ per recursive cycle
  - $$T$$ is the number of updates of $$y$$ per run
- The depth is: $$\mathrm{Depth} = T(n + 1)n_{\mathrm{layers}}$$, which is $$3 \times 7 \times 2 = 42$$ for the original TRM
  - $$n_{\mathrm{layers}}$$ is the number of layers
  - By “original TRM” I meant the Sudoku TRM in the paper
- The backpropagation depth is 14 layers
- Something else to take note of is that increasing $$T$$ does not change the number of layers for backpropagation, while increasing $$n$$ increases the number of layers for backpropagation. It also increases the activation memory.

The paper criticizes the biological arguments made in the Hierarchical Reasoning Model paper quite harshly, haha.

## References

A. Jolicoeur-Martineau, “Less Is More: Recursive Reasoning with Tiny Networks,” arXiv preprint arXiv:2510.04871, 2025. [Online]. Available: [https://arxiv.org/abs/2510.04871](https://arxiv.org/abs/2510.04871)
