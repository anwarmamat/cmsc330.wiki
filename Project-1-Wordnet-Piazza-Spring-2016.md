# Circle in graph #
## Question ##
For the test cases, is it possible the graph contains a circle?

## Student Answer ##
The graph structure you are asked to build is a DAG (Directed, Acyclic Graph) by definition, it is acyclic (meaning that it contains no cycles) so no, it is not possible for the graph to contain a circle unless you are structuring it incorrectly.


## Instructor Answer ##
What do you mean by a circle? If you mean that there is a cycle, then there won't be as all the test cases use directed acyclic graphs. If you mean a graph that has hypernyms like the following, then this is definitely possible:
 
1,2
1,3
2,3