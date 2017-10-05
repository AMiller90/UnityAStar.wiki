<h1>Welcome To the Unity A* Wiki!</h1>
The <b>A* Algorithm</b> is a pathfinding algorithm used to find the shortest path between 2 points.
It evaluates the points using a <b>heuristic</b> value(also known as H score), a movement cost from the current point
to its neighbor point(also known as the <b>G score</b>) and the <b>F Score</b> which is calculated by adding the heuristic value to the G score. There is an open list used to evaluate points, and a closed list which will contain the points already evaluated. A point will also have a parent point that it is associated with.

<dl>
 <dt>What is the heuristic value?</dt>
  <dd>The heuristic value is the estimated movement cost to move from a given point to the end point of the path.
      The method I used to calculate this value is by using the Manhattan method. This was calculated by the total number
      of points moved horizontally and vertically to reach the goal point of the path. This ignores diagonal movement and
      any obstacles blocking the way. Then multiply it by 10, which is the cost for moving 1 point horizontal or vertical.
  </dd>
</dl>

<dl>
 <dt>What is the G Cost?</dt>
 <dd>The G Cost is the movement cost from a point to its neighbor.
     The way to figure out the G cost of a point is to take the G cost of its parent, and then add 10 or 14 depending on
     whether it is diagonal or orthogonal (non-diagonal) from that parent square.
 </dd>
</dl>

<dl>
 <dt> What is the F Cost?</dt>
 <dd>The F cost is calculated by adding the G Score and the H Score. This is used for finding the correct path as the 
     current node will be selected based on the lowest F cost.</dd>
</dl>

<b><i>Algorithm Pseudocode:</i></b>
<ol>
 <li>
   Add the starting point to the open list.
 </li>
 <li>
   Repeat these next steps:
 </li>

 <ul>
    <li type ="square">
        Remove the point in the open list that has the lowest f cost. This will be your current point to evaluate.
    </li>
    <li type ="square">
        Add that point to the closed list.
    </li>
    <li type ="square">
        For each of the 8 points adjacent to the current point:
    </li>
 </ul>
    <ol>
        a) If the adjacent point is not walkable or in the closed list..then skip it.
    </ol>
    <ol>
         b) If the adjacent point is not on the open list, add it to the list. Make the current point the parent of this 
         adjacent point. Calculate the F,G and H costs.
    </ol>
    <ol>
         c) If the adjacent point is already on the open list, check to see if the path to that adjacent point is better, by 
          checking the G cost. If the G cost is lower, then the path is better, so change the parent of this adjacent 
          point to the current point and recalculate the G and F scores of the point.
    </ol>
</ol>

   <b><i>Stop repeating steps a - c when one of these conditions is met:<br></br>
   A. The goal point is in the closed list. Which means the path has been found.<br></br>
   B. The open list is empty, which means a path could not be found.</i></b>

  3. Save the path. Now starting from the goal point, work your way backwards going from each point to its parent point.
    Until you reach the start point. This is your path.