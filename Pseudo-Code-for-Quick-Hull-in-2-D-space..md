## Pseudo Code to make a convex hull using Quick Hull algorithm.

Input = a set S of n points 
Assume that there are at least 2 points in the input set S of points
                                                                                                         
### function QuickHull(S) is                                                                           
    // Find convex hull from the set S of n points  
    Find left and rightmost points, say A & B, and add A & B to the convex hull 
    Segment AB divides the remaining (n − 2) points into 2 groups S1 and S2 
        where S1 is points in S that are on the right side of the oriented line from A to B, 
        and S2 are points in S that are on the right side of the oriented line from B to A 
    FindHull(S1, A, B) 
    FindHull(S2, B, A) 
    Output := Convex Hull
### end function



![AB divides all points in two subsegments S1 and S2](https://upload.wikimedia.org/wikipedia/commons/thumb/f/ff/Quickhull_example3.svg/330px-Quickhull_example3.svg.png)


###  function FindHull(Sk, P, Q) is
    // Find points on convex hull from the set Sk of points 
    // that are on the right side of the oriented line from P to Q
    if Sk has no point then
        return
    From the given set of points in Sk, find farthest point, say C, from segment PQ 
    Add point C to convex hull at the location between P and Q 
    Three points P, Q, and C partition the remaining points of Sk into 3 subsets: S0, S1, and S2 
        where S0 are points inside triangle PCQ, S1 are points on the right side of the oriented 
        line from P to C, and S2 are points on the right side of the oriented line from C to Q. 
    FindHull(S1, P, C) 
    FindHull(S2, C, Q) 
### end function


![Steps 3-5: Find maximal distance point, ignore points inside triangle and repeat it](https://upload.wikimedia.org/wikipedia/commons/thumb/c/ce/Quickhull_example6.svg/330px-Quickhull_example6.svg.png)


### Keep repeating the logic above until no more points are left
![Convex hull using recursing above 2 steps.](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fb/Quickhull_example7.svg/330px-Quickhull_example7.svg.png)


[Refer to wiki article for more details](https://en.wikipedia.org/wiki/Quickhull)



