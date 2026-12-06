https://www.jstor.org/stable/2630272?seq=1

## Introduction

The paper serves as a guide on different optimisation models used for public sector planning and why they are insufficient.

- They only serve economic efficiency objectives
- Multi-objective optimisation is hard

## Why is mutli-objective optimisation hard?

Trade-offs amongst objectives can be examined by carrying out a parametric analysis of objectives expressed as constraints or weights assigned to individual objectives.
- It may be computationally impractical to generate a complete set of trade-off relationships

Further, the reason why we do muti-objective models, is because the best planning solution may lie in an inferiror region
### Goal programming

### Setting targets to find one solution on the non-inferior set and then to inspect the values of the Lagrange multiplier

The directions of changes in the targets which leads to incremental improvements is indicated by the multipliers. The global optimum can thus be obtained under certain conditions. See [6] for more.

The local optima achieved through this method, which is a version of gradient descent, may be numerous, and it would ne necessary to examine the complete non-inferiror set to guarantee the best solution has been obtained.

![[Screenshot 2026-12-07 094104.png]]

The indifference curve is the curve in the optimisation space with the same objective value. In a linear optimisation problem, the indifference curve will be the line representing the objective function.

## Trade-offs in the non inferior set (Pareto optimisation)

This should be used with caution because these tradeoffs may be different from those at the point of interest in the inferior region. This is interesting because the best solutions may be in the inferior region (due to structural uncertainties)

## Introduction of the wicked problem

Wicked problem are problems where different members in society may not agree on public goals [18]. The author Liebman concludes that optimisation methods cannot and should not be used to resolve these conflicts and should instead provide intuition, insight, and understanding which supplements that of the decision makers.

## Developing a planning framework around optimisation models

![[Screenshot 2026-12-07 095252.png]]

- The paper highlighted branch and bound algorithm used for a facility location problem [2] [20]. Each node solution in the branch and bound algorithm is used to provide an alternative solution, and the algorithm was designed to provide this output. the branch and bound tree contains intermediate information on the lower and upper bounds that may be adequate for decision making during the iterative design process.
- [25] is the land use planning approach that generates alternatives that are totally different. However, random sampling for this purpose are that there may be an uneven coverage of the feasible space. On this, the authors highlights that the Lagrange multiples, would indicate the relative effects of relaxing various targets to allow a larger jump to a more different solutions.
- The authors mainly stressed that simulation and optimisation models should be used iterative to refine the creative decision making process.