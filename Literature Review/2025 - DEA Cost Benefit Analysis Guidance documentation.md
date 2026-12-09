https://ieecp.org/wp-content/uploads/2025/12/Resource_A1_CostBenefitAnalysisGuidance.pdf

## Energy Efficiency


![[Screenshot 2026-12-09 at 9.52.06 am.png]]

Note that demand side flexibility can improve system efficiency across multiple stages by allowing smoothing of peak demand to reduce reliance of inefficient power production facilities (gas peaking plants). Alternatively, it can also reduce the network investment costs., which can be classified as secondary energy savings.
- Also reduce transmission distance by matching local load with local demand

The document subsequently outlines the energy efficiency improvement options in both the supply side and demand side.
![[Screenshot 2026-12-09 at 9.56.23 am.png]]
![[Screenshot 2026-12-09 at 9.56.48 am.png]]

## Cost item framework

The cost items can be split into 3 main categories in a cost taxonomy to reduce double counting...

See table 4 in the document for more details. (How do we quantify each of them, and what are the potential data sources?)

A. Explicit Internal Costs: Benefits with an observable market price
	A.1. Capital-related costs
		A.1.1. Equipment
		A.1.2. Installation
		A.1.3. Land/site acquisition
		A.1.4. Design & Project Managament
		A.1.5. Decommissioning/ end of life
	A.2. Operations-related costs
		A.2.1. O&M
	A.3. Public charges and transfers
		A.3.1. Taxes
		A.3.2. Emission permits
		A.3.3. Subsidies
		A.3.4. Environmental levies
	A.4. Energy related costs
		A.4.1. Energy procurement & retail
		A.4.2. Network charges
B. Implicit Internal Costs/Benefits: Benefits that accrue to decision makers but lack a clear price signal
	B.1. Transaction costs
		B.1.1. Search and information costs
		B.1.2. Bargaining & decision costs
		B.1.3. Enforcement and compliance costs 
	B.2. Other private non-market costs
		B.2.1. User comfort
		B.2.2. Stress and convenience
C. Implicit External Costs: Impacts that falls on the wider third party such as cleaner air, avoided $CO_2$ 
	C.1. External costs
		C.1.1 GHG emissions
		C.1.2. Air pollution emissions
		C.1.3. Noise emissions
		C.1.4. Water pollution
		C.1.5. Land use
		C.1.6. Aesthetics
		C.1.7. Catastrophic accidents

**~={green}Table 6 further recommends potential data sources for each item.=~**

Note that when quantifying the benefits of a decarbonisation project, it can bring around
- First round effects: which can be monetised directly and entered once into the CBA
	- Fuel savings
	- deferred grid investments
- Second round effects, which risks double counting because the underlying wage and supplier payments are booked in A-items.
	- Jobs created
	- GDP growth

We can combine items from the list above to quantify these wider benefits.

![[Screenshot 2026-12-09 at 10.29.37 am.png]]
## Potential cost factors for a financial actor

- A1. Capital related costs
- A2. Operation related costs
- A3. Public charges and transfers
- A4 Energy related costs
- ~={red}B.1. Transaction costs (hassle costs, may or may not be counted)=~
- ~={red}B.2. Other private and non market costs (may or may not be counted)=~

When considering these costs, there are three types
- Direct market valuations are primary cost items with real price signals
- Secondary market valuations draw on secondary assumptions such as avoided cost methods, damage cost factors, or benefit transfer values
- Stated preference valuations are where no market data exists and data often lack geographic or temporal coverage. Such as comfort, stress, and landscape or willingness to pay.

Note that more uncertain values should be flagged and tests.

You can break them down into fiscal and private costs after finding the optimal social costs by looking at the individual cost items.



## EE1st principles - performance metrics recommended

#### Decision metric 1
One of the main decisions to make is the scope of comparison. This can be at the 
- Option level
- Portfolio level
- System (scenario level). This is where marginal costs come into play, moving from kWh saved to how the whole system is built and operated.

Energy efficiency can be built endogenously or exogenously through sensitivity analysis. Table 8 provides some scenarios for how this can be applied and the scenarios that can be generated

#### Optimisation of discounted social costs

The guide specifies the optimisation problem as finding the balance between too much energy infrastructure and too much energy efficiency.
$$\sum_{t=1}^T\frac{C_t(x^{EE},x^S)}{(1+\delta)^t}$$

where $x^{EE}$ is the decisions variables around different energy efficiency options and $x^S$ is the decisions variables around generation and storage options. This is then subject to 
- energy service constraints (space heating comfort)
- Technical constraints (network capacity, operational limits)
- Policy constraints (emission targets and phase out dates)

The total social cost includes the real resource costs and externalities.

In an optimisation method where energy efficiency is endogenous to the problem, then we would use the discounted social cost as the objective function. Alternative, in the variant, sensitivity analysis approach, energy efficiency can be quantified through the following metrics

