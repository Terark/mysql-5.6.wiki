### Installing on Ubuntu 16.04.2 LTS
#### Setting up prerequisites
Install deps
```
sudo apt-get update
sudo apt-get install g++ cmake libbz2-dev libaio-dev bison \
zlib1g-dev libsnappy-dev 
sudo apt-get install libgflags-dev libreadline6-dev libncurses5-dev \
libssl-dev liblz4-dev gdb git
```

#### Clone the project and submodules
```
git clone https://github.com/facebook/mysql-5.6.git
cd mysql-5.6
git submodule init
git submodule update
```

#### Export WITH_TEROCKS before compile
Run `export WITH_TEROCKS=path/to/terark_zip_table` to enviroment variables to add static terark library in compile. 

The terark_zip_table directories looks like:
```
total 20
drwxrwxr-x. 2 terark terark 4096 Feb 24 18:13 bin
drwxrwxr-x. 3 terark terark 4096 Feb 24 18:13 include
drwxrwxr-x. 2 terark terark 4096 Feb 24 18:13 lib
drwxrwxr-x. 2 terark terark 4096 Feb 24 18:13 lib_static
-rw-rw-r--. 1 terark terark   68 Feb 24 18:13 package.buildtime.txt
```

##### Cmake
```
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo -DWITH_SSL=system -DWITH_ZLIB=bundled -DMYSQL_MAINTAINER_MODE=0 -DENABLED_LOCAL_INFILE=1 -DENABLE_DTRACE=0 -DCMAKE_CXX_FLAGS="-march=native" -DCMAKE_INSTALL_PREFIX=/usr/local/mysql-terocks
```

##### And mysql user and mysql group
useradd mysql

##### Initlize
```
sudo scripts/mysql_install_db --basedir=/usr/local/mysql-terocks --datadir=/usr/local/mysql-terocks/data --user=mysql --log-bin=/usr/local/mysql-terocks/data/terark-1-bin
```

##### Add localTempdir to enable terark zip table:
```
sudo env TerarkZipTable_localTempDir=/usr/local/mysql-terocks/terark-datadir ./mysqld --user=mysql
```