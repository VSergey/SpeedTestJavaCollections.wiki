##Test (String) sets

* test add(String)

| Set type                          |    50k   |   100k   |    500k   |    1M     |
| --------------------------------- |:--------:|:--------:|:---------:|:---------:|
| Hppc_ObjectHashSet                |  9,140.0 | 21,067.3 | 209,944.0 | 533,667.5 |
| Hppc_ObjectScatterSet             |  8,266.6 | 20,714.0 | 174,191.5 | 441,973.4 |
| Oracle_TreeSet                    | 14,041.7 | 29,258.7 | 173,218.5 | 350,389.2 |
| Eclipse_TreeSortedSet             | 12,467.2 | 27,131.9 | 179,666.8 | 335,251.6 |
| Eclipse_UnifiedSet                |  5,945.9 | 15,146.7 |  80,120.3 | 177,032.7 |
| Oracle_LinkedSet                  |  4,610.1 | 12,778.7 |  72,586.2 | 160,197.8 |
| Oracle_HashSet                    |  5,254.8 | 13,707.4 |  63,534.1 | 140,601.3 |

![Test put](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.add.object.png)

* test memory utilization in set(String)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| Set type              |    50k    |    100k    |    500k    |     1M      |
| --------------------- |:---------:|:----------:|:----------:|:-----------:|
| Oracle_LinkedSet      | 5,244,392 | 10,568,680 | 52,114,408 | 104,308,712 |
| Oracle_HashSet        | 4,844,384 |  9,768,672 | 48,114,400 |  96,308,704 |
| Eclipse_TreeSortedSet | 4,720,096 |  9,520,096 | 47,920,096 |  95,920,096 |
| Oracle_TreeSet        | 4,720,080 |  9,520,080 | 47,920,080 |  95,920,080 |
| Eclipse_UnifiedSet    | 3,457,392 |  7,044,336 | 34,811,184 |  69,692,496 |
| Hppc_ObjectHashSet    | 3,244,400 |  6,568,688 | 32,114,416 |  64,308,720 |
| Hppc_ObjectScatterSet | 3,244,376 |  6,568,664 | 32,114,392 |  64,308,696 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.memory.object.png)

* test count of objects allocation in set(string)

| Set type               |   50k   |   100k  |   500k    |    1M     |
| ---------------------- |--------:| -------:|----------:|----------:|
| Oracle_LinkedSet	 | 150,004 | 300,004 | 1,500,004 | 3,000,004 |
| Oracle_HashSet	 | 150,004 | 300,004 | 1,500,004 | 3,000,004 |
| Eclipse_TreeSortedSet	 | 150,004 | 300,004 | 1,500,004 | 3,000,004 |
| Oracle_TreeSet	 | 150,003 | 300,003 | 1,500,003 | 3,000,003 |
| Eclipse_UnifiedSet	 | 106,660 | 214,868 | 1,084,278 | 2,168,247 |
| Hppc_ObjectHashSet	 | 100,004 | 200,004 | 1,000,004 | 2,000,004 |
| Hppc_ObjectScatterSet	 | 100,003 | 200,003 | 1,000,003 | 2,000,003 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.memory.count.object.png)
