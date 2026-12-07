---
title: "Finding intuitive sense in controls jargon"
pubDate: 2021-12-25
description: "Building intuition for control theory terms, from state space and optimal control to LQR, LQG, H2 control and MPC"
theme: "Motion Planning & Navigation"
tags: []
mathjax: true
draft: false
---

Control theory papers and lectures throw around a lot of terms: LQR, LQG, Riccati, MPC, $H_2$, system identification. Each one has a precise definition, but what I wanted was an intuitive sense of how they relate to each other. These are my notes, arranged so that each idea builds on the previous one.

### Two ways to look at a system

The first split to understand is between classical and modern control.

**Classical control** works in the frequency domain. It uses the Laplace transform to turn an ordinary differential equation (ODE) in time into an algebraic expression, the transfer function. Once a system is in the frequency domain, it can be manipulated with greater ease: you reason about poles, zeros, gain and phase margins.

**Modern control** stays in the time domain. Instead of changing domains to avoid the complexity of time-domain ODEs, it converts an $n$-th order differential equation into a system of $n$ first-order equations called state equations:

$$\dot{x} = Ax + Bu, \qquad y = Cx$$

Here $x$ is the state, $u$ is the input and $y$ is the output. These equations can be manipulated with linear algebra, and they extend naturally to systems with many inputs and outputs. In short, modern control theory is control in state space, and everything below uses this form.

### Optimal control: asking for the best controller

Once a system is written in state space, a natural question is: what is the *best* input to apply? Optimal control is the process of determining control and state trajectories for a dynamic system over a period of time to minimize a cost.

That cost is usually written as a **cost-to-go function**. In Borrelli's MPC book (*Predictive Control for Linear and Hybrid Systems*), the cost from time step $j$ to the end of the horizon $N$ is

$$J_{j\rightarrow N} (x_j , u_j, u_{j+1}, \dots, u_{N-1}) = p(x_N) + \sum_{k=j}^{N-1} q(x_k, u_k)$$

It has two parts: a terminal cost $p(x_N)$ for where you end up, and a stage cost $q(x_k, u_k)$ for the journey there. A general objective function can be anything (for example, only the cost of the final state), but the cost-to-go structure is what makes the problem solvable step by step, working backwards from the end.

### The Riccati equation

Solving optimal control problems for linear systems keeps leading to the same equation, so it is worth meeting it on its own first.

A Riccati equation is any first-order ordinary differential equation that is quadratic in the unknown function:

$$
y^{\prime}(x)=q_{0}(x)+q_{1}(x) y(x)+q_{2}(x) y^{2}(x)
$$

In control we use the matrix version. In continuous time it is called the Riccati differential equation, and in discrete time the Riccati difference equation. Its steady-state version, where the unknown matrix $P$ no longer changes, is the **algebraic Riccati equation**. It shows up in infinite-horizon optimal control problems, either in continuous time (CARE, the Continuous-time Algebraic Riccati Equation):

$$
A^{T} P+P A-P B R^{-1} B^{T} P+Q=0
$$

or in discrete time (DARE, the Discrete-time Algebraic Riccati Equation):

$$
P=A^{T} P A-\left(A^{T} P B\right)\left(R+B^{T} P B\right)^{-1}\left(B^{T} P A\right)+Q
$$

### LQR: the optimal controller when you can see the state

Now combine the pieces. When the system dynamics are linear and the cost is quadratic, we have the LQ problem:

$$
\min _{u(\cdot)} \int_{0}^{T}\left(x^{T} Q x+u^{T} R u\right) d t+x(T)^{T} Q_{f} x(T)
$$

$$\begin{array}{ll}\text { subject to } & \dot{x}=A x+B u \\ & y=x \\ & x(0)-\text { Given }\end{array}$$

The matrices $Q$ and $R$ set how much we care about state error versus control effort. The constraint $y = x$ means we observe the full state.

The linear quadratic regulator (LQR) is the solution to this problem, and it turns out to be simple: linear state feedback, $u(t) = -K(t)\,x(t)$ with $K(t) = R^{-1}B^T P(t)$. Here $P(t)$ comes from integrating the Riccati differential equation backwards from $P(T) = Q_f$. For an infinite horizon ($T \to \infty$), $K$ becomes constant and $P$ solves the CARE above.

LQR is optimal for linear systems with quadratic cost and full state observation. In practice, the hard part is choosing $Q$ and $R$. Finding the right weights often takes trial and error, and this limits how easily LQR can be applied.

### LQE and LQG: when you can't see the state

