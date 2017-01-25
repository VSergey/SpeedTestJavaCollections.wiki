##Test (int,String) maps

* test put(int,String)

| Map type                             |    50k   |   100k   |  500k     |  1M       |
| ------------------------------------ |:--------:|:--------:|:---------:|:---------:|
| FastUtil_Int2ObjectLinkedOpenHashMap |  6,636.4 | 16,587.9 | 161,365.8 | 469,378.2 |
| FastUtil_Int2ObjectRBTreeMap         | 12,027.3 | 27,336.4 | 156,281.8 | 335,796.2 |
| Oracle_TreeMap                       | 10,674.3 | 24,215.8 | 146,027.9 | 318,288.5 |
| FastUtil_Int2ObjectAVLTreeMap        |  9,644.9 | 20,054.7 | 129,815.0 | 277,332.0 |
| Hppc_LongLongHashMap                 |  5,164.7 | 11,614.4 |  64,372.4 | 158,279.1 |
| Koloboke_MutableHashIntObjMap        |  4,182.5 |  9,440.3 |  57,833.7 | 142,011.1 |
| Koloboke_UpdatableHashIntObjMap      |  4,251.4 |  9,265.0 |  55,817.8 | 136,132.4 |
| Hppc_LongLongScatterMap              |  4,349.6 |  9,379.9 |  55,273.7 | 131,633.6 |
| FastUtil_Int2ObjectOpenHashMap       |  4,453.9 |  9,467.6 |  55,791.5 | 130,320.1 |
| Oracle_LinkedHashMap                 |  3,867.4 |  8,636.7 |  45,856.9 |  96,061.4 |
| Oracle_HashMap                       |  3,650.9 |  7,319.9 |  40,645.4 |  86,956.6 |
| Trove_TIntObjectHashMap              |  3,421.4 |  7,014.7 |  38,120.2 |  79,436.3 |
| Eclipse_IntObjectHashMap             |  3,135.3 |  6,625.5 |  32,653.8 |  67,396.8 |

![Test put](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.put.int.object.png)

* test memory utilization in maps(int,object)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| Map type                             |    50k    |    100k    |    500k    |     1M      |
| ------------------------------------ |:---------:|:----------:|:----------:|:-----------:|
| Oracle_LinkedHashMap                 | 6,044,360 | 12,168,648 | 60,114,376 | 120,308,680 |
| Oracle_HashMap                       | 5,644,352 | 11,368,640 | 56,114,368 | 112,308,672 |
| Oracle_TreeMap                       | 5,520,048 | 11,120,048 | 55,920,048 | 111,920,048 |
| FastUtil_Int2ObjectLinkedOpenHashMap | 4,817,296 |  9,714,448 | 44,697,360 |  89,474,576 |
| FastUtil_Int2ObjectRBTreeMap         | 4,320,416 |  8,720,416 | 43,920,416 |  87,920,416 |
| FastUtil_Int2ObjectAVLTreeMap        | 4,320,128 |  8,720,128 | 43,920,128 |  87,920,128 |
| Trove_TIntObjectHashMap              | 3,646,040 |  7,371,976 | 42,736,280 |  85,552,552 |
| Koloboke_MutableHashIntObjMap        | 3,768,832 |  7,617,408 | 36,308,864 |  72,697,472 |
| Koloboke_UpdatableHashIntObjMap      | 3,768,832 |  7,617,408 | 36,308,864 |  72,697,472 |
| Hppc_LongLongHashMap                 | 3,768,720 |  7,617,296 | 36,308,752 |  72,697,360 |
| Hppc_LongLongScatterMap              | 3,768,696 |  7,617,272 | 36,308,728 |  72,697,336 |
| FastUtil_Int2ObjectOpenHashMap       | 3,768,688 |  7,617,264 | 36,308,720 |  72,697,328 |
| Eclipse_IntObjectHashMap             | 3,768,672 |  7,617,248 | 36,308,704 |  72,697,312 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.memory.int.object.png)

* test count of objects allocation in maps (int,object)

| Map type                             |   50k   |   100k  |   500k    |    1M     |
| ------------------------------------ |--------:| -------:|----------:|----------:|
| Oracle_LinkedHashMap                 | 200,002 | 400,002 | 2,000,002 | 4,000,002 |
| Oracle_HashMap                       | 200,002 | 400,002 | 2,000,002 | 4,000,002 |
| Oracle_TreeMap                       | 200,001 | 400,001 | 2,000,001 | 4,000,001 |
| FastUtil_Int2ObjectRBTreeMap         | 150,003 | 300,003 | 1,500,003 | 3,000,003 |
| FastUtil_Int2ObjectAVLTreeMap        | 150,002 | 300,002 | 1,500,002 | 3,000,002 |
| Koloboke_MutableHashIntObjMap        | 100,009 | 200,009 | 1,000,009 | 2,000,009 |
| Koloboke_UpdatableHashIntObjMap      | 100,009 | 200,009 | 1,000,009 | 2,000,009 |
| Hppc_LongLongHashMap                 | 100,005 | 200,005 | 1,000,005 | 2,000,005 |
| Trove_TIntObjectHashMap              | 100,005 | 200,005 | 1,000,005 | 2,000,005 |
| Hppc_LongLongScatterMap              | 100,004 | 200,004 | 1,000,004 | 2,000,004 |
| Eclipse_IntObjectHashMap             | 100,004 | 200,004 | 1,000,004 | 2,000,004 |
| FastUtil_Int2ObjectLinkedOpenHashMap | 100,004 | 200,004 | 1,000,004 | 2,000,004 |
| FastUtil_Int2ObjectOpenHashMap       | 100,003 | 200,003 | 1,000,003 | 2,000,003 |

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20map.memory.count.int.object.png)
