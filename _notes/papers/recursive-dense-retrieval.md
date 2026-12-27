---
title: "Recursive Dense Retrieval"
study_order: 4
---

These are my notes on the paper with AI-assisted learning, not AI-generated notes. Please refer to the [original publication](https://arxiv.org/abs/2612.18472) for authoritative details.

## Quick summary

- RDR recursively generates new probe vectors based on previously retrieved documents
  - I got scooped, bro
- The mechanism creates a retrieval tree. Each time a paper is retrieved, it branches off into, e.g., 3 different directions.
  - Then aggregates relevance scores across the entire tree.

## Introduction

### Limitations of conventional retrieval

Conventional embedding-based retrieval systems work like this:

$$
z = f_\theta(q)
$$

- $$q$$: query
- $$z$$: search probe embedding

The system retrieves documents based on cosine similarity:

$$
\operatorname{sim}(z,e_d) = \frac{z^\top e_d}{\lVert z\rVert\,\lVert e_d\rVert}
$$

- $$e_d$$ is the embedding of a document

Limitation: Newly retrieved information cannot directly influence the original search vector.

- P.S. check this out: [*Why Single-Vector Retrieval Is Insufficient for Scientific Discovery*](https://maxchen1105.github.io/blogs/single-vector-retrieval/)

### Three types of retrieval

Single-hop refinement

- Improve the relevance of a search by iteratively incorporating information about the same concept

Multi-hop depth

- Retrieve one piece of info that helps determine what to retrieve next

Multi-hop width

- Retrieve complementary info covering different parts of a larger/broader problem

### Research question

Can the embedding model itself determine what to search for next, without relying on an external LLM to generate new textual queries?

Solution:

Instruction-conditioned encoder. Conceptually:

$$
z_{t+1} = f_\theta(\iota,q,O_t)
$$

- $$\iota$$: retrieval instruction
- $$q$$: original query
- $$O_t$$: previously observed documents
- $$z_{t+1}$$: next search probe
- $$f_\theta$$: trained encoder

Lacuna basically got scooped at the surface level.

- RDR is now a mandatory baseline for Lacuna.

## Related work

Pretty important for Lacuna since it establishes which parts of recursive retrieval have already been investigated.

The authors split previous research into three categories

### Test-time refinement

First category: Pseudo-Relevance Feedback (PRF)

- Use initially retrieved documents to improve the original query

PRF primarily attempts to improve the relevance of an existing search direction.

- Not for Lacuna. Topical relevance is not what Lacuna is aiming for.

### Decomposition-free multi-hop retrieval

Retrieving information that helps determine what to retrieve next.

### Search and aggregation

Most relevant to my multi-probe architecture.

CoR specifically targets academic paper retrieval

- Use an LLM to decompose a query paper into multiple aspects
- Search for relevant papers for each aspect
- Promote retrieved papers into new queries
- Recursively expand the retrieval tree
- Aggregate the rankings using reciprocal rank fusion

MMR:

$$
\begin{aligned}
d^* = \underset{d\in R\setminus S}{\arg\max}\;\bigl[
&\lambda\operatorname{sim}(d,q) \\
&-(1-\lambda)\max_{s\in S}\operatorname{sim}(d,s)\bigr]
\end{aligned}
$$

- $$R$$: candidate document set
- $$S$$: already selected documents
- $$q$$: original query
- $$d$$: candidate document
- $$\lambda$$: relevance-diversity trade-off
- $$d^\ast$$: next document to select

The first term rewards relevance; the second penalizes redundancy.

- Useful for Lacuna

CoveR

- Instead of exclusively using relevance labels, it incorporates supervision indicating which sub-questions a document can answer
- Read before designing Lacuna’s training methods/objectives

### What RDR contributes over previous work

RDR combines learned contextual queries, recursive retrieval tree construction, and global relevance aggregation across different search states.

- Third contribution is quite important

## Recursive Dense Retrieval

Main methodology section.

Architecture consists of three components

- Instruction-conditioned encoder that generates search probes
- Recursive retrieval tree that gathers information
- Global readout mechanism that ranks retrieved documents

The methodology is relatively simple. A lot of the contribution is from how the encoder is trained.

### Variables

| Symbol | Meaning |
| --- | --- |
| $$\mathcal{D}$$ | Entire document corpus |
| $$d$$ | An individual document |
| $$e_d$$ | Precomputed embedding of document $$d$$ |
| $$\iota$$ | Retrieval instruction |
| $$q$$ | Original query, text form |
| $$O_s$$ | Ordered observations associated with state $$s$$ |
| $$s$$ | Current search state |
| $$f_\theta$$ | Trained contextual encoder |
| $$z_s$$ | Generated search probe |
| $$\ell_s(d)$$ | Similarity between probe and document |
| $$H$$ | Number of tree levels |
| $$b$$ | Branching factor |
| $$K$$ | Number of documents retrieved per state |

### Instruction-conditioned next-state prediction

Construct the search state:

$$
s = [\iota;q;\operatorname{ctx}(O_s)]
$$

- Semicolons represent concatenation
- $$s$$ is text, not an embedding
- $$\operatorname{ctx}$$ converts retrieved artifacts into text-based representations

Generate the search probe:

$$
z_s = f_\theta(s)
$$

- Entire search state is passed through the encoder
- Authors chose an encoder based on Qwen3-Embedding-8B

Retrieve documents:

$$
\ell_s(d) = \cos(z_s,e_d) = \frac{z_s^\top e_d}{\lVert z_s\rVert\,\lVert e_d\rVert}
$$

- Documents ranked by similarity to $$z_s$$

Document embeddings remain fixed throughout inference

### Continuation and recovery instructions

**Continuation:** Find missing information given what has already been retrieved.

**Recovery:** Correct the search direction when previously retrieved information is bad.

- Misleading or not relevant enough

Both use the same encoder and weights.

$$
\begin{aligned}
z_{\mathrm{cont}} &= f_\theta([\iota_{\mathrm{cont}};q;\operatorname{ctx}(O_s)]) \\
z_{\mathrm{rec}} &= f_\theta([\iota_{\mathrm{rec}};q;\operatorname{ctx}(O_s)])
\end{aligned}
$$

- Learned during training

### Recursive retrieval tree

Width and depth introduced
Authors use

- $$H=4$$
  - Evaluate for four levels, including initial query
- $$b=3$$
  - Select up to three documents to continue with
- $$K=200$$
  - Retrieve 200 candidate documents from each search probe

The fourth level should have 27 states.

Maximum number of search states:

$$
N_{\mathrm{states}} = \sum_{h=0}^{H-1} b^h
$$

- Basic sum. For the previous example, $$N_{\mathrm{states}}=1+3+9+27=40$$

Look at one branch of the tree:

- At the root: $$s_{0}=[\iota ;q;\varnothing]$$
- Retrieve a document $$d_{1}$$, then construct: $$s_{1}=[\iota ;q;\operatorname{ctx}(d_{1})]$$
- Retrieve another document $$d_{2}$$: $$s_{2}=[\iota ;q;\operatorname{ctx}(d_{1},d_{2})]$$
- Again: $$s_{3}=[\iota ;q;\operatorname{ctx}(d_{1},d_{2},d_{3})]$$
- Each state generates a new search probe: $$z_{s_i}=f_\theta(s_i)$$

Different branches have different observations and therefore generate different search directions.

### Global readout

Equation (1) in the paper
Now we have potentially thousands of retrieved document entries. How should we combine them into one final ranking?

The authors introduce two equations.

$$
p_s(d) = \frac{\mathbf{1}[d\in\mathcal{C}_s]\,\exp(\ell_s(d)/\tau)}{\displaystyle\sum_{u\in\mathcal{C}_s}\exp(\ell_s(u)/\tau)}
$$

For documents in $$\mathcal{C}_s$$, this is $$\operatorname{softmax}(\ell_s/\tau)_d$$.

- $$\mathcal{C}_s$$: Top-$$K$$ documents retrieved by state $$s$$
- $$u$$: index variable representing a document
- $$\tau$$: softmax temperature, authors set to $$0.05$$
  - Low temperature: favours the highest-scoring documents
  - High temperature: less favour, relevance distributed more evenly
  - Normal softmax temperature is $$1$$
- $$p_s(d)$$: normalized relevance score
- $$\mathbf{1}[d\in\mathcal{C}_s]$$: $$1$$ if $$d$$ was retrieved by this state, otherwise $$0$$

Softmax applied to the cosine similarity scores of the top 200 documents
If a document is not within that state’s top-$$K$$, its relevance score for that state is $$0$$.

$$
r(d) = \frac{1}{L}\sum_{h:\,\mathcal{F}_h\ne\varnothing}\frac{1}{\lvert\mathcal{F}_h\rvert}\sum_{s\in\mathcal{F}_h}p_s(d)
$$

- Average those level scores across the entire tree
- $$\mathcal{F}_h$$: set of search states at level $$h$$
- $$\lvert\mathcal{F}_h\rvert$$: number of states at that level
- $$L$$: number of nonempty levels
- $$r(d)$$: final global relevance score

Two averaging operations

- Average relevance scores across all states within a level
- Average those level scores across the entire tree

Average by level, or else the deepest level would dominate since it contains more search states.

## Recursive Retrieval Worlds (RRW)

How the encoders learn to generate useful search probes conditioned on previously retrieved information.

Hard part: generate training data for RDR.

Lacuna will likely face the same problem: a lack of training data.

### Training corpus

The authors made a dataset called Recursive Retrieval Worlds (RRW) containing 4.75 million training samples.

- All training samples follow the format: $$(\iota ,q,O_s,d^{+})$$
- $$\iota$$: retrieval instruction
- $$q$$: original query
- $$O_s$$: previously observed documents
- $$d^{+}$$: target document to retrieve next

The encoder receives the first three variables and learns to generate one pointing towards the fourth ($$d^+$$).

$$
z_s = f_\theta([\iota;q;\operatorname{ctx}(O_s)])
$$

Training objective: make $$z_s$$ similar to the embedding of $$d^{+}$$.

### Constructing training samples

There are four main types of training examples.

- Ordinary retrieval
- Evidence-chain retrieval
- Complementary evidence
- Recovery supervision

#### Ordinary retrieval

- Simplest training sample
- Contains no previous observations

#### Evidence-chain retrieval

Suppose we know that answering a question requires three documents:

$$
d_1\rightarrow d_2\rightarrow d_3
$$

We can turn this into a chain of separate training examples:

| Training sample | Observations | Target |
| --- | --- | --- |
| 1 | $$\varnothing$$ | $$d_1$$ |
| 2 | $$d_1$$ | $$d_2$$ |
| 3 | $$d_1,d_2$$ | $$d_3$$ |

- This teaches the encoder to search for information that becomes relevant after retrieving previous information
- Individually supervised transitions. Do not need to backpropagate through the entire chain.

#### Complementary evidence

- Instead of requiring a sequential evidence chain, a question might require multiple pieces of information that cover different parts of it.

#### Recovery supervision

- Authors purposefully added misleading observations into training samples without changing the correct target
- Teaches the encoder to not blindly trust previous information
- Without recovery supervision, the entire branch could collectively drift

### Training

Equation (2) in the paper

Main mathematical component of Section 4.

Authors use a contrastive loss:

$$
\begin{gathered}
\mathcal{L}(s,d^+) \\
= -\log\frac{\exp\!\left(\cos(f_\theta(s),e_{d^+})/\tau_{\mathrm{train}}\right)}
{\displaystyle\sum_{d\in\{d^+\}\cup\mathcal{N}_s}\exp\!\left(\cos(f_\theta(s),e_d)/\tau_{\mathrm{train}}\right)}
\end{gathered}
$$

Looks complicated, but is basically the same softmax algorithm we just covered, followed by a negative logarithm.

Variables

- $$s$$: search state containing instruction, query and observations
- $$f_\theta(s)$$: generated search probe
- $$d^+$$: correct target document
- $$e_{d^+}$$: embedding of correct target document
- $$\mathcal{N}_s$$: set of negative documents
- $$e_d$$: embedding of document $$d$$
- $$\tau_{\mathrm{train}}$$: softmax training temperature
  - Authors use $$0.02$$

$$
z_s = f_\theta(s),\qquad \ell_d = \cos(z_s,e_d)
$$

$$
\mathcal{L}(s,d^+) = -\log
\frac{\exp(\ell_{d^+}/\tau_{\mathrm{train}})}
{\displaystyle\sum_{j\in\{d^+\}\cup\mathcal{N}_s}\exp(\ell_j/\tau_{\mathrm{train}})}
$$

$$
p_d = \frac{\exp(\ell_d/\tau_{\mathrm{train}})}
{\displaystyle\sum_{j\in\{d^+\}\cup\mathcal{N}_s}\exp(\ell_j/\tau_{\mathrm{train}})}
$$

$$
\mathcal{L}(s,d^+) = -\log p_{d^+}
$$

Backpropagate:

$$
\theta\leftarrow\theta-\eta\nabla_\theta\mathcal{L}
$$

The authors fine-tuned Qwen3-Embedding-8B using supervised contrastive learning, not reinforcement learning.

### Evaluation setup

Capabilities evaluated

- Single-hop: nDCG@10
- Multi-aspect: $$\alpha$$-nDCG@10
- Multi-hop: Recall@5 and Recall@10

Recall@10 measures the fraction of all relevant documents retrieved in the top 10 results.

nDCG@10 additionally rewards placing relevant documents higher in the ranking.

$$\alpha$$-nDCG@10 additionally accounts for coverage and redundancy across different query aspects.

- Important for Lacuna

My takeaways

- Recursive retrieval does not require training an entire recursive system from one end to the other. RDR trained transitions or individual choices.
- I could use a similar contrastive objective for my TRMs

## Experiments

Tests four research areas:

- Does recursive retrieval improve multi-hop retrieval?
- Does it also improve ordinary single-hop retrieval?
- How to allocate computation between depth and width
- Improvement from search strategy vs. Improvement from final ranking mechanism.

### RQ1 - Multi-hop retrieval: depth versus width

Four benchmarks

- MuSiQue: finding documents connected through multi-hop evidence chains
- BrowseComp+: retrieving evidence across difficult multi-source questions
- FanOutQA: finding complementary evidence from multiple sources
- FRAMES: multi-source evidence retrieval and aggregation

First two mostly test evidence chaining, second two mostly test coverage.

Three main configurations

- Single-step: generate only one search probe
- Backbone with recursive search: use original Qwen3 model in RDR’s retrieval tree
- RDR: pretty self-explanatory

RDR achieved pretty substantial improvement across all four categories.

Control experiment: The authors took the original Qwen3 encoder and ran it through the same retrieval tree.

- Results improved only marginally

Significance of the control experiment

- Encoder must learn to use the newly acquired information
  - Main contribution of RDR’s training procedure
- Repeatedly encoding the accumulated context does not automatically produce substantial improvements

The authors tested two additional mechanisms: recovery fusion and assembly.

#### Recovery fusion

- Re-encode the same observations using the recovery instruction and combine its scores with the original continuation view
- Improves Recall@5 by ~1.17 points
- Z-agreement fusion
  - Calculate document scores from the primary view.
  - Calculate document scores from the recovery view.
  - Standardize each view's scores into z-scores.
  - Add the two standardized scores.

$$
s_{\mathrm{agree}}(d) = z_{\mathrm{primary}}(d) + z_{\mathrm{recovery}}(d)
$$

#### Assembly

- Set-conditioned selection
- Each branch knows its own documents, but not the documents chosen by sibling branches. Assembly tries to solve this problem.
- Assembly can also hurt performance on chained-evidence benchmarks

#### Assembly step 1: Make a candidate pool

First, take ~50 documents from the retrieval tree.

Candidate pool:

$$
\mathcal{C} = \{d_1,d_2,d_3,\ldots,d_{50}\}
$$

Assembly selects from the candidate pool.

#### Assembly step 2: Select first document

Select the highest-scoring document, starting with $$S_0=\varnothing$$:

$$
d_1 = \underset{d\in\mathcal{C}}{\arg\max}\;\cos\!\left(f_\theta([\iota_{\mathrm{set}};q;\operatorname{ctx}(S_0)]),e_d\right)
$$

Now, $$S_1=\{d_1\}$$.

#### Assembly step 3: Select next document

$$
d_2 = \underset{d\in\mathcal{C}\setminus S_1}{\arg\max}\;\cos\!\left(f_\theta([\iota_{\mathrm{set}};q;\operatorname{ctx}(S_1)]),e_d\right)
$$

$$
S_2 = \{d_1,d_2\}
$$

Results for assembly:
Big improvement only on FanOutQA

- Slightly hurts the chained-evidence benchmarks
- Selecting a diverse collection of documents $$\ne$$ useful sequential chain

### Does recursion improve single-hop retrieval?

For ordinary retrieval, not for documents that need to be chained.

Six benchmarks

- BRIGHT: reasoning-intensive retrieval
- BRIGHT-Pro: multi-aspect reasoning retrieval
- NanoBEIR: general-purpose retrieval
- ToolRet: tool selection
- CoIR: code retrieval
- TopiOCQA: conversational retrieval

Almost all had small improvements. The largest improvement was in TopiOCQA.

Why?

- A conversation keeps evolving/steering directions. New information and recursive retrieval would obviously likely perform better.

### Depth vs. breadth

Experiment:

- $$\mathrm{RDR}(H=4,b=3)$$ and $$\mathrm{RDR}(H=2,b=39)$$
- Both have a total of 40 search states

The deeper tree almost always outperforms the wider one.

Optimal breadth and depth depend on the retrieval objective.

- Important for Lacuna

Computational cost is to be taken into account too.

### Search strategy vs readout

Possibly the most interesting argument in the paper.

Recall that RDR has two distinct components

- Search: generating new search states
- Readout: combining relevance scores from those states

Which component contributes more to performance?

Experiment 1: compare different search strategies

- RDR performs best
- However, this doesn’t tell us whether the advantage comes from the search strategy or the readout.

Experiment 2: change the readout

Compared three ways of evaluating documents

- Terminal-state scoring: only use the final search state
- Path-based scoring: score documents according to the search path that retrieved them
- Global readout: aggregate scores across all search states

The global readout greatly improved performance even when the search strategy didn’t change.

### Main findings

- Learned contextual updates matter
- Recursion helps ordinary retrieval too
- Global readout is extremely important

## Ablations and further studies

Very short section. Most supporting experiments are in the appendices.

### Learned contextual updates vs. additional computation

Do RDR’s improvements come from learned recursive retrieval or more computation?

Using the original Qwen3-Embedding-8B, the results with recursive retrieval were a lot worse.

Result/conclusion for this section: retrieval-conditioned reasoning is a capability that needs to be learned, not something that automatically comes from feeding retrieved information into a model.

### Does RDR actually retrieve better documents?

Is RDR discovering more useful information or just better at ranking information?

They tested RDR and Qwen3 with another 27B-parameter reranker LLM.

The RDR performed noticeably better even with another paper ranking mechanism.

RDR improves the candidate pool, not just the ranking.

### Candidate pool quality

Recall@50 RDR results: noticeably higher than all baselines.

Discovery vs. selection

- Like the PTRM, RDR faces problems with correct ‘answer’ selection.
  - PTRM’s Q-head

For Lacuna: stage 1 doesn’t need to perfectly rank every retrieved paper.

## Conclusion

Authors note three main contributions

- Learned contextual updates
- Unified retrieval
- Global readout

Experiments suggest that improvements are likely not only from more inference computation.

## Limitations

### Computational efficiency

RDR has repeated encoder evaluations
For $$H=4$$ and $$b=3$$, there are up to $$40$$ forward passes through an $$8$$-billion-parameter encoder.

Every next state re-encodes previous observations.

TRM carries latent states forward through recursive reasoning.

- Might cause an information bottleneck

### Fixed hyperparameters

Fixed hyperparameters such as $$\tau =0.05$$ and $$K=200$$ were tuned for RDR, not for competing encoders.

### Limited corpus sizes

Unclear how exact search would perform for larger corpus sizes.

## My thoughts

For Lacuna:

- Design candidate generation and candidate aggregation separately. RDR shows that the aggregation mechanism can have a big impact on retrieval quality.
  - Rethink their global averaging mechanism. Combining papers could revert RDR’s goal.
- Their chained-evidence aggregation mechanism only gives single embeddings relevance scores, not for the branch. Chained evidence should not be separated after being chained.
  - Evaluate the chained evidence based on the chain

The authors did no actual comparison with LLM query decomposition.

- Are RDR’s methods more effective, or just computationally efficient?
  - Question for Lacuna too

Constructing contextual training samples using existing LitSearch labels

- Should I still use LitSearch?

## References

[1] J.-J. Erker, I. Paul, N. Yadav, N. Reimers, G. Glavaš, and I. Gurevych, “Recursive Dense Retrieval,” arXiv:2612.18472, Dec. 2026. [Online]. Available: [https://arxiv.org/abs/2612.18472](https://arxiv.org/abs/2612.18472)
