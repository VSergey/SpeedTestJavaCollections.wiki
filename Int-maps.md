##Test (int,int) maps

* test combo(int,int)

| Map type                      |    50k   |   100k   |    500k   |    1M     |
| ----------------------------- |---------:| --------:|----------:|----------:|
| FastUtil_IntLinkedOpenHashMap |  5,339.5 | 13,648.7 | 182,866.1 | 497,278.7 |
| FastUtil_Int2IntRBTreeMap     | 13,690.5 | 30,702.5 | 196,783.7 | 441,800.1 |
| Oracle_TreeMap                | 11,325.6 | 25,328.2 | 176,097.7 | 403,237.6 |
| FastUtil_Int2IntAVLTreeMap    | 11,457.4 | 24,539.2 | 152,891.1 | 330,416.2 |
| Hppc_IntIntHashMap            |  3,759.8 |  8,278.3 |  45,996.8 | 117,463.0 |
| FastUtil_IntOpenHashMap       |  3,124.2 |  6,759.6 |  36,730.4 |  88,107.2 |
| Hppc_IntIntScatterMap         |  2,847.0 |  6,747.0 |  34,734.1 |  85,044.0 |
| Koloboke_MutableHashIntIntMap |  2,659.9 |  5,667.9 |  31,274.8 |  81,685.1 |
| Oracle_LinkedHashMap          |  2,745.8 |  5,399.3 |  33,948.3 |  67,184.0 |
| Oracle_HashMap                |  2,191.7 |  4,521.0 |  30,600.1 |  64,760.2 |
| Trove_TIntIntHashMap          |  1,905.0 |  3,765.5 |  22,961.3 |  47,349.1 |
| Eclipse_IntIntHashMap         |  1,099.7 |  2,221.7 |   9,636.7 |  19,508.1 |

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.combo.int.int.png)

* test put(int,int)

| Map type                      |    50k   |   100k   |    500k   |    1M     |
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

| Map type                      |   50k   |  100k   |   500k   |    1M    |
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

| Map type                      |   50k   |   100k  |   300k   |   500k   |   750k   |    1M    |
| ----------------------------- |--------:| -------:|---------:|---------:|---------:|---------:|
| FastUtil_Int2IntRBTreeMap     | 1,715.6 | 3,654.5 | 11,813.4 | 35,580.9 | 31,878.5 | 42,969.6 |
| Oracle_TreeMap                | 1,270.4 | 2,985.7 | 11,407.0 | 18,587.6 | 31,173.8 | 38,697.4 |
| FastUtil_Int2IntAVLTreeMap    | 1,250.4 | 2,680.5 |  8,746.5 | 33,496.5 | 23,157.7 | 31,009.7 |
| Eclipse_IntIntHashMap         |   588.9 | 1,322.6 |  3,793.4 |  9,419.8 | 17,801.4 | 30,277.2 |
| Koloboke_HashIntIntMap        |   153.1 |   304.8 |  1,373.9 |  2,140.1 |  4,832.5 |  7,774.4 |
| FastUtil_IntLinkedOpenHashMap |   160.6 |   257.3 |  1,136.6 |  1,545.2 |  4,398.8 |  7,638.1 |
| Hppc_IntIntHashMap            |   149.6 |   371.2 |  1,542.0 |  2,309.9 |  4,926.1 |  5,363.8 |
| Hppc_IntIntScatterMap         |   108.1 |   234.8 |  1,019.2 |  1,409.2 |  3,262.5 |  5,289.7 |
| FastUtil_IntOpenHashMap       |   125.7 |   261.0 |  1,134.9 |  1,448.2 |  3,537.0 |  4,090.1 |
| Trove_TIntIntHashMap          |   133.1 |   265.7 |    829.3 |  1,353.2 |  2,007.7 |  3,054.0 |
| Oracle_HashMap                |    67.4 |   125.1 |    380.3 |    618.8 |  1,008.2 |  1,348.4 |
| Oracle_LinkedMap              |    68.7 |   126.5 |    381.4 |    601.3 |  1,003.0 |  1,301.1 |

![Test remove](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.remove.int.png)

