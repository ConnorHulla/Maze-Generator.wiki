This page describes how it works!

# Maze-Generator
This project will randomly generate and solve mazes

The files are under src, I will upload the build soon. I still need to make some improvements.

How we represent the maze:
---------------------------
The maze is represented with a graph data structure (as you may expect). However, each node has limited neighbors. For instance, the top
left corner of the maze can only connect to the right or below itself. This graph uses an adjacency list to represent the nodes, heres
an example



Disclaimer: My code does NOT represent mazes like this, my program draws the matrix with a graphics library and it has a GUI
```
-------------------
|        |        |
|    1   |   2    |
|        |        |
|
|    3        4
|
-------------------
```
heres how it looks in an adjacency list
```
1 -> 3
2 -> 4
3 -> 1 -> 4
2 -> 4
```
Note: 1 could never connect to 4, and 3 could never connect to 2. Diagonals are not allowed. Likewise, if we had a node
that was too far away, we couldn't connect it


How we generate the maze:
----------------------------------
I recommend reading about kruskals algorithm before reading this (although its not required)

```
--------------------------------------
            |            |           |
      1     |     2      |      3    |    
            |            |           |
|------------------------------------|
|           |            |           |
|     4     |     5      |      6    |    
|           |            |           |
|------------------------------------|
|           |            |            
|     7     |     8      |      9        
|           |            |            
--------------------------------------
```
This maze is unsolvable. You there are too many walls. So lets start removing edges. I create a list of edges and shuffle them.

{1, 2}, {1, 4}, {2, 5}, {2, 3}, {3, 6}, {4, 5}, {4, 7}, {5, 8}, {5, 6}, {6, 9}, {7, 8}, {8, 9}

Now we randomly delete them.. But how do we know which order to delete them in? I need to be able to get to every other point of the
maze from the starting point. If we want multiple solutions, we must make cycles impossible. why?
```
--------------------------------------
                                     |
      1           2             3    |    
                                     |
            --------------           |
|                        |           |
|     4           5      |      6    |    
|                        |           |
|           --------------
|                                     
|     7           8             9        
|                                     
--------------------------------------
```

This is not a very well designed maze. As you can see, there is a cycle, its mostly empty, and there are multiple solutions.

Solution 1: 1, 2, 3, 6, 9
Solution 2: 1, 4, 7, 8, 9

So.. instead of deleting edges randomly lets add some rules. We need to use the Union Find ADT

Lets go back to our full edge (with no deleted edges)

Lets delete the edge {1, 2}
```
--------------------------------------
                         |           |
      1           2      |      3    |    
                         |           |
-------------------------|-----------|
|           |            |           |
|     4     |     5      |      6    |    
|           |            |           |
|-----------|------------|-----------|
|           |            |            
|     7     |     8      |      9        
|           |            |           
--------------------------------------
```

Now 1 and 2 are in the same set. If I do find(2), it returns 1. If I do find(1), it returns 1. This is because 1 and 2 are in their own 
set Every other sectioned off number is in its own set, so if I do find(8) I get 8, find(9) returns 9, find(5) still returns 5 and so on

Lets  delete the edge {2, 5}. Heres where we need to check to see if this is a good edge to delete. I want to avoid creating a cycle.
It's pretty easy to tell that deleting edge {2, 5} won't create a cycle. How does my program no this?

I can do find(2) and find(5). find(2) returns 1, find(5) returns 5. If find(2) and find(5) were equal, we would not remove the edge.

so find(2) != find(5) implies that we can delete the edge {2, 5}


Now, if we do find(5), it returns 1!

```
______________________________________
                         |           |
      1           2      |      3    |    
                         |           |
|-----------|            |-----------|
|           |            |           |
|     4     |     5      |      6    |    
|           |            |           |
|------------------------------------|
|           |            |            
|     7     |     8      |      9        
|           |            |            
--------------------------------------

```

What happens if we try to create a cycle? First, to make this situation possible I will try to delete {4, 5}
```
______________________________________
                         |           |
      1           2      |      3    |    
                         |           |
-------------            |-----------|
|                        |           |
|     4           5      |      6    |    
|                        |           |
|------------------------------------|
|           |            |            
|     7     |     8      |      9        
|           |            |            
|-------------------------------------
```
This is what happens. find(4) = 1, find(1) = 1. find(4) = find(1), so this is NOT a valid edge to delete.

Observe that deleting {1, 4} would have created a cycle. The algorithm detects that

We keep deleting edges randomly, avoiding edges that create a cycle. Once we are done, we end up with a maze like this.

```
--------------------------------------
                                     |
      1           2             3    |    
                                     |
--------------                       |
|                        |           |
|     4           5      |      6    |    
|                        |           |
|               ---------------------|
|                                    
|     7           8            9        
|                                  
-------------------------------------
```

Our path is 1, 2, 5, 4, 7, 8, 9 

The path can found using depth first search, breadth first search, Dijkstras algorithm, A*, etc. Use your favorite algorithm, I like
Depth first search and dijkstras. I wanted to use depth first, but Dijkstras won out for a very important reason. I decided that
it would be cool to also randomly generate mazes with multiple solutions. 

How is this done? This is done by breaking the rule we set.Our rule is, if each element of the set has the same find value, we won't 
delete the edge. I break this rule based on a random chance. The probability is different for a different size maze, and the probability 
value was picked somewhat arbitrarily. For a really large maze, the probability of deleting a random edge is under .01%.

If you find all paths, it can take a really long time for large mazes. Sometimes it doesn't, depends on your luck and how many solutions 
are possible with the configuration we created.




Problems:

1. The program has to redraw the maze whenever we print out a path. I need to layer multiple canvases over each other to fix this.
one canvas for the maze, one canvas for the path. This way, I only have to redraw the path and the maze will stay
2. The code itself could be cleaner. Instead of setting the boolean values that need to be drawn, the methods that draw the maze
should take in boolean values and an index. Because there are multiple paths, we need an index so we can know which path to display.
the boolean value will tell us if we want to print out the path.
3. In order to generate a maze of a different size, you have to go back to the main menu. The main menu has a horizontal layout, I think 
it should be verticle instead. 
4. My union find isn't the most efficient one out there, but my graph library has union find, so I could use that instead of my own

Features to add

- Right now, the size limit is 200x200.I want to increase this limit a lot.
- the ability to save mazes
- the ability to load saved mazes
- Multithreading to draw the maze faster