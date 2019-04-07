An omnitree is an N-D spacial partitioning tree (SPT). It allows sorting along multiple dimensions. An SPT works by continually dividing spaces so that massive culling can be performed based on the spacial groupings.

There are two version of the Omnitree in the Towel Framework: **OmnitreePoints** and **OmnitreeBounds**. OmnitreePoints stores vectors while OmnitreeBounds stores spaces. If you want to store people (first name, last name, date of birth) then you probably want to use OmnitreePoints because those values are points rather than ranges. If you want to store 3D objects (minX -> maxX, minY -> maxY, minZ -> maxZ) then you probably want to use OmnitreeBounds because those values are ranges rather than points.

The maximum number of children any node will have in an SPT is equal to 2 ^ N where "N" is the number of dimensions the tree is sorting on. Here is a table showing the maximum number of child nodes per sorting dimensions:

| Dimensions | Max # Children |
|------------|----------------|
| 1          | 2 ^ 1 = 2      |
| 2          | 2 ^ 2 = 4      |
| 3          | 2 ^ 3 = 8      |
| 4          | 2 ^ 4 = 16     |
| ...        | ...            |

## 1-Dimensional Visualization

Max # Children = 2 ^ 1 = 2

![](https://github.com/ZacharyPatten/Towel/blob/master/WikiFiles/Omnitree%20Example%201D.svg)

Code Example
Omnitree