* test memory utilization in maps(int,int)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| Set type                          |    50k    |    100k   |    500k    |     1M     |
| --------------------------------- |----------:| ---------:|-----------:|-----------:|
| Oracle_LinkedHashMap              | 4,122,312 | 8,246,600 | 40,192,328 | 80,386,632 |
| Oracle_HashMap                    | 3,722,304 | 7,446,592 | 36,192,320 | 72,386,624 |
| Oracle_TreeMap                    | 3,598,000 | 7,198,000 | 35,998,000 | 71,998,000 |
| FastUtil_Int2IntLinkedOpenHashMap | 2,097,296 | 4,194,448 | 16,777,360 | 33,554,576 |
| FastUtil_Int2IntRBTreeMap         | 1,600,416 | 3,200,416 | 16,000,416 | 32,000,416 |
| FastUtil_Int2IntAVLTreeMap        | 1,600,128 | 3,200,128 | 16,000,128 | 32,000,128 |
| Trove_TIntIntHashMap              |  926,016  | 1,851,952 |  9,638,952 | 19,277,920 |
| Koloboke_HashIntIntMap            | 1,048,816 | 2,097,392 |  8,388,848 | 16,777,456 |
| HPPC_IntIntHashMap                | 1,048,720 | 2,097,296 |  8,388,752 | 16,777,360 |
| HPPC_IntIntScatterMap             | 1,048,696 | 2,097,272 |  8,388,728 | 16,777,336 |
| FastUtil_Int2IntOpenHashMap       | 1,048,688 | 2,097,264 |  8,388,720 | 16,777,328 |
| Eclipse_IntIntHashMap             | 1,048,648 | 2,097,224 |  8,388,680 | 16,777,288 |
| Oracle_array                      |   400,016 |   800,016 |  4,000,016 |  8,000,016 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.memory.int.int.png)

if take memory size of Oracle_array by 100% we can make related size values in %

| Set type                          |   50k   |   100k  |  500k   |   1M    |
| --------------------------------- |--------:| -------:|--------:|--------:|
| Oracle_LinkedHashMap              | 1030.5% | 1030.8% | 1004.8% | 1004.8% |
| Oracle_HashMap                    |  930.5% |  930.8% |  904.8% |  904.8% |
| Oracle_TreeMap                    |  899.5% |  899.7% |  899.9% |  900.0% |
| FastUtil_Int2IntLinkedOpenHashMap |  524.3% |  524.3% |  419.4% |  419.4% |
| FastUtil_Int2IntRBTreeMap         |  400.1% |  400.0% |  400.0% |  400.0% |
| FastUtil_Int2IntAVLTreeMap        |  400.0% |  400.0% |  400.0% |  400.0% |
| Trove_TIntIntHashMap              |  231.5% |  231.5% |  241.0% |  241.0% |
| Koloboke_HashIntIntMap            |  262.2% |  262.2% |  209.7% |  209.7% |
| HPPC_IntIntHashMap                |  262.2% |  262.2% |  209.7% |  209.7% |
| HPPC_IntIntScatterMap             |  262.2% |  262.2% |  209.7% |  209.7% |
| FastUtil_Int2IntOpenHashMap       |  262.2% |  262.2% |  209.7% |  209.7% |
| Eclipse_IntIntHashMap             |  262.2% |  262.1% |  209.7% |  209.7% |
| Oracle_array                      |  100.0% |  100.0% |  100.0% |  100.0% |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.memory.pst.int.int.png)

* test count of objects allocation in maps (int,int)

| Set type                          |   50k   |   100k  |   500k    |    1M     |
| --------------------------------- |--------:| -------:|----------:|----------:|
| Oracle_LinkedHashMap              | 149,874 | 299,874 | 1,499,874 | 2,999,874 |
| Oracle_HashMap                    | 149,874 | 299,874 | 1,499,874 | 2,999,874 |
| Oracle_TreeMap                    | 149,873 | 299,873 | 1,499,873 | 2,999,873 |
| FastUtil_Int2IntLinkedOpenHashMap |       4 |       4 |         4 |         4 |
| FastUtil_Int2IntRBTreeMap         |  50,003 | 100,003 |   500,003 | 1,000,003 |
| FastUtil_Int2IntAVLTreeMap        |  50,002 | 100,002 |   500,002 | 1,000,002 |
| Trove_TIntIntHashMap              |       4 |       4 |         4 |         4 |
| Koloboke_HashIntIntMap            |       8 |       8 |         8 |         8 |
| HPPC_IntIntHashMap                |       5 |       5 |         5 |         5 |
| HPPC_IntIntScatterMap             |       4 |       4 |         4 |         4 |
| FastUtil_Int2IntOpenHashMap       |       3 |       3 |         3 |         3 |
| Eclipse_IntIntHashMap             |       3 |       3 |         3 |         3 |
| Oracle_array                      |       1 |       1 |         1 |         1 |



