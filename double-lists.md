## Test (double) lists

* test combo operations with (double)

| List type                       |  50k  |  100k   |  500k   |    1M    |
| ------------------------------- |------:| -------:|--------:|---------:|
| Eclipse_DoubleArrayList         | 490.9 | 1,070.4 | 5,715.0 | 10,134.9 |
| Hppc_DoubleArrayList            | 501.9 | 1,026.0 | 5,384.3 |  9,907.4 |
| Oracle_ArrayList                | 435.6 |   868.3 | 4,379.0 |  9,430.0 |
| Oracle_LinkedList               | 379.7 |   755.1 | 4,106.3 |  9,190.0 |
| FastUtil_DoubleArrayList        | 444.7 |   898.2 | 4,272.2 |  9,020.0 |
| FastUtil_DoubleBigArrayBigList  | 450.1 |   949.8 | 4,460.4 |  8,952.8 |
| Trove_TDoubleLinkedList         | 198.7 |   398.6 | 2,017.9 |  4,248.7 |
| Trove_TDoubleArrayList          | 203.0 |   451.4 | 1,829.1 |  3,807.9 | 

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.combo.double.png)

* test add(double)

| List type                      |  50k  |  100k   |  500k   |    1M    |
| ------------------------------ |------:| -------:|--------:|---------:|
| Eclipse_DoubleArrayList        | 615.9 | 1,271.2 | 6,846.6 | 13,323.3 |
| Hppc_DoubleArrayList           | 645.6 | 1,353.9 | 6,936.6 | 12,619.2 |
| Oracle_ArrayList               | 568.4 | 1,020.2 | 5,555.5 | 11,897.6 |
| FastUtil_DoubleBigArrayBigList | 572.0 | 1,134.3 | 5,915.6 | 11,063.6 |
| FastUtil_DoubleArrayList       | 618.8 | 1,197.1 | 5,649.6 | 10,309.3 |
| Oracle_LinkedList              | 463.8 |   943.8 | 4,379.1 |  9,486.8 |
| Trove_TDoubleLinkedList        | 225.8 |   480.9 | 2,384.1 |  4,877.3 |
| Trove_TDoubleArrayList         | 276.1 |   566.1 | 2,312.1 |  4,435.8 |

![Test add](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.add.double.png)

* test get(double)

| List type                      |  50k  | 100k  |  500k   |    1M    |
| ------------------------------ |------:| -----:|--------:|---------:|
| Oracle_LinkedList              | 233.3 | 416.9 | 6,276.2 | 14,720.9 |
| Hppc_DoubleArrayList           | 255.1 | 510.8 | 2,126.7 |  4,822.2 |
| Oracle_ArrayList               |  66.0 | 130.7 | 1,364.7 |  2,966.9 |
| FastUtil_DoubleBigArrayBigList |  76.6 | 137.0 |   713.1 |  1,541.8 |
| FastUtil_DoubleArrayList       |  57.7 | 108.3 |   600.9 |  1,125.0 |
| Trove_DoubleArrayList          |  51.2 | 106.1 |   549.2 |  1,047.4 |
| Eclipse_DoubleArrayList        |  50.1 | 106.1 |   527.6 |    974.6 |


![Test get](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.get.double.png)

* test memory utilization in lists (double)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| List type                      |    50k    |    100k   |    500k    |     1M     |
| ------------------------------ |----------:| ---------:|-----------:|-----------:|
| Oracle_LinkedList              | 2,400,032 | 4,800,032 | 24,000,032 | 48,000,032 |
| Trove_TDoubleLinkedList        | 1,600,032 | 3,200,032 | 16,000,032 | 32,000,032 |
| Oracle_ArrayList               | 1,484,600 | 2,826,880 | 14,160,912 | 28,861,992 |
| Trove_TDoubleArrayList         |   655,408 | 1,310,768 |  5,242,928 | 10,485,808 |
| Hppc_DoubleArrayList           |   523,336 | 1,177,416 |  5,960,376 |  8,940,528 |
| FastUtil_DoubleBigArrayBigList |   524,352 | 1,048,640 |  4,194,368 |  8,388,672 |
| FastUtil_DoubleArrayList       |   524,328 | 1,048,616 |  4,194,344 |  8,388,648 |
| Eclipse_DoubleArrayist         |   470,736 | 1,059,120 |  5,361,680 |  8,042,504 |
| Oracle_array                   |   400,016 |   800,016 |  4,000,016 |  8,000,016 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.memory.double.png)

if take memory size of Oracle_array by 100% we can make related size values in %

| List type                      |  50k   |  100k  |  500k  |   1M   |
| ------------------------------ |-------:|-------:|-------:|-------:|
| Oracle_LinkedList              | 600.0% | 600.0% | 600.0% | 600.0% |
| Trove_TDoubleLinkedList        | 400.0% | 400.0% | 400.0% | 400.0% |
| Oracle_ArrayList               | 371.1% | 353.4% | 354.0% | 360.8% |
| Trove_TDoubleArrayList         | 163.8% | 163.8% | 131.1% | 131.1% |
| Hppc_DoubleArrayList           | 130.8% | 147.2% | 149.0% | 111.8% |
| FastUtil_DoubleBigArrayBigList | 131.1% | 131.1% | 104.9% | 104.9% |
| FastUtil_DoubleArrayList       | 131.1% | 131.1% | 104.9% | 104.9% |
| Eclipse_DoubleArrayList        | 117.7% | 132.4% | 134.0% | 100.5% |
| Oracle_array                   | 100.0% | 100.0% | 100.0% | 100.0% |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.memory.pst.double.png)

* test count of objects allocation in lists (double)

| List type                      |  50k   |  100k  |  500k   |   1M    |
| ------------------------------ |-------:| ------:|--------:|--------:|
| Oracle_LinkedList              | 100001 | 200001 | 1000001 | 2000001 |
| Oracle_ArrayList               |  50002 | 100002 |  500002 | 1000002 |
| Trove_TDoubleLinkedList        |  50001 | 100001 |  500001 | 1000001 |
| FastUtil_DoubleBigArrayBigList |      3 |      3 |       3 |       3 |
| Hppc_DoubleArrayList           |      3 |      3 |       3 |       3 |
| Eclipse_DoubleArrayList        |      2 |      2 |       2 |       2 |
| FastUtil_DoubleArrayList       |      2 |      2 |       2 |       2 |
| Trove_TDoubleArrayList         |      2 |      2 |       2 |       2 |
| Oracle_array                   |      1 |      1 |       1 |       1 |
