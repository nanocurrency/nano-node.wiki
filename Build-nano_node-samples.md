# Notes
* This documentation is intended only for developers of the Nano Node software, and will not result in a supported configuration.  End-users are advised to use releases.
* Using docker has been recommended as a faster method of installation: https://github.com/nanocurrency/nano-node/wiki/Docker-node

**[Running node as a service](https://github.com/nanocurrency/nano-node/wiki/Running-nano_node-as-a-service)**
    
**To manage node, use [RPC commands](https://github.com/nanocurrency/nano-node/wiki/RPC-protocol) or [CLI](https://github.com/nanocurrency/nano-node/wiki/Command-line-interface)**   

***

# Ubuntu 16.04 LTS Server, Ubuntu 16.10+, Debian 8 Jessie, Debian 9 Stretch
_Debian 8 requires Cmake 3.4+_

### Dependency Build Instructions 

```bash
sudo apt-get update && sudo apt-get upgrade   
sudo apt-get install git cmake g++ curl wget
```   
### Building static Boost
```bash
wget -O boost_1_67_0.tar.gz https://netix.dl.sourceforge.net/project/boost/boost/1.67.0/boost_1_67_0.tar.gz   
tar xzvf boost_1_67_0.tar.gz   
cd boost_1_67_0   
./bootstrap.sh --with-libraries=filesystem,log,program_options,system,thread   
./b2 --prefix=../[boost] link=static install   
cd ..
```
### Building nano_node

```bash
git clone --recursive https://github.com/nanocurrency/nano-node.git nano_build   
cd nano_build   
cmake -DBOOST_ROOT=../[boost]/ -G "Unix Makefiles"   
make nano_node   
cp nano_node ../nano_node && cd .. && ./nano_node --diagnostics
```

# CentOS 7
_requires GCC comiler version 4.9+ or other compiler with C++14 language support (default Centos 7 compilers are outdated) + Cmake 3.4+_
### Dependency Build Instructions 

```bash
sudo yum check-update   
sudo yum install git libstdc++-static curl wget   
```

### Configure repository with modern GCC
```bash
sudo yum install centos-release-scl   
sudo yum install devtoolset-7-gcc*   
scl enable devtoolset-7 bash   
```

### Building modern Cmake
```bash
wget https://cmake.org/files/v3.12/cmake-3.12.1.tar.gz   
tar zxvf cmake-3.12.1.tar.gz && cd cmake-3.12.1    
./bootstrap --prefix=/usr/local   
make -j$(nproc)   
sudo make install   
cd ..    
```

### Building static Boost

```bash
wget -O boost_1_67_0.tar.gz https://netix.dl.sourceforge.net/project/boost/boost/1.67.0/boost_1_67_0.tar.gz   
tar xzvf boost_1_67_0.tar.gz && cd boost_1_67_0   
./bootstrap.sh --with-libraries=filesystem,log,program_options,system,thread   
./b2 --prefix=../[boost] link=static install   
cd ..
```

### Building nano_node

```bash
git clone --recursive https://github.com/nanocurrency/nano-node.git nano_build   
cd nano_build   
cmake -DBOOST_ROOT=../[boost]/ -G "Unix Makefiles"   
make nano_node   
cp nano_node .. && cd .. && ./nano_node --diagnostics
```

# Ubuntu 16.04 on Digital Ocean Droplet
Sign up at digitalocean.com

Create Droplet

Add swap space -https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04

```bash
sudo fallocate -l 2G /swapfile  
sudo chmod 600 /swapfile  
sudo mkswap /swapfile  
sudo swapon /swapfile

sudo apt-get update  
sudo apt-get install g++ make cmake -y

wget -O boost_1_67_0.tar.gz https://dl.bintray.com/boostorg/release/1.67.0/source/boost_1_67_0.tar.gz  
tar xzvf boost_1_67_0.tar.gz  
cd boost_1_67_0  
./bootstrap.sh --with-libraries=filesystem,log,program_options,system,thread   
./b2 --prefix=../[boost] link=static install  
cd ..

git clone https://github.com/nanocurrency/nano-node.git  
cd nano-node/

git submodule init  
git submodule update

cmake -DBOOST_ROOT=../[boost]/ -G "Unix Makefiles" 
 
make nano_node

./nano_node --daemon

# check block count  
./nano_node --debug_block_count
```

# OSX

```
git clone https://github.com/nanocurrency/nano-node.git
cd nano-node 
sh util/build_prep/bootstrap_boost.sh -m
git submodule update --init --recursive
cmake -DBOOST_ROOT=../[boost]/ -G "Unix Makefiles"
make
./nano_node/nano_node --daemon
```
