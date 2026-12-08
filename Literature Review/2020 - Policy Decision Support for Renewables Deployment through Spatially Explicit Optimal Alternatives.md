https://www.cell.com/joule/fulltext/S2542-4351(20)30348-2
## Contribution

~={red}Spatially explicit=~ application of neat optimal solutions.

Highlights that cost optimal solutions are restrictive, and an increased willingness to pay can lead to energy systems that are more resilient to sensitivities and varied operating conditions. Through the application of SPORES modelling, Lombardi is able to the technologies that are must haves (PV) or hard to replace (bioenergy for instance).
- More potential options means that were are exploring the design space more effectively

Spatial considerations comes from location of demands and its relative position to the deployed renewable generation.
- For example, Lombardi highlights that the regions which have a high degree of adjacency to other zones was able to achieve higher utilisation of renewable energy as different zones have different weather conditions, and thus they were less susceptible to poor renewable output due to weather.
Other mechanistic reasons for why locational variables matter includes 
- variability of renewable generation as a function of the siting of wind and solar capacity
- The interdependency of such siting and the resulting distance from the point of consumption
These locational considerations gave rise to two primary strategies for the Italian energy system
- coupled solar and battery for local generation'
- wind and large transmission/gas pipeline investment to move energy around the country

In addition to cost, the SPORE solutions are compared based on their 
- concentration of wind generation in a region
- transmission overcapacity
- renewable energy overcapacity

The SPORES method ensures ~={green}maximally=~ different from the cost optimal solution, within a $5,10,20\%$ cost margin of the cost optimal case.
- Weights of these pre-explored combinations proportional to their utilization of available expansion potential
## Problem formulation

Italy is modelled as 20 regions grouped further into 6 electricity market bidding zones
- The model is then solved using hourly data for a specific weather year, determining the capacity and location of electricity generation, storage, and transmission technology to deploy
- Note that Calliope, solves for operational and structural constraints in the energy system, with each region considered a node in the energy planning model.

The choice of weighting algorithm matters. This is rather than using integer values of $1$ and $0$ and prevents the weighting scheme from producing similar weights across multiple loc::techs. Which will complicate the search for maximally different alternatives. Assigning weights based on capacities is expected to penalise more those locations that are fully utilised in the previous iterations, favouring an earlier unlocking of poorly utilised locations. But will this cause additional constraints in the constraints space that limits the generation of further iterations?

What is the weighting that allows us to find the maximal number of SPORE alternatives? Is there potential for an ensemble approach? And then we can quantify this using the variance in the alternatives generated.

$$w_{ij}^n=w_{ij}^{n-1}+\frac{x_{ij}^{cap,n}}{x_{ij,max}^{cap}}$$

This discussion of weighting function is not rigorously stepped through.
## Content/Results

An example where cost optimality conflicts with physical constraints and social barriers
- cost optimal solution placed exceedingly high level of wind in a single region, which may raise social opposition. There is also the issue where some regions exports most of their power to another region, creating concerns about the equality in the energy system

Through analysis of the 178 SPORES, Lombardi was able to look at the frequency of solutions, showing that bioenergy, international transmission, and pumped hydro are hard to replace at lower cost relaxations.
![[Screenshot 2026-10-27 154532.png]]






We also see with selective SPOREs (selected for optimal metrics), that there is a high variance in metrics even with a $5\%$ cost relaxation

![[Screenshot 2026-10-27 155706.png]]
#### What happens when certain technologies are turned off?
![[Screenshot 2026-10-27 160252.png]]

This demonstrates coupling of technologies highlighted by the SPORES methodology. For example, eliminating battery capacity leads to a downturn in PV capacity.
- As a rule, down turn in one technology is often replaced by another
- Accepting a cost relaxation of 20% allows us to find SPORES that keep wind farm concentration low and transmission line use high

## Limitations

Ultimately, the spatial considerations of this paper highlights the relative positive of generation and load in an electricity system. It highlights that there are a variety of strategies to handle the spatial distribution of the generation in relation to a static load. 
- Does this mean that there are multiple suitable heating systems in each location, rather than 1? The methodology for this stage of the analysis in my study needs to be stepped out more clearly.

Further, Lombardi just highlights that there are many alternative energy systems, and general rules that cost relaxation (aka willingness to pay) enable more resilient energy networks. However, optimality under expanded set of metrics is not looked at.

Can we also place emphasis on absolute sustainability (which the paper does not talk about)