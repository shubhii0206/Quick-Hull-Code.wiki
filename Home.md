# Quickhull Algorithm

## What is Quickhull algorithm?
Quickhull is a method of computing the convex hull of a finite set of points in n-dimensional space. It uses a divide and conquer approach similar to that of quicksort, from which its name derives. Its worst-case complexity for 2-dimensional and 3-dimensional space is considered to be {\displaystyle O(n\log(r))}{\displaystyle O(n\log(r))}, where {\displaystyle n}n is the number of input points and {\displaystyle r}r is the number of processed points[1]. However, unlike quicksort, there is no obvious way to convert quickhull into a randomized algorithm. Thus, its average time complexity cannot be easily calculated.

##Convex Set
Equivalently, a convex set or a convex region is a subset that intersects every line into a single line segment (possibly empty).
The intersection of all the convex sets that contains the given subset A of Eucaledian space is called convex hull of A.
[Refer to wikipedia.](https://en.wikipedia.org/wiki/Convex_set)

## Example (for 2-D space)
I![Convex hull stretching a rubber band.](https://upload.wikimedia.org/wikipedia/commons/thumb/d/de/ConvexHull.svg/330px-ConvexHull.svg.png)magine stretching a rubber band so that it surrounds the entire set {\displaystyle S}S and then releasing it, allowing it to contract; when it becomes taut, it encloses the convex hull of {\displaystyle S}S. 
