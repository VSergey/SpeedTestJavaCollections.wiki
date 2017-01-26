##Test (int,Object) maps

* test combo(int,Object)

| Map type                             |    50k   |   100k   |    500k   |    1M     |
| ------------------------------------ |:--------:|:--------:|:---------:|:---------:|
| FastUtil_Int2ObjectLinkedOpenHashMap |  6,498.3 | 16,929.4 | 197,064.5 | 533,184.0 |
| FastUtil_Int2ObjectRBTreeMap         | 13,983.1 | 31,139.4 | 194,473.6 | 412,792.3 |
| Oracle_TreeMap                       | 12,243.7 | 28,651.2 | 184,190.9 | 392,879.9 |
| FastUtil_Int2ObjectAVLTreeMap        | 12,588.8 | 26,396.7 | 170,206.3 | 347,067.8 |
| Hppc_IntObjectHashMap                |  4,653.3 |  9,960.0 |  60,744.7 | 153,336.0 |
| Koloboke_MutableHashIntObjMap        |  4,412.3 |  8,468.4 |  53,052.1 | 132,020.8 |
| FastUtil_Int2ObjectOpenHashMap       |  4,149.8 |  9,101.0 |  54,676.3 | 126,889.0 |
| Hppc_IntObjectScatterMap             |  3,899.8 |  8,413.9 |  52,739.5 | 121,247.2 |
| Oracle_LinkedHashMap                 |  3,288.5 |  6,879.6 |  40,056.8 |  78,024.8 |
| Oracle_HashMap                       |  2,991.2 |  5,807.8 |  32,412.9 |  68,157.6 |
| Trove_TIntObjectHashMap              |  2,809.7 |  5,804.2 |  32,400.0 |  64,131.2 |
| Eclipse_IntObjectHashMap             |  2,398.2 |  5,535.2 |  20,879.8 |  43,435.1 |

![Test put](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.combo.int.object.png)

* test put(int,Object)

| Map type                             |   50k   |   100k   |    500k   |    1M     |
| ------------------------------------ |:-------:|:--------:|:---------:|:---------:|
| FastUtil_Int2ObjectLinkedOpenHashMap | 4,318.9 | 12,204.4 | 140,453.3 | 391,637.8 |
| FastUtil_Int2ObjectRBTreeMap         | 9,947.7 | 22,156.2 | 131,008.8 | 287,620.4 |
| Oracle_TreeMap                       | 8,294.3 | 17,977.4 | 119,053.5 | 256,436.7 |
| FastUtil_Int2ObjectAVLTreeMap        | 8,143.8 | 16,867.2 | 104,302.5 | 216,766.9 |
| Hppc_IntObjectHashMap                | 2,942.7 |  6,539.4 |  34,471.5 |  92,470.5 |
| Koloboke_UpdatableHashIntObjMap      | 2,344.3 |  4,791.4 |  25,500.6 |  62,816.7 |
| Koloboke_MutableHashIntObjMap        | 2,282.7 |  4,933.5 |  26,008.0 |  62,536.7 |
| Hppc_IntObjectScatterMap             | 2,233.9 |  4,971.6 |  25,206.2 |  58,428.0 |
| FastUtil_Int2ObjectOpenHashMap       | 2,262.8 |  4,954.1 |  25,770.9 |  58,424.0 |
| Oracle_LinkedHashMap                 | 1,983.3 |  3,881.2 |  22,159.0 |  44,516.7 |
| Oracle_HashMap                       | 1,458.6 |  3,347.4 |  15,881.1 |  35,134.7 |
| Trove_TIntObjectHashMap              | 1,231.6 |  2,497.4 |  15,601.6 |  32,366.9 |
| Eclipse_IntObjectHashMap             | 1,200.8 |  2,545.3 |  10,941.3 |  24,082.9 |

![Test put](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.put.int.object.png)

* test get(int,Object)

