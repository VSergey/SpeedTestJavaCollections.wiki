## Test (long) sets

* test combo operations with (long)

| Set type                        |    50k   |   100k   |   500k    |   1000k   |
| ------------------------------- |---------:| --------:|----------:|----------:|
| Fastutil_LongLinkedOpenHashSet  |  5,314.6 | 12,940.1 | 160,865.0 | 452,926.6 |
| Fastutil_LongRBTreeSet          | 12,033.3 | 28,195.8 | 176,162.3 | 393,484.6 |
| Fastutil_LongAVLTreeSet         |  9,022.2 | 19,599.1 | 126,697.9 | 282,035.6 |
| Fastutil_LongOpenHashBigSet     |  4,213.2 |  9,175.0 |  54,461.1 | 129,622.4 |
| Koloboke_MutableLongSetQ        |  3,920.4 |  8,112.4 |  45,242.1 | 108,330.4 |
| HPPC_LongHashSet                |  3,880.4 |  7,982.7 |  41,454.4 | 101,423.8 |
| Eclipse_LongHashSet             |  3,081.6 |  6,792.0 |  35,906.1 |  95,625.4 |
| HPPC_LongScatterSet             |  2,915.4 |  6,489.9 |  36,674.8 |  85,869.6 |
| Koloboke_MutableLongSetL        |  2,888.1 |  5,880.9 |  33,178.2 |  81,944.2 |
| Fastutil_LongOpenHashSet        |  2,969.5 |  6,232.8 |  34,730.6 |  80,875.0 |
| Oracle_LinkedHashSet            |  2,519.0 |  4,878.2 |  30,125.6 |  61,183.8 |
| Oracle_HashSet                  |  1,921.2 |  4,349.4 |  24,787.0 |  52,470.4 |
| Trove_TLongHashSet              |  1,588.4 |  3,095.3 |  18,291.3 |  39,251.5 |

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.combo.long.png)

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
| Fastutil_LongAVLTreeSet        | 1,586.7 | 5,534.3 | 28,982.4 | 58,368.5 |
| Fastutil_LongRBTreeSet         | 1,636.5 | 6,155.0 | 29,640.4 | 58,133.9 |
| Oracle_TreeSet                 | 1,195.1 | 2,794.5 | 15,421.4 | 32,351.9 |
| Oracle_HashSet                 |   146.5 |   332.1 |  3,792.6 |  8,398.0 |
| Eclipse_LongHashSet            |   174.9 |   363.7 |  2,717.6 |  8,007.1 |
| Koloboke_MutableLongSetQ       |   197.7 |   398.3 |  2,356.6 |  7,902.5 |
| Fastutil_LongOpenHashBigSet    |   134.8 |   320.4 |  2,385.4 |  7,598.5 |
| Koloboke_UpdatableLongSetL     |   204.0 |   406.7 |  2,418.0 |  7,005.9 |
| Oracle_LinkedHashSet           |   167.8 |   390.7 |  3,330.0 |  6,746.9 |
| HPPC_LongHashSet               |   130.3 |   272.3 |  2,072.2 |  6,740.6 |
| HPPC_LongScatterSet            |   109.5 |   239.9 |  2,143.8 |  6,041.2 |
| Fastutil_LongOpenHashSet       |   104.2 |   225.0 |  1,872.6 |  5,960.8 |
| Koloboke_MutableLongSetL       |    94.1 |   211.3 |  1,825.2 |  5,770.2 |
| Fastutil_LongLinkedOpenHashSet |    98.8 |   220.4 |  1,811.1 |  5,679.6 |
| Koloboke_UpdatableLongSetQ     |    92.0 |   211.0 |  1,810.6 |  5,519.0 |
| Trove_TLongHashSet             |    69.7 |   134.6 |    656.5 |  1,360.6 |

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


