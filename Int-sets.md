## Test (int) sets

* test combo operations with (int)

| Set type                      |   50k    |   100k   |   500k    |   1000k   |
| ----------------------------- |---------:| --------:|----------:|----------:|
| Fastutil_IntRBTreeSet         | 12,420.9 | 27,239.6 | 175,728.8 | 402,510.8 |
| Fastutil_IntLinkedOpenHashSet |  4,582.8 | 10,876.1 | 130,430.6 | 382,064.6 |
| Oracle_TreeSet                |  8,546.3 | 20,570.7 | 149,657.0 | 345,217.4 |
| Fastutil_IntAVLTreeSet        | 11,377.6 | 24,824.4 | 137,910.6 | 305,183.0 |
| Fastutil_IntOpenHashBigSet    |  4,221.1 |  8,866.7 |  42,829.9 |  96,972.1 |
| HPPC_IntHashSet               |  3,137.2 |  6,637.5 |  33,069.6 |  78,625.5 |
| Eclipse_IntHashSet            |  2,897.8 |  5,862.3 |  29,828.7 |  68,598.7 |
| Oracle_LinkedHashSet          |  2,077.3 |  4,240.1 |  26,969.4 |  59,982.2 |
| HPPC_IntScatterSet            |  2,313.4 |  5,270.6 |  26,132.0 |  58,280.6 |
| Koloboke_MutableLHashIntSet   |  2,424.0 |  4,920.0 |  24,567.1 |  58,071.2 |
| Fastutil_IntOpenHashSet       |  2,415.1 |  5,469.7 |  26,774.4 |  57,064.4 |
| Koloboke_MutableQHashIntSet   |  2,945.9 |  4,571.2 |  31,286.0 |  52,655.3 |
| Oracle_HashSet                |  1,891.8 |  3,698.8 |  23,441.3 |  47,790.2 |
| Trove_TIntHashSet             |  1,419.4 |  2,748.7 |  16,619.9 |  33,147.4 |

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.combo.int.png)

* test add(int)

| Set type                      |   50k   |   100k   |   500k    |   1000k   |
| ----------------------------- |--------:| --------:|----------:|----------:|
| Fastutil_IntRBTreeSet         | 9,154.0 | 21,174.8 | 135,262.6 | 306,072.6 |
| Fastutil_IntLinkedOpenHashSet | 3,461.9 |  8,416.2 |  98,309.8 | 289,984.9 |
| Oracle_TreeSet                | 5,292.0 | 13,791.9 |  99,608.0 | 233,566.0 |
| Fastutil_IntAVLTreeSet        | 8,696.5 | 20,554.8 | 106,051.2 | 230,573.2 |
| Fastutil_IntOpenHashBigSet    | 3,084.1 |  6,558.7 |  31,959.9 |  66,265.4 |
| HPPC_IntHashSet               | 2,302.6 |  5,219.6 |  25,835.0 |  57,215.9 |
| Eclipse_IntHashSet            | 2,044.0 |  4,282.0 |  21,957.3 |  51,786.2 |
| Fastutil_IntOpenHashSet       | 1,752.4 |  4,211.8 |  19,651.0 |  41,919.9 |
| Koloboke_MutableQHashIntSet   | 2,512.5 |  4,127.2 |  22,655.6 |  41,788.8 |
| HPPC_IntScatterSet            | 1,720.5 |  3,999.4 |  19,026.7 |  40,132.4 |
| Koloboke_MutableLHashIntSet   | 1,759.6 |  3,774.9 |  17,405.8 |  40,011.3 |
| Oracle_LinkedHashSet          | 1,775.0 |  2,992.5 |  20,091.5 |  39,935.9 |
| Koloboke_UpdatableLHashIntSet | 1,820.5 |  3,801.7 |  17,282.9 |  39,183.5 |
| Koloboke_UpdatableQHashIntSet | 2,378.1 |  3,466.7 |  19,799.7 |  36,119.8 |
| Oracle_HashSet                | 1,384.5 |  2,781.2 |  14,933.4 |  28,502.5 |
| Trove_TIntHashSet             |   805.3 |  1,607.0 | 1 0,051.9 |  20,574.2 |