| Map type                             |   50k   |  100k   |   500k   |   1M     |
| ------------------------------------ |:-------:|:-------:|:--------:|:--------:|
| Oracle_TreeMap                       | 1,238.1 | 2,860.0 | 23,931.1 | 42,369.0 |
| FastUtil_Int2ObjectAVLTreeMap        | 1,157.4 | 2,444.2 | 13,986.2 | 35,300.8 |
| FastUtil_Int2ObjectRBTreeMap         | 1,180.1 | 2,686.8 | 16,852.4 | 32,168.2 |
| Hppc_IntObjectHashMap                |   289.7 |   615.3 |  7,820.7 | 18,598.2 |
| Koloboke_MutableHashIntObjMap        |   232.9 |   511.8 |  6,271.7 | 17,147.6 |
| FastUtil_Int2ObjectLinkedOpenHashMap |   201.7 |   451.2 |  6,234.9 | 15,111.2 |
| FastUtil_Int2ObjectOpenHashMap       |   209.2 |   431.1 |  6,308.2 | 14,868.2 |
| Hppc_IntObjectScatterMap             |   228.7 |   436.7 |  6,214.3 | 14,421.9 |
| Oracle_LinkedHashMap                 |   213.5 |   637.9 |  5,757.3 | 14,052.4 |
| Oracle_HashMap                       |   212.4 |   488.7 |  5,699.4 | 13,063.0 |
| Eclipse_IntObjectHashMap             |   126.2 |   246.3 |  2,476.2 |  7,112.0 |
| Trove_TIntObjectHashMap              |   164.9 |   305.3 |  3,190.6 |  6,788.8 |

![Test put](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.get.int.object.png)

* test remove(int,Object)

| Map type                             |   50k   |  100k   |   500k   |    1M    |
| ------------------------------------ |:-------:|:-------:|:--------:|:--------:|
| FastUtil_Int2ObjectRBTreeMap         | 1,786.6 | 3,611.0 | 20,626.3 | 42,175.8 |
| Oracle_TreeMap                       | 1,246.6 | 2,815.0 | 17,858.2 | 35,599.7 |
| FastUtil_Int2ObjectAVLTreeMap        | 1,290.2 | 2,638.4 | 15,558.9 | 32,407.8 |
| Eclipse_IntObjectHashMap             |   733.0 | 1,520.0 | 10,211.9 | 25,377.3 |
| Hppc_IntObjectHashMap                |   173.8 |   348.9 |  2,198.7 |  5,542.4 |
| FastUtil_Int2ObjectLinkedOpenHashMap |   156.6 |   240.9 |  1,604.3 |  5,422.1 |
| FastUtil_Int2ObjectOpenHashMap       |    99.9 |   238.3 |  1,438.4 |  5,095.5 |
| Koloboke_MutableHashIntObjMap        |   121.1 |   280.8 |  1,704.8 |  4,810.8 |
| Hppc_IntObjectScatterMap             |    99.4 |   251.1 |  1,488.1 |  4,297.5 |
| Trove_TIntObjectHashMap              |   160.4 |   319.7 |  1,431.3 |  3,023.3 |
| Oracle_LinkedHashMap                 |    67.2 |   126.9 |    638.6 |  1,393.8 |
| Oracle_HashMap                       |    67.3 |   132.3 |    645.9 |  1,319.1 |

![Test put](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.remove.int.object.png)

* test memory utilization in maps(int,object)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| Map type                             |    50k    |    100k   |    500k    |     1M     |
| ------------------------------------ |:---------:|:---------:|:----------:|:----------:|
| Oracle_LinkedHashMap                 | 4,124,360 | 8,248,648 | 40,194,376 | 80,388,680 |
| Oracle_HashMap                       | 3,724,352 | 7,448,640 | 36,194,368 | 72,388,672 |
| Oracle_TreeMap                       | 3,600,048 | 7,200,048 | 36,000,048 | 72,000,048 |
| FastUtil_Int2ObjectLinkedOpenHashMap | 2,897,296 | 5,794,448 | 24,777,360 | 49,554,576 |
| FastUtil_Int2ObjectRBTreeMap         | 2,400,416 | 4,800,416 | 24,000,416 | 48,000,416 |
| FastUtil_Int2ObjectAVLTreeMap        | 2,400,128 | 4,800,128 | 24,000,128 | 48,000,128 |
| Trove_TIntObjectHashMap              | 1,726,040 | 3,451,976 | 22,816,280 | 45,632,552 |
| Koloboke_MutableHashIntObjMap        | 1,848,832 | 3,697,408 | 16,388,864 | 32,777,472 |
| Koloboke_UpdatableHashIntObjMap      | 1,848,832 | 3,697,408 | 16,388,864 | 32,777,472 |
| Hppc_IntObjectHashMap                | 1,848,720 | 3,697,296 | 16,388,752 | 32,777,360 |
| Hppc_IntObjectScatterMap             | 1,848,696 | 3,697,272 | 16,388,728 | 32,777,336 |
| FastUtil_Int2ObjectOpenHashMap       | 1,848,688 | 3,697,264 | 16,388,720 | 32,777,328 |
| Eclipse_IntObjectHashMap             | 1,848,672 | 3,697,248 | 16,388,704 | 32,777,312 |
| Reference size                       | 1,200,056 | 2,400,056 | 12,000,056 | 24,000,056 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.memory.int.object.png)