Note that these metrics can be expressed through combinations of waterfall charts and cost potential curves. 
##### Incremental NPV
$$NPV = TDC_{no,eff}-TDC_{variant}$$
Where the TDC is the total discounted cost. This represents the net present value with respect to a base case, and therefore is dependent on the reference case and the assumptions associated with that.

Ideally, you want a negative positive NPV, but this creates bias against energy efficiency gains that requires negative cost, as most social and environmental (fuzzy costs) are not encapsulated in the price signal.
##### Benefit cost ratio

Higher cost than the reference scenario, but this should be expected and there is no way to benchmark how much you should be paying for energy efficiency.
$$BCR=\frac{TDC_{variant}}{TDC_{no,eff}}$$

##### Levelised cost of energy (LCOE)

$$LCOE_{variant}=\frac{TDC_{variant}}{\sum_{t=1}^T\frac{E_{t,v}}{(1+\delta)^t}}$$

$E$ is the energy delivered over the project lifetime.

### Appropriate discount rate

An underestimated discount rate undervalues allocations of necessary investments but an overestimated discount rate underrates expected future revenues.

- Private discount rates: Hurdle rate, the minimum rate of return to cover the costs of capital as well as the investors' incurred running costs. This hurdle rate correspond to WACC. The WACC is sector dependent and also dependent based on project risks and actors' credit worthiness. ~={red}Note that constant discount rate is disadvantaged in developing countries due to varying discount rates and higher costs of capital.=~

- Social discount rate: reflects long term opportunity cost of resource for society as a whole. Resources used in one project have alternate uses that are foregone. SDRs can be calculated using the formula in Annex II of the 2014 CBA guide. [41] offers estimations of the SDR at the national level for several countries.

# Transfer payments

These are monetary flows created by policies which artificially influence price signals to affect a certain outcome.
- The transfer payment show up different based on perspective, and getting them right is key to avoiding bias and double counting.

Transfer payments should only show up private perspective as in flows. And as outflows in state budget and fiscal perspectives. However, in system cost perspective, transfer payments are stripped out because it is a pure redistribution and does not change total resource use. It adds underlying externalities such as climate and health damages to the price signal, and keeps real adminstrative costs of policies (which consume resource such as staff time and IT systems)

What are transfer payments. Costs/financial flows are transfer payments
- It does not help buy real resources or reflect a real external effect
- Does it simply move money between actors because of a policy choice (Taxes, levies, and fees, subsidies and grants, tradable permits and carbon taxes)

The report provides an example of how including the social cost of carbon and energy/carbon tax creates bias and double counting.

## Distinction between project level and marginal (system) level values

Focus on project level cost and energy savings (kWH saved x average price) says nothing of the locational and time value of electricity.
- This neglects network cost to increase capacity to meet peak demands.

The marginal value reflects the extra cost of emissions or supplying one more unit, from a system level, at a specific time, location and system state.
- It is not a yearly average.

The report highlights 3 ways to think about costs
- Flat project centric screening: uses only average price and energy saved (project level)
- Sector focussed infrastructure planning (spatial and temporal models for one energy vector. However, wider systems appears as exogenous prices and emission factors)
- ~={red}Integrated energy system modelling: These are dispatch and capacity expansion models that represents hourly demand, networks and technologies in details=~
	- PyPSA and other energy system model provides planning capacilities. LOOK MORE into this!

![[Screenshot 2026-12-09 at 12.54.39 pm.png]]

## Distributional inequality and how to account for it in CBA

CBA through metrics such as LCOE or the NPV are biased against energy poor households, which are less insulated or use more inefficient technologies. Therefore, disadvantaged households often need twice the subsidies to achieve similar levels of EE. Further, households in embedded networks cannot invest in energy efficiency measures and landlords do not see benefits from energy efficiency. Therefore, energy efficiency projects in these networks relies on goodwill of the landlrods.
- Subsidies can ringfence for energy poor communities
- Add multi-criteria analysis or contextualise NPV under the energy poverty quantifier.

## Map of key uncertainties

- Market and price
- Technology cost and performace
	- learning rates
	- cost
	- lifetimes
	- efficiencies
	- utilisation rates
- Demand and behavioural
- Policy and regulation such as carbon pricing or phase out dates
- RES deployment, electrification pace, power mix, network constraints, fuel import dependence
- Discount rates, macroeconomic shocks and access to finance

The report highlights that these uncertainties should be explored through 
- Sensitivity analysis. However, you cannot account for structural uncertainties through this method.
- Otherwise, you can do stochastic optimisation, where variables are described through probability distributions
- Or build specific combinations of scenarios.

## Conclusion

The report highlights that a lot of things are hard to monetize (or controversial to do so).
- Health or mortality impacts (how do you put a price tag on a human life)
- Aesthetics and place identity
- Biodiversity and ecosystem integrity
- Energy poverty and basic needs
- Security and resilience

You can quantify these into the analysis through MCDA (multi-criteria decision analysis). By keeping multiple criteria side by side, decision makers can assign explicit weights to reflect priorities.
- CBA condenses every number into a single number
- We have to be explicit about what MCDA brings to the table and what CBA leaves out
