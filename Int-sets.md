## Test (int) sets

* test put(int,int)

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