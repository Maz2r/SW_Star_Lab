---
description: Overview for the class "FreeSpace".
---

# Overview

### FreeSpace

`FreeSpace` models the free space diagram used in the computation of Fréchet Distance between two polygonal curves.\
It takes two polygonal curves and a distance threshold (`epsilon`) and computes intervals (`L` and `B`) where points of one curve are within `epsilon` distance of segments of the other.

This class provides the foundation for algorithms that decide whether two curves are within Fréchet distance `ε` and to construct feasible traversals.

#### Class Synopsis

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

### Dependencies

* **Internal**
  * `PolygonalCurve` (class for representing polylines)
* **STL**
  * `std::vector`, `std::pair`
  * `<cmath>`, `<utility>`
* **Types**
  * `PointPair` = `std::pair<Point_2, Point_2>`
  * `PointPairVector` = `std::vector<PointPair>`

***

### Design Notes

* **Curves stored by value**
  * Internally holds copies of `PolygonalCurve P` and `PolygonalCurve Q`.
* **Precomputation**
  * Constructor immediately calls `computeFreeSpace()` to initialize `L` and `B`.
* **Epsilon updates**
  * Changing `epsilon` with `setEpsilon()` triggers recomputation.
* **Results**
  * `L` corresponds to curve P edges checked against Q points.
  * `B` corresponds to curve Q edges checked against P points.

***

### Overall Structure

{% tabs %}
{% tab title="Member Variable" %}
<table><thead><tr><th width="106">Name</th><th width="153">Type</th><th>Description</th></tr></thead><tbody><tr><td><code>P</code></td><td><code>PolygonalCurve</code></td><td>First curve (rows of free space diagram).</td></tr><tr><td><code>Q</code></td><td><code>PolygonalCurve</code></td><td>Second curve (columns of free space diagram).</td></tr><tr><td><code>epsilon</code></td><td><code>double</code></td><td>Distance threshold for free space.</td></tr><tr><td><code>L</code></td><td><code>PointPairVector</code></td><td>Computed intervals along edges of P for each vertex of Q.</td></tr><tr><td><code>B</code></td><td><code>PointPairVector</code></td><td>Computed intervals along edges of Q for each vertex of P.</td></tr></tbody></table>
{% endtab %}

{% tab title="Constructor" %}
<table><thead><tr><th width="381">Name</th><th>Input</th><th>Complexity</th></tr></thead><tbody><tr><td><code>FreeSpace(const PolygonalCurve&#x26; P, const PolygonalCurve&#x26; Q, double epsilon)</code></td><td>Initializes members and computes free space (<code>L</code> and <code>B</code>)</td><td><span class="math">O(pq)</span> typically</td></tr><tr><td><code>~FreeSpace()</code></td><td>Destructor (trivial)</td><td><span class="math">O(1)</span></td></tr></tbody></table>
{% endtab %}

{% tab title="Member Function" %}
<table><thead><tr><th width="228">Name</th><th width="135">Input</th><th width="131">Output</th><th>Complexity</th></tr></thead><tbody><tr><td><code>const PolygonalCurve&#x26; getCurveP() const</code></td><td>—</td><td>reference</td><td><span class="math">O(1)</span></td></tr><tr><td><code>const PolygonalCurve&#x26; getCurveQ() const</code></td><td>—</td><td>reference</td><td><span class="math">O(1)</span></td></tr><tr><td><code>double getEpsilon() const</code></td><td>—</td><td>value</td><td><span class="math">O(1)</span></td></tr><tr><td><code>const PointPairVector&#x26; getL() const</code></td><td>—</td><td>ref to vector</td><td><span class="math">O(1)</span></td></tr><tr><td><code>const PointPairVector&#x26; getB() const</code></td><td>—</td><td>ref to vector</td><td><span class="math">O(1)</span></td></tr><tr><td><code>void setEpsilon(double newEpsilon)</code></td><td>epsilon</td><td>—</td><td><span class="math">O(pq)</span></td></tr><tr><td><code>void computeFreeSpace()</code></td><td>—</td><td>—</td><td><span class="math">O(pq)</span></td></tr><tr><td><code>checkPointsOnEdge(...)</code></td><td>edge endpoints, query point</td><td>result (status, floats)</td><td><span class="math">O(1)</span></td></tr></tbody></table>
{% endtab %}
{% endtabs %}

***

### Example Usage

```cpp
#include <CGAL/Exact_predicates_inexact_constructions_kernel.h>
#include "polygonal_curve.h"
#include "free_space.h"
#include <vector>
#include <iostream>

using Kernel  = CGAL::Exact_predicates_inexact_constructions_kernel;
using Point_2 = Kernel::Point_2;

int main() {
  // Define two polygonal curves
  PolygonalCurve P({ {0.0, 0.0}, {1.0, 1.0}, {2.0, 1.0} });
  PolygonalCurve Q({ {0.0, 1.0}, {1.0, 2.0} });

  // Build free space with epsilon = 1.0 (precomputes L and B)
  FreeSpace fs(P, Q, 1.0);

  std::cout << "Epsilon: " << fs.getEpsilon() << "\n";
  std::cout << "L size: " << fs.getL().size() << "\n";
  std::cout << "B size: " << fs.getB().size() << "\n";

  // Update epsilon and recompute
  fs.setEpsilon(2.0);
  std::cout << "Recomputed with epsilon=2.0, L size: " << fs.getL().size() << "\n";

  return 0;
}

```

