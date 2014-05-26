### Rules for Interaction types
For each type, the user defines a mathematical operation to use in case of the interaction A-B, where A and B have scores a and b, respectively. 

**Example**

Suppose there are two types of interactions in the network: activation and inhibition. The user may choose to define the updated score of node B as follows: 
(a*b) or (a+b) in case of activation,
((1/a)*b) or (-a+b) in case of inhibition. 

Let us name the * and + operands set before b, “**simple rule operands**”.
Additionally, there may be introduced coefficients or complex functions, which will be parsed with Java parsers for symbolic operations.  

### Rules for multiple incoming and outgoing signals
If a node receives signals from multiple nodes, an overall signal should be computed from the incoming ones and multiplied or added to the target node score.

**Example**

Suppose we have nodes A and B interacting with node C: {A,B}->C, with scores equal to a, b and c respectively. Let us mark the user-defined simple rule operand as # (see “Rules for interaction types” above). Note that for one pathway there can be only one simple rule operand. There’s a number of choices for updated signal calculation for current case. E.g.  the user may define it as (waa+wbb)#c, where wa and wb are weights that can be calculated by a user-defined function, e.g. wa = a/(a+b) and wb = b/(a+b), or simply wa=wb=1. Weights are helpful to introduce expression dependency for the number of binding events and signal propagation rate.  
A similar approach should be implemented for configurations, where one node has several outgoing edges. The user may (and may not) set these two rules different from each other. 

### Rules for treating cycles/loops
The presence of negative and positive feedback loops in biomolecular pathways is a major obstacle for developing optimal algorithms for pathway activity scoring. To our knowledge, there is no single solution for treatment of loops in signal propagation algorithms and the existing ones are resource consuming and not accurate. Thus, initially existing simple approaches will be implemented in the app, with the vision of extending the list of provided options, as new solutions emerge.

**Approach 1:**
 
Find backward edges that introduce cycles in the graph. This can be done if, e.g., DFS algorithm is used for graph traversal (see “Pathway sorting with selected algorithm”). Name the node to which a backward edge is targeted, a feedback node. Next, pre-calculate the signal flow starting from the first descendent of the feedback node up to the feedback node itself, and update the score of the feedback node. Afterwards, remove the backward edge. Do this for all the backward edges in the graph, and proceed to signal propagation as there were no cycles in  the graph. 

**Approach 2:**

Calculate signal flow with multiple iterations, until reaching convergence. This idea has been suggested by [7]. This approach works fine for negative feedback loops, where multiple iterations of signal propagation will eventually lead to converged scores, meaning that further iterations will update the score with a difference value smaller than a predefined threshold. However, in the case of positive feedback loops, convergence may not be reached, in which case flow calculation will enter an infinite loop. For these cases, the user will be offered the option to chose an arbitrary number of maximum iterations after which to stop the calculation. The resulting scores in this case will be much larger for nodes in positive feedback loop, but at least, this will ensure that the algorithm stops. 

**Approach 3:**

Run the signal propagation algorithm in cyclic manner, but with a constraint on the maximum number of times each edge can be considered. In other words, signal propagation chain should start at the input, flow in the direction of one branch, enter a cycle it encounters, loop through the cycle until the number of edges encountered reaches the defined maximum value, exit the loop and continue until the output, and finally switch to the next branch. E.g. if the maximum value is set to two, it will be similar to Approach 1: the loop nodes will have precalculated updated scores. For numbers larger than two, the signal will propagate through loops multiple times, exit the loops and continue its flow through downstream nodes. With this approach, the algorithm will always stop and will ensure avoidance of large biases, as in the case of Approach 2. 
