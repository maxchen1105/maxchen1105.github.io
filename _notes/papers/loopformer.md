---
title: "LoopFormer: Elastic-Depth Looped Transformers for Latent Reasoning via Shortcut Modulation"
study_order: 5
---

These are my notes on the paper with AI-assisted learning, not AI-generated notes. Please refer to the [original publication](https://arxiv.org/abs/2602.11451) for authoritative details.

Format:

- Problem
- Related work
- Core insight
- Methodology
- Evaluation
- Results
- Assumptions
- Limitations
- My thoughts
- Mock peer review
- References

## Problem

Many current looped transformers have two problems

- Poor generalization across computational depths
  - A peak in performance per number of loops
    - Like a TRM overshooting
  - Model needs to learn how to “distribute” its reasoning
- Representation stagnation
  - Training a model to produce useful outputs at EVERY iteration can encourage it to overshoot or “converge prematurely”
  - Additional loops after can often fail to produce improvements, giving nearly the same answer for multiple iterations
    - Waste of computational resources
    - One of TRM’s problems, briefly mentioned in one of my previous blog posts
    - Can also be a cause of poor generalization across computational depths

## Related work

Four categories

- Recursive transformers
- Dynamic computation
- Latent reasoning
- Diffusion models & shortcut conditioning

Check the paper.

## Core insight

The amount of progress made during each recursive loop/iteration should depend on the amount of available computational budget.

Model receives two additional inputs every iteration

- $$t$$: How far along the reasoning process it currently is
  - Starts with $$t=0$$
  - Reasoning ends when $$t=1$$
- $$\Delta t$$: How much progress the model should make in the current iteration
  - Recall from physics class: $$\Delta$$ basically means the difference/change.
  - For $$\Delta t=0.25$$, it takes four steps to reach $$t=1$$. This also means that the model reasons a quarter total each time.
    - Assuming $$\Delta t$$ stays the same
- Different from early exiting

A model with fewer recursions can mimic one with more recursions by taking larger steps.

## Methodology

### Variables and notation

| Symbol | Meaning |
| --- | --- |
| $$T$$ | Number of input tokens |
| $$X$$ | Input sequence of tokens: a vector of token IDs, or indices, with dimensions $$T\times 1$$ |
| $$d$$ | Transformer hidden dimension |
| $$h^{(i)}\in\mathbb{R}^{T\times d}$$ | Hidden state after $$i$$ iterations |
| $$k$$ | Number of distinct Transformer blocks, not counting repeats |
| $$L$$ | Maximum number of loop iterations |
| $$M$$ | Number of iterations during inference; $$M=1/\Delta t$$ for constant step sizes |
| $$S$$ | Number of iterations in a sampled trajectory during training |
| $$t_i$$ | Cumulative progress after iteration $$i$$ |
| $$\Delta_i=t_i-t_{i-1}$$ | Step size, or amount of change, in iteration $$i$$ |
| $$\phi_k$$ | Stack of $$k$$ Transformer blocks |

$$\phi_k$$ is not a stack of Transformer models, just a stack of Transformer blocks.

If $$k=3$$:

$$
\phi_3 = B_3\circ B_2\circ B_1
$$

- $$B_i$$ is a Transformer block
- These blocks are modified so that they are also dependent on $$t$$ and $$\Delta$$

Model architecture: $$(k\otimes L)$$

- $$k$$ distinct Transformer blocks that can be used/applied up to $$L$$ times in one trajectory

### Architecture

Steps

1. Initialize the hidden representation
2. Define the trajectory
3. Encode time and step size
4. Modulate the Transformer blocks
5. Recursively apply the shared stack

#### Step 1: Initialize the hidden representation

$$
h^{(0)} = E_{\mathrm{tok}}(X) + E_{\mathrm{pos}}[1:T]
$$

Simply the sum of token embeddings and positional embeddings.

#### Step 2: Define the trajectory

Only requirement:

$$
\sum_{i=1}^{M}\Delta_i = 1
$$

#### Step 3: Encode time and step size

Two different networks transform $$t_{i-1}$$ and $$\Delta_i$$ into $$d$$-dimensional vectors.

- Each network has sinusoidal Fourier features followed by a two-layer MLP

$$
\begin{aligned}
e_t &= \phi_t(t_{i-1}) \\
e_\Delta &= \phi_\Delta(\Delta_i)
\end{aligned}
$$

Then added together:

$$
c_i = e_t + e_\Delta
$$

- Conditioning vector

Also:

- During training, the step sizes are randomized
- During inference, the step sizes are chosen by the user. So the model does not choose the step sizes by itself
- Could we make it so that the model could also choose the step sizes?

#### Step 4: Modulate the Transformer blocks

Main architectural modification

$$
\begin{bmatrix}
\alpha_{\mathrm{msa}} \\
\alpha_{\mathrm{mlp}} \\
\gamma_{\mathrm{msa}} \\
\gamma_{\mathrm{mlp}}
\end{bmatrix}
= W\operatorname{SiLU}(c_i)+b
$$

- $$W\in\mathbb{R}^{4d\times d}$$
- $$b\in\mathbb{R}^{4d\times 1}$$
- $$\alpha_{\mathrm{msa}},\alpha_{\mathrm{mlp}},\gamma_{\mathrm{msa}},\gamma_{\mathrm{mlp}}\in\mathbb{R}^{d\times 1}$$
- The four column vectors on the left are concatenated vertically.

Four vector roles

| Vector | Role |
| --- | --- |
| $$\gamma_{\mathrm{msa}}$$ | Modifies attention input |
| $$\alpha_{\mathrm{msa}}$$ | Modifies attention output before residual addition |
| $$\gamma_{\mathrm{mlp}}$$ | Modifies feedforward input |
| $$\alpha_{\mathrm{mlp}}$$ | Modifies feedforward output before residual addition |

How are the vectors used?

The feature vectors are transposed and broadcast across the token rows of $$h$$ below.

**Modification 1: Scale the input into attention**

Recall:

$$
h' = h+\operatorname{MHSA}(\operatorname{RMSNorm}(h))
$$

The attention input changes to:

$$
\bar{h} = \operatorname{RMSNorm}(h)\odot(1+\gamma_{\mathrm{msa}}^\top)
$$

- Some features are suppressed and others are amplified

**Modification 2: Gate the residual updates**

$$
\begin{aligned}
\widetilde{h} = h+\alpha_{\mathrm{msa}}^\top\odot{}&\operatorname{MHSA}\bigl( \\
&\operatorname{RMSNorm}(h)\odot(1+\gamma_{\mathrm{msa}}^\top)\bigr)
\end{aligned}
$$

$$
\begin{aligned}
h' = \widetilde{h}+\alpha_{\mathrm{mlp}}^\top\odot{}&\operatorname{FFN}\bigl( \\
&\operatorname{RMSNorm}(\widetilde{h})\odot(1+\gamma_{\mathrm{mlp}}^\top)\bigr)
\end{aligned}
$$

