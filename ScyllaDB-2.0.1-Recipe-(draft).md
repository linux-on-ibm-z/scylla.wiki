# Building ScyllaDB 2.0.1 on LinuxONE

ScyllaDB is a high performance distributed NoSQL database. For more information see the ScyllaDB website: http://www.scylladb.com.

## Pre-requisites

ScyllaDB has been successfully built on the following Linux distributions:

* RHEL (7.4)

Ensure that the kernel you are using is the latest available.

General Notes:
* _ScyllaDB and its dependencies are large projects and take a significant amount of time to build. The build can be sped up on large systems by increasing the `-j` parameter passed to make and/or ninja. The build was tested on a machine with 8 vCPUs and 32GB RAM._
* _Building ScyllaDB takes a large amount of disk space. Ensure you have at least 75GB available on the filesystem you are using. Significantly more space will be necessary if you wish to add debug information to the test binaries._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

The following instructions assume the `root` user. The command `sudo -i` can be used to enter commands as root.

## 1) Install Dependencies

### 1.1) Install pre-built packages

* RHEL (7.4):

```bash
yum install ant java-1.8.0-openjdk-devel python-devel gnutls-devel libaio-devel systemtap-sdt-devel \
            lksctp-tools-devel xfsprogs-devel snappy-devel libyaml-devel maven cmake openssl-devel  \
            perl-devel c-ares libevent-devel libyaml-devel gmp-devel mpfr-devel libmpcdec xz-devel  \
            automake gcc git make texinfo
```

### 1.2) Install Python 3

The scripts shipped with ScyllaDB, including the build scripts, require python3.

```bash
cd /<source_root>/
mkdir python3
cd python3
wget https://www.python.org/ftp/python/3.6.2/Python-3.6.2.tgz
tar -xf Python-3.6.2.tgz
cd Python-3.6.2
./configure
make -j 8
```

Some scripts directly reference `/usr/bin/python3` so we need to create that as well.

```bash
ln -sf `pwd`/python /usr/bin/python3
```

### 1.3) Install pyparsing

Pyparsing is a python library for building parsers.

```bash
cd /<source_root>/
mkdir pyparsing
cd pyparsing
wget https://sourceforge.net/projects/pyparsing/files/pyparsing/pyparsing-2.2.0/pyparsing-2.2.0.tar.gz
tar -xf pyparsing-2.2.0.tar.gz
cd pyparsing-2.2.0
python3 setup.py install
```

### 1.4) Install Ninja

ScyllaDB uses `ninja` to manage builds.

```bash
cd /<source_root>/
mkdir ninja
cd ninja
wget https://github.com/ninja-build/ninja/archive/v1.7.2.zip
unzip v1.7.2.zip
cd ninja-1.7.2
./configure.py --bootstrap
cp ninja /usr/local/bin
```

### 1.5) Install Ragel

Ragel is a state machine compiler for regular expressions.

```bash
cd /<source_root>/
mkdir ragel
cd ragel
wget http://www.colm.net/files/ragel/ragel-6.10.tar.gz
tar -xzf ragel-6.10.tar.gz
cd ragel-6.10
./configure
make -j 8
make install
```

### 1.6) Install Crypto++

Crypto++ is a library of cryptographic algorithms in C++.

```bash
cd /<source_root>/
mkdir cryptopp
cd cryptopp
wget https://www.cryptopp.com/cryptopp565.zip
unzip cryptopp565.zip
CXXFLAGS="-std=c++11 -g -O2" make
make install
```

### 1.7) Install LZ4

LZ4 is a compression library.

```bash
cd /<source_root>/
mkdir lz4
cd lz4
wget https://github.com/lz4/lz4/archive/v1.7.5.tar.gz
tar -xzf v1.7.5.tar.gz
cd lz4-1.7.5
CC=gcc CFLAGS="-g -O3" make install
```

### 1.8) Install Antlr 3

Antlr is a parser generator.

