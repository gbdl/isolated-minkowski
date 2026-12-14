This GitHub repository provides the flux solutions and supplementary clarifications for the manuscript “Isolated $\mathcal{N}=1$, $D=4$ Minkowski Vacua”, by **G. Bruno De Luca** and **Muthusamy Rajaguru** ([arXiv:2612.19035](https://arxiv.org/abs/2612.19035)).

## Flux solutions

The Mathematica notebook `Solutions.nb` contains **2,086,650 flux solutions** for the orientifold of the $(x^3)^{\otimes 3}\otimes(x^6)^{\otimes 3}$ Landau–Ginzburg orbifold considered in the manuscript. Each entry represents a distinct orbit under the symmetry group $\Gamma$ defined in Section III of the paper. The catalogue combines solutions from the integer walks and a subsequent search at fixed charge. All entries have $Y=36$ and $R=84$.

## Using the notebook

Download `Solutions.nb`, open it in Mathematica and choose **Evaluation → Evaluate Notebook**. All data are embedded in the notebook.

Evaluate `sol[n]` for any integer from `1` to `2086650`. Each result is a sum of exact complex coefficients multiplying basis elements of the form `AA[{l1,l2,l3,l4,l5,l6}]`. 

## Clarifications on the search counts

The table summarizes the intermediate counts reported in Section III and Appendix A. A **sign class** identifies a flux vector $a$ with $-a$. The group $\Gamma$ used for the catalogue also includes field permutations and phase rotations.

| Stage in the manuscript | Reported count | What it counts |
| --- | ---: | --- |
| First continuous search | 63,701 | Solutions across charges $Y\leq 36$ in Fig. 1 |
| Full-rank subset | 258 | Vectors with $R=84$ and a nonzero coefficient for the label $(2,2,2,1,1,1)$ |
| Same subset up to sign | 247 | Classes under $a\sim -a$ |
| Targeted continuous search | 7,232 | New sign classes from the combined ECD and Adam search |
| Targeted collection including prior results | 7,826 | The 7,232 new classes plus 594 previously known classes |
| Integer walks | 8,064 | Starting entries, reported as 238 + 7,826 |
| Integer-walk output | 3,145,477 | New flux vectors reported at $Y=36$ and $R=84$, before reduction by $\Gamma$ |

The first search yielded **247 sign classes**. The manuscript lists **238 entries** from that search in the starting pool for the walks. 

Each starting entry launched two 30-minute walks, one at $T=2$ and one at $T=6$. The resulting 16,128 walks account for the **8,064 CPU hours** reported in Appendix A.

## Clarification on the orientifold projection

As a further check of the orientifold projection discussed in Appendix B, we compute both the Klein bottle amplitude and the RR charge using the same crosscap. For the undressed parity considered in Section II, the coefficient of the character shared by the twisted modulus $T$ and the monomial $x_4^2x_5^2x_6^2$ in the NSNS Klein bottle amplitude, normalized by the vacuum coefficient, is $+2$. Both states therefore survive the projection, giving $84$ complex-structure moduli. For the same crosscap, we obtain the O-plane charge

$$[C]=-12\big([\Lambda_1]+[\Lambda_2]\big)=-36[\mathrm{pt}].$$

This reproduces the charge reported in the first row of Table 5 of [Morros, Walcher and You](https://arxiv.org/abs/2606.28511). The difference in the number of surviving complex-structure moduli ($84$ versus $83$) originates from the choice of parity action on the twisted sector discussed in Section 4.1 of their paper.

We acknowledge the use of Claude and Codex for assitance in creating and checking the contents of this repository. As with the manuscript, the authors take full responsbility for the content presented here. 