LQR assumes we know the full state. Real sensors give us noisy, partial measurements, so we need an estimator.

The linear quadratic estimator (LQE) is the Kalman filter. It is the best *linear* estimator (minimum mean-square error) for a linear system with known noise covariances, and when the noise is Gaussian it is the best estimator of any kind.

The linear quadratic Gaussian (LQG) controller just means using LQR and LQE at the same time. It concerns linear systems driven by additive white Gaussian noise:

$$
\min _{u(\cdot)} \mathbb{E}\left[\int_{0}^{T}\left(x^{T} Q x+u^{T} R u\right) d t+x(T)^{T} Q_{f} x(T)\right]
$$

$$\begin{array}{ll}\text { subject to } & \dot{x}=A x+B u+w \\ & y=C x+v \\ & x(0)-\text { Given } \\ & v, w-\text { Gaussian noises }\end{array}$$

The optimal controller is $u(t) = -K(t)\,\hat{x}(t)$, where $K$ is the LQR gain from the Riccati equation and $\hat{x}$ is the Kalman filter's estimate of the state from the noisy output $y$.

What makes this work is the **separation principle**: the state estimator and the state feedback can be designed independently. Design the best LQR as if you had the true state, design the best Kalman filter, then connect them.

### $H_2$ control: the same idea in frequency-domain language

$H_2$ control consists of internally stabilizing the control system while minimizing the $H_2$ norm of its transfer function.

The $H_2$ norm of a stable system $H$ is the square root of the total energy of its impulse response, $\|H\|_2 = \sqrt{\int_0^\infty \operatorname{tr}\left(h(t)^T h(t)\right) dt}$. Equivalently, it is the RMS value of the output when the system is driven by unit-intensity white noise.

That second description is the link back to LQG. Minimizing the expected quadratic cost under white noise is the same as minimizing an $H_2$ norm, so LQG is a special case of $H_2$ optimal control. It is the same problem described in frequency-domain language.

### MPC: re-planning at every step

LQR computes its feedback law ahead of time. Model predictive control (MPC) takes a different approach: at every time step, solve an optimal control problem over a short, finite horizon, apply only the first input, then re-solve at the next step with the new state. This is the receding horizon idea. It optimizes the current time step while keeping future time steps in account.

The "model" in MPC is a forward model. It doesn't tell you the correct action; it predicts what will happen for a given sequence of inputs, much like a physics engine in a game. This divides control into two tasks. The first is predicting future states of the system for different inputs. The second is searching for the input sequence that brings the system to a goal state at the lowest cost.

Generalized predictive control (GPC) and dynamic matrix control (DMC) are classical examples of MPC from the process industry.

### System identification: where the model comes from

The forward model is the most important part of an MPC controller. If it's unclear how a system behaves, it's not possible to search for meaningful actions. In practice, MPC controllers often rely on linear empirical models built from data.

The process of building such a model is called system identification. It uses statistical methods to build mathematical models of dynamical systems from measured data. The idea is to find a set of equations that behaves like the real system, and to measure the error between the real system and the model.

### MPC vs LQR

Both MPC and LQR are expressions of optimal control. They differ in when and how the optimization is solved.

MPC | LQR
--- | ---
Re-solves an optimization online at each time step over a finite receding horizon | Computes the optimal gain offline (from the algebraic Riccati equation for infinite horizon, or a backward Riccati pass for finite horizon)
Can handle constraints on states and inputs | No constraint handling
Computationally expensive at run time | Cheap at run time: one matrix multiplication

The ability to handle constraints, like joint limits or friction cones, is the main reason MPC is so popular in robotics despite its cost.

### A few more terms from robotics

These came up alongside the ones above, but they stand a bit apart.

**Underactuation.** A mechanical system is underactuated if it cannot be commanded to follow arbitrary trajectories in configuration space. Typically this is because there are fewer independent actuators than degrees of freedom. A cart-pole, an Acrobot, and a legged robot's floating base are all examples.

**Impedance vs admittance control.** Both regulate how a robot interacts with its environment. Impedance control measures motion (or deviation from a set point) and commands a force, so the robot behaves like a spring and damper. Admittance control does the reverse: it measures force and commands a motion.

**Model-free control.** When a system is highly nonlinear or time-varying, getting a good global model can be very difficult. Model-free methods control the system without an explicit model. The opposite is everything above, where we are able to model the system.

### Still on my list

Terms I haven't written up yet: full state feedback (pole placement), controllability and observability, controller and observer canonical forms, duality, zero moment point (ZMP), backstepping control, hybrid zero dynamics (HZD), and the Jacobian.