```bash
cd /<source_root>/
mkdir antlr3
cd antlr3
wget https://github.com/antlr/antlr3/archive/3.5.2.tar.gz
tar -xzf 3.5.2.tar.gz
cd antlr3-3.5.2
cp runtime/Cpp/include/antlr3* /usr/local/include/
cd antlr-complete
MAVEN_OPTS="-Xmx4G" mvn
echo 'java -cp '`pwd`'/target/antlr-complete-3.5.2.jar org.antlr.Tool $@' > /usr/local/bin/antlr3
chmod +x /usr/local/bin/antlr3
```
### 1.9) Install libunwind

Libunwind is required so that ScyllaDB can generate stack traces when something goes wrong. A more detailed recipe may be found here: https://github.com/linux-on-ibm-z/docs/wiki/Building-libunwind.

```bash
cd /<source_root>/
git clone https://github.com/linux-on-ibm-z/libunwind
cd libunwind
git checkout s390x-rebased
./autogen.sh
./configure
make install
```

### 1.10) Install GCC 7

ScyllaDB requires GCC 7.x for C++14 and over-alignment support. We will use this version of GCC to install all of ScyllaDB's other dependencies.

```bash
cd /<source_root>/
mkdir gcc
cd gcc
wget https://ftpmirror.gnu.org/gcc/gcc-7.2.0/gcc-7.2.0.tar.xz
tar -xf gcc-7.2.0.tar.xz
cd gcc-7.2.0
./contrib/download_prerequisites
mkdir objdir
cd objdir
../configure --prefix=/opt/gcc-7.2.0 --enable-languages=c,c++ --with-arch=z196 --with-long-double-128 \
             --build=s390x-linux-gnu --host=s390x-linux-gnu --target=s390x-linux-gnu                  \
             --enable-threads=posix --with-system-zlib --disable-multilib
make -j 8
make install
```

Once GCC 7.2 has been installed we need to set up our environment to use it. You may find it useful to put this into a script and use the `source` command to update your environment with it.

```bash
export PATH=/opt/gcc-7.2.0/bin:"$PATH"
export LD_LIBRARY_PATH=/opt/gcc-7.2.0/lib64:"$LD_LIBRARY_PATH"
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig/
```

### 1.11) Install Boost

Boost is a suite of C++ libraries that ScyllaDB makes use of.

```bash
cd /<source_root>/
mkdir boost
cd boost
wget https://dl.bintray.com/boostorg/release/1.64.0/source/boost_1_64_0.tar.gz
tar -xf boost_1_64_0.tar.gz
cd boost_1_64_0
```

We need to patch a couple of files to work around https://svn.boost.org/trac/boost/ticket/12982.

```bash
sed -i 's/array\.hpp/array_wrapper.hpp/g' boost/numeric/ublas/matrix.hpp
sed -i 's/array\.hpp/array_wrapper.hpp/g' boost/numeric/ublas/storage.hpp
```

For optimal performance we also need to patch lockfree queues.

```bash
sed -i 's/BOOST_LOCKFREE_CACHELINE_BYTES 64/BOOST_LOCKFREE_CACHELINE_BYTES 256/g' \
       boost/lockfree/detail/prefix.hpp
```

Once the patches have been applied we can continue with the build.

```bash
./bootstrap.sh
./b2 toolset=gcc variant=release link=static runtime-link=static threading=multi cxxflags="-g -std=c++11" --prefix=/usr/local/ install
```

### 1.12) Install Thrift 0.9.3

Thrift is a framework for services and is an alternative to CQL.

```bash
cd /<source_root>/
mkdir thrift
cd thrift
wget http://archive.apache.org/dist/thrift/0.9.3/thrift-0.9.3.tar.gz
tar -xzf thrift-0.9.3.tar.gz
cd thrift-0.9.3
./configure --without-lua --without-go
make -j 8
make install
```

### 1.13) Install yaml-cpp

YAML library for C++.

