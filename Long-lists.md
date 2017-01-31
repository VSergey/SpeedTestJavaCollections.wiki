## Test (long) lists

* test combo operations with (long)

| List type                      |   50k    |   100k   |   500k    |   1M   |
| ----------------------------- |---------:| --------:|----------:|----------:|

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.combo.long.png)

* test add(long)

| List type                    |  50k  |  100k   |   500k  |    1M    |
| ---------------------------- |------:|--------:|--------:|---------:|
| Oracle_LinkedList            | 583.1 | 1,113.9 | 5,953.4 | 14,145.1 |
| Oracle_ArrayList             | 514.0 |   894.2 | 4,612.1 | 10,785.2 |
| Hppc_LongArrayList           | 336.6 |   774.3 | 3,760.1 |  6,434.3 |
| FastUtil_LongBigArrayBigList | 330.3 |   739.2 | 3,054.3 |  5,904.2 |
| Eclipse_LongArrayList        | 283.3 |   763.2 | 3,660.8 |  5,809.1 |
| Trove_TLongLinkedList        | 235.0 |   506.4 | 2,422.2 |  5,245.8 |
| Trove_TLongArrayList         | 262.8 |   497.4 | 2,183.0 |  4,914.7 |
| FastUtil_LongArrayList       | 217.4 |   443.9 | 2,033.8 |  4,223.9 |

![Test add](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.add.long.png)

* test get(long)

| List type                    |  50k  | 100k  |  500k   |    1M    |
| ---------------------------- |------:| -----:|--------:|---------:|
| Oracle_LinkedList            | 240.4 | 482.2 | 6,197.2 | 14,681.2 |
| Oracle_ArrayList             | 183.8 | 443.3 | 3,230.2 |  5,943.7 |
| Hppc_LongArrayList           | 236.3 | 458.3 | 2,153.4 |  4,679.4 |
| FastUtil_LongBigArrayBigList |  70.2 | 149.3 |   695.1 |  1,470.4 |
| Trove_TLongArrayList         |  18.7 |  46.6 |   206.1 |    505.1 |
| FastUtil_LongArrayList       |  20.9 |  36.2 |   215.9 |    502.6 |
| Eclipse_LongArrayList        |  19.2 |  37.1 |   216.3 |    455.4 |

![Test get](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.get.long.png)

* test memory utilization in lists (long)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| List type                    |    50k    |    100k   |    500k    |     1M     |
| ---------------------------- |----------:| ---------:|-----------:|-----------:|
| Oracle_LinkedList            | 2,400,032 | 4,800,032 | 24,000,032 | 48,000,032 |
| Trove_TLongLinkedList        | 1,600,032 | 3,200,032 | 16,000,032 | 32,000,032 |
| Oracle_ArrayList             | 1,484,600 | 2,826,880 | 14,160,912 | 28,861,992 |
| Trove_TLongArrayList         |   655,408 | 1,310,768 |  5,242,928 | 10,485,808 |
| Hppc_LongArrayList           |   523,336 | 1,177,416 |  5,960,376 |  8,940,528 |
| FastUtil_LongBigArrayBigList |   524,352 | 1,048,640 |  4,194,368 |  8,388,672 |
| FastUtil_LongArrayList       |   524,328 | 1,048,616 |  4,194,344 |  8,388,648 |
| Eclipse_LongArrayList        |   470,736 | 1,059,120 |  5,361,680 |  8,042,504 |
| Oracle_array                 |   400,016 |   800,016 |  4,000,016 |  8,000,016 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.memory.long.png)

if take memory size of Oracle_array by 100% we can make related size values in %

| List type                    |  50k   |  100k  |  500k  |   1M   |
| ---------------------------- |-------:| ------:|-------:|-------:|
| Oracle_LinkedList            | 600.0% | 600.0% | 600.0% | 600.0% |
| Trove_TLongLinkedList        | 400.0% | 400.0% | 400.0% | 400.0% |
| Oracle_ArrayList             | 371.1% | 353.4% | 354.0% | 360.8% |
| Trove_TLongArrayList         | 163.8% | 163.8% | 131.1% | 131.1% |
| Hppc_LongArrayList           | 130.8% | 147.2% | 149.0% | 111.8% |
| FastUtil_LongBigArrayBigList | 131.1% | 131.1% | 104.9% | 104.9% |
| FastUtil_LongArrayList       | 131.1% | 131.1% | 104.9% | 104.9% |
| Eclipse_LongArrayList        | 117.7% | 132.4% | 134.0% | 100.5% |
| Oracle_array                 | 100.0% | 100.0% | 100.0% | 100.0% |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.memory.pst.long.png)

* test count of objects allocation in lists (long)

| List type                    |  50k   |  100k  |  500k   |   1M    |
| ---------------------------- |-------:| ------:|--------:|--------:|
| Oracle_LinkedList            | 100001 | 200001 | 1000001 | 2000001 |
| Oracle_ArrayList             |  50002 | 100002 |  500002 | 1000002 |
| Trove_TLongLinkedList        |  50001 | 100001 |  500001 | 1000001 |
| FastUtil_LongBigArrayBigList |      3 |      3 |       3 |       3 |
| Hppc_LongArrayList           |      3 |      3 |       3 |       3 |
| Eclipse_LongArrayList        |      2 |      2 |       2 |       2 |
| FastUtil_LongArrayList       |      2 |      2 |       2 |       2 |
| Trove_TLongArrayList         |      2 |      2 |       2 |       2 |
| Oracle_array                 |      1 |      1 |       1 |       1 |
