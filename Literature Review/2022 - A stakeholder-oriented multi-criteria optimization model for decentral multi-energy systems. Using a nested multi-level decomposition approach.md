https://arxiv.org/pdf/2204.06545

## Context

To develop a sustainable energy system, the reduction of primary and end energy consumption are essential
- Retrofitting building stock,
- New heat and electricity supply technology 
- Energy storage systems

DMES further offer building and cross sector efficiency on a larger but local scale. Flexibility in operation allows for more efficient use of energy across different energy vectors.
- Introduces this idea of energy democracy, where people are more in charge of their energy supply. This can eb seen in the concepts of renewable energy economies, linked energy sharing

The coverage of Energy System Optimisation Models (ESOM) includes
- spaitial ressolution
- tempoeral resolution
- time horizon
- sectoral coverage
- network coverage
- technical coverage
- market and service coverage (ancillary, self consumption, energy sharing.)

## Contribution

The model combines centralised technology selection optimisation with operation optimisation on the customer side.

Hierachal algorithm: Nested multilevel decomposition approach is chosen that separates the problem in the time and system (spatial) domain.
- 1st stage: Expansion decisions for the routing of the DHN is determined using a genetic algorithm.
- 2nd stage: Technology expansion takes place from the second stage, being the Master problem of a Benders decomposition approach for a MILP.
- 3rd stage: Optimisation of operation in a Benders subproblem. This can be further decomposed through Lagrange relaxations in case of cross building operations.

Market signals are important to coordinate customer behavior.
- conventional supply contracts,
- self consumption of electricity
- Feed in of electricity

The model looks at this market degree of freedom.

## Objective function

Expenditure of energy investment and operations $TOTEX^{ANN}$ and the climate impact measured in annual CO2 on the full life cycle of assets (from raw material, production, composition, and transport/recycling)

## First stage (Genetic algorithm)

Decision variables being pipelines and households that are connected.
- However, genetic defects can occur where the DHN is interrupted by a random mutation. This can be repaired by a repair function (which can be implemented equivalently through a penalty cost function as part of the fitness evaluation)

Buildings are available as a georeferenced format

Starts with pre-existing genes and predefined chromosomes. 

The fitness evaluation is done through the Bender's decomposition of the master problem.
- The first is a pre-calculation of the maximum mass flow per DHN pipe section to find a suitable dimensioning of pipes and to derive respective grid loss (Only the heat size of the system is considered)
- The second criteria, which uses the results of the pre-optimisation, is the evaluation of t he annuity and annual CO2 equivalent emissions. (~={red}But why do this when operation and technology selection will affect the overall metric?=~)
These relationships are inherently non-linear
![[Screenshot 2026-12-16 115127.png]]

Pareto efficiency to be used as a selection criteria. Pareto dominance is where one metric is at least as good as another across every criterion and strictly better in at least 1.
- non dominance sort and tournament selection
- crowd distancing is used to determine between individual in the same rank based on fitness. This measures the diversity within a population, by assuming proximity of solution fitness to all adjacent solution fitness. The individual with the higher CD value is chosen to maximal diversity and prevent convergence to a local optima.

Tabu search is done so that candidates are not allowed to be used chain after it has been examined.

Simulated annealing is a local search procedure that accepts a bad individual in the neat vicinity of the best individual based on probability based acceptance to leave the local optima. This is only switched on after no improvements is seen after several generation (stalling or stagnating)
- A new candidate is introduced that is not the best candidate, determined probabilistically.

Adaptive mechanism is the adjustment of recombination and mutation probabilities based on stalling degree
- As the number of generation that have stalled is increases, the mutation and recombination probability also increases.

Elitism (how to choose who passes on their genes)
- Always adopt the best candidate solution to guarantee an upperbound for the worst best solution per generation
- Each generation always store the best candidate so far, but the candidates are only transferred to the population if stagnation occurs. This limits the potential solution space to a lesser extent than in case 1.
- Determining a new population only on the basis of the current best individuals (pareto front). However, the exclusive entrainment of the elite can lead to convergence in the local optimum.

![[Screenshot 2026-12-16 170610.png]]
## Bender's decomposition

## Lagrange Relaxation

Relaxation means that we are moving the hardest complicating constraints into the objective function with a penalty, rather than forcing those constraints to hold strictly.

In this energy system problem, it is the constraint of energy conservation between multiple buildings.

![[Screenshot 2026-12-16 172504.png]]

This Lagrange relaxation problem exists within the subproblem of the bender's decomposition of the original linearisation problem.

How is convergence determined?
- Inner loop convergence and outer loop convergence are determined through the gap between z, the operational cost of the multi-building coordination, and the shadow price of residuals. This is the actual cost of operation for the system, with technology configuration given in the master problem.

The Lambda methods are updated using the resilient backpropagation method, searching for the optimal coordination price, by stepping up or down the price through normal gradient method.
- This lambda is optimised as the price signal to zero residual production.


