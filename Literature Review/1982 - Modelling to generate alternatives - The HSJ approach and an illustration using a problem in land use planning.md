https://www.jstor.org/stable/2630877?seq=1

This paper provides a toy problem to the application of the HSJ algorithm
# Alternatives to MGA 

- Parametric sensitivities on the existing optimization model
- Generating planning alternatives at random (difficult in high dimensional cases to land in the feasible location)
- Obtaining alternative optima (if they exist as in linear programming problems with degenerate solutions). It is also cumbersome to search through all of them
- Obtaining near optima (cannot guarantee maximal difference)
- Branch and bound algorithms (again cannot guarantee maximal difference)
- Random starting points to find local optima (only works if there are local optima
- Using different representations of the problem is largely unexplored but difficult to generalise.

## Stopping condition for the HSJ algorithm

## Different initial solution

The entire procedure can be started by using a different initial solution

## Toy problem

Brill started by finding the maximum and minimum of each objective 
- Travel time
- Conflict
- Environmental
- Tax Cost 
By doing this, Brill commented that some objectives have larger possible values/ranges for different objective functions. This shows that tax cost is not sensitive to changes in the model. Note that the there are 13 zones and 10 land use. Therefore there are $10^{13}$ variables

![[Screenshot 2026-12-07 125025.png]]

Note that the environmental constraint was the consider in the post analysis.  

Ways to allocate relaxation 
- A fixed percentage of the best possible value of that objective function
- A fixed percentage of the possible range of that objective function
- A fixed percentage of the value of that objective function obtained in the first solution
- A fixed percentage of the possible relaxation for the objective function

## Significance of the dual variable

The dual variable price on the objective function reveals if the resource is in abundance. If there is a higher shadow price, then that indicates that a relaxation of the constraint by one unit will produce a solution that is more different than the solution produced. This shadow price will decrease, which reflects the fact that the minimization process becomes more limited by the constraints on land use and less by the targets on objectives.
![[Screenshot 2026-12-07 152807.png]]


![[Screenshot 2026-12-07 152843.png]]

Further, this shows that the travel time and conflict constraints are binding constraints, while tax cost is a abundant resource. The travel time and conflict constraint can be further relaxed to get more different solutions. 
## How to measure the difference between variables

Found that the difference diminishes the more iterations go by. We can measure the differences between models through the following method

- Visual inspection of the different decision variables
- Variance and differences based on an unmodelled metric (in this case environmental objective)
- Differences as measured by the number of new land uses in regions (number of new basic variables)
- Differences as measured by changes in the acreage of land use within regions
- Differences as measured by changes in the HSJ objective function
## Sensitivity to different relaxation thresholds

There is an interesting result when relaxing the threshold to 5%, 10%, 20%, and 40% of the available range.

It can be seen that a large relaxation does not necessarily translate to more optimal solutions. Indeed, in the first timestep, it is able to find a more different solution (more number of new basic (non zero) variables), However, this also means its has less flexibility for later solutions.
- Conversely, 5% case have less variation initially, but more HSJ solutions, each with smaller variations.
- This shows that lax targets could be used to obtain a few solutions with large differences and strict targets could be used to obtain many solutions with relatively small differences

![[Screenshot 2026-12-07 150849.png]]

Alternatively, you can maximize the sum of the variables of the non basic variables in the last solutions