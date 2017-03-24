### Table of Contents
Working on English version...

<br/>
<br/>
<br/>


### 目录
- 1.前言
- 2.测试方式
  - 2.1 硬件配置
- 3.写性能
- 4.压缩率
- 5.读性能
  - 5.1.数据远小于内存（内存64GB）
  - 5.2.数据略小于内存（内存8GB）
  - 5.3.数据略大于内存（内存4GB）
  - 5.4.数据远大于内存（内存2GB）

### 1.前言
[MyRocks](https://github.com/facebook/mysql-5.6)是使用了 [RocksDB](https://github.com/facebook/rocksdb) 作为存储引擎的MySQL. [MySQL on TerarkDB](https://github.com/Terark/mysql-on-terarkdb) 是使用我们替换了 SST (Static Sorted Table) 后的 RocksDB 作为存储引擎的 MySQL.

### 2.测试方式
- 测试工具
  - YCSB([https://github.com/Terark/YCSB-mongo](https://github.com/Terark/YCSB-mongo))
- 测试数据
  - 由于YCSB的数据都是纯随机字符串生成的，离用户的真实场景相差较大，我们采用了[Amazon movie data (~8 million reviews)](https://snap.stanford.edu/data/web-Movies.html)数据进行测试
- 测试数据集尺寸
  - 约为9.1GB
  - 约800万条数据
  - 平均每条数据大约1KB
- 测试使用的引擎
  - 官方原版 MySQL-5.6,使用 InnoDB 作为存储引擎
  - Facebook 的 [MyRocks](https://github.com/facebook/mysql-5.6),使用 RocksDB 作为存储引擎
  - Terark 的 [MySQL on TerarkDB](https://github.com/Terark/mysql-on-terarkdb),使用 TerarkDB 作为存储引擎
- 读性能测试均是**均匀分布**与**齐普夫(Zipf)分布**测试
- 这里测量了读95/99分位延迟数据

#### 2.1.硬件配置

- Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz
- Kingston 16G @ 2133 MHz x4 (64G Total)
- SanDisk SD8SBAT256G1122 (256G SSD)
- CentOS 7

### 3.写性能
- 以下为**写入速度**与**95/99分位延迟数据**：

### 4.压缩率
原数据集约为9.1GB,一共约800万条数据,平均每条数据大约1KB.
- 压缩后的大小如下:
- 压缩率如下:

### 5.读性能
- 内存限制使用 cgroups 达成
- 其中 RocksDB 开启 allow_mmap_reads 选项，BlockSize 为 16k
- TerarkDB 使用默认配置选项
- MySQL 使用默认配置选项
- MySQL 使用文件IO接口读取文件，cgroups 无法限制系统缓存，所以使用内核参数限制内存
- 测试客户端均在内网的其他服务器运行
- 所有的读测试使用16线程,每一线程启动一个连接

所有的读测试均分为**均匀分布**与**齐普夫分布**。

#### 5.1.数据远小于内存（内存64GB）
- 此时不限制内存,系统内存为64GB
- RocksDB的 block_cache_size 设为 8G
- 读95/99分位延迟数据为均匀分布测试结果

#### 5.2.数据略小于内存（内存8GB）
- 此时设置虚拟机内存为8G
- 测试 MySQL 时限制系统内存为8.6G,除去系统占用,MySQL所能使用内存为8G
- RocksDB 的 block_cache_size 设置为 2G 
- TerarkDB 需要的内存只有 3.3G，远小于8G，不影响性能
- 读95/99分位延迟数据为均匀分布测试结果

#### 5.3.数据略大于内存（内存4GB）
- 此时设置虚拟机内存为4G
- RocksDB 的 block_cache_size 设置为 1G
- TerarkDB 需要的内存只有 3.3G，小于4G，不影响性能
- 读95/99分位延迟数据为均匀分布测试结果

#### 5.4.数据大于内存（内存2GB）
- 此时设置虚拟机内存为2G
- RocksDB 的 block_cache_size 设置为 500M
- 此种情况下所有存储引擎都达不到需要的内存,瓶颈在于文件IO，所有引擎的速度严重下降
- 读95/99分位延迟数据为均匀分布测试结果