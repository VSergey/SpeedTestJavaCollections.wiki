## Test (long) sets

* test add(long)

| Set type                        |   50k   |   100k   |   500k    |   1000k   |
| ------------------------------- |--------:| --------:|----------:|----------:|
| Fastutil_LongLinkedOpenHashSet  | 4,163.2 | 10,296.9 | 125,551.7 | 334,442.4 |
| Oracle_TreeSet                  | 9,139.8 | 22,878.1 | 143,556.4 | 302,696.8 |
| Fastutil_LongRBTreeSet          | 9,088.3 | 21,550.6 | 138,111.9 | 297,920.4 |
| Fastutil_LongAVLTreeSet         | 6,453.3 | 19,388.9 | 105,400.9 | 184,907.9 |
| Fastutil_LongOpenHashBigSet     | 3,524.0 |  6,963.7 |  36,252.8 |  84,317.7 |
| Koloboke_MutableLongSetQ        | 3,043.8 |  6,708.9 |  33,115.1 |  81,756.5 |
| Koloboke_UpdatableLongSetL      | 2,594.9 |  5,691.5 |  30,236.7 |  75,443.8 |
| HPPC_LongHashSet                | 2,877.7 |  6,116.9 |  31,092.3 |  70,509.4 |
| Eclipse_LongHashSet             | 2,249.2 |  4,773.3 |  27,578.1 |  65,383.3 |
| Fastutil_LongOpenHashSet        | 2,251.0 |  4,897.2 |  26,486.0 |  64,873.3 |
| HPPC_LongScatterSet             | 2,248.9 |  4,963.4 |  27,132.4 |  62,873.8 |
| Koloboke_UpdatableLongSetQ      | 2,060.2 |  4,144.6 |  23,443.6 |  53,307.5 |
| Koloboke_MutableLongSetL        | 1,984.9 |  4,108.7 |  21,499.9 |  49,989.2 |
| Oracle_LinkedHashSet            | 1,585.0 |  2,980.1 |  20,017.3 |  40,581.2 |
| Oracle_HashSet                  | 1,517.0 |  3,067.2 |  15,844.0 |  32,300.0 |
| Trove_TLongHashSet              |   884.3 |  1,810.2 |  11,138.7 |  21,581.0 |

![Test add](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.add.long.png)

* test contains(long)

| Set type                      |   50k   |   100k  |   500k    |  1000k  |
| ----------------------------- |--------:| -------:|----------:|--------:|



![Test get](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.contains.long.png)

* test remove(long)

| Set type                      |   50k   |   100k  |   500k   |   1000k  |
| ----------------------------- |--------:| -------:|---------:|---------:|



![Test remove](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.remove.long.png)
