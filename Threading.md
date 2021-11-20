## Thread pool

TODO

## Parallelization

Actions can be performed by multiple threads, either individually or over separate ranges of any collection:

```cpp
#include <RaZ/Utils/Threading.hpp>

// Executing an action on 4 different threads. Be careful about data concurrency!
Raz::Threading::parallelize([] () { ... }, 4);

std::array<int, 5> values = { 1, 2, 3, 4, 5 };

// Incrementing all elements in the array on multiple threads
// No overlap between values is created, making this function thread safe for the given collection
// This of course works even when giving a number of threads not divisible by the collection's size
Raz::Threading::parallelize(values, [&values] (const Raz::Threading::IndexRange& range) {
    for (std::size_t i = range.beginIndex; i < range.endIndex; ++i)
        ++values[i];
}, 4);

// Like the above, but with iterators
Raz::Threading::parallelize(values, [] (const Raz::Threading::IterRange<std::array<int, 5>>& range) {
    for (int& val : range)
        ++val;
});
```