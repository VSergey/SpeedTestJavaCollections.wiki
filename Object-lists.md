# Test (String) lists

* test add(String)

| List type                      |  50k  |  100k |   500k  |   1M    |
| ------------------------------ |:-----:|:-----:|:-------:|:-------:|
| FastUtil_ObjectBigArrayBigList | 394.6 | 542.3 | 3,492.8 | 7,534.7 |
| Oracle_ArrayList               | 275.5 | 542.7 | 2,681.9 | 6,205.2 |
| Hppc_ObjectArrayList           | 301.9 | 543.5 | 3,289.4 | 5,467.4 |
| Oracle_LinkedList              | 219.5 | 459.8 | 2,368.7 | 5,077.5 |
| FastUtil_ObjectArrayList       | 190.3 | 381.0 | 2,129.7 | 3,962.8 |

![Test add](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.add.object.png)

* test get String

| List type                      |  50k  |  100k |   500k  |   1M    |
| ------------------------------ |:-----:|:-----:|:-------:|:-------:|
| Hppc_ObjectArrayList           | 329.3 | 599.5 | 5,401.6 | 9,532.7 |
| Oracle_LinkedList              | 189.8 | 514.8 | 4,308.5 | 9,408.6 |
| FastUtil_ObjectBigArrayBigList | 156.8 | 449.0 | 3,970.2 | 7,530.8 |
| FastUtil_ObjectArrayList       | 108.4 | 219.8 | 3,147.9 | 5,887.2 |
| Oracle_ArrayList               | 120.4 | 219.2 | 3,435.2 | 5,684.2 |

![Test add](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.get.object.png)

* test memory utilization in list(String)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| List type                      |    50k    |    100k   |    500k    |     1M     |
| ------------------------------ |:---------:|:---------:|:----------:|:----------:|
| Oracle_LinkedList              | 3,920,032 | 7,920,032 | 39,920,032 | 79,920,032 |
| Oracle_ArrayList               | 3,004,600 | 5,946,880 | 30,080,912 | 60,781,992 |
| Hppc_ObjectArrayList           | 2,981,704 | 6,108,744 | 30,900,224 | 60,390,296 |
| FastUtil_ObjectBigArrayBigList | 2,982,216 | 6,044,360 | 30,017,224 | 60,114,376 |
| FastUtil_ObjectArrayList       | 2,982,184 | 6,044,328 | 30,017,192 | 60,114,344 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.memory.object.png)

* test count of objects allocation in list(string)

| List type                      |   50k   |   100k  |   500k    |    1M     |
| ------------------------------ |--------:| -------:|----------:|----------:|
| Oracle_LinkedList              | 150,001 | 300,001 | 1,500,001 | 3,000,001 |
| FastUtil_ObjectBigArrayBigList | 100,003 | 200,003 | 1,000,003 | 2,000,003 |
| Hppc_ObjectArrayList           | 100,003 | 200,003 | 1,000,003 | 2,000,003 |
| FastUtil_ObjectArrayList       | 100,002 | 200,002 | 1,000,002 | 2,000,002 |
| Oracle_ArrayList               | 100,002 | 200,002 | 1,000,002 | 2,000,002 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.memory.count.object.png)
