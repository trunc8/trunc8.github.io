---
title: "Paper Review: MILP Models for Multi-Robot Non-Adversarial Search"
pubDate: 2021-04-01
description: "Review of MILP-based models for the Multi-robot Efficient Search Path Planning problem"
ogImage: /img/content/pr-mespp/Banner.png
theme: "Paper Reviews"
tags: []
mathjax: true
draft: false
---

*My implementation is available on [this GitHub repo](https://github.com/trunc8/multirobot-efficient-search-path-planning)*

### In One Line
This paper[^1] attempts to solve the Multi-robot Efficient Search Path Planning problem using Mixed Integer Linear Programming


### Contrasting with Previous Work
The original paper by Hollinger[^2] used sequential allocation and receding-horizon planning. In this paper, the proposed MILP models for the MESPP problem allow path enumeration to be performed in a much more efficient way by leveraging the sophisticated branching and pruning techniques of modern MILP solvers.


### Pre-requisite Terminology
#### MESPP
In Multi-robot Efficient Search Path Planning (MESPP), a team of robots is tasked with capturing a moving target within a given deadline.

#### Non-adversarial
In this paper, we assume that the target is non-adversarial. This simply means that the target doesn't try to foil the capture team's plans and sticks to its pre-defined course of actions.

#### NP-Hard
A problem is NP-Hard if every problem in NP can be reduced to it in polynomial time, so it is at least as hard as the hardest problems in NP. No polynomial-time algorithm is known for any NP-Hard problem. MESPP is NP-Hard, which is why exact solutions require search over an exponentially large space of joint paths, and why the efficiency of that search (here, through a MILP solver's branch-and-bound) matters.

#### MILP
Mixed Integer Linear Programming (MILP) is an optimization problem where some (but not necessarily all) variables are constrained to be integers, while other variables can be non-integers. It deals with linear objective function subjected to linear constraints.

#### Explicit Coordination
All robots participate in the path-planning for all robots (thus, planning in the joint path space).

#### Implicit Coordination
Multiple robots share information and plan for themselves rather than planning in the joint path space.

#### False Negatives
Target was present within sensing range but the capture robot missed it.

#### Arbitrary Capture Ranges vs Same Vertex Capture
How far the capture robot's sensing range can reach. Analogously, how close the capture team robots need to be to the moving target to declare the target as captured.
Same vertex capture means that the searcher and object must be on the same vertex to declare that target has been captured.


### Environment Representation
- We use $G = (V, E)$, as an undirected, connected, and simple graph representing a known environment with $V = \{1, 2, \dots, n\}$
- There are $n$ vertices; Discrete time intervals; There are $m$ searchers

### Optimization Problem: Objective

$$\mathbf{\pi^*} = \arg\max_{\pi \in P} \sum_{t=0}^{\tau} \gamma^t b_c(t) $$

- $\mathbf{\pi^*}$: We're trying to optimize the path taken by ALL searchers to maximize our probability of capturing the target at the earliest time.
$b_c(t)$ is the probability that the target has been captured by time $t$. Summing it over time (with discounting) rewards plans that raise the capture probability early
- $P$: set of all possible [joint paths](#explicit-coordination) across all searchers
- $\gamma^t$: $\gamma$ is discount factor (Discounting is done by raising to time t)
- $\gamma \in (0, 1)$, and the purpose is to give greater weight to finding the object sooner.

### Optimization Problem: Constraints
#### Legal Path for Searchers

$$x_v^{s,t} \in \{0,1\}, \forall s \in S, (v,t) \in V^{s,t}$$

$$y_{uv}^{s,t} \in \{0,1\}, \forall s \in S, (u,t < \tau) \in V^{s,t}, v \in \delta'(u)$$

$$y_{uv_g}^{s,\tau} \in \{0,1\}, \forall s \in S, u \in V^{s,t}(\tau)$$

- $x_v^{s,t}$ and $y_{uv}^{s,t}$ are binary variables
- $x_v^{s,t} = 1$ denotes presence of searcher $\textbf{s}$ in vertex $\textbf{v}$ at time t
- $y_{uv}^{s,t} = 1$ denotes the searcher $\textbf{s}$ will move from $\textbf{u}$ to $\textbf{v}$ in [t,t+1]
- $\delta(v)$ denotes the neighbors of $v \in V$ and $\delta'(v)$ denotes $\delta(v) \cup \{v\}$
- $v_g$ is explained below

$$ x_{v_o^s}^{s,0} = 1 = \sum_{ j \in \delta'(v_o^s)} y_{v_o^s j}^{s,0} = \sum_{ j \in V^{s,t}(\tau)} y_{j v_g}^{s,\tau}, \forall s \in S $$

$$ x_v^{s,t} = \sum_{ j \in \delta'(v) \,\cap\, V^{s,t}(t-1) } y_{j v}^{s,t-1} = \sum_{ i \in \delta'(v)} y_{v i}^{s,t}, \forall (v,t < \tau) \in V^{s,t}$$

$$ x_v^{s,\tau} = \sum_{ j \in \delta'(v) \,\cap\, V^{s,t}(\tau-1) } y_{j v}^{s,\tau-1} = y_{v v_g}^{s,\tau}, \forall v \in V^{s,t}(\tau)$$

- The first constraint:
    + Presence of searcher s at its start location is 1 (by definition)
    + The second equality forces the searcher s to take some action, whether stay in the same vertex $v_o^s$ or move to any of its neighbors
    + The last equality refers to a fictitious vertex $v_g$ that we introduce to ensure that all searchers leave the world at the deadline $\tau$. We assume $v_g$ is connected to all vertices at the deadline.
- The second constraint:
    + If a searcher s is present in vertex v at time t, the presence variable will become 1
    + Simultaneously, we ensure that it had entered vertex v from legitimate edge-sharing vertices in the previous time step
    + Also ensures that the searcher exits the vertex v legally and if presence variable is 1, the searcher picks exactly 1 destination
- The third constraint:
    + Rules at the deadline or time horizon
    + The exit rule is special, it is forced to enter the fictitious goal vertex (thus exiting the world)

#### Target's Motion

$$\beta_i^t \in [0,1], \forall i \in V \cup \{c\}, t \in \{0\} \cup T$$

$$\alpha_v^t \in [0,1], \forall v \in V, t \in T$$

- $\beta_i^t$ - entry of the belief vectors at time t
- $\alpha_v^t$ - result of the application of the motion model

$$ \beta_i^0 = b_i(0), \forall i \in V \cup \{c\} $$

$$ \alpha_v^t = \sum_{u \in V} \mathbf{M}_{uv} \beta_u^{t-1}, \forall v\in V, t\in T$$

- Here we talk about the belief propagation at any time instant t using a motion model. We can see from the second equation that $\alpha$ is being evolved from the previous belief $\beta$
- $\mathbf{M}$ represents a known motion model of the object. It is an $n\times n$ matrix, where $\mathbf{M}_{uv}$ denotes the probability that the object will move from u to v in time interval $[t,t+1]$. This has been referred to as the dispersion model $\mathbf{D}$ in the original paper by Hollinger[^2]


#### Capture Events in Same Vertex, Binary Detection

We introduce another binary variable, $\psi_v^t = 1 \iff  \exists$ at least one searcher is located in v at t

$$ \beta_v^t = \alpha_v^t (1-\psi_v^t), \forall t \in T, v \in V $$

- If at least one searcher is present in vertex v, then with perfect (binary, no false negative) detection the target cannot be at v and still uncaptured. So the belief $\beta_v^t$ becomes 0, and that probability mass moves to the capture state $c$
- Note that we're planning for the future, so this is the expected belief under the plan, not the result of a real observation
- If no searcher is present in vertex v, the best that we can predict is from the belief propagation using the motion model

The product $\alpha_v^t (1-\psi_v^t)$ is nonlinear (a continuous variable times a binary variable), so we replace it with an exact linear reformulation

$$ \beta_v^t \leq 1-\psi_v^t $$

$$ \beta_v^t \leq \alpha_v^t $$

$$ \beta_v^t \geq \alpha_v^t - \psi_v^t $$

$$ \psi_v^t \in \{0,1\} $$

The beauty in the above linearization is if you substitute $\psi_v^t$ as 0 or 1, the result is same from the non-linear equation and the linear formulation. (If you're working this out, keep in mind that $\beta_v^t$ is lower bounded at 0)

The next two constraints tie $\psi_v^t$ to the searcher positions. The first forces $\psi_v^t = 1$ whenever at least one searcher is at v (the left side can be as large as $m$):

$$ \sum_{s \in S\, s.t.\, v\in V^{s,t}(t)} x_v^{s,t} \leq m\psi_v^t, \forall v\in V, t\in T $$

The second forces $\psi_v^t = 0$ when no searcher is at v:

$$ \psi_v^t \leq \sum_{s \in S \, s.t.\, v\in V^{s,t}(t)} x_v^{s,t}, \forall v\in V, t\in T $$

Probability of object being captured:

$$\beta_c^t = 1 - \sum_{v\in V}\beta_v^{t}, \forall t \in T $$

If we have sufficiently explored all vertices where we suspect the target to be the most, the capture probability goes closer and closer to 1


#### Capture Events Within Given Range, Binary Detection
Just 2 equations change (related to capture). The searcher s is located at u, to detect the object within the sensing range of vertex v

$$ \sum_{s \in S} \sum_{u \in V^{s,t}(t)\, s.t.\, \mathbf{C}_{v,0}^{s,u}=1} x_u^{s,t} \leq m\psi_v^t, \forall v\in V, t\in T $$

$$ \psi_v^t \leq \sum_{s \in S} \sum_{u \in V^{s,t}(t)\, s.t.\, \mathbf{C}_{v,0}^{s,u}=1} x_u^{s,t}, \forall v\in V, t\in T $$

- $\mathbf{C}^{s,u}$ is the (n+1)x(n+1) capture matrix. It represents which vertices of the graph fall within the sensing range of searcher s, when s is located in vertex u. The subscript refers to the location in the capture matrix


### Related Terminology (Trivia)
#### Transcription
Conversion of a complex mathematical problem into constrained parameter optimization problem.

#### Presolve level
Presolve is a preprocess of the Linear Programming model. It looks for ways to simplify it. For example it can delete unused variables and restrictions. Substitute fixed variable values by a constant and so on. The result is a new model that is less complex than the original model and likely solves faster.
Usually, there are fewer variables and/or constraints in the presolved model.


### References
[^1]: [B. A. Asfora, J. Banfi and M. Campbell, "Mixed-Integer Linear Programming Models for Multi-Robot Non-Adversarial Search," in IEEE Robotics and Automation Letters, vol. 5, no. 4, pp. 6805-6812, Oct. 2020, doi: 10.1109/LRA.2020.3017473](https://arxiv.org/abs/2011.12480)
[^2]: [Hollinger G, Singh S, Djugash J, Kehagias A. Efficient Multi-robot Search for a Moving Target. The International Journal of Robotics Research. 2009;28(2):201-219. doi:10.1177/0278364908099853](https://www.ri.cmu.edu/pub_files/2009/2/HollingerIJRR.pdf)
