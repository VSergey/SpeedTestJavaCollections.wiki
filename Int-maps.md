##Test (int,int) maps

* test put(int,int)

| Map type                      |    50k   |   100k   |    500k   |   1000k   |
| ----------------------------- |---------:| --------:|----------:|----------:|
| FastUtil_IntLinkedOpenHashMap |  3,927.0 | 11,237.8 | 132,505.9 | 383,132.0 |
| FastUtil_Int2IntRBTreeMap     | 10,338.7 | 23,551.3 | 147,178.1 | 321,190.3 |
| Oracle_TreeMap                |  7,462.7 | 16,544.2 | 105,095.1 | 234,862.2 |
| FastUtil_Int2IntAVLTreeMap    |  8,122.7 | 17,050.0 | 107,330.9 | 228,258.4 |
| Hppc_IntIntHashMap            |  2,857.9 |  6,160.1 |  32,451.9 |  80,034.9 |
| Hppc_IntIntScatterMap         |  2,092.1 |  4,647.7 |  22,644.3 |  53,347.0 |
| FastUtil_IntOpenHashMap       |  2,076.0 |  4,634.0 |  22,931.4 |  52,054.6 |
| Koloboke_HashIntIntMap        |  1,997.2 |  4,194.0 |  21,046.3 |  50,732.1 |
| Oracle_LinkedHashMap          |  1,980.2 |  3,343.6 |  20,317.2 |  43,706.0 |
| Oracle_HashMap                |  1,591.7 |  3,373.6 |  15,153.1 |  35,009.7 |
| Trove_TIntIntHashMap          |  1,110.5 |  2,241.6 |  14,066.5 |  28,961.9 |
| Eclipse_IntIntHashMap         |    911.5 |  1,718.9 |   7,241.5 |  14,343.7 |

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