![Test add](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.add.int.png)


* test contains(int)

| Set type                      |   50k   |   100k  |   500k    |  1000k  |
| ----------------------------- |--------:| -------:|----------:|--------:|
| Fastutil_IntRBTreeSet         | 1,595.0 | 5,457.5 | 21,426.6 | 41,690.5 |
| Fastutil_IntAVLTreeSet        | 1,631.8 | 5,468.2 | 21,287.6 | 41,104.3 |
| Oracle_TreeSet                | 1,245.5 | 2,675.1 | 15,241.4 | 31,114.4 |
| Oracle_HashSet                |   166.7 |   323.4 |  4,990.1 | 10,067.8 |
| Oracle_LinkedHashSet          |   184.2 |   398.1 |  3,998.4 |  8,595.0 |
| Eclipse_IntHashSet            |   137.9 |   292.0 |  2,155.3 |  5,606.3 |
| Fastutil_IntOpenHashBigSet    |   119.5 |   291.6 |  1,849.2 |  5,013.6 |
| HPPC_IntHashSet               |   120.1 |   242.8 |  1,567.3 |  4,150.1 |
| HPPC_IntScatterSet            |    81.4 |   174.2 |  1,086.9 |  3,262.3 |
| Koloboke_MutableLHashIntSet   |    74.3 |   161.5 |  1,073.3 |  3,245.6 |
| Koloboke_UpdatableLHashIntSet |    72.2 |   158.1 |  1,037.7 |  3,234.7 |
| Fastutil_IntOpenHashSet       |    79.3 |   165.0 |  1,003.4 |  2,973.4 |
| Fastutil_IntLinkedOpenHashSet |    79.8 |   169.0 |    994.6 |  2,818.3 |
| Koloboke_UpdatableQHashIntSet |    59.1 |   110.6 |  2,411.3 |  2,626.8 |
| Koloboke_MutableQHashIntSet   |    61.8 |   121.0 |  2,599.7 |  2,410.8 |
| Trove_TIntHashSet             |    66.4 |   122.1 |    609.4 |  1,191.5 |

![Test contains](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.contains.int.png)

* test remove(int)

| Set type                      |   50k   |   100k  |   500k   |   1000k  |
| ----------------------------- |--------:| -------:|---------:|---------:|
| Fastutil_IntRBTreeSet         | 2,159.1 | 6,040.4 | 34,162.4 | 68,987.4 |
| Oracle_TreeSet                | 1,813.1 | 4,733.7 | 35,029.7 | 65,776.7 |
| Fastutil_IntAVLTreeSet        | 1,711.6 | 5,228.7 | 30,084.1 | 55,306.6 |
| Eclipse_IntHashSet            |   400.5 |   840.9 |  5,848.5 | 14,704.3 |
| Fastutil_IntOpenHashBigSet    |   167.0 |   469.4 |  2,925.0 |  7,565.7 |
| HPPC_IntHashSet               |   158.5 |   351.5 |  2,193.8 |  6,529.2 |
| Fastutil_IntLinkedOpenHashSet |   113.6 |   244.8 |  1,523.7 |  5,676.1 |
| Koloboke_MutableLHashIntSet   |   124.9 |   280.4 |  1,712.5 |  4,928.6 |
| HPPC_IntScatterSet            |   107.9 |   251.3 |  1,534.5 |  4,205.7 |
| Fastutil_IntOpenHashSet       |    98.0 |   246.8 |  1,519.8 |  4,118.6 |
| Koloboke_MutableQHashIntSet   |   129.3 |   233.6 |  4,109.5 |  3,749.6 |
| Trove_TIntHashSet             |   160.9 |   260.4 |  1,441.0 |  2,726.4 |
| Oracle_LinkedHashSet          |    76.6 |   139.5 |    980.1 |  2,375.9 |
| Oracle_HashSet                |    68.8 |   139.9 |    931.2 |  2,265.7 |

![Test remove](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.remove.int.png)

* test iterate(int)

