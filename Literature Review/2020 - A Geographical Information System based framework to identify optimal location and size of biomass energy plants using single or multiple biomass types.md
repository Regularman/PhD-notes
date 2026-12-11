https://www.sciencedirect.com/science/article/pii/S0306261920309107

Combines suitability analysis, spatial biomass assessment, and optimality analysis to locate plants for bio-electricity generation.

- Optimality based on road network and spatially distributed biomass availability. From this we can pull transportation distance, which can be translated to cost and environmental emissions.

It doesn't have to be woody residual. Biomass can be further processed into
- Bio char
- Bio methane

The paper highlights that there are a lot of papers that looks at linear programming of the bio-energy generation optimization. The paper suggests the use of GIS to solve spatial decision problems.
- Particularly, GIS can be integrated into LP frameworks to optimise energy supply chains
- Seasonal availability of biomass is also important, but where can we get data for this? This study just accounts for this via multi-source biomass strategies. However, the study does not even quantify the availability of both biomass source and their seasonal variations

GIS based analysis method includes
- Optimal route
- Service area analysis
- Closest facility
- Location allocation analysis
- Origin destination analysis

## Methodology 

Using GIS model, this paper identifies optimal locations and sizes of biomass energy plants and thereby propose a biomass supply chain using sugarcane waste and/or forest waste in Queensland Australia.
- Ultimately, the optimal biomass energy plant considers both biomass spatial availability and biomass delivery cost

Firstly, used fuzzy logic to weight a selection criteria through an analytical hierarchy process (AHP). The process develops a pair-wise comparison matrix by expert judgement to derive the priority scale. This then creates a suitability map for locating biomass energy plants.
- Selected potential locations were transferred into point geometry as potential locations for single and multi-biomass approaches to optimise the supply chain.
- It solves location allocation by solving the $p$-median problem to optimise an evaluation function minimising demand weighted distances, travel times, or costs under different types of constraints. Locations are selected from pre-screen locations using the fuzzy selection criteria
- This then generates an origin destination matrix of the shortest path distances and travel times between supply and power plants using Dijkstra's algorithm. This includes data on road connectivity and traffic directions

The study was repeated for single biomass and multi biomass approaches using scenarios in
- Centralised and decentralised plants
- Small scale vs large scale plants

### Biomass availability formula

$$\alpha_i=\sum_j \frac{a_{ij}}{A}w$$
Where 
- $\alpha_i$ is the biomass availability in the $i^{th}$ grid of the GIS layer
- $a_{ij}$ is the area of the $j^{th}$ landuse polygon in the $i^{th}$ grid
- $A$ is the area of the biomass supply region
- $w$ is the biomass availability in the selected biomass supply region.

The location of the biomass supply point was assumed to be the COM of each grid and its respective availability was assumed to be the weighted arithmetic mean of all biomass available in each grid.

Use average values of biomass disposal assigned to each plant. This average value was derived by dividing the total biomass disposal with the number of industrial plants in the LGAs.

### Cost methodology

The farm-gate costs of biomass processing involves several components
- Farm gate costs (collection and preprocessing): these are provided in table 2
- Transportation costs: Estimated based on the bulk density of the waste and the resulting actual truck load for the round trip from the supply point to the destination
	- Fixed costs 
		- Loading and unloading
		- Insurance
		- Depreciation
		- Ownership costs
	- Variable costs
		- Labour costs
		- Repair and maintenance costs
		- Fuel costs
- Storage costs: these are provided in table 2

Note that biomass availability was considered within a $100km$ threshold

The paper does not specify the methodology used to calculate how the biomass is converted into bio electricity, only that 2 GJ/dry tonnes can be produced.
### Determining the optimal capacity for biomass energy plant

$57$ suitable locations were identified for biomass energy supplies in Queensland. This was achieved through
- Neighborhood analysis using the AREMI availability data to identify hotspots with high biomass concentration to create heat maps

There were a total of 5977 trash supply points and their trash availability spanned between 336 and 1384 dry tonnes per year. (Trash is the residual biomass used to fertilise the sugar cane fields but must be disposed of)

Available bagasse was derived from 21 sugar mills.

There were 2865 supply points with availability varying from 35 to 25,30 dry tonnes per year

### Impacts of centralisation

The impacts of centralisation onyl looks at increasing competition with the biomass supply points, and does not look at how it affects the electricity network.

- Decentralised smaller plants enable more effective utilisation of sugarcane waste covering all region in queensland.
	- However, the impacts of this on the electricity network is not discussed

### Impact of plant capacity

Increasing plant capacity increased in the travel costs due to the plant having to go further out to obtain the biomass

### Increasing the maximum transportation distance

In the reference case, the maximum transportation distance is $100$km. What happens when we increase this threshold to $200km$?

## Bagasse in the sugar cane industry

95% in Queensland with the rest in NSW, Sugar cane farms are highly concentrated in coastal plains and river valleys, giving an average 100t/ha of cane production.
- Annually, 11million tonnes of bagasse is generated.
- Sugar cane harvesting facilities also leave more than half of the crop residual to maintain soil quality (9 million tonnes)
- Softwood mill residual accounts for 1.25 million tonnes of mass per year
- Estimated availability consists of the amount of biomass not required for primary production that can be utilised for biomass energy conversion.