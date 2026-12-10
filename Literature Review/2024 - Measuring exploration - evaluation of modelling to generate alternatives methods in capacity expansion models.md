https://iopscience.iop.org/article/10.1088/2753-3751/ad7d10/pdf

# Contributions 

This paper look at the different MGA methods that have been invented since its origin in 1982 with the Hop Skip Jump approach provided by Brill and Chang et al. These methods are 
- Hop Skip Jump (HSJ)
- Variable Min/Max
- Random Vector
- Modelling All Alternatives

Also further looked at using capacity (which look at the investment, retirement and sizing of generation capacities in each model region) versus generation variables (which looks at the operation decisions in each timestep) in the objective function of the optimization problem.

| Method           | Summary                                                                                                                                                | Pros                                                                                                                                                        | Cons                                                                                                                                                                           |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| HSJ              | In each iteration, the HSJ approach explores a vertex of the feasible space which contains as few previously relied on decision variables as possible. | It can focus on edge cases that minimise each decision variable and can represent a fair breadth of system configurations in a reasonable computation time. | Incompatible with parallelisation                                                                                                                                              |
|                  |                                                                                                                                                        |                                                                                                                                                             | Rigid objective formulation rule limits exploratory power. It tends to explore regions closest to the original objective, without deviating towards the rest of the polyhedron |
| Variable Min/Max | Arbitrarily maximising or minimising a randomly selected variables in each MGA iteration.                                                              | Parallelisable and computationally inexpensive to create the                                                                                                |                                                                                                                                                                                |
