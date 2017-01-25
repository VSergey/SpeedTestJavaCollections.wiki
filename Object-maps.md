##Test (String,String) maps

* test put(String,String)

| Map type                          |    50k   |   100k   |  500k     |  1M       |
| --------------------------------- |:--------:|:--------:|:---------:|:---------:|
| Hppc_ObjectHashMap                |  8,366.0 | 22,934.7 | 201,084.6 | 524,109.3 |
| FastUtil_Object2ObjectOpenHashMap |  7,691.9 | 18,564.9 | 162,907.7 | 406,566.6 |
| Hppc_ObjectScatterMap             |  7,596.6 | 18,294.7 | 168,244.3 | 404,625.8 |
| Koloboke_UpdatableHashObjObjMap   | 12,602.1 | 31,123.3 | 202,166.1 | 404,309.6 |
| Koloboke_MutableHashObjObjMap     | 12,449.2 | 30,667.1 | 202,381.4 | 390,927.4 |
| Apache_PatriciaTrie               | 17,008.2 | 31,180.5 | 183,565.5 | 341,439.6 |
| Apache_LinkedMap                  |  6,205.4 | 17,244.0 | 139,253.9 | 339,406.7 |
| Apache_HashedMap                  |  6,095.1 | 16,628.9 | 146,950.9 | 325,207.9 |
| Eclipse_SortedTreeMap             | 13,435.7 | 26,934.7 | 151,262.0 | 316,286.4 |
| Oracle_TreeMap                    | 12,917.4 | 27,068.1 | 153,005.4 | 314,584.5 |
| Google_HashBiMap                  |  6,317.8 | 13,936.8 | 130,682.5 | 307,284.3 |
| Trove_THashMap                    |  5,499.1 | 12,512.1 |  97,725.5 | 203,341.8 |
| Eclipse_UnifiedMap                |  6,667.5 | 14,933.3 |  87,352.6 | 193,327.0 |
| Oracle_LinkedMap                  |  5,046.2 | 10,971.1 |  60,943.7 | 133,072.1 |
| Oracle_HashMap                    |  4,686.2 |  9,987.5 |  57,444.7 | 120,641.1 |

![Test put](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.put.object.object.png)

* test memory utilization in maps(string,object)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

*

| Map type                          |    50k    |    100k    |    500k    |     1M      |
| --------------------------------- |----------:| ----------:|-----------:|----=-------:|
| Apache_LinkedMap                  | 6,044,416 | 12,168,704 | 60,114,432 | 120,308,736 |
| Google_HashBiMap                  | 6,044,368 | 12,168,656 | 60,114,384 | 120,308,688 |
| Oracle_LinkedMap                  | 6,044,360 | 12,168,648 | 60,114,376 | 120,308,680 |
| Apache_HashedMap                  | 5,644,360 | 11,368,648 | 56,114,376 | 112,308,680 |
| Oracle_HashMap                    | 5,644,352 | 11,368,640 | 56,114,368 | 112,308,672 |
| Apache_PatriciaTrie               | 5,520,104 | 11,120,104 | 55,920,104 | 111,920,104 |
| Eclipse_SortedTreeMap             | 5,520,064 | 11,120,064 | 55,920,064 | 111,920,064 |
| Oracle_TreeMap                    | 5,520,048 | 11,120,048 | 55,920,048 | 111,920,048 |
| Trove_THashMap                    | 4,343,128 |  8,766,184 | 49,090,008 |  98,260,024 |
| Eclipse_UnifiedMap                | 4,792,096 |  9,721,728 | 47,173,200 |  94,451,952 |
| Koloboke_MutableHashObjObjMap     | 4,568,824 |  9,217,400 | 44,308,856 |  88,697,464 |
| Koloboke_UpdatableHashObjObjMap   | 4,568,824 |  9,217,400 | 44,308,856 |  88,697,464 |
| Hppc_ObjectHashMap                | 4,568,720 |  9,217,296 | 44,308,752 |  88,697,360 |
| Hppc_ObjectScatterMap             | 4,568,696 |  9,217,272 | 44,308,728 |  88,697,336 |
| FastUtil_Object2ObjectOpenHashMap | 4,568,688 |  9,217,264 | 44,308,720 |  88,697,328 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.memory.object.object.png)

* test count of objects allocation in maps (string,object)

| Map type                          |   50k   |   100k  |   500k    |    1M     |
| --------------------------------- |--------:| -------:|----------:|----------:|
| Apache_LinkedMap                  | 200,004 | 400,004 | 2,000,004 | 4,000,004 |
| Apache_PatriciaTrie               | 200,003 | 400,003 | 2,000,003 | 4,000,003 |
| Google_HashBiMap                  | 200,003 | 400,003 | 2,000,003 | 4,000,003 |
| Eclipse_SortedTreeMap             | 200,002 | 400,002 | 2,000,002 | 4,000,002 |
| Oracle_HashMap                    | 200,002 | 400,002 | 2,000,002 | 4,000,002 |
| Oracle_LinkedMap                  | 200,002 | 400,002 | 2,000,002 | 4,000,002 |
| Apache_HashedMap                  | 200,002 | 400,002 | 2,000,002 | 4,000,002 |
| Oracle_TreeMap                    | 200,001 | 400,001 | 2,000,001 | 4,000,001 |
| Eclipse_UnifiedMap                | 156,659 | 314,856 | 1,584,207 | 3,168,000 |
| Koloboke_MutableHashObjObjMap     | 150,009 | 300,009 | 1,500,009 | 3,000,009 |
| Koloboke_UpdatableHashObjObjMap   | 150,009 | 300,009 | 1,500,009 | 3,000,009 |
| Hppc_ObjectHashMap                | 150,005 | 300,005 | 1,500,005 | 3,000,005 |
| Hppc_ObjectScatterMap             | 150,004 | 300,004 | 1,500,004 | 3,000,004 |
| Trove_THashMap                    | 150,004 | 300,004 | 1,500,004 | 3,000,004 |
| FastUtil_Object2ObjectOpenHashMap | 150,003 | 300,003 | 1,500,003 | 3,000,003 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.memory.count.object.object.png)
