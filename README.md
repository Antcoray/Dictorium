# Dictorium

Dictorium is a C++20 library our team built to compare dictionary data structures. This is my fork of the [original team repository](https://github.com/boykopovar/Dictorium).

## My contributions

I implemented **five hash table variants** and analyzed how their collision strategies affect lookup, insertion and deletion. I wrote a chapter on hashing, five algorithm walkthroughs and five API references. The team merged all six of my pull requests.

### Algorithm analysis and documentation

In [**Hash tables**](docs/General/HashAlgorithms.md) ([PR #33](https://github.com/boykopovar/Dictorium/pull/33)), I wrote pseudocode and compared best-case, worst-case and amortized costs for **62 procedures** across the five implementations. I also worked through how the cost of resizing a table spreads across successive insertions.

**Why can an insertion miss 14 empty slots?** In a 16-slot table, starting at slot 1 and stepping by 8 gives `1 → 9 → 1 → 9 → …`. My [double hashing walkthrough](docs/Algorithms/DoubleHashAlgorithm.md) explains how choosing a step size coprime to the table capacity lets the search reach every slot.

**How did the implementations perform?** I analyzed the [team's benchmark results](docs/General/HashAlgorithms.md#18-тестирование-производительности) for one million entries. In that run, linear probing averaged 291 ns per lookup versus 492 ns for `std::unordered_map`. Building the table took longer with linear probing (1,519 ms versus 795 ms).

### Implementations and technical references

The documentation is in Russian. Each row links to my C++ implementation, algorithm walkthrough, method complexity table and merged pull request.

| C++ implementation | Algorithm walkthrough | API and complexity | Merged PR |
| --- | --- | --- | --- |
| [Separate chaining](src/ChainingHashDictionary/ChainingHashDictionary.tpp) | [Buckets and rehashing](docs/Algorithms/ChainingHashAlgorithm.md) | [Methods](docs/Entities/ChainingHashDictionary.md) | [#21](https://github.com/boykopovar/Dictorium/pull/21) |
| [Linear probing](src/LinearProbingDictionary/LinearProbingDictionary.tpp) | [Deletion and slot reuse](docs/Algorithms/LinearProbingAlgorithm.md) | [Methods](docs/Entities/LinearProbingDictionary.md) | [#22](https://github.com/boykopovar/Dictorium/pull/22) |
| [Quadratic probing](src/QuadraticProbingDictionary/QuadraticProbingDictionary.tpp) | [Probe sequences and table size](docs/Algorithms/QuadraticProbingAlgorithm.md) | [Methods](docs/Entities/QuadraticProbingDictionary.md) | [#25](https://github.com/boykopovar/Dictorium/pull/25) |
| [Double hashing](src/DoubleHashDictionary/DoubleHashDictionary.tpp) | [Step size and probe cycles](docs/Algorithms/DoubleHashAlgorithm.md) | [Methods](docs/Entities/DoubleHashDictionary.md) | [#26](https://github.com/boykopovar/Dictorium/pull/26) |
| [Robin Hood hashing](src/RobinHoodHashDictionary/RobinHoodHashDictionary.tpp) | [Probe distance and backward-shift deletion](docs/Algorithms/RobinHoodHashAlgorithm.md) | [Methods](docs/Entities/RobinHoodHashDictionary.md) | [#27](https://github.com/boykopovar/Dictorium/pull/27) |

---

## Project overview (in Russian)

Dictorium - это C++ библиотека, посвящённая реализации и исследованию **алгоритмов поиска элементов по ключу**.

## Реализованные структуры

### 1. Алгоритмы поиска по первичному ключу и индексные структуры в СУБД

- [AvlDictionary](include/Dictorium/Entities/AvlDictionary.h) (заголовочный файл)
- [RedBlackTreeDictionary](docs/Entities/RedBlackTreeDictionary.md)


### 2. Гарантированно константное время доступа

- [PerfectHashDictionary](docs/Entities/PerfectHashDictionary.md)
- [CuckooHashDictionary](docs/Entities/CuckooHashDictionary.md)

### 3. Хеш-таблицы.

- [ChainingHashDictionary](docs/Entities/ChainingHashDictionary.md)
- [LinearProbingDictionary](docs/Entities/LinearProbingDictionary.md)
- [QuadraticProbingDictionary](docs/Entities/QuadraticProbingDictionary.md)
- [DoubleHashDictionary](docs/Entities/DoubleHashDictionary.md)
- [RobinHoodHashDictionary](docs/Entities/RobinHoodHashDictionary.md)


### 4. Вероятностные структуры

- [SkipListDictionary](docs/Entities/SkipListDictionary.md)
- [TreapDictionary](docs/Entities/TreapDictionary.md)

Реализованные классы и интерфейсы находятся в пространстве имен `dtr`.

[Соглашения по написанию кода](docs/CONVENTIONS.md)

[Требования к реализации](docs/REQUIREMENTS.md)

[Реализованные структуры](docs/Entities)
