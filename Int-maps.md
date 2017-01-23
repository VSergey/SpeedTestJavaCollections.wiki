##Test (int,int) maps

* test put(int,int)

| Map type                | 50k   | 100k  | 500k   | 1000k  |
| ----------------------- |------:| -----:|-------:|-------:|
| Hppc_IntIntHashMap      | 2,815 | 6,024 | 32,542 | 79,617 |
| Hppc_IntIntScatterMap   | 2,053 | 4,643 | 23,161 | 55,737 |
| FastUtil_IntOpenHashMap | 2,142 | 4,885 | 23,944 | 53,580 |
| Koloboke_HashIntIntMap  | 1,936 | 4,161 | 20,720 | 49,864 |
| Oracle_LinkedMap        | 1,933 | 3,343 | 20,232 | 44,877 |
| Oracle_HashMap          | 1,595 | 2,989 | 15,673 | 35,966 |
| Trove_TIntIntHashMap    | 1,143 | 2,273 | 14,841 | 28,979 |
| Eclipse_IntIntHashMap   | 901   | 1,732 | 7,452  | 15,094 |

![Test put](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.put.int.int.png)

* test get(int)

| Map type                      |   50k   |  100k   |   500k   |   1000k  |
| ----------------------------- |--------:| -------:|---------:|---------:|
| Oracle_TreeMap                | 1,258.2 | 2,623.7 | 15,176.8 | 31,686.9 |
| FastUtil_Int2IntAVLTreeMap    | 1,028.1 | 2,094.3 | 11,716.4 | 24,186.5 |
| FastUtil_Int2IntRBTreeMap     | 1,035.3 | 2,128.2 | 12,046.8 | 23,978.2 |
| Hppc_IntIntHashMap            |   161.6 |   332.4 |  2,950.8 |  9,799.6 |
| Oracle_HashMap                |   152.8 |   334.3 |  4,246.0 |  8,302.6 |
| Oracle_LinkedMap              |   155.0 |   457.1 |  3,972.3 |  7,933.3 |
| Hppc_IntIntScatterMap         |   107.8 |   219.6 |  2,135.5 |  6,980.1 |
| FastUtil_IntOpenHashMap       |   106.0 |   220.9 |  2,154.9 |  6,793.1 |
| FastUtil_IntLinkedOpenHashMap |   104.8 |   217.6 |  2,037.2 |  6,616.2 |
| Koloboke_HashIntIntMap        |    78.7 |   177.0 |  1,375.3 |  4,901.5 |
| Trove_TIntIntHashMap          |    68.1 |   131.0 |    687.1 |  1,415.9 |
| Eclipse_IntIntHashMap         |    52.4 |   109.3 |    541.0 |  1,174.7 |

![Test get](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.get.int.png)

* test remove(int)

| Map type                      | 50k   |   100k  |  500k   |  1000k  |
| ----------------------------- |------:| -------:|--------:|--------:|
| Eclipse_IntIntHashMap         | 543.8 | 1,278.1 | 10,048.8| 32,001.9|
| Koloboke_HashIntIntMap        | 148.3 | 322.2   | 2,132.0 | 7,702.8 |
| Hppc_IntIntHashMap            | 162.3 | 376.2   | 2,260.6 | 5,589.4 |
| FastUtil_IntLinkedOpenHashMap | 173.1 | 324.7   | 1,640.3 | 4,573.6 |
| FastUtil_IntOpenHashMap       | 115.5 | 249.9   | 1,573.2 | 4,013.9 |
| Hppc_IntIntScatterMap         | 95.3  | 228.8   | 1,413.0 | 3,822.9 |
| Trove_TIntIntHashMap          | 130.3 | 267.0   | 1,340.7 | 2,767.7 |
| Oracle_LinkedMap              | 66.4  | 133.4   | 844.4   | 2,057.7 |

![Test get](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.remove.int.png)