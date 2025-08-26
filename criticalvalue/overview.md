---
description: Overview for the class "CriticalValue".
---

# Overview

### CriticalValue

`CriticalValue` precomputes candidate distance thresholds (“critical values”) between two polygonal curves `P` and `Q`.\
These values are useful for parametric search / decision procedures in Fréchet-distance style algorithms. The class computes three families:

* **Type A:** endpoint–endpoint distances
* **Type B:** point–segment distances
* **Type C:** radii from a point to the intersection of a segment with the **perpendicular bisector** of a point pair on the other curve

The union of all three sets, deduplicated and sorted, forms the final `critical_values` list.

#### Class Synopsis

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

### Dependencies

* **Internal**
  * `PolygonalCurve`
* **CGAL**
  * `Exact_predicates_inexact_constructions_kernel`, `squared_distance_2`
* **STL**
  * `<vector>`, `<algorithm>`, `<cmath>`

***

### Design Notes

* **By-value curves**
  * `P` and `Q` are stored by value; the constructor triggers a full precomputation.
* **Incremental sets**
  * Public methods `computeTypeA/B/C()` fill `typeAValues`, `typeBValues`, `typeCValues`.
* **Canonical set**
  * `computeAndSortAllTypes()` merges, sorts, and deduplicates into `critical_values`.
* **No exceptions**
  * Public methods don’t throw; degenerate edges are handled internally.

***

### Overall Structure

{% tabs %}
{% tab title="Member Variable" %}
<table><thead><tr><th width="152">Name</th><th width="198">Type</th><th>Description</th></tr></thead><tbody><tr><td><code>P</code></td><td><code>PolygonalCurve</code></td><td>First curve.</td></tr><tr><td><code>Q</code></td><td><code>PolygonalCurve</code></td><td>Second curve.</td></tr><tr><td><code>typeAValues</code></td><td><code>std::vector&#x3C;double></code></td><td>Endpoint–endpoint distances.</td></tr><tr><td><code>typeBValues</code></td><td><code>std::vector&#x3C;double></code></td><td>Point–segment distances.</td></tr><tr><td><code>typeCValues</code></td><td><code>std::vector&#x3C;double></code></td><td>Distances induced by perpendicular-bisector intersections.</td></tr><tr><td><code>critical_values</code></td><td><code>std::vector&#x3C;double></code></td><td>Merged, sorted, de-duplicated union of <span class="math">A \cup B \cup C</span>.</td></tr></tbody></table>
{% endtab %}

{% tab title="Constructor" %}
<table><thead><tr><th width="381">Name</th><th>Input</th><th>Complexity</th></tr></thead><tbody><tr><td><code>CriticalValue(const PolygonalCurve&#x26; P, const PolygonalCurve&#x26; Q)</code></td><td>two curves</td><td>See below</td></tr></tbody></table>

**Complexity (typical):**

* `computeTypeA` → O(1)
* `computeTypeB` → O(p·(q−1) + q·(p−1)) ≈ O(p·q)
* `computeTypeC` → O((p−1)·(p−i)·(q−1) + (q−1)·(q−i)·(p−1)) ≈ O(p²·q + q²·p)
* Merge/sort/dedupe → O(N log N), where `N = |A| + |B| + |C|`
{% endtab %}

{% tab title="Member Function" %}
<table><thead><tr><th width="278">Name</th><th width="86">Input</th><th width="99">Output</th><th>Complexity</th></tr></thead><tbody><tr><td><code>void computeTypeA()</code></td><td>—</td><td>—</td><td><span class="math">O(1)</span></td></tr><tr><td><code>void computeTypeB()</code></td><td>—</td><td>—</td><td><span class="math">O(pq)</span></td></tr><tr><td><code>void computeTypeC()</code></td><td>—</td><td>—</td><td><span class="math">O(p^2q + pq^2)</span></td></tr><tr><td><code>void computeAndSortAllTypes()</code></td><td>—</td><td>—</td><td><span class="math">O(p^2q + pq^2 + N \log N)</span></td></tr><tr><td><code>const std::vector&#x3C;double>&#x26; getTypeAValues() const</code></td><td>—</td><td>vector ref</td><td><span class="math">O(1)</span></td></tr><tr><td><code>const std::vector&#x3C;double>&#x26; getTypeBValues() const</code></td><td>—</td><td>vector ref</td><td><span class="math">O(1)</span></td></tr><tr><td><code>const std::vector&#x3C;double>&#x26; getTypeCValues() const</code></td><td>—</td><td>vector ref</td><td><span class="math">O(1)</span></td></tr><tr><td><code>const std::vector&#x3C;double>&#x26; getCriticalValues() const</code></td><td>—</td><td>vector ref</td><td><span class="math">O(1)</span></td></tr><tr><td><code>double distance(const Point_2&#x26;, const Point_2&#x26;) const</code></td><td>two points</td><td>double</td><td><span class="math">O(1)</span></td></tr><tr><td><code>double closestPointOnEdge(const Point_2&#x26;, const Point_2&#x26;, const Point_2&#x26;) const</code></td><td>point, edge</td><td>double</td><td><span class="math">O(1)</span></td></tr><tr><td><code>Point_2 findIntersectionWithPerpendicularBisector(...) const</code></td><td>two points, edge</td><td>Point_2</td><td><span class="math">O(1)</span></td></tr></tbody></table>
{% endtab %}
{% endtabs %}

***

### Example Usage

```cpp
#include <CGAL/Exact_predicates_inexact_constructions_kernel.h>
#include "polygonal_curve.h"
#include "critical_value.h"
#include <vector>
#include <iostream>

using Kernel  = CGAL::Exact_predicates_inexact_constructions_kernel;
using Point_2 = Kernel::Point_2;

int main() {
  // Curves
  PolygonalCurve P({ {0.0, 0.0}, {1.0, 1.0}, {2.0, 1.0} });
  PolygonalCurve Q({ {0.0, 1.0}, {1.0, 2.0} });

  // Precompute all critical values on construction
  CriticalValue cv(P, Q);

  // Inspect counts
  std::cout << "|A|=" << cv.getTypeAValues().size()
            << " |B|=" << cv.getTypeBValues().size()
            << " |C|=" << cv.getTypeCValues().size()
            << " |All|=" << cv.getCriticalValues().size() << "\n";

  // Print the smallest few critical values
  const auto& all = cv.getCriticalValues();
  for (std::size_t i = 0; i < std::min<std::size_t>(all.size(), 5); ++i) {
    std::cout << "critical[" << i << "] = " << all[i] << "\n";
  }

  return 0;
}

```

