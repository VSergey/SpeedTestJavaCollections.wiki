##Test (String,String) maps

* test put(String,String)

| Map type                          |    50k   |   100k   |    500k   |    1M     |
| --------------------------------- |---------:| --------:|----------:|----------:|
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

