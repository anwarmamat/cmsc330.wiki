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

# Part 3 - Hypernyms file #
## Question ##
I am debugging my code and noticed that the given file has a line with just:
 
38003
 
Is this a valid hypernym input?

## Instructor Answer ##
Yes, for example a root.

## Discussion ##
Also note that not all roots will be listed like that in the hypernym files. If a synset is a root, it is also possible that the id won't be listed on its own line in the hypernyms file. For example, given a very simple graph with two synsets, where synset (ID: 1) has edge to synset (ID: 2), the hypernyms file may look like the following:
 
1, 2
2 (this line may be omitted)
