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

| Map type                      | 50k   | 100k  |  500k   |  1000k  |
| ----------------------------- |------:| -----:|--------:|--------:|
| Hppc_IntIntHashMap            | 160.1 | 318.3 | 3,014.3 | 9,101.1 |
| Oracle_LinkedMap              | 152.7 | 354.9 | 3,975.8 | 8,134.7 |
| Oracle_HashMap                | 150.0 | 325.1 | 3,797.5 | 7,968.3 |
| Hppc_IntIntScatterMap         | 117.2 | 245.7 | 2,123.0 | 6,424.3 |
| FastUtil_IntLinkedOpenHashMap | 98.1  | 217.3 | 2,045.3 | 6,398.4 |
| FastUtil_IntOpenHashMap       | 100.2 | 215.9 | 1,974.1 | 6,358.2 |
| Koloboke_HashIntIntMap        | 77.2  | 168.2 | 1,268.0 | 4,374.3 |
| Trove_TIntIntHashMap          | 66.5  | 135.9 | 667.9   | 1,341.3 |
| Eclipse_IntIntHashMap         | 41.2  | 80.7  | 411.7   | 872.3   |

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