```bash
cd /<source_root>/
mkdir yaml-cpp
cd yaml-cpp
wget https://github.com/jbeder/yaml-cpp/archive/yaml-cpp-0.5.3.tar.gz
tar -xzf yaml-cpp-0.5.3.tar.gz
mkdir yaml-cpp-yaml-cpp-0.5.3/build
cd yaml-cpp-yaml-cpp-0.5.3/build
cmake .. -DCMAKE_CXX_COMPILER=/opt/gcc-7.2.0/bin/g++
make
make install
```

### 1.14) Install jsoncpp

JSON library for C++.

```bash
cd /<source_root>/
mkdir jsoncpp
cd jsoncpp
wget https://github.com/open-source-parsers/jsoncpp/archive/1.7.7.tar.gz
tar -xzf 1.7.7.tar.gz
cd jsoncpp-1.7.7
mkdir -p build/release
cd build/release
cmake ../.. -DCMAKE_CXX_COMPILER=/opt/gcc-7.2.0/bin/g++
make -j 8
make install
```

### 1.15) Install Protobuf

Protobuf is a serialization library.

```bash
cd /<source_root>/
mkdir protobuf
cd protobuf
wget https://github.com/google/protobuf/archive/v3.3.0.tar.gz
tar -xzf v3.3.0.tar.gz
cd protobuf-3.3.0
./autogen.sh
./configure
make -j 8
make check
make install
```

## 2) Build ScyllaDB

### 2.1) Checkout

The following commands will clone the repository for v2.0.1 and initialize its submodules.

```bash
cd /<source_root>/
git clone https://github.com/linux-on-ibm-z/scylla
cd scylla
git checkout 2.0.1-s390x
git submodule update --init --recursive
```

### 2.2) Configure and compile ScyllaDB

The following commands will build a release binary targeting z13 and newer machines. You can override the target (e.g. to target a zEC12) by modifying the `--target` flag. Boost and Thrift are linked into ScyllaDB statically in this example.

```bash
cd /<source_root>/scylla
./configure.py --mode=release --target=z13  --cflags='-fsigned-char' --debuginfo 1 --static-boost --static-thrift
ninja -j 8
```

**Note**: if you encounter error messages from the linker about missing symbols then the most likely cause is an ABI mismatch between object files generated by the two versions of GCC being used. Libraries compiled using GCC 7.2 will try to link against strings containing `[cxx11]` (this may be mangled), which the system default GCC doesn't generate. Recompiling the affected library using GCC 7.2 should fix the issue.

## 3) Test ScyllaDB

Once ScyllaDB has been built we can run the tests. By default the tests will not contain debug information. To enable debug information add `--tests-debuginfo 1` to the `configure.py` parameters above. This will make the build significantly larger (10s of gigabytes).

```bash
export LD_LIBRARY_PATH=/opt/gcc-7.2.0/lib64:/usr/local/lib:"$LD_LIBRARY_PATH"
./test.py --mode=release
```

All 62 tests are expected to pass.

## 4) Performance Tuning

The performance tuning scripts that ship with ScyllaDB don't fully support LinuxONE at this stage. To maximize performance receive packet steering (RPS) should be enabled on network adapters.

## 5) Run ScyllaDB

The `scylla` binary can be found at `/<source_root>/build/release/scylla`. To run it the `LD_LIBRARY_PATH` needs to be set up as follows:

```bash
export LD_LIBRARY_PATH=/opt/gcc-7.2.0/lib64:/usr/local/lib:"$LD_LIBRARY_PATH"
/<source_root>/scylla/build/release/scylla --help
```

To run the binary on a different machine it can be easier to copy across only the shared libraries that are needed at runtime and setup `LD_LIBRARY_PATH` to point at them. For example:

```
/opt/gcc-7.2.0/lib64/libstdc++.so.6
/opt/gcc-7.2.0/lib64/libgcc_s.so.1
/usr/local/lib/liblz4.so.1
/usr/local/lib/libunwind.so.8
/usr/local/lib/libprotobuf.so.13
```

For more information on how to run and test ScyllaDB see the links below.

## References

* http://www.scylladb.com/
* https://github.com/scylladb/scylla/blob/master/HACKING.md