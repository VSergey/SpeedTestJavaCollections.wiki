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