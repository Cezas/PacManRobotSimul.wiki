#The Details

More information will be tacked on as I make more progress.

#The Map

Because this thing is a maze, that means that each tile may or may not be connected with each other.  Because of this structure, the best way to represent this as well as the most effective way for the robot to actually use this information is to use a graph.

The graph must apply breadth-first search (find the shortest path) in good time, as it'll be running on a Raspberry Pi, so performance is a must.  
