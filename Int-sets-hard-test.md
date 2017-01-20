## Hard test (int) sets (top 10)

* test combo operations with (int)

| Set type                     |  1M   |   25M   |
| ---------------------------- |------:| -------:|
| Oracle_LinkedHashSet         | 364.6 | 5,804.5 |
| Fastutil_IntOpenHashBigSet   | 673.5 | 4,431.9 |
| HPPC_IntHashSet              | 579.2 | 3,868.5 |
| Oracle_HashSet               | 296.3 | 3,637.0 |
| Eclipse_IntHashSet           | 547.9 | 2,894.9 |
| Koloboke_MutableQHashIntSet  | 469.5 | 2,663.4 |
| Fastutil_IntOpenHashSet      | 428.1 | 2,648.1 |
| HPPC_IntScatterSet           | 420.0 | 2,591.7 |
| Koloboke_MutableLHashIntSet  | 412.3 | 2,215.1 |
| Trove_TIntHashSet            | 150.1 |   693.5 |

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.hard.combo.int.png)

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.hard.combo.1M.int.png)

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.hard.combo.25M.int.png)

* test memory utilization in bytes for sets (int)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| Set type                      |     1M     |      5M     |
| ----------------------------- |-----------:| -----------:|
| Oracle_LinkedHashSet          | 64,388,712 | 313,554,536 |
| Oracle_HashSet                | 56,388,704 | 273,554,528 |
| Oracle_TreeSet                | 56,000,080 | 280,000,080 |
| Fastutil_IntRBTreeSet         | 32,000,400 | 160,000,400 |
| Fastutil_IntAVLTreeSet        | 32,000,104 | 160,000,104 |
| Fastutil_IntLinkedOpenHashSet | 25,165,928 | 100,663,400 |
| Trove_TIntHashSet             | 16,462,544 |  65,849,984 |
| Koloboke_MutableLHashIntSet   |  8,388,848 |  33,554,672 |
| Koloboke_UpdatableLHashIntSet |  8,388,848 |  33,554,672 |
| HPPC_IntHashSet               |  8,388,720 |  33,554,544 |
| Fastutil_IntOpenHashBigSet    |  8,388,712 |  33,554,536 |
| HPPC_IntScatterSet            |  8,388,696 |  33,554,520 |
| Fastutil_IntOpenHashSet       |  8,388,672 |  33,554,496 |
| Eclipse_IntHashSet            |  8,388,664 |  67,108,920 |
| Koloboke_MutableQHashIntSet   |  7,343,952 |  59,620,752 |
| Koloboke_UpdatableQHashIntSet |  7,343,936 |  59,620,736 |
| Oracle_array                  |  4,000,016 |  20,000,016 |

if take memory size of Oracle_array by 100% we can make related size values in %

| Set type                      |   1M    |    5M   |
| ----------------------------- |--------:| -------:|
| Oracle_LinkedHashSet          | 1609.7% | 1567.8% |
| Oracle_HashSet                | 1409.7% | 1367.8% |
| Oracle_TreeSet                | 1400.0% | 1400.0% |
| Fastutil_IntRBTreeSet         |  800.0% |  800.0% |
| Fastutil_IntAVLTreeSet        |  800.0% |  800.0% |
| Fastutil_IntLinkedOpenHashSet |  629.1% |  503.3% |
| Trove_TIntHashSet             |  411.6% |  329.2% |
| Koloboke_MutableLHashIntSet   |  209.7% |  167.8% |
| Koloboke_UpdatableLHashIntSet |  209.7% |  167.8% |
| HPPC_IntHashSet               |  209.7% |  167.8% |
| Fastutil_IntOpenHashBigSet    |  209.7% |  167.8% |
| HPPC_IntScatterSet            |  209.7% |  167.8% |
| Fastutil_IntOpenHashSet       |  209.7% |  167.8% |
| Eclipse_IntHashSet            |  209.7% |  335.5% |
| Koloboke_MutableQHashIntSet   |  183.6% |  298.1% |
| Koloboke_UpdatableQHashIntSet |  183.6% |  298.1% |
| Oracle_array                  |  100.0% |  100.0% |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.hard.memory.int.png)

* test count of objects allocation in sets (int)

| Set type                      |    1M     |     5M     |
| ----------------------------- |----------:| ----------:|
| Oracle_LinkedHashSet          | 2,000,004 | 10,000,004 |
| Oracle_HashSet                | 2,000,004 | 10,000,004 |
| Oracle_TreeSet                | 2,000,003 | 10,000,003 |
| Fastutil_IntRBTreeSet         | 1,000,003 |  5,000,003 |
| Fastutil_IntAVLTreeSet        | 1,000,002 |  5,000,002 |
| Fastutil_IntLinkedOpenHashSet |         3 |          3 |
| Trove_TIntHashSet             |         3 |          3 |
| Koloboke_MutableLHashIntSet   |         8 |          8 |
| Koloboke_UpdatableLHashIntSe  |         8 |          8 |
| HPPC_IntHashSet               |         4 |          4 |
| Fastutil_IntOpenHashBigSet    |         3 |          3 |
| HPPC_IntScatterSet            |         3 |          3 |
| Fastutil_IntOpenHashSet       |         2 |          2 |
| Eclipse_IntHashSet            |         2 |          2 |
| Koloboke_MutableQHashIntSet   |         8 |          8 |
| Koloboke_UpdatableQHashIntSe  |         8 |          8 |
| Oracle_array                  |         1 |          1 |
