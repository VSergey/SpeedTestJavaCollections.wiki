# Test (String) sets

* test add(String)

| Set type                      |    50k   |   100k   |    500k   |    1M     |
| ----------------------------- |:--------:|:--------:|:---------:|:---------:|
| FastUtil_ObjectOpenHashBigSet	| 15,273.6 | 37,512.8 | 277,458.8 | 696,159.3 |
| Hppc_ObjectHashSet           	|  9,605.8 | 26,575.9 | 228,264.0 | 563,378.4 |
| FastUtil_ObjectOpenHashSet   	|  8,329.1 | 22,533.1 | 193,548.0 | 478,297.2 |
| Hppc_ObjectScatterSet        	|  8,586.5 | 20,787.2 | 191,150.9 | 450,128.8 |
| Eclipse_TreeSortedSet        	| 13,663.2 | 30,204.4 | 170,825.5 | 362,574.8 |
| Oracle_TreeSet               	| 14,590.8 | 31,236.0 | 179,608.4 | 357,036.9 |
| Trove_THashSet               	|  6,071.7 | 11,438.4 | 104,663.6 | 235,575.4 |
| Eclipse_UnifiedSet           	|  6,468.2 | 15,580.8 |  93,986.6 | 209,139.5 |
| Trove_TLinkedHashSet         	|  6,536.1 | 12,150.0 |  87,144.0 | 201,064.6 |
| Oracle_LinkedSet             	|  5,032.9 | 12,537.1 |  72,226.2 | 150,878.7 |
| Oracle_HashSet               	|  5,047.4 | 12,604.1 |  75,915.3 | 143,677.6 |

![Test add](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.add.object.png)

* test memory utilization in set(String)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| Set type                      |    50k    |    100k    |    500k    |     1M      |
| ----------------------------- |:---------:|:----------:|:----------:|:-----------:|
| Oracle_LinkedSet              | 5,244,392 | 10,568,680 | 52,114,408 | 104,308,712 |
| Oracle_HashSet                | 4,844,384 |  9,768,672 | 48,114,400 |  96,308,704 |
| Eclipse_TreeSortedSet         | 4,720,096 |  9,520,096 | 47,920,096 |  95,920,096 |
| Oracle_TreeSet                | 4,720,080 |  9,520,080 | 47,920,080 |  95,920,080 |
| Trove_TLinkedHashSet          | 3,543,160 |  7,166,216 | 41,090,040 |  82,260,056 |
| Eclipse_UnifiedSet            | 3,457,392 |  7,044,336 | 34,811,184 |  69,692,496 |
| Trove_THashSet                | 3,131,592 |  6,343,120 | 34,505,032 |  69,090,040 |
| Hppc_ObjectHashSet            | 3,244,400 |  6,568,688 | 32,114,416 |  64,308,720 |
| FastUtil_ObjectOpenHashBigSet | 3,244,392 |  6,568,680 | 32,114,408 |  64,308,712 |
| Hppc_ObjectScatterSet         | 3,244,376 |  6,568,664 | 32,114,392 |  64,308,696 |
| FastUtil_ObjectOpenHashSet    | 3,244,352 |  6,568,640 | 32,114,368 |  64,308,672 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.memory.object.png)

* test count of objects allocation in set(string)

| Set type                      |   50k   |   100k  |   500k    |    1M     |
| ----------------------------- |--------:| -------:|----------:|----------:|
| Eclipse_TreeSortedSet	        | 150,004 | 300,004 | 1,500,004 | 3,000,004 |
| Oracle_HashSet	        | 150,004 | 300,004 | 1,500,004 | 3,000,004 |
| Oracle_LinkedSet	        | 150,004 | 300,004 | 1,500,004 | 3,000,004 |
| Oracle_TreeSet	        | 150,003 | 300,003 | 1,500,003 | 3,000,003 |
| Eclipse_UnifiedSet	        | 106,660 | 214,868 | 1,084,278 | 2,168,247 |
| Trove_TLinkedHashSet	        | 100,005 | 200,005 | 1,000,005 | 2,000,005 |
| Hppc_ObjectHashSet	        | 100,004 | 200,004 | 1,000,004 | 2,000,004 |
| Hppc_ObjectScatterSet	        | 100,003 | 200,003 | 1,000,003 | 2,000,003 |
| FastUtil_ObjectOpenHashBigSet | 100,003 | 200,003 | 1,000,003 | 2,000,003 |
| Trove_THashSet	        | 100,003 | 200,003 | 1,000,003 | 2,000,003 |
| FastUtil_ObjectOpenHashSet    | 100,002 | 200,002 | 1,000,002 | 2,000,002 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.memory.count.object.png)
