### Installing on Ubuntu 16.04.2 LTS
#### 1.Setting up prerequisites
Install deps
```
sudo apt-get update
sudo apt-get install g++ cmake libbz2-dev libaio-dev bison \
zlib1g-dev libsnappy-dev 
sudo apt-get install libgflags-dev libreadline6-dev libncurses5-dev \
libssl-dev liblz4-dev gdb git
```

#### 2.Clone the project and submodules
```
git clone https://github.com/facebook/mysql-5.6.git
cd mysql-5.6
git submodule init
git submodule update
```

#### 3.Get libdivsufsort
Download libdivsufsort.zip, unzip it, and add the directory to PATH
```
export PATH=path/to/libdivsufsort:$PATH
```

#### 4.Get TerarkDB and export WITH_TEROCKS before compile
Run `export WITH_TEROCKS=path/to/terark_zip_table` export WITH_TEROCKS to enviroment variables in order to add static terark library when compile. 

The terark_zip_table directories looks like:
```
total 20
drwxrwxr-x. 2 terark terark 4096 Feb 24 18:13 bin
drwxrwxr-x. 3 terark terark 4096 Feb 24 18:13 include
drwxrwxr-x. 2 terark terark 4096 Feb 24 18:13 lib
drwxrwxr-x. 2 terark terark 4096 Feb 24 18:13 lib_static
-rw-rw-r--. 1 terark terark   68 Feb 24 18:13 package.buildtime.txt
```

#### 5.Make
```
mkdir build
cd build
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo -DWITH_SSL=system -DWITH_ZLIB=bundled -DMYSQL_MAINTAINER_MODE=0 -DENABLED_LOCAL_INFILE=1 -DENABLE_DTRACE=0 -DCMAKE_CXX_FLAGS="-march=native" -DCMAKE_INSTALL_PREFIX=/usr/local/myrocks
make
sudo make install
```

#### 6.And mysql user and mysql group
Create mysql user and user group if there not exist in the os:

```
groupadd mysql
useradd -g mysql mysql
```

#### 7.Set up my.cnf
To enable RocksDB storage engine, you need to set at least the following parameters in my.cnf.
```
[mysqld]
rocksdb
default-storage-engine=rocksdb
skip-innodb
default-tmp-storage-engine=MyISAM
collation-server=latin1_bin #(or utf8_bin, binary)

log-bin
binlog-format=ROW
```


#### 7.Initlize MySQL
```
scripts/mysql_install_db --basedir=/usr/local/mysql-terocks --datadir=/usr/local/mysql-terocks/data --user=mysql --log-bin=/usr/local/mysql-terocks/data/terark-1-bin
```

#### 8.Add TerarkZipTable_localTempdir enviroment variables to enable TerarkZipTable:
```
mkdir terark-datadir
env TerarkZipTable_localTempDir=/usr/local/mysql-terocks/terark-datadir ./mysqld --user=mysql
```