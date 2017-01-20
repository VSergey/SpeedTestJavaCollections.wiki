## Hard test (long) sets (top 10)

* test combo operations with (long)

| Set type                     |  1M   |   25M   |
| ---------------------------- |------:| -------:|
| Oracle_LinkedHashSet         |  63.1 | 6,840.5 |
| Oracle_HashSet               |  52.1 | 5,721.3 |
| Fastutil_LongOpenHashBigSet  | 124.7 | 5,270.4 |
| Koloboke_MutableLongSetQ     | 106.6 | 4,437.5 |
| HPPC_LongHashSet             | 103.8 | 4,357.4 |
| Eclipse_LongHashSet          |  97.3 | 3,618.9 |
| Fastutil_LongOpenHashSet     |  83.1 | 3,559.1 |
| HPPC_LongScatterSet          |  88.4 | 3,460.3 |
| Koloboke_MutableLongSetL     |  80.4 | 3,159.4 |
| Trove_TLongHashSet           |  37.1 |   889.3 |

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.hard.combo.long.png)

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.hard.combo.1M.long.png)

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.hard.combo.25M.long.png)

* test memory utilization in bytes for sets (long)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| Set type                      |     1M     |     5M      |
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

| Set type                       |  1M    |   5M   |
| ------------------------------ |-------:| ------:|
| Oracle_LinkedHashSet           | 904.9% | 883.9% |
| Oracle_HashSet                 | 804.9% | 783.9% |
| Oracle_TreeSet                 | 800.0% | 800.0% |
| Fastutil_LongLinkedOpenHashSet | 419.4% | 335.5% |
| Fastutil_LongRBTreeSet         | 400.0% | 400.0% |
| Fastutil_LongAVLTreeSet        | 400.0% | 400.0% |
| Trove_TIntHashSet              | 241.0% | 236.3% |
| Koloboke_MutableLongSetL       | 209.7% | 167.8% |
| Koloboke_UpdatableLongSetL     | 209.7% | 167.8% |
| HPPC_LongHashSet               | 209.7% | 167.8% |
| Fastutil_LongOpenHashBigSet    | 209.7% | 167.8% |
| HPPC_LongScatterSet            | 209.7% | 167.8% |
| Fastutil_LongOpenHashSet       | 209.7% | 167.8% |
| Eclipse_LongHashSet            | 209.7% | 335.5% |
| Koloboke_MutableLongSetQ       | 199.9% | 199.7% |
| Koloboke_UpdatableLongSetQ     | 199.9% | 199.7% |
| Oracle_array                   | 100.0% | 100.0% |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.hard.memory.long.png)

* test count of objects allocation in sets (long)

| Set type                      |    1M     |    5M    |
| ----------------------------- |----------:| --------:|
| Oracle_LinkedHashSet	        | 2,000,004 | 10000004 |
| Oracle_HashSet		| 2,000,004 | 10000004 |
| Oracle_TreeSet		| 2,000,003 | 10000003 |
| Fastutil_LongLinkedOpenHashSet|         3 |        3 |
| Fastutil_LongRBTreeSet	| 1,000,003 |  5000003 |
| Fastutil_LongAVLTreeSet	| 1,000,002 |  5000002 |
| Trove_TIntHashSet		|         3 |        3 |
| Koloboke_MutableLongSetL	|         8 |        8 |
| Koloboke_UpdatableLongSetL	|         8 |        8 |
| HPPC_LongHashSet		|         4 |        4 |
| Fastutil_LongOpenHashBigSet	|         3 |        3 |
| HPPC_LongScatterSet		|         3 |        3 |
| Fastutil_LongOpenHashSet	|         2 |        2 |
| Eclipse_LongHashSet		|         2 |        2 |
| Koloboke_MutableLongSetQ	|         8 |        8 |
| Koloboke_UpdatableLongSetQ	|         8 |        8 |
| Oracle_array			|         1 |        1 |