- Controls the strength of each feature of the attention output’s contribution to the residual update. Gates are not constrained between $$0$$ and $$1$$
- Scaling then gating.

Why do all this?

- The Transformer block can now perform different computations depending on $$t$$ and $$\Delta$$, without changing the underlying attention or feedforward weights each time.
  - Flexible computation depending on $$t$$ and $$\Delta$$ without needing multiple specialized Transformers.
- Examples:
  - $$t=0,\Delta=0.5$$: big shortcut steps
  - $$t=0,\Delta=0.125$$: small steps
  - $$t=0.9,\Delta=0.1$$: small answer refinement
- The model must also learn these behaviours or methods during training.

Extra

- MHSA stands for Multi-head Self-Attention
- $$W$$ and $$b$$ are learned parameters that remain fixed per run. The four modulation vectors are generated each loop.

#### Step 5: Repeatedly apply the shared Transformer stack

Main equation:

$$
h^{(i)} = \phi_k(h^{(i-1)};t_{i-1},\Delta_i)
$$

Generating final prediction:

$$
Z = h^{(M)}W_{\mathrm{LM}}^\top
$$

- $$Z\in\mathbb{R}^{T\times\lvert V\rvert}$$, where $$\lvert V\rvert$$ is the vocabulary size

Use softmax.

- During inference, we only apply softmax to the last row for the answer

### Training

Train the model to perform well regardless of the number of recursive iterations.

Shortcut-consistency training

- Sample a training batch
- Construct two trajectories
- Calculate losses

#### Step 1: Sample a training batch

Unlike during inference, supervise the next-token prediction at every position, rather than just the last position.

#### Step 2: Construct two trajectories

- First trajectory: $$L$$ recursive iterations with constant step sizes, $$\Delta_i=1/L$$
- Second trajectory: Randomly sample the number of iterations $$S$$ and a valid step schedule for $$S$$

#### Step 3: Calculate the three losses

$$
\mathcal{L} = \mathcal{L}_L+\lambda_1\mathcal{L}_S+\lambda_2\mathcal{L}_{\mathrm{cons}}
$$

The authors set $$\lambda_1=\lambda_2=0.1$$, so:

$$
\mathcal{L} = \mathcal{L}_L+0.1\mathcal{L}_S+0.1\mathcal{L}_{\mathrm{cons}}
$$