if take memory size of Oracle_array by 100% we can make related size values in %

| Set type                             |  50k   |  100k  |  500k  |   1M   |
| ------------------------------------ |-------:| ------:|-------:|-------:|
| Oracle_LinkedHashMap                 | 343.7% | 343.7% | 335.0% | 335.0% |
| Oracle_HashMap                       | 310.3% | 310.4% | 301.6% | 301.6% |
| Oracle_TreeMap                       | 300.0% | 300.0% | 300.0% | 300.0% |
| FastUtil_Int2ObjectLinkedOpenHashMap | 241.4% | 241.4% | 206.5% | 206.5% |
| FastUtil_Int2ObjectRBTreeMap         | 200.0% | 200.0% | 200.0% | 200.0% |
| FastUtil_Int2ObjectAVLTreeMap        | 200.0% | 200.0% | 200.0% | 200.0% |
| Trove_TIntObjectHashMap              | 143.8% | 143.8% | 190.1% | 190.1% |
| Koloboke_MutableHashIntObjMap        | 154.1% | 154.1% | 136.6% | 136.6% |
| Koloboke_UpdatableHashIntObjMap      | 154.1% | 154.1% | 136.6% | 136.6% |
| Hppc_IntObjectHashMap                | 154.1% | 154.1% | 136.6% | 136.6% |
| Hppc_IntObjectScatterMap             | 154.1% | 154.0% | 136.6% | 136.6% |
| FastUtil_Int2ObjectOpenHashMap       | 154.1% | 154.0% | 136.6% | 136.6% |
| Eclipse_IntObjectHashMap             | 154.0% | 154.0% | 136.6% | 136.6% |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.memory.pst.int.object.png)

* test count of objects allocation in maps (int,object)

| Map type                             |   50k   |   100k  |   500k    |    1M     |
| ------------------------------------ |--------:| -------:|----------:|----------:|
| Oracle_LinkedHashMap                 | 150,002 | 300,002 | 1,500,002 | 3,000,002 |
| Oracle_HashMap                       | 150,002 | 300,002 | 1,500,002 | 3,000,002 |
| Oracle_TreeMap                       | 150,001 | 300,001 | 1,500,001 | 3,000,001 |
| FastUtil_Int2ObjectRBTreeMap         | 100,003 | 200,003 | 1,000,003 | 2,000,003 |
| FastUtil_Int2ObjectAVLTreeMap        | 100,002 | 200,002 | 1,000,002 | 2,000,002 |
| Koloboke_MutableHashIntObjMap        |  50,009 | 100,009 |   500,009 | 1,000,009 |
| Koloboke_UpdatableHashIntObjMap      |  50,009 | 100,009 |   500,009 | 1,000,009 |
| Hppc_IntObjectHashMap                |  50,005 | 100,005 |   500,005 | 1,000,005 |
| Trove_TIntObjectHashMap              |  50,005 | 100,005 |   500,005 | 1,000,005 |
| Hppc_IntObjectScatterMap             |  50,004 | 100,004 |   500,004 | 1,000,004 |
| Eclipse_IntObjectHashMap             |  50,004 | 100,004 |   500,004 | 1,000,004 |
| FastUtil_Int2ObjectLinkedOpenHashMap |  50,004 | 100,004 |   500,004 | 1,000,004 |
| FastUtil_Int2ObjectOpenHashMap       |  50,003 | 100,003 |   500,003 | 1,000,003 |
| Reference count                      |  50,003 | 100,003 |   500,003 | 1,000,003 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.memory.count.int.object.png)
