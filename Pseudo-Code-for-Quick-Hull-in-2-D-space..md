# Pseudo Code to make a convex hull using Quick Hull algorithm.

Input = a set S of n points 
Assume that there are at least 2 points in the input set S of points
                                                                                                         
## function QuickHull(S) is                                                                               ![AB divides all points in two subsegments S1 and S2](https://upload.wikimedia.org/wikipedia/commons/thumb/f/ff/Quickhull_example3.svg/330px-Quickhull_example3.svg.png)
    // Find convex hull from the set S of n points  
    Find left and rightmost points, say A & B, and add A & B to the convex hull 
    Segment AB divides the remaining (n − 2) points into 2 groups S1 and S2 
        where S1 is points in S that are on the right side of the oriented line from A to B, 
        and S2 are points in S that are on the right side of the oriented line from B to A 
    FindHull(S1, A, B) 
    FindHull(S2, B, A) 
    Output := Convex Hull
## end function



