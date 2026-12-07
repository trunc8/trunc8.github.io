---
title: "Paper Review: OctoMap - 3D mapping framework based on octrees"
pubDate: 2020-12-20
description: "Review of the OctoMap paper on efficient probabilistic 3D occupancy mapping using octrees"
ogImage: /img/content/pr-octomap/Banner.png
theme: "Paper Reviews"
tags: []
mathjax: true
draft: false
---

### In One Line
This paper[^1] attempts to efficiently build a probabilistic 3D occupancy map using the octree data structure


### Review
The key characteristics that contribute to the efficiency of OctoMap are noted below:

- **Volumetric Model**
  It implements an occupancy grid mapping approach based on an octree.

  ![Octree](/img/content/pr-octomap/octree.png)
  *Fig 1: Octree storing free (shaded white), occupied (shaded black) and unexplored (dots) cells*

- **Probabilistic Sensor Fusion Model**
  $P(n \mid z_{1:t})$ represents the probability of leaf node $n$ to be occupied given sensor measurements $z_{1:t}$

  $$P(n \mid z_{1:t}) = \left[1 + \frac{1-P(n \mid z_t)}{P(n \mid z_t)} \frac{1-P(n \mid z_{1:t-1})}{P(n \mid z_{1:t-1})} \frac{P(n)}{1-P(n)} \right]^{-1}$$

  We introduce the log-odds notation and assume a uniform prior $P(n) = 0.5$

  $$L(n) = \log\left(\frac{P(n)}{1-P(n)}\right)$$

  This allows us to simplify the update equation as follows

  $$L(n \mid z_{1:t}) = L(n \mid z_{1:t-1}) + L(n \mid z_{t})$$

- **Clamping the Update Policy** The log-odds value of each node is clamped between $l_{min}$ and $l_{max}$. This bounds how confident a node can become, so the map can still adapt quickly to dynamic changes in the environment. It also means that stable nodes converge to exactly the same clamped value, which is what makes tree pruning (below) possible.

  $$L(n \mid z_{1:t}) = \max\left( \min\left(L(n \mid z_{1:t-1})+L(n \mid z_t),\ l_{max}\right),\ l_{min}\right)$$

- **Tree pruning**
  If all children of an inner node of the octree are known to have the same occupancy probability, the children are pruned. This is lossless as the parent still contains the occupancy probability value. Tree pruning, carried out recursively, drastically reduces memory utilisation and speeds up map updates.


### References

[^1]: [Hornung, A., Wurm, K.M., Bennewitz, M. et al. OctoMap: an efficient probabilistic 3D mapping framework based on octrees. Auton Robot 34, 189–206 (2013). https://doi.org/10.1007/s10514-012-9321-0](https://www.arminhornung.de/Research/pub/hornung13auro.pdf)