**Full trajectory loss: $$\mathcal{L}_L$$**

$$
Z_L = \operatorname{LMHead}(h^{(L)})
$$

$$
\begin{aligned}
\mathcal{L}_L &= \operatorname{CE}(Z_L,Y) \\
&= -\frac{1}{T}\sum_{j=1}^{T}\log P_L(j,y_j)
\end{aligned}
$$

**Shortcut prediction loss: $$\mathcal{L}_S$$**

$$
\begin{aligned}
Z_S &= \operatorname{LMHead}(h^{(S)}) \\
\mathcal{L}_S &= \operatorname{CE}(Z_S,Y)
\end{aligned}
$$

- Exact same thing with the shorter trajectory.

**Shortcut consistency loss: $$\mathcal{L}_{\mathrm{cons}}$$**

- Most important part of the training methodology

$$
\mathcal{L}_{\mathrm{cons}} = \left\lVert\operatorname{stopgrad}(h^{(L)})-h^{(S)}\right\rVert_F^2
$$

- Squared error loss between the full and shortcut trajectories.
- Small inconsistency in the paper. Check the end of my notes for more information.

#### Step 4: What does stopgrad do?

Both the shortcut and full trajectories use the same model weights $$\theta$$.

When calculating the consistency loss, treat $$h^{(L)}$$ as a fixed target. Use stopgrad so that the gradient only flows through the shortcut branch.

Encourage the shortcut trajectory to move towards the full trajectory, not both to move towards each other.

- Self-distillation?
- Both trajectories use the same updated weights

#### Step 5: Update the weights

Recall:

$$
\mathcal{L} = \mathcal{L}_L+0.1\mathcal{L}_S+0.1\mathcal{L}_{\mathrm{cons}}
$$

Model parameters updated using gradients and AdamW.

## Evaluation

### Setup

- Trained on 25B tokens from The Pile
- Evaluated with different values of $$k,L$$ and $$M$$
- Uniform step sizes used unless stated otherwise

### Baselines

- Standard non-looped Transformer
- Conventional looped Transformer
- TMLT (Time-Modulated Looped Transformer)
- Early exit variants with and without consistency training

### Language modelling and reasoning

- Perplexity across three datasets
- Zero-shot accuracy across ten language benchmarks

### Computational scaling

- Investigates how increasing $$k$$ and $$M$$ respectively impacts performance
- Compare other architectures with similar inference budgets

### Representation collapse

- Whether hidden representations stagnate across iterations
- Anisotropy, curvature, prompt entropy, and CKA similarity are used as diagnostics

### Trajectory scheduling

- Evaluate different step-size schedules under the same number of iterations
- Investigate whether the allocation of computational progress affects the performance independently of computational cost

## Results

I only noted down the results of experiments most relevant to my interests/direction.

### Language modelling and reasoning

LoopFormer very slightly beats all the looped baselines with the same computational budget. The conventional Transformer still works better, but LoopFormer uses 3 distinct Transformer blocks while the conventional Transformer uses 24 distinct ones.

LoopFormer’s improvement compared to fixed-depth TMLT is minimal, but LoopFormer’s advantage is its flexibility.

### Scaling recursive computation

Compared against TMLT-EE and Naive-Loop-EE

- Naive early exiting performs better than LoopFormer at $$M=2$$
- LoopFormer makes better use of computational budget as $$M$$ increases
  - Not sure if this is true for $$M>8$$, as the paper only measured up to $$M=8$$ for the $$k=3$$ configuration

LoopFormer can reliably operate at different reasoning depths.

### Representation collapse

Authors’ observation

- Early exit baselines usually produce highly similar representations across iterations.
- LoopFormer, however, produces larger representational changes.

LoopFormer has more evidence of change in anisotropy, curvature, prompt entropy and CKA.

- Not direct proof of continuous improvement, but supporting evidence of it.

### Trajectory scheduling

Even when the computational budget $$M$$ is identical, different step-size budgets can cause very different performance.

The better-performing schedules usually start with large steps and end with smaller steps

- Decreasing step size
- More refinement?
- Can experiment with this with TRMs

### Training computation overhead

Also look at Appendix B.3

Since LoopFormer has two trajectories during training, it uses about 50% more FLOPs than a fixed-loop model under the same token budget.

When the authors control the total training FLOPs, LoopFormer no longer beats TMLT at max depth.

## Assumptions

Authors did not explicitly include an assumptions section, but there are multiple stated/obvious ones in the paper.

### Recursive computation is compressible

The architecture assumes that for reasoning tasks, multiple smaller transformations could be approximated by fewer larger transformations. But can all reasoning tasks be reliably compressed into fewer transformations?

