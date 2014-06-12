Summarize meetings, key questions and developments here (most recent up top):

**June 12, 2014:**

Alex, Scooter, Megan and Graham met to discuss PSFC. Alex will answer cityscape related questions on the issues page. We disused the panel mockup and conclude that if a typical user will do lots of iterations with the panel widgets, then a panel is worthwhile, but if they will only typically make one or two modifications than a dialog is recommended instead.  

Regarding the panel, all of the buttons could probably fit into a single scrollable panel.
The order of the buttons will be critical to guide the user through a typical work flow.

Add a big [Calculate Signal Flow] button at the bottom.

Suggestion to clearly define the term "Node".

Alex will answer question about logging- task monitor (if just a number) and network analyzer (if a graph, etc.) are options depending on the type of output that a PSFC user expects.

Question from June 10 discussion- Should there be an easy/visual way for a user to see and modify the sorted list- should the list sort itself by level initially and could a user click and drag to manually shift objects?  Currently, the table will remain unchanged and the levels will be listed in a column, but not ordered, so will it be difficult to see which one is first vs last etc.?

Long term- combine elements of sigViz and PSFC into a more universal modeling system?


**June 10, 2014:**

Ask Alex/Scooter if its possible to order nodes by level with a hierarchical (or is that proprietary).  Should we also sort the table by level.  Answer logging question from last week.



**June 3, 2014:**

Panel vs menu/dialogs?  Depends on number of widgets.  Scrolling panel?
Batch run a list of networks that point to separate config files?

Two questions for Alex and Scooter:

1) What are best methods to output results to a log file? (See detailed question on issues list)

2) Is there a better way to pass JGraphT levels back to cityscape after sorting?  (See issues)

For meeting of A, S, M, and G:
Methods for users to define and apply edge rules.  Interactive vs offline editing in a spreadsheet or other software.  File type to save network settings for general use or modification in a spreadsheet.  
Consider mapping edgeType–>rule and edgesOfNetwork–>edgeTypes
Methods for users to predict the gene expression of a node in a network useful to major users?