| Set type                      |   50k   |   100k  |   500k   |   1000k  |
| ----------------------------- |--------:| -------:|---------:|---------:|
| Fastutil_IntLinkedOpenHashSet |   794.6 | 1,634.3 | 26,849.0 | 72,101.2 |
| Oracle_TreeSet                | 1,124.8 | 4,588.6 | 13,434.4 | 24,693.4 |
| Fastutil_IntAVLTreeSet        | 1,168.2 | 4,913.3 | 14,136.9 | 24,371.0 |
| Fastutil_IntRBTreeSet         |   962.9 | 4,818.0 | 14,039.9 | 23,763.1 |
| Oracle_LinkedHashSet          |   777.8 | 2,849.9 |  8,890.8 | 16,171.8 |
| Oracle_HashSet                |   545.1 | 2,004.3 |  7,791.8 | 14,179.9 |
| Fastutil_IntOpenHashBigSet    |   759.1 | 1,533.0 |  6,548.0 | 13,329.8 |
| Fastutil_IntOpenHashSet       |   521.9 | 1,095.3 |  4,913.3 |  9,413.3 |
| Eclipse_IntHashSet            |   418.4 |   849.8 |  4,216.9 |  8,339.5 |
| Koloboke_UpdatableLHashIntSet |   421.6 |   852.7 |  4,015.0 |  8,192.0 |
| HPPC_IntHashSet               |   413.6 |   834.0 |  3,983.1 |  8,033.3 |
| HPPC_IntScatterSet            |   423.1 |   856.1 |  4,052.9 |  8,007.5 |
| Koloboke_MutableLHashIntSet   |   410.0 |   853.3 |  4,077.3 |  7,912.4 |
| Trove_TIntHashSet             |   127.5 |   182.0 |  1,095.1 |  2,734.4 |
| Koloboke_MutableQHashIntSet   |   114.9 |   152.6 |  1,162.5 |  2,292.6 |
| Koloboke_UpdatableQHashIntSet |   111.7 |   156.5 |  1,166.6 |  2,100.3 |

![Test iterate](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.iterate.int.png)

* test memory utilization in sets (int)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| Set type                      |    50k    |    100k   |    500k    |     1M     |
| ----------------------------- |----------:| ---------:|-----------:|-----------:|
| Oracle_LinkedHashSet          | 3,324,392 | 6,648,680 | 32,194,408 | 64,388,712 |
| Oracle_HashSet                | 2,924,384 | 5,848,672 | 28,194,400 | 56,388,704 |
| Oracle_TreeSet                | 2,800,080 | 5,600,080 | 28,000,080 | 56,000,080 |
| Fastutil_IntRBTreeSet         | 1,600,400 | 3,200,400 | 16,000,400 | 32,000,400 |
| Fastutil_IntAVLTreeSet        | 1,600,104 | 3,200,104 | 16,000,104 | 32,000,104 |
| Fastutil_IntLinkedOpenHashSet | 1,572,968 | 3,145,832 | 12,583,016 | 25,165,928 |
| Trove_TIntHashSet             |   514,480 | 1,028,888 |  8,231,280 | 16,462,544 |
| Koloboke_MutableLHashIntSet   |   524,528 | 1,048,816 |  4,194,544 |  8,388,848 |
| Koloboke_UpdatableLHashIntSet |   524,528 | 1,048,816 |  4,194,544 |  8,388,848 |
| HPPC_IntHashSet               |   524,400 | 1,048,688 |  4,194,416 |  8,388,720 |
| Fastutil_IntOpenHashBigSet    |   524,392 | 1,048,680 |  4,194,408 |  8,388,712 |
| HPPC_IntScatterSet            |   524,376 | 1,048,664 |  4,194,392 |  8,388,696 |
| Fastutil_IntOpenHashSet       |   524,352 | 1,048,640 |  4,194,368 |  8,388,672 |
| Eclipse_IntHashSet            |   524,344 | 1,048,632 |  4,194,360 |  8,388,664 |
| Koloboke_MutableQHashIntSet   |   452,896 |   907,536 |  3,654,816 |  7,343,952 |
| Koloboke_UpdatableQHashIntSet |   452,880 |   907,520 |  3,654,800 |  7,343,936 |
| Oracle_array                  |   200,016 |   400,016 |  2,000,016 |  4,000,016 |

