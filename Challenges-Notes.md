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

    1    5    9    13
    
    2    6   10    14
    
    3    7   11    15
    
    4    8   12    16

This calculation is in the class: au.azzmosphere.pgprog.utilities.lists.ComputeNumNodes

To populate the graph, the following formula seems to be on the right track:

V[n].e1 = V[n + 1]
V[n].e2 = V[n + 3]

where e1 and e2 are the connecting edges to V[n].  The formula fails when we reach the end of each row, for example if we had a graph with the following:

    0   1   2
    3   4   5
    6   7   8

the correct output would be:

    V[0] = V[1], V[3]
    V[1] = V[2], V[4]
    V[2] = V[5]
    V[3] = V[4], V[6]
    V[4] = V[5], V[7]
    V[5] = V[8]
    V[6] = V[7]
    V[7] = V[8]
    V[8]

To correct this populating can use some sort of boundary check.  For a NxN graph, the amount of nodes per row would be N + 1.  Therefore we could state:

    rsize = width + 1;
    gheight = height + 1;
    for (n = 0; n < rsize; n ++) {
        current_row = floor((n + 1) / rsize) + 1;
        if ((n + 1) < (current_row * (rsize - 1))) {
            V[n].e1 = V[n + 1];
        }
        // Compute which row 
        if (((n + rsize) / rsize) < gheight) {
            V[n].e2 = V[n + 3];
        }
    }

walking through this algorithm using the examples above this results in:
rsize   = 2 + 1 = 3
gheight = 2 + 1 = 3
...

## Case 1  n = 0
    current_row = floor((0 + 1) / 3) + 1 = 1
    if ((0 + 1) < (1 * 2)) 
        V[0].e1 = V[1] 

    if ((0 + 3) / 3) < 3)
        V[0].e2 = V[3]

## Case 2 n = 2
    current_row = floor((0 + 1) / 3) + 1 = 1
    if ((2 + 1) < (1 * (3 - 1)))
    
    if (((2 + 3) / 3) < 3)  
    becomes: if (1 < 3)
    V[0].e2 = V[5]

## Case 3 n = 5
    current_row = floor((5 + 1) / 3) + 1 = 2
    if (6 < 4) 

    if (((n + rsize) / rsize) < gheight) 
    becomes:
    if (((5 + 3) / 3) < 3)
    if (8 / 3) < 3
    V[5].e2 = V[5 + 3];