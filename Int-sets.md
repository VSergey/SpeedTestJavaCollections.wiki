## Test (int) sets

* test add(int)

| Set type                      |   50k   |   100k   |   500k    |   1000k   |
| ----------------------------- |--------:| --------:|----------:|----------:|
| Fastutil_IntRBTreeSet         | 9,154.0 | 21,174.8 | 135,262.6 | 306,072.6 |
| Fastutil_IntLinkedOpenHashSet | 3,461.9 |  8,416.2 |  98,309.8 | 289,984.9 |
| Oracle_TreeSet                | 5,292.0 | 13,791.9 |  99,608.0 | 233,566.0 |
| Fastutil_IntAVLTreeSet        | 8,696.5 | 20,554.8 | 106,051.2 | 230,573.2 |
| Fastutil_IntOpenHashBigSet    | 3,084.1 |  6,558.7 |  31,959.9 |  66,265.4 |
| HPPC_IntHashSet               | 2,302.6 |  5,219.6 |  25,835.0 |  57,215.9 |
| Eclipse_IntHashSet            | 2,044.0 |  4,282.0 |  21,957.3 |  51,786.2 |
| Fastutil_IntOpenHashSet       | 1,752.4 |  4,211.8 |  19,651.0 |  41,919.9 |
| Koloboke_MutableQHashIntSet   | 2,512.5 |  4,127.2 |  22,655.6 |  41,788.8 |
| HPPC_IntScatterSet            | 1,720.5 |  3,999.4 |  19,026.7 |  40,132.4 |
| Koloboke_MutableLHashIntSet   | 1,759.6 |  3,774.9 |  17,405.8 |  40,011.3 |
| Oracle_LinkedHashSet          | 1,775.0 |  2,992.5 |  20,091.5 |  39,935.9 |
| Koloboke_UpdatableLHashIntSet | 1,820.5 |  3,801.7 |  17,282.9 |  39,183.5 |
| Koloboke_UpdatableQHashIntSet | 2,378.1 |  3,466.7 |  19,799.7 |  36,119.8 |
| Oracle_HashSet                | 1,384.5 |  2,781.2 |  14,933.4 |  28,502.5 |
| Trove_TIntHashSet             |   805.3 |  1,607.0 | 1 0,051.9 |  20,574.2 |

![Test put](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.add.int.png)


* test contains(int)

| Set type                      |   50k   |   100k  |   500k    |  1000k  |
| ----------------------------- |--------:| -------:|----------:|--------:|
| Fastutil_IntRBTreeSet         | 1,595.0 | 5,457.5 | 21,426.6 | 41,690.5 |
| Fastutil_IntAVLTreeSet        | 1,631.8 | 5,468.2 | 21,287.6 | 41,104.3 |
| Oracle_TreeSet                | 1,245.5 | 2,675.1 | 15,241.4 | 31,114.4 |
| Oracle_HashSet                |   166.7 |   323.4 |  4,990.1 | 10,067.8 |
| Oracle_LinkedHashSet          |   184.2 |   398.1 |  3,998.4 |  8,595.0 |
| Eclipse_IntHashSet            |   137.9 |   292.0 |  2,155.3 |  5,606.3 |
| Fastutil_IntOpenHashBigSet    |   119.5 |   291.6 |  1,849.2 |  5,013.6 |
| HPPC_IntHashSet               |   120.1 |   242.8 |  1,567.3 |  4,150.1 |
| HPPC_IntScatterSet            |    81.4 |   174.2 |  1,086.9 |  3,262.3 |
| Koloboke_MutableLHashIntSet   |    74.3 |   161.5 |  1,073.3 |  3,245.6 |
| Koloboke_UpdatableLHashIntSet |    72.2 |   158.1 |  1,037.7 |  3,234.7 |
| Fastutil_IntOpenHashSet       |    79.3 |   165.0 |  1,003.4 |  2,973.4 |
| Fastutil_IntLinkedOpenHashSet |    79.8 |   169.0 |    994.6 |  2,818.3 |
| Koloboke_UpdatableQHashIntSet |    59.1 |   110.6 |  2,411.3 |  2,626.8 |
| Koloboke_MutableQHashIntSet   |    61.8 |   121.0 |  2,599.7 |  2,410.8 |
| Trove_TIntHashSet             |    66.4 |   122.1 |    609.4 |  1,191.5 |

![Test put](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.contains.int.png)

* test remove(int)

| Set type                      |   50k   |   100k  |   500k   |   1000k  |
| ----------------------------- |--------:| -------:|---------:|---------:|
| Fastutil_IntRBTreeSet         | 2,737.9 | 6,763.5 | 29,414.4 | 59,699.2 |
| Fastutil_IntAVLTreeSet        | 2,140.6 | 6,019.9 | 23,351.5 | 48,383.2 |
| Oracle_TreeSet                | 1,205.6 | 2,513.4 | 16,547.8 | 31,410.6 |
| Eclipse_IntHashSet            |   419.5 |   870.2 |  6,283.0 | 16,777.2 |
| Fastutil_IntOpenHashBigSet    |   172.6 |   407.1 |  3,313.9 |  9,381.8 |
| Koloboke_MutableLHashIntSet   |   188.1 |   380.8 |  2,680.6 |  8,583.2 |
| Koloboke_MutableQHashIntSet   |   198.3 |   353.9 |  4,395.7 |  7,747.8 |
| HPPC_IntHashSet               |   157.1 |   346.4 |  2,441.5 |  7,086.4 |
| Fastutil_IntLinkedOpenHashSet |   112.3 |   246.0 |  1,582.6 |  6,147.2 |
| HPPC_IntScatterSet            |   115.0 |   254.4 |  1,624.8 |  5,134.5 |
| Fastutil_IntOpenHashSet       |   103.4 |   242.6 |  1,631.4 |  4,673.4 |
| Trove_TIntHashSet             |   159.0 |   315.5 |  1,499.7 |  2,967.6 |
| Oracle_LinkedHashSet          |    75.1 |   148.3 |    762.7 |  1,569.8 |
| Oracle_HashSet                |    74.8 |   145.0 |    733.9 |  1,564.4 |

![Test put](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20set.remove.int.png)
