---
description: API document for the class "CriticalValue".
---

# API

### Type Aliases

```cpp
using Kernel  = CGAL::Exact_predicates_inexact_constructions_kernel;
using Point_2 = Kernel::Point_2;
```

***

```cpp
class CriticalValue {
 public:
  CriticalValue(const PolygonalCurve& P, const PolygonalCurve& Q);
  ~CriticalValue();

  void computeTypeA();
  void computeTypeB();
  void computeTypeC();
  void computeAndSortAllTypes();

  const std::vector<double>& getTypeAValues() const;
  const std::vector<double>& getTypeBValues() const;
  const std::vector<double>& getTypeCValues() const;
  const std::vector<double>& getCriticalValues() const;

 private:
  PolygonalCurve P;
  PolygonalCurve Q;

  std::vector<double> typeAValues;
  std::vector<double> typeBValues;
  std::vector<double> typeCValues;
  std::vector<double> critical_values;

  double distance(const Point_2& p1, const Point_2& p2) const;
  double closestPointOnEdge(const Point_2& p, const Point_2& start,
                            const Point_2& end) const;
  Point_2 findIntersectionWithPerpendicularBisector(const Point_2& p1,
                                                    const Point_2& p2,
                                                    const Point_2& start,
                                                    const Point_2& end) const;
};
```

***

### Member Variable

#### `PolygonalCurve P`, `PolygonalCurve Q`

* Internal copies of input curves.
* **Description**
  * Used across all computations; preserved for getter access patterns in downstream algorithms.

#### `std::vector<double> typeAValues`

* Holds endpoint–endpoint distances: `d(P[0], Q[0])` and `d(P[last], Q[last])`.
* **Description**
  * Filled by `computeTypeA()`.

#### `std::vector<double> typeBValues`

* Holds point–segment distances.
* **Description**
  * Filled by `computeTypeB()` by projecting each point of one curve onto each edge of the other and taking the nearest point on the segment.

#### `std::vector<double> typeCValues`

* Holds distances obtained from **perpendicular-bisector** intersections.
* **Description**
  * Filled by `computeTypeC()`.
  * For each pair of points `(u_i, u_j)` on one curve and each edge `(v_k, v_{k+1})` on the other curve, if the edge intersects the perpendicular bisector of `u_i` and `u_j`, add `d(u_i, intersection)` (equal to `d(u_j, intersection)`).

#### `std::vector<double> critical_values`

* Final merged, sorted, unique list of all critical values across types.
* **Description**
  * Produced by `computeAndSortAllTypes()` using `std::sort` + `std::unique`.

***

### Constructor

#### `CriticalValue(const PolygonalCurve& P, const PolygonalCurve& Q)`

* **Input:** Two polygonal curves.
* **Output:** Initialized `CriticalValue` with precomputed data.
* **Complexity**
  * `computeTypeA() = O(1)`
  * `computeTypeB() ≈ O(p·q)`,&#x20;
  * `computeTypeC() ≈ O(p²·q + q²·p)`
  * merge/sort ≈ `O(N log N)`
* **Description**
  * Stores by-value copies of `P` and `Q`, calls `computeAndSortAllTypes()`.
* **Example**

```cpp
#include <CGAL/Exact_predicates_inexact_constructions_kernel.h>
#include "polygonal_curve.h"
#include "critical_value.h"
#include <vector>

using Kernel  = CGAL::Exact_predicates_inexact_constructions_kernel;
using Point_2 = Kernel::Point_2;

int main() {
  PolygonalCurve P({ {0,0}, {1,1}, {2,1} });
  PolygonalCurve Q({ {0,1}, {1,2} });
  CriticalValue cv(P, Q);
  return 0;
}
```

#### `~CriticalValue()`

* **Input:** None.
* **Output:** None.
* **Description**
  * Trivial destructor.

***

### Member Function

#### `void computeTypeA()`

* **Input:** None.
* **Output:** None.
* **Description**
  * Appends two values: `d(P[0],Q[0])` and `d(P[last],Q[last])`.
* **Example**

```cpp
CriticalValue cv(P, Q); // already computed
// If called again (not typically necessary), it appends again to typeAValues:
cv.computeTypeA();
std::cout << "|A| = " << cv.getTypeAValues().size() << "\n";
```

#### `void computeTypeB()`

* **Input:** None.
* **Output:** None.
* **Description**
  * For each `p_i ∈ P` and for each edge `(q_j,q_{j+1}) ∈ Q`, appends the distance from `p_i` to that segment; repeats symmetrically for each `q_i ∈ Q` against edges of `P`.
* **Example**

