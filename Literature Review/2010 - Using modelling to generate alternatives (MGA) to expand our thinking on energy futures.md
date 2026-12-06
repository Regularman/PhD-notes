https://www.sciencedirect.com/science/article/pii/S0140988310000721

The problem is that we have a task with decade long timespan and high uncertainty which precludes predicting the future. However, energy systems modellers are ignoring this uncertainty, generating point estimates rather than robust insights. 

Modelling to generate alternatives was first used in the 1980s for land and water management problems. It is introduced in this paper as a method of addressing uncertainty. 

Addresses the evolution of energy modelling to complex, detailed model, ran under several detailed scenarios. This produces inflexible models that only tell pre-supposed storylines, obscure alternatives, and betray the true underlying uncertainty. 

- Other ways to deal with these uncertainties includes sensitivity analysis, which identify the model parameters with the largest effects on the outcome, or  
    
- Monte Carlo simulations, which yields a distribution of outputs that reflects the uncertainty in the parameters.  
    

- There is also multi-stage stochastic optimisation whereby decisions at specific points in time are made based on a joint distribution that describes the possible outcomes in future time periods. 
    
There are two types of uncertainties, parameter uncertainties, which can be addressed through the methods mentioned above. Alternatively, there are structural uncertainties in the model which cannot be resolved as easily.  

- These structural uncertainties (unmodelled objectives being one), means that even if we have a crystal ball and perfect foresight of system parameters, the output solution sill still be sub-optimal. In essence, structural uncertainties limit feasible space exploration to inferior regions. 
    

- Pareto optimisation enables the model to explore the non-inferior frontier (through the pareto optima), but measuring the trade-off of many variables becomes tedious and it does not account for the other unmodelled objectives. 
    

The paper highlights that attention should paid on the exploration of the design space to produce insights with robust estimates of both parametric and structural uncertainties. In essence, MGA aims to map the decision space to different inputs and scenarios (locational variables for instance). 

This paper introduces the Hop-Skip-Jump approach (followed by Lombardi et al in their SPORES work),   

which is as follows 

1. Obtain an initial optimal solution by any method. 
    

2. Encode the adjusted objective function values as an upper bound condition. 
    

3. Formulate a new objective function that minimises the weighted sum of decision variables that appeared in the previous solution (which minimises similarity between iterations and maximises the distance). Ultimately, the amount of spacing between the decision variables will depend on the variance of the objective function coefficients, the amount of slack, and the initial constraints of the problem. 
    

4. Reiterate the reformulated optimisation and terminate the process when there are not significant changes to the objective function. 
    

Ultimately, once these MGAs are generated, how they are used to inform policy planning is up to the subsequent human decision framework. The aim of the MGA work is to find a series of suitable alternatives which can be used if the least cost (or objectively optimal solution) presents a socio-politically unfavourable result. The alternative may be to add constraints to change the solution, but this introduces additional cognitive bias to the modelling until the solution us just a reflection of what the energy system planner wants the system to be. These MGAs can be accounted for as both 

1. Equally plausible alternatives within the cost relaxation limitation 
    

2. A perturbation of objective function coefficients in the original model formulation. However it is not possible as new extreme points in the reconfigured optimisation problem lie in the feasible, non-extreme boundary of the original optimisation problem.  
    

One of the limitations of this method is that the cause and effect between changing the parameters and the solution space becomes more complex. The authors highlighted that it would be valuable to know if the MGA from the reformulated objective function can be reproduced through tweaking the objective coefficients in the original optimisation problem (or by tweaking the limiting constraints).  

- If we look at how MGAs are formed, the introduction of the objective function as a constraint will create a new extreme point. Therefore, the MGAs always lie on the lines between two extreme points of the original optimisation function. This MGA can be recovered from the original optimisation function only if the slope of the objective function is the same as the slope of the demand constraint (physically interpreted as if the new technology is as price competitive as others).  
    

In addition to finding energy alternatives, the HSJ approach also sees which energy solution is the most robust. If a technology is always present in energy systems, then it is more robust, according to the  

The paper also only explores linear optimisation problem. The intricacies of MGA of non-linear problems were beyond the scope of the paper. However, this is predicated on non-exhaustive discovery of MGAs (the middle of feasible solutions are not examined). 

We are just adding the optimal cost as an additional constraint in the reformulated optimisation problem. What is the purpose of minimising the weighted sum of the decision variables?  

- The paper briefly answers this by highlighting that the objective function can be changed to anything in the MGA, such as to minimise pulverised coal deployment, or a secondary objective function. 
- What happens when we do this multiple times to do relaxation across multiple objective metrics? 
    

Ultimately, the paper highlights that sensitivity analysis, stochastic optimisation, and MGA should not be mutually exclusive. Sensitivity analysis can provide a priority ranking of the important coefficients, stochastic optimisation can then outline the uncertain parameters using probabilistic distribution, and MGA applied to the stochastic optimised solution to test the robustness of the optimal hedging strategy (solution given the uncertainties of the parameters). Explanation of stochastic optimisation should be in Research Optimisation: An introduction.