## Test (int) lists

* test combo operations with (int)

| List type                    |  50k  | 100k  |  500k   |   1M     |
| ---------------------------- |------:| -----:|--------:|---------:|
| Oracle_LinkedList            | 492.1 | 947.9 | 5,859.5 | 11,891.5 |
| Hppc_IntArrayList            | 399.6 | 826.3 | 4,248.7 |  8,134.4 |
| Oracle_ArrayList             | 398.8 | 610.9 | 3,447.4 |  7,769.6 |
| FastUtil_IntBigArrayBigList  | 255.5 | 521.0 | 2,575.9 |  5,124.9 |
| Eclipse_IntArrayList         | 174.3 | 330.3 | 2,085.6 |  3,666.4 |
| Trove_TIntArrayList          | 155.0 | 346.5 | 1,484.1 |  2,997.5 |
| FastUtil_IntArrayList        | 116.8 | 251.7 | 1,104.0 |  2,414.5 |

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

| List type                   | 50k   | 100k  |  500k   |    1M    |
| --------------------------- |------:| -----:|--------:|---------:|
| Oracle_LinkedList           | 236.9 | 491.1 | 5,285.7 | 13,743.2 |
| Hppc_IntArrayList           | 247.4 | 496.5 | 2,456.5 |  4,461.4 |
| Oracle_ArrayList            |  58.4 | 133.4 | 1,240.9 |  3,189.3 |
| FastUtil_IntBigArrayBigList |  89.6 | 149.7 |   776.2 |  1,713.9 |
| Trove_TIntArrayList         |  17.2 |  38.6 |   168.6 |    383.1 |
| Eclipse_IntArrayList        |  18.7 |  40.6 |   173.7 |    378.3 |
| FastUtil_IntArrayList       |  17.2 |  40.8 |   191.5 |    371.1 |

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