![Test iterate](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.memory.int.png)

if take memory size of Oracle_array by 100% we can make related size values in %

| Set type                      |   50k   |   100k  |  500k   |   1M    |
| ----------------------------- |--------:| -------:|--------:|--------:|
| Oracle_LinkedHashSet          | 1662.1% | 1662.1% | 1609.7% | 1609.7% |
| Oracle_HashSet                | 1462.1% | 1462.1% | 1409.7% | 1409.7% |
| Oracle_TreeSet                | 1399.9% | 1400.0% | 1400.0% | 1400.0% |
| Fastutil_IntRBTreeSet         |  800.1% |  800.1% |  800.0% |  800.0% |
| Fastutil_IntAVLTreeSet        |  800.0% |  800.0% |  800.0% |  800.0% |
| Fastutil_IntLinkedOpenHashSet |  786.4% |  786.4% |  629.1% |  629.1% |
| Trove_TIntHashSet             |  257.2% |  257.2% |  411.6% |  411.6% |
| Koloboke_MutableLHashIntSet   |  262.2% |  262.2% |  209.7% |  209.7% |
| Koloboke_UpdatableLHashIntSet |  262.2% |  262.2% |  209.7% |  209.7% |
| HPPC_IntHashSet               |  262.2% |  262.2% |  209.7% |  209.7% |
| Fastutil_IntOpenHashBigSet    |  262.2% |  262.2% |  209.7% |  209.7% |
| HPPC_IntScatterSet            |  262.2% |  262.2% |  209.7% |  209.7% |
| Fastutil_IntOpenHashSet       |  262.2% |  262.1% |  209.7% |  209.7% |
| Eclipse_IntHashSet            |  262.2% |  262.1% |  209.7% |  209.7% |
| Koloboke_MutableQHashIntSet   |  226.4% |  226.9% |  182.7% |  183.6% |
| Koloboke_UpdatableQHashIntSet |  226.4% |  226.9% |  182.7% |  183.6% |
| Oracle_array                  |  100.0% |  100.0% |  100.0% |  100.0% |

![Test iterate](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.memory.pst.int.png)

* test count of objects allocation in sets (int)

| Set type                      |  50k   |  100k  |  500k   |    1M     |
| ----------------------------- |-------:| ------:|--------:|----------:|
| Oracle_LinkedHashSet          | 100004 | 200004 | 1000004 | 2,000,004 |
| Oracle_HashSet                | 100004 | 200004 | 1000004 | 2,000,004 |
| Oracle_TreeSet                | 100003 | 200003 | 1000003 | 2,000,003 |
| Fastutil_IntRBTreeSet         |  50003 | 100003 |  500003 | 1,000,003 |
| Fastutil_IntAVLTreeSet        |  50002 | 100002 |  500002 | 1,000,002 |
| Fastutil_IntLinkedOpenHashSet |      3 |      3 |       3 |         3 |
| Trove_TIntHashSet             |      3 |      3 |       3 |         3 |
| Koloboke_MutableLHashIntSet   |      8 |      8 |       8 |         8 |
| Koloboke_UpdatableLHashIntSe  |      8 |      8 |       8 |         8 |
| HPPC_IntHashSet               |      4 |      4 |       4 |         4 |
| Fastutil_IntOpenHashBigSet    |      3 |      3 |       3 |         3 |
| HPPC_IntScatterSet            |      3 |      3 |       3 |         3 |
| Fastutil_IntOpenHashSet       |      2 |      2 |       2 |         2 |
| Eclipse_IntHashSet            |      2 |      2 |       2 |         2 |
| Koloboke_MutableQHashIntSet   |      8 |      8 |       8 |         8 |
| Koloboke_UpdatableQHashIntSe  |      8 |      8 |       8 |         8 |
| Oracle_array                  |      1 |      1 |       1 |         1 |