### Full trajectory is a good teacher

Read the “My thoughts” section at the end of these notes. I elaborated a lot on my opinions and ideas there.

### Different trajectories should reach similar endings

The consistency objective assumes that trajectories with different computational budgets should produce similar predictions. There are also likely multiple valid representations which lead to the correct prediction.

## Limitations

Ones admitted by the author.

**No adaptive computation allocation**

- Model cannot independently determine or choose $$M$$ or $$\Delta_i$$; they need to be specifically specified
  - Very big problem, but that can be left for later.

**Increased training cost**

- Approximately 50% more training FLOPs
- Approximately 30% more training time

**Hidden state evolution only correlates with answer improvement**

- What if it’s only just changing “randomly”? The authors never showed that it was positive evolution.
- Correlation, not causation.
- Was it just a slower converging process?

## My thoughts

**Inconsistency found!!!**

- For the training methodology, consistency loss $$\mathcal{L}_{\mathrm{cons}}$$
- Section 3.3 talks about aligning logits, aka $$Z$$, while Algorithm 1 aligns hidden states, aka $$h$$.

**Full trajectory drifting from training**

- The full trajectory shares weights with the shortcut trajectory. When the weights are changed so that the shortcut trajectory is more similar to the full trajectory, it could also “derail” and have numerous negative effects on the full trajectory. Additionally, if the shortcut trajectory was better, the training method also encourages it to mimic the worse answer, the full trajectory.
- High potential flaw
- The authors likely tried to lessen the negative possible impact of this by making $$\lambda_1$$ and $$\lambda_2$$ small. Making it small does not fix the problem, though.
- The authors should have noted this problem, as it was very obvious.

**How to possibly improve this???**

- Maintain a delayed update or a slowly updated teacher
  - Using EMA, the full trajectory changes less/later, and the short trajectory could better approximate the actual teacher. The teacher could also be susceptible to negative changes too.
- Quality assessment
  - Only take into account $$\mathcal{L}_{\mathrm{cons}}$$ when the full trajectory performs better than the shortcut trajectory.
- Combine the losses of the current full and shortcut trajectories compared to the previous teacher trajectory
  - Don’t only change the weights so that the shortcut mimics the full.
- RL policies
  - Two objectives
  - Drift penalty
    - How to enforce?
    - Maybe measure whether the drift was positive or negative, aka improvement or worse?
- Just quick ideas, nothing that actually improves the problem by too much.

**Alternative training method**

- GRPO with the shortcut trajectories, maybe don’t use the full trajectory as the teacher?

**Cosine similarity test**

- Check if the full-trajectory and consistency gradient are in the same direction nearly all the time. If the value is negative, it would mean conflicting gradient directions.

**Marginal improvements**

- 1.5 times more training compute and 1.3 times more training time is… not really worth it on its own?

I could make a blog post, trying to improve the training methods and seeing if there are any improvements and larger differences with current baselines.

## Mock peer review

**Pros**

- Computationally flexible shortcut trajectory
- Architecture is cool, mostly the modulating the Transformer blocks part
- Observation that starting out with larger steps and ending with smaller steps typically produces the best answers
  - Basic intuition could already guess this. The paper provided supporting evidence for this aspect.
- A lot of potential for future research

**Cons**

- Inconsistency
- Disregard for a definitely improvable training method
  - Seemed purposeful
- Marginal improvement over benchmarks and baselines, doesn’t beat all vanilla baselines when limited to the same FLOPs for training
- LoopFormer’s use is not too obvious. Works best when the step schedule and $$M$$ are given.
  - We would almost never have a step schedule and $$M$$ specified for the model
  - Could train a model to do that, or at least use a preliminary method for this
- No Deep Supervision-style training for intermediate reasoning processes, only evaluated the end answer.
  - I don’t mean from the start to end, but rather somewhere from the middle to the end.

**In the middle**

- Novelty and impact is slightly mid

My final rating: **6/10**

I’d like to see more evaluations for more intermediate recursive steps during inference compared to that of other models’. I’d also like to see a comparison of intermediate recursion steps of LoopFormer with itself to see if the hidden state is actually improving the whole time or simply just changing.

I’d like to see the training problems at least addressed.

I like the direction/ideas, but the paper’s obvious contributions were a bit underwhelming.

## References

[1] A. Jeddi, M. Ciccone, and B. Taati, “LoopFormer: Elastic-Depth Looped Transformers for Latent Reasoning via Shortcut Modulation,” arXiv:2602.11451, Feb. 2026. [Online]. Available: [https://arxiv.org/abs/2602.11451](https://arxiv.org/abs/2602.11451)
