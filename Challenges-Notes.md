# Challenges

## Lattice Paths

The problem definition speaks of a matrix that is a 2x2 grid.  It uses the following [visual graph](https://projecteuler.net/project/images/p015.gif) to define this.  If we use the definition defined by [Maths Is Fun](https://www.mathsisfun.com/quadrilaterals.html) this graph can be considered a complete planner graph that where each region is a closed quadrilateral shape.  Because each region is a quadrilateral the assumption can be made that each region is constructed of four nodes, that can be shared with other regions (it is a closed shape). Therefore if the grid size is 2x2=4 the amount of nodes used to construct the graph is 9.  

Using the formula 

V =  (h + 1) * (w + 1) 

where 'V' = vertices, 'e' = edge, w = width, and h = height, and knowing that for each node there are two edges.  We can compute the following:

I derived to this formula because there are two edges connecting each vertex, and each vertex is connected to another except for the outer most edges.  Therefore a grid of 2x2, would have the following:

V = (2 + 1) * (2 + 1)

So vertices is 9.

A grid of 3 * 3 would have the following

V = (3 + 1) * (3 + 1)

So vertices = 16.

V = (3 + 1) * (3 + 1)

    1    5    9    13
    
    2    6   10    14
    
    3    7   11    15
    
    4    8   12    16