* test memory utilization in bytes for sets (long)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| Set type                       |    50k    |    100k   |    500k    |     1M     |
| ------------------------------ |----------:| ---------:|-----------:|-----------:|
| Oracle_LinkedHashSet           | 3,724,392 | 7,448,680 | 36,194,408 | 72,388,712 |
| Oracle_HashSet                 | 3,324,384 | 6,648,672 | 32,194,400 | 64,388,704 |
| Oracle_TreeSet                 | 3,200,080 | 6,400,080 | 32,000,080 | 64,000,080 |
| Fastutil_LongLinkedOpenHashSet | 2,097,256 | 4,194,408 | 16,777,320 | 33,554,536 |
| Fastutil_LongRBTreeSet         | 1,600,400 | 3,200,400 | 16,000,400 | 32,000,400 |
| Fastutil_LongAVLTreeSet        | 1,600,104 | 3,200,104 | 16,000,104 | 32,000,104 |
| Trove_TIntHashSet              |   925,992 | 1,851,928 |  9,638,928 | 19,277,896 |
| Koloboke_MutableLongSetL       | 1,048,816 | 2,097,392 |  8,388,848 | 16,777,456 |
| Koloboke_UpdatableLongSetL     | 1,048,816 | 2,097,392 |  8,388,848 | 16,777,456 |
| HPPC_LongHashSet               | 1,048,688 | 2,097,264 |  8,388,720 | 16,777,328 |
| Fastutil_LongOpenHashBigSet    | 1,048,680 | 2,097,256 |  8,388,712 | 16,777,320 |
| HPPC_LongScatterSet            | 1,048,664 | 2,097,240 |  8,388,696 | 16,777,304 |
| Fastutil_LongOpenHashSet       | 1,048,640 | 2,097,216 |  8,388,672 | 16,777,280 |
| Eclipse_LongHashSet            | 1,048,632 | 2,097,208 |  8,388,664 | 16,777,272 |
| Koloboke_MutableLongSetQ       |   798,848 | 1,598,528 |  7,996,192 | 15,990,880 |
| Koloboke_UpdatableLongSetQ     |   798,824 | 1,598,504 |  7,996,168 | 15,990,856 |
| Oracle_array                   |   400,016 |   800,016 |  4,000,016 |  8,000,016 |


![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.memory.long.png)

if take memory size of Oracle_array by 100% we can make related size values in %

| Set type                       |  50k   |  100k  |  500k  |  1M    |
| ------------------------------ |-------:| ------:|-------:|-------:|
| Oracle_LinkedHashSet           | 931.1% | 931.1% | 904.9% | 904.9% |
| Oracle_HashSet                 | 831.1% | 831.1% | 804.9% | 804.9% |
| Oracle_TreeSet                 | 800.0% | 800.0% | 800.0% | 800.0% |
| Fastutil_LongLinkedOpenHashSet | 524.3% | 524.3% | 419.4% | 419.4% |
| Fastutil_LongRBTreeSet         | 400.1% | 400.0% | 400.0% | 400.0% |
| Fastutil_LongAVLTreeSet        | 400.0% | 400.0% | 400.0% | 400.0% |
| Trove_TIntHashSet              | 231.5% | 231.5% | 241.0% | 241.0% |
| Koloboke_MutableLongSetL       | 262.2% | 262.2% | 209.7% | 209.7% |
| Koloboke_UpdatableLongSetL     | 262.2% | 262.2% | 209.7% | 209.7% |
| HPPC_LongHashSet               | 262.2% | 262.2% | 209.7% | 209.7% |
| Fastutil_LongOpenHashBigSet    | 262.2% | 262.2% | 209.7% | 209.7% |
| HPPC_LongScatterSet            | 262.2% | 262.1% | 209.7% | 209.7% |
| Fastutil_LongOpenHashSet       | 262.1% | 262.1% | 209.7% | 209.7% |
| Eclipse_LongHashSet            | 262.1% | 262.1% | 209.7% | 209.7% |
| Koloboke_MutableLongSetQ       | 199.7% | 199.8% | 199.9% | 199.9% |
| Koloboke_UpdatableLongSetQ     | 199.7% | 199.8% | 199.9% | 199.9% |
| Oracle_array                   | 100.0% | 100.0% | 100.0% | 100.0% |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.memory.pst.long.png)

* test count of objects allocation in sets (long)

| Set type                       |   50k   |   100k  |   500k    |    1M     |
| ------------------------------ |--------:| -------:|----------:|----------:|
| Oracle_LinkedHashSet           | 100,004 | 200,004 | 1,000,004 | 2,000,004 |
| Oracle_HashSet                 | 100,004 | 200,004 | 1,000,004 | 2,000,004 |
| Oracle_TreeSet                 | 100,003 | 200,003 | 1,000,003 | 2,000,003 |
| Fastutil_LongLinkedOpenHashSet |       3 |       3 |         3 |         3 |
| Fastutil_LongRBTreeSet         |  50,003 | 100,003 |   500,003 | 1,000,003 |
| Fastutil_LongAVLTreeSet        |  50,002 | 100,002 |   500,002 | 1,000,002 |
| Trove_TIntHashSet              |       3 |       3 |         3 |         3 |
| Koloboke_MutableLongSetL       |       8 |       8 |         8 |         8 |
| Koloboke_UpdatableLongSetL     |       8 |       8 |         8 |         8 |
| HPPC_LongHashSet               |       4 |       4 |         4 |         4 |
| Fastutil_LongOpenHashBigSet    |       3 |       3 |         3 |         3 |
| HPPC_LongScatterSet            |       3 |       3 |         3 |         3 |
| Fastutil_LongOpenHashSet       |       2 |       2 |         2 |         2 |
| Eclipse_LongHashSet            |       2 |       2 |         2 |         2 |
| Koloboke_MutableLongSetQ       |       8 |       8 |         8 |         8 |
| Koloboke_UpdatableLongSetQ     |       8 |       8 |         8 |         8 |
| Oracle_array                   |       1 |       1 |         1 |         1 |

