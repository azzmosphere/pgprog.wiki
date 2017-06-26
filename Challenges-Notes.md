# Challenges

## Lattice Paths
After doing a fair bit of research on this problem, I went for a purely mathematical solution, rather than using a recursive algorithm. The solution itself will only tell you how many paths there are.  It will not be a able to transverse the paths.

As stated beneath, the problem can be re-arranged in a triangle, what is interesting is that pascal's triangle can be used to solve the problem:

https://en.wikipedia.org/wiki/Pascal%27s_triangle

One this was realized then I started looking at binomial coefficients to solve the problem.  http://mathworld.wolfram.com/BinomialCoefficient.html

The easiest one I could find to code was the factorial solution.  So that is what I did.  It worked surprisingly fast. 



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

       if ((transversedPaths.size() > 1) && (transversedPaths.get(transversedPaths.size() - 1).getId() == startNode.getId())) {
            return false;
        }

        transversedPaths.add(startNode);
        if (checkNode(startNode, targetNode)) {
            foundPaths.add(transversedPaths);
            return true;
        }

        for (Object e : startNode.allEdges()) {
            Node n = (Node) e;
            transverseMap(n, targetNode, foundPaths, cloneArray(transversedPaths));
        }

        return false;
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

# Current Challenge

Currently when running the application I am getting a memory issue.  However after reviewing http://www.journaldev.com/4098/java-heap-space-vs-stack-memory and from advice given by Ali Ben Zarrouk through Slack. It appears that I have to identify what type of memory problem it is.  Is it a heap error or a stack error.  According to the way to determine this is:

" When stack memory is full, Java runtime throws java.lang.StackOverFlowError whereas if heap memory is full, it throws java.lang.OutOfMemoryError: Java Heap Space error."

After using JProfiler to profile the application I found that ArrayList was greedy with memory so I have made some efforts to use something less intense, such as LinkedList.  My interpretation of the difference between the two memory types is as follows:

** _Heap_ _Memory_ is used to store objects, as soon as a object is created it is placed into heap memory and only removed from it by the JVM garbage collector.

** _Stack_ _Memory_ is used with in a code block, for primitives and is destroyed once the code block has completed execution.

The error that is getting generated is:
> org.springframework.web.util.NestedServletException: Handler dispatch failed; nested exception is java.lang.OutOfMemoryError: GC overhead limit exceeded

this suggests strongly that the problem is related to too many objects in memory.  The recursive algorithm will need to use primitives.

After re-coding the transverser algorithm to use generic array primitives, which should be on the stack.  I am receiving the same error message and JProfiler is showing that my array of Node is becoming very greedy.  The following article has been suggested to me to hopfully offer some more insights into the problem

https://dzone.com/articles/jvm-architecture-explained

However my gut feeling is that if I remove the recursive nature of the algorithm and stick to one object it will reduce alot of space.

What I should of done at the start is a little more research into the actual problem.  Found this great resource http://www.robertdickau.com/lattices.html 

The rule that simplifies things a lot is that we can draw an imaginary line through the center of the paths then double it.  

So we start with a graph

    0   1   2
    3   4   5
    6   7   8

and turn into a diamond.

            0
         3     1
      6     4      2
         7     5
            8

the imaginary line is drawn between, 6->4->2.  So now the graph becomes

           0
         3     1
      6     4     2

the total number of vertices is 6. Which means there are still a total number of 6 paths transversed.  When this scales up it should be much more efficient.  Thus grid of 2x2 can be defined as binomial(a, b)

reference http://mathworld.wolfram.com/LatticePath.html

3 x 3  = 9

So a grid of 3x3 has 15 nodes.

        0   1   2    3
        4   5   6    7
        8   9   10  11
        12  13  14  15


or

                     0
                  4     1
              8     5     2
           12     9     6     3
              13     10     7
                 14      11
                     15

becomes

                     0
                  4     1
               8     5     2
           12     9     6     3

        