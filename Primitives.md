1. Test maps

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
![Test get](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.get.int.png)