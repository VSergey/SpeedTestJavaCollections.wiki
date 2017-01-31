## Test (int) lists

* test combo operations with (int)

| List type                     |   50k    |   100k   |   500k    |    1M     |
| ----------------------------- |---------:| --------:|----------:|----------:|

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.combo.int.png)

* test add(int)

| List type                   |  50k  |  100k   |  500k   |    1M    |
| --------------------------- |------:| -------:|--------:|---------:|
| Oracle_LinkedList           | 515.6 | 1,131.7 | 5,753.6 | 11,154.3 |
| Oracle_ArrayList            | 477.7 |   862.0 | 4,231.1 |  9,660.0 |
| FastUtil_IntBigArrayBigList | 244.1 |   525.3 | 2,336.4 |  4,832.7 |
| Trove_TIntLinkedList        | 213.1 |   417.2 | 2,026.9 |  4,622.5 |
| Eclipse_IntArrayList        | 223.6 |   493.5 | 2,605.5 |  4,474.8 |
| Hppc_IntArrayList           | 238.5 |   514.3 | 2,678.1 |  4,228.9 |
| Trove_TIntArrayList         | 166.5 |   336.3 | 1,540.4 |  3,011.6 |
| FastUtil_IntArrayList       | 122.4 |   288.9 | 1,341.4 |  2,545.5 |

![Test add](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.add.int.png)


* test get(int)

| List type                   |     50k     |   100k  |   500k    |  1M   |
| --------------------------- |------------:| -----------:|--------------:|--------------:|
| Trove_TIntLinkedList        | 1,097,324.0 | 4,330,917.5 | 164,058,871.8 | 936,535,701.2 |
| Oracle_LinkedList           |       212.5 |       447.8 |       6,176.2 |      12,427.9 |
| Oracle_ArrayList            |       212.2 |       436.8 |       2,359.8 |       5,245.3 |
| Hppc_IntArrayList           |       244.5 |       523.4 |       2,126.8 |       4,434.1 |
| FastUtil_IntBigArrayBigList |        80.4 |       181.7 |         818.0 |       1,601.8 |
| Eclipse_IntArrayList        |        17.7 |        39.6 |         187.6 |         420.9 |
| FastUtil_IntArrayList       |        18.5 |        37.5 |         193.7 |         403.0 |
| Trove_TIntArrayList         |        18.0 |        34.2 |         179.7 |         351.3 |

![Test get](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.get.int.png)

* test memory utilization in lists (int)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| List type                   |    50k    |    100k   |    500k    |     1M     |
| --------------------------- |----------:| ---------:|-----------:|-----------:|
| Oracle_LinkedList           | 2,000,032 | 4,000,032 | 20,000,032 | 40,000,032 |
| Trove_TIntLinkedList        | 1,200,032 | 2,400,032 | 12,000,032 | 24,000,032 |
| Oracle_ArrayList            | 1,084,600 | 2,026,880 | 10,160,912 | 20,861,992 |
| Trove_TIntArrayList         |   327,720 |   655,400 |  2,621,480 |  5,242,920 |
| Hppc_IntArrayList           |   261,704 |   588,744 |  2,980,224 |  4,470,296 |
| FastUtil_IntBigArrayBigList |   262,208 |   524,352 |  2,097,216 |  4,194,368 |
| FastUtil_IntArrayList       |   262,184 |   524,328 |  2,097,192 |  4,194,344 |
| Eclipse_IntArrayList        |   235,392 |   529,584 |  2,680,864 |  4,021,272 |
| Oracle_array                |   200,016 |   400,016 |  2,000,016 |  4,000,016 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.memory.int.png)

if take memory size of Oracle_array by 100% we can make related size values in %

| List type                   |  50k   |   100k  |  500k   |   1M    |
| --------------------------- |-------:| -------:|--------:|--------:|
| Oracle_LinkedList           | 999.9% | 1000.0% | 1000.0% | 1000.0% |
| Trove_TIntLinkedList        | 600.0% |  600.0% |  600.0% |  600.0% |
| Oracle_ArrayList            | 542.3% |  506.7% |  508.0% |  521.5% |
| Trove_TIntArrayList         | 163.8% |  163.8% |  131.1% |  131.1% |
| Hppc_IntArrayList           | 130.8% |  147.2% |  149.0% |  111.8% |
| FastUtil_IntBigArrayBigList | 131.1% |  131.1% |  104.9% |  104.9% |
| FastUtil_IntArrayList       | 131.1% |  131.1% |  104.9% |  104.9% |
| Eclipse_IntArrayList        | 117.7% |  132.4% |  134.0% |  100.5% |
| Oracle_array                | 100.0% |  100.0% |  100.0% |  100.0% |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.memory.pst.int.png)

* test count of objects allocation in lists (int)

| List type                   |  50k   |  100k  |  500k   |   1M    |
| --------------------------- |-------:| ------:|--------:|--------:|
| Oracle_LinkedList           | 100001 | 200001 | 1000001 | 2000001 |
| Oracle_ArrayList            |  50002 | 100002 |  500002 | 1000002 |
| Trove_TIntLinkedList        |  50001 | 100001 |  500001 | 1000001 |
| FastUtil_IntBigArrayBigList |      3 |      3 |       3 |       3 |
| Hppc_IntArrayList           |      3 |      3 |       3 |       3 |
| Eclipse_IntArrayList        |      2 |      2 |       2 |       2 |
| FastUtil_IntArrayList       |      2 |      2 |       2 |       2 |
| Trove_TIntArrayList         |      2 |      2 |       2 |       2 |
| Oracle_array                |      1 |      1 |       1 |       1 |
