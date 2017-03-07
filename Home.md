Welcome to the MySQL-on-TerarkDB wiki!

MySQL-on-TerarkDB is MySQL use [RocksDB](https://github.com/facebook/rocksdb) as storage engine which powered by Terark Alogrithm. 

This project is forked from [MyRocks](https://github.com/facebook/mysql-5.6), we simply make same small changes in [storage/rocksdb/CMakeList.txt](https://github.com/Terark/mysql-on-terarkdb/blob/fb-mysql-5.6.35/storage/rocksdb/CMakeLists.txt) and commet a compatibility check after restart in [storage/rocksdb/ha_rocksdb.cc](https://github.com/Terark/mysql-on-terarkdb/blob/fb-mysql-5.6.35/storage/rocksdb/ha_rocksdb.cc#L3496) (for we have handled it in our own Alogrithm).

