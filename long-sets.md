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

| Set type                       |   50k   |   100k  |   500k   |   1000k  |
| ------------------------------ |--------:| -------:|---------:|---------:|
| Fastutil_LongRBTreeSet         | 1,542.9 | 5,151.5 | 16,414.6 | 31,883.9 |
| Oracle_TreeSet                 | 1,243.0 | 2,668.0 | 15,159.6 | 30,946.2 |
| Eclipse_LongHashSet            |   183.1 |   388.5 |  3,252.7 |  9,820.1 |
| Oracle_HashSet                 |   143.3 |   325.9 |  3,829.4 |  8,527.0 |
| Fastutil_LongOpenHashBigSet    |   143.8 |   323.0 |  2,651.5 |  7,762.1 |
| Koloboke_MutableLongSetQ       |   170.5 |   369.2 |  2,819.9 |  7,657.7 |
| Koloboke_UpdatableLongSetL     |   182.1 |   388.7 |  2,647.1 |  7,425.5 |
| Oracle_LinkedHashSet           |   147.4 |   393.8 |  3,710.3 |  7,184.0 |
| HPPC_LongHashSet               |   131.2 |   279.9 |  2,046.5 |  6,673.0 |
| Fastutil_LongOpenHashSet       |   101.2 |   220.2 |  1,858.1 |  6,027.8 |
| HPPC_LongScatterSet            |   111.3 |   243.1 |  2,131.9 |  5,900.1 |
| Koloboke_UpdatableLongSetQ     |    94.9 |   208.6 |  1,751.8 |  5,769.8 |
| Koloboke_MutableLongSetL       |    91.0 |   218.2 |  1,872.6 |  5,450.7 |
| Trove_TLongHashSet             |    65.2 |   142.8 |    693.3 |  1,380.2 |
| Fastutil_LongLinkedOpenHashSet |    25.9 |    47.4 |    237.4 |    490.6 |
| Fastutil_LongAVLTreeSet        |     5.1 |    10.7 |     51.9 |    103.8 |

![Test get](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.contains.long.png)

* test remove(long)

| Set type                       |   50k   |   100k  |   500k   |   1000k  |
| ------------------------------ |--------:| -------:|---------:|---------:|
| Fastutil_LongRBTreeSet         | 2,278.1 | 6,603.5 | 35,115.4 | 66,147.1 |
| Oracle_TreeSet                 | 1,688.9 | 4,869.1 | 33,728.9 | 57,406.6 |
| Eclipse_LongHashSet            |   487.2 |   849.6 |  7,528.1 | 21,554.3 |
| Koloboke_MutableLongSetQ       |   448.2 |   956.2 |  5,673.5 | 16,925.0 |
| Fastutil_LongOpenHashBigSet    |   233.3 |   404.8 |  3,109.3 | 10,818.1 |
| HPPC_LongHashSet               |   169.6 |   412.5 |  2,932.7 |  9,108.0 |
| Koloboke_MutableLongSetL       |   161.0 |   365.2 |  2,514.4 |  8,640.7 |
| Fastutil_LongOpenHashSet       |   132.9 |   312.5 |  2,252.5 |  7,268.4 |
| HPPC_LongScatterSet            |   105.8 |   283.2 |  2,811.0 |  7,112.4 |
| Fastutil_LongLinkedOpenHashSet |    53.5 |    96.3 |    787.1 |  3,486.2 |
| Trove_TLongHashSet             |   142.8 |   287.4 |  1,344.2 |  2,653.8 |
| Oracle_LinkedHashSet           |    75.6 |   148.7 |    877.5 |  2,322.1 |
| Oracle_HashSet                 |    75.3 |   152.2 |    875.2 |  2,236.9 |
| Fastutil_LongAVLTreeSet        |    41.7 |    77.6 |    386.6 |    753.6 |

![Test remove](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.remove.long.png)

* test iterate(long)

| Set type                       |   50k   |   100k  |   500k   |   1000k  |
| ------------------------------ |--------:| -------:|---------:|---------:|
| Fastutil_LongLinkedOpenHashSet |   760.6 | 1,683.7 | 29,087.7 | 71,161.8 |
| Fastutil_LongAVLTreeSet        | 1,013.7 | 4,644.3 | 24,301.7 | 41,929.5 |
| Oracle_TreeSet                 | 1,241.6 | 4,676.0 | 22,500.7 | 41,288.0 |
| Fastutil_LongRBTreeSet         |   980.7 | 4,775.8 | 22,811.3 | 41,135.2 |
| Oracle_LinkedHashSet           | 1,017.5 | 2,800.7 | 13,195.2 | 25,058.8 |
| Oracle_HashSet                 |   660.5 | 2,256.1 | 11,357.6 | 22,476.9 |
| Fastutil_LongOpenHashBigSet    |   750.5 | 1,530.6 |  6,629.7 | 13,435.7 |
| Fastutil_LongOpenHashSet       |   537.4 | 1,091.1 |  4,760.9 |  9,457.5 |
| Eclipse_LongHashSet            |   418.6 |   850.0 |  4,489.2 |  8,318.7 |
| Koloboke_UpdatableLongSetQ     |   149.3 |   274.3 |  4,008.6 |  8,220.3 |
| HPPC_LongHashSet               |   144.6 |   245.5 |  3,975.4 |  8,193.5 |
| Koloboke_UpdatableLongSetL     |   235.3 |   179.3 |  4,040.5 |  8,016.2 |
| Koloboke_MutableLongSetL       |   152.4 |   252.8 |  4,108.7 |  7,973.2 |
| Koloboke_MutableLongSetQ       |   234.0 |   187.7 |  3,905.9 |  7,967.3 |
| HPPC_LongScatterSet            |   151.4 |   254.2 |  3,607.4 |  7,650.3 |
| Trove_TLongHashSet             |   136.6 |   178.5 |  1,234.4 |  3,082.9 |

![Test iterate](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.iterate.long.png)