```cpp
CriticalValue cv(P, Q); // already computed
// Recomputing manually (for demonstration):
cv.computeTypeB();
std::cout << "|B| = " << cv.getTypeBValues().size() << "\n";
```

#### `void computeTypeC()`

* **Input:** None.
* **Output:** None.
* **Description**
  * For each pair `(u_i, u_j)` on one curve and each edge on the other, if that edge intersects the pair’s perpendicular bisector, appends distance to the intersection (equal for both `u_i` and `u_j`). Performs both directions (P-pairs vs Q-edges, and Q-pairs vs P-edges).
* **Example**

```cpp
CriticalValue cv(P, Q); // already computed
cv.computeTypeC();
std::cout << "|C| = " << cv.getTypeCValues().size() << "\n";
```

#### `void computeAndSortAllTypes()`

* **Input:** None.
* **Output:** None.
* **Description**
  * Calls `computeTypeA/B/C()`, concatenates into `critical_values`, sorts ascending, removes duplicates.
* **Example**

```cpp
CriticalValue cv(P, Q);
const auto& all = cv.getCriticalValues();
std::cout << "min critical = " << (all.empty() ? 0.0 : all.front()) << "\n";
```

#### `const std::vector<double>& getTypeAValues() const`

* **Input:** None.
* **Output:** Const reference to internal `typeAValues`.
* **Example**

```cpp
for (double v : cv.getTypeAValues()) std::cout << v << "\n";
```

#### `const std::vector<double>& getTypeBValues() const`

* **Input:** None.
* **Output:** Const reference to internal `typeBValues`.
* **Example**

```cpp
std::cout << "B count = " << cv.getTypeBValues().size() << "\n";
```

#### `const std::vector<double>& getTypeCValues() const`

* **Input:** None.
* **Output:** Const reference to internal `typeCValues`.
* **Example**

```cpp
if (!cv.getTypeCValues().empty())
  std::cout << "C max = " << cv.getTypeCValues().back() << "\n";
```

#### `const std::vector<double>& getCriticalValues() const`

* **Input:** `scalingFactor` — a nonzero double.
* **Output:** Const reference to internal merged list.
* **Example**

```cpp
const auto& all = cv.getCriticalValues();
for (std::size_t i = 0; i < std::min<std::size_t>(all.size(), 10); ++i)
  std::cout << i << ": " << all[i] << "\n";
```

#### `double distance(const Point_2& p1, const Point_2& p2) const`

* **Input:** Two points.
* **Output:** Euclidean distance `sqrt(CGAL::squared_distance(p1,p2))`.
* **Description**
  * Uses CGAL for robustness.

#### `double closestPointOnEdge(const Point_2& p, const Point_2& start, const Point_2& end) const`

* **Input:** Query point and segment endpoints.
* **Output:** Distance from `p` to the **segment** `start–end`.
* **Description**
  * Projects `p` onto the supporting line; clamps parameter to `[0,1]` (nearest endpoint if outside). Handles degenerate edges (`start==end`).

`Point_2 findIntersectionWithPerpendicularBisector(const Point_2& p1, const Point_2& p2, const Point_2& start, const Point_2& end) const`

* **Input:** Point pair `(p1,p2)` and a segment `(start,end)`.
* **Output:** Intersection point with the pair’s perpendicular bisector **if it lies on the segment**; otherwise returns sentinel `(-1,-1)`.
* **Description**
  * Internally projects endpoints onto the vector `p1→p2` and checks whether the parameter interval straddles `0.5`. Edge/degenerate cases are handled, including exact 0.5 hits.

***

### End-to-End Example

```cpp
#include <CGAL/Exact_predicates_inexact_constructions_kernel.h>
#include "polygonal_curve.h"
#include "critical_value.h"
#include <vector>
#include <iostream>
#include <algorithm>

using Kernel  = CGAL::Exact_predicates_inexact_constructions_kernel;
using Point_2 = Kernel::Point_2;

int main() {
  PolygonalCurve P({ {0,0}, {1,1}, {2,1} });
  PolygonalCurve Q({ {0,1}, {1,2} });

  CriticalValue cv(P, Q);

  std::cout << "|A|=" << cv.getTypeAValues().size()
            << " |B|=" << cv.getTypeBValues().size()
            << " |C|=" << cv.getTypeCValues().size() << "\n";

  const auto& all = cv.getCriticalValues();
  std::cout << "Total critical values: " << all.size() << "\n";
  if (!all.empty()) {
    std::cout << "Min: " << all.front() << ", Max: " << all.back() << "\n";
  }

  return 0;
}
```
