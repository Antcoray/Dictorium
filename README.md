# Dictorium

Dictorium is a C++20 library our team built to compare different ways of storing and looking up key-value pairs. This is my fork of the [original team repository](https://github.com/boykopovar/Dictorium).

## My contributions

I implemented five hash tables and wrote a [guide to hashing and collision resolution](docs/General/HashAlgorithms.md) ([PR #33](https://github.com/boykopovar/Dictorium/pull/33)). The team merged all six of my pull requests.

| Implementation | How it handles collisions | Merged PR |
| --- | --- | --- |
| Separate chaining | Stores entries that share a bucket in a linked list. | [#21](https://github.com/boykopovar/Dictorium/pull/21) |
| Linear probing | Checks consecutive slots. | [#22](https://github.com/boykopovar/Dictorium/pull/22) |
| Quadratic probing | Uses quadratic offsets to choose the next slot. | [#25](https://github.com/boykopovar/Dictorium/pull/25) |
| Double hashing | Uses a second hash function to set the step size. | [#26](https://github.com/boykopovar/Dictorium/pull/26) |
| Robin Hood hashing | Gives priority to the entry farther from its original slot. | [#27](https://github.com/boykopovar/Dictorium/pull/27) |

One design problem was how to delete a key without breaking lookups for other keys. In linear probing, I marked deleted slots with tombstones so searches could continue past them. In [Robin Hood hashing](src/RobinHoodHashDictionary/RobinHoodHashDictionary.tpp), I shifted entries back to close the gap.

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
