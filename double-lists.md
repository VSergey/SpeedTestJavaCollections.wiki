## Test (double) lists

* test combo operations with (double)

| List type                      |   50k    |   100k   |   500k    |   1000k   |
| ----------------------------- |---------:| --------:|----------:|----------:|

![Test combo](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.combo.double.png)

* test add(double)

| List type                      |   50k   |   100k   |   500k    |   1000k   |
| ----------------------------- |--------:| --------:|----------:|----------:|
| 

![Test add](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.add.double.png)


* test get(double)

| List type                      |   50k   |   100k  |   500k    |  1000k  |
| ----------------------------- |--------:| -------:|----------:|--------:|
| 

![Test get](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.get.double.png)

* test memory utilization in lists (double)

> Running 64-bit HotSpot VM.

> Using compressed oop with 3-bit shift.

> Using compressed klass with 3-bit shift.

> Objects are 8 bytes aligned.

> Field sizes by type: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

> Array element sizes: 4, 1, 1, 2, 2, 4, 4, 8, 8 [bytes]

| List type                      |    50k    |    100k   |    500k    |     1M     |
| ----------------------------- |----------:| ---------:|-----------:|-----------:|
| 

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.memory.double.png)

if take memory size of Oracle_array by 100% we can make related size values in %

| List type                      |   50k   |   100k  |  500k   |   1M    |
| ----------------------------- |--------:| -------:|--------:|--------:|
| 

![Test memory](https://github.com/VSergey/SpeedTestJavaCollections/blob/master/docs/Test%20list.memory.pst.double.png)

* test count of objects allocation in lists (double)

| List type                      |  50k   |  100k  |  500k   |    1M     |
| ----------------------------- |-------:| ------:|--------:|----------:|
| 