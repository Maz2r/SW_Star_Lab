---
description: API document for the class "FreeSpace".
---

# API

### Type Aliases

```cpp
typedef std::pair<Point_2, Point_2> PointPair;
typedef std::vector<PointPair> PointPairVector;
```

***

```cpp
class FreeSpace {
 public:
  FreeSpace(const PolygonalCurve& P, const PolygonalCurve& Q, double epsilon);
  ~FreeSpace();

  const PolygonalCurve& getCurveP() const;
  const PolygonalCurve& getCurveQ() const;
  double getEpsilon() const;
  const PointPairVector& getL() const;
  const PointPairVector& getB() const;

  void setEpsilon(double newEpsilon);
  void computeFreeSpace();

 private:
  PolygonalCurve P;
  PolygonalCurve Q;
  double epsilon;

  PointPairVector L;
  PointPairVector B;

  void processCurveForL();
  void processCurveForB();
  std::pair<int, std::vector<float>> checkPointsOnEdge(
      const Point_2& start, const Point_2& end, const Point_2& point) const;
};
```

***

### Member Variable

#### `PolygonalCurve P`, `PolygonalCurve Q`

* Internal copies of the two input curves.
* **Description**
  * Define the rows and columns of the free space diagram.

#### `double epsilon`

* Distance threshold for free space.
* **Description**
  * Points within distance `epsilon` contribute to intervals in `L` and `B`.

#### `PointPairVector L`

* Stores results of projecting Q’s vertices onto edges of P.
* **Description**
  * Each entry represents an interval of free space on curve P.

#### `PointPairVector B`

* Stores results of projecting P’s vertices onto edges of Q.
* **Description**
  * Each entry represents an interval of free space on curve Q.

***

### Constructor

#### `FreeSpace(const PolygonalCurve& P, const PolygonalCurve& Q, double epsilon)`

* **Input:** Two curves and an epsilon value.
* **Output:** Initialized `FreeSpace` object.
* **Complexity**: $$O(pq)$$ in worst case
* **Description**
  * Stores deep copies of curves, sets epsilon, calls `computeFreeSpace()`.
* **Example**

```cpp
PolygonalCurve P({ {0,0}, {1,1} });
PolygonalCurve Q({ {0,1}, {1,2} });

FreeSpace fs(P, Q, 1.0);
```

#### `~FreeSpace()`

* **Description**
  * Default destructor, no manual cleanup required.

***

### Member Function

#### `const PolygonalCurve& getCurveP() const`

* **Input:** None.
* **Output:** Reference to stored curve P.
* **Description**
  * Allows access for inspection.
* **Example**

```cpp
const PolygonalCurve& Pc = fs.getCurveP();
std::size_t n = Pc.numPoints();
```

#### `const PolygonalCurve& getCurveQ() const`

* **Input:** None.
* **Output:** Reference to stored curve Q.
* **Description**
  * Allows access for inspection.
* **Example**

```cpp
const PolygonalCurve& Qc = fs.getCurveQ();
double len = Qc.curveLength();
```

#### `double getEpsilon() const`

* **Input:** None.
* **Output:** Current epsilon value.
* **Description**
  * Simple accessor.
* **Example**

```cpp
std::cout << "epsilon = " << fs.getEpsilon() << "\n";
```

#### `const PointPairVector& getL() const`

* **Input:** None.
* **Output:** Computed intervals for curve P.
* **Description**
  * Read-only access to intervals along P’s edges vs Q’s vertices.
* **Example**

```cpp
const PointPairVector& L = fs.getL();
for (std::size_t k = 0; k < std::min<std::size_t>(L.size(), 3); ++k) {
  const Point_2& a = L[k].first;
  const Point_2& b = L[k].second;
  std::cout << "L[" << k << "] = [(" << a.x() << "," << a.y()
            << ") -> (" << b.x() << "," << b.y() << ")]\n";
}
```

#### `const PointPairVector& getB() const`

* **Input:** None.
* **Output:** Computed intervals for curve Q.
* **Description**
  * Read-only access to intervals along Q’s edges vs P’s vertices.
* **Example**

```cpp
const PointPairVector& B = fs.getB();
if (!B.empty()) {
  const auto& pr = B.front();
  std::cout << "B[0] = [(" << pr.first.x() << "," << pr.first.y()
            << ") -> (" << pr.second.x() << "," << pr.second.y() << ")]\n";
}
```

#### `void setEpsilon(double newEpsilon)`

* **Input:** `newEpsilon`.
* **Output:** None.
* **Complexity**: $$O(pq)$$
* **Description**
  * Updates `epsilon` and recomputes `L` and `B`.
* **Example**

```cpp
fs.setEpsilon(2.0);
std::cout << "epsilon' = " << fs.getEpsilon() << "\n";
std::cout << "|L| = " << fs.getL().size() << ", |B| = " << fs.getB().size() << "\n";
```

#### `void computeFreeSpace()`

* **Input:** None.
* **Output:** None.
* **Complexity**: $$O(pq)$$
* **Description**
  * Clears and recomputes `L` and `B` for the current `epsilon`.
* **Example**

```cpp
// After mutating curves externally (if ever allowed) or for benchmarking:
fs.computeFreeSpace();
```

#### `checkPointsOnEdge(...) const`&#x20;

* **Input:** `start`, `end` — edge endpoints; `point` — query vertex.
* **Output:** `(status, params)` where:
  * `status == 0` → no intersection with the epsilon-offset tube;
  * `status == 1` → exactly one valid parameter `t` (tangent case);
  * `status == 2` → two parameters `t1, t2` delimiting a free interval.
* **Complexity**: $$O(1)$$
* **Description**
  * Computes projection of `point` to the edge and determines intersection(s) with the radius-`epsilon` disk.
  * Used internally by `processCurveForL/B`.

***

### End-to-End Example

```cpp
#include <CGAL/Exact_predicates_inexact_constructions_kernel.h>
#include "polygonal_curve.h"
#include "free_space.h"
#include <vector>
#include <iostream>
#include <algorithm>

using Kernel  = CGAL::Exact_predicates_inexact_constructions_kernel;
using Point_2 = Kernel::Point_2;

int main() {
  // Build curves
  PolygonalCurve P({ {0,0}, {1,1}, {2,1} });
  PolygonalCurve Q({ {0,1}, {1,2} });

  // Construct free-space with epsilon = 1.0
  FreeSpace fs(P, Q, 1.0);

  std::cout << "epsilon = " << fs.getEpsilon() << "\n";
  std::cout << "|L| = " << fs.getL().size() << ", |B| = " << fs.getB().size() << "\n";

  // Peek at a couple of intervals
  const PointPairVector& L = fs.getL();
  for (std::size_t k = 0; k < std::min<std::size_t>(L.size(), 2); ++k) {
    const auto& seg = L[k];
    std::cout << "L[" << k << "] = [(" << seg.first.x() << "," << seg.first.y() 
              << ") -> (" << seg.second.x() << "," << seg.second.y() << ")]\n";
  }

  // Change epsilon and recompute automatically
  fs.setEpsilon(2.0);
  std::cout << "After setEpsilon(2.0): |L| = " << fs.getL().size() 
            << ", |B| = " << fs.getB().size() << "\n";

  return 0;
}
```
