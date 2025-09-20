## Global space computation

The point is simply compared to the AABB's limits, both in world space.

```cpp
bool AABB::contains(const Vec3f& point) const {
  const bool isInBoundsX = point.x() >= m_minPos.x() && point.x() <= m_maxPos.x();
  const bool isInBoundsY = point.y() >= m_minPos.y() && point.y() <= m_maxPos.y();
  const bool isInBoundsZ = point.z() >= m_minPos.z() && point.z() <= m_maxPos.z();

  return (isInBoundsX && isInBoundsY && isInBoundsZ);
}
```

## Local space computation

Here we move the point in the AABB's local space, then compare its absolute coordinates to the box's half-extents.

```cpp
bool AABB::contains(const Vec3f& point) const {
  const Vec3f localPoint  = point - computeCentroid();
  const Vec3f halfExtents = computeHalfExtents();

  return (std::abs(localPoint.x()) <= halfExtents.x()
       && std::abs(localPoint.y()) <= halfExtents.y()
       && std::abs(localPoint.z()) <= halfExtents.z());
}
```

Going further, it's also possible to precompute and store the centroid and half-extents inside the type to avoid calculating them every time (below shown as "Local precomputed").

## Benchmark

The below code has been run under Windows 11 24H2 (KB5065426, 26100.6584), with an Intel i5-12400F (2.50 GHz) and 2x16 GB DDR4 RAM (3200 MT/s).

### Code

```cpp
constexpr std::size_t N = 200'000'000;
std::vector<Raz::Vec3f> points;
points.reserve(N);
std::size_t total = 0;

std::mt19937 generator(0); // We want the result to be deterministic, so no actual random there
std::uniform_real_distribution<float> negDistrib(-2.f, -1.f);
std::uniform_real_distribution<float> posDistrib(1.f, 2.f);
std::uniform_real_distribution<float> pointDistrib(-4.f, 4.f);

const Raz::AABB aabb(Raz::Vec3f(negDistrib(generator), negDistrib(generator), negDistrib(generator)),
                     Raz::Vec3f(posDistrib(generator), posDistrib(generator), posDistrib(generator)));

for (std::size_t i = 0; i < N; ++i)
  points.emplace_back(pointDistrib(generator), pointDistrib(generator), pointDistrib(generator));

auto start = std::chrono::high_resolution_clock::now();
for (std::size_t i = 0; i < N; ++i)
  total += aabb.contains(points[i]);
auto end = std::chrono::high_resolution_clock::now();
std::cout << "Time: " << std::chrono::duration<float>(end - start).count() << '\n';

std::cout << total << '\n'; // To prevent the compiler from optimizing the computations
```

### Results

||Global|Local|Local precomputed|
|:-|:-|:-|:-|
|1|3.72677|2.44646|1.32236|
|2|3.66157|2.47155|1.28962|
|3|3.59181|2.48872|1.24238|
|4|3.36658|2.38646|1.3337|
|Average|3.584062|2.447988|1.296525|
|**Speedup**|-|**31.70%**|**63.83%**|