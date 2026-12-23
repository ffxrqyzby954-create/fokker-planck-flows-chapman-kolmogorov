# Solution flows for linear Fokker–Planck equations without the Chapman–Kolmogorov property

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 23, 2026

[Read the paper (PDF, 10 pages)](Fokker_Planck_Flows_and_Chapman_Kolmogorov.pdf) · [LaTeX source](Fokker_Planck_Flows_and_Chapman_Kolmogorov.tex)

## The question

Suppose a particle starts at a point and has distribution $\nu$ at time $r$. Does continuing the solution from $\nu$ give the same result as restarting at each point $y$ and averaging against $\nu(dy)$?

Rehmeier and Röckner pose this question for linear Fokker–Planck equations in the paragraph preceding Corollary 3.15 of [*On Nonlinear Markov Processes in the Sense of McKean*](https://doi.org/10.1007/s10959-025-01428-7).

## The counterexample

The paper constructs a solution flow $F_t$ on **all probability measures**. It satisfies $F_{r+t}\mu=F_t(F_r\mu)$, and every selected solution curve is extreme for its initial law. Yet the point kernels $K_t(x,\cdot)=F_t\delta_x$ can fail the Chapman–Kolmogorov equations by the largest possible amount.

In the first example one coordinate moves as Brownian motion while the other waits at zero. The spread of the first coordinate tells the flow when to end the wait. Restarting from an individual point resets the waiting time. For $x=(0,0)$, $D=\mathbb R\times\{0\}$ and every $0<h\leq 1$, the two procedures give

$$
K_{1+h}(x,D)=0,\qquad \int K_h(y,D)\,K_1(x,dy)=1.
$$

## Guide to the paper

| Where | Result |
| --- | --- |
| Theorem 1.1 and Section 2 | The planar counterexample with bounded continuous coefficients and a switching rule valid for every initial distribution. |
| Theorem 3.1 | A driftless example in three dimensions with a single unit diffusion vector arbitrarily close to a constant. |
| Theorem 4.1 | A one-dimensional flow jointly continuous in time and initial law for the weak topology, with total variation defect arbitrarily close to one. |
| Theorem 5.1 | A jointly continuous driftless planar example with a unit diffusion vector and total variation defect equal to one. |
| Section 6 | The distinction between the Chapman–Kolmogorov equations for point kernels and the mixture identity for general initial laws, including the path-law formulation. |

For driftless equations driven by one Brownian motion with a unit diffusion vector, the Hölder threshold for the universal Chapman–Kolmogorov property is $1/2$ in dimension two and $1$ in dimensions three and higher. The paper gives the corresponding integral tests for general moduli of continuity.

## Related work

Liu, Z. (2026). *Initial information and the laws of solutions to stochastic differential equations*. Zenodo. [https://doi.org/10.5281/zenodo.25543974](https://doi.org/10.5281/zenodo.25543974)

Section 3 of this paper adapts the angular entrance and unit-vector construction from Section 3.1 of that earlier work.
