# Challenges

## Lattice Paths

The problem definition speaks of a matrix that is a 2x2 grid.  It uses the following [visual graph](https://projecteuler.net/project/images/p015.gif) to define this.  If we use the definition defined by [Maths Is Fun](https://www.mathsisfun.com/quadrilaterals.html) this graph can be considered a complete planner graph that where each region is a closed quadrilateral shape.  Because each region is a quadrilateral the assumption can be made that each region is constructed of four nodes, that can be shared with other regions (it is a closed shape). Therefore if the grid size is 2x2=4 the amount of nodes used to construct the graph is 9.  

Using the formula V = (e + (w / e)) * (e + (h / e)) where 'V' = vertices, 'e' = edge, w = width, and h = height, and knowing that for each node there are two edges.  We can compute the following:

(2 + (2 /2)) * (2 + (2/2)) = 9.

So the total number of edges in the graph is '9'.
