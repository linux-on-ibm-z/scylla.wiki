# ScyllaDB on LinuxONE

## Pre-requisites

RHEL 7.4

## Install Dependencies

### Install packages

```bash
$ yum install ant java-1.8.0-openjdk-devel python-devel gnutls-devel libaio-devel systemtap-sdt-devel \
              lksctp-tools-devel xfsprogs-devel snappy-devel libyaml-devel maven cmake openssl-devel  \
              perl-devel c-ares libevent-devel libyaml-devel gmp-devel mpfr-devel libmpcdec
```

### Install GCC 7.2

ScyllaDB requires GCC 7.x for C++14 and over-alignment support. We will use this version of GCC to install all of ScyllaDB's other dependencies.

```bash
$ mkdir gcc
$ cd gcc
$ wget https://ftpmirror.gnu.org/gcc/gcc-7.2.0/gcc-7.2.0.tar.xz
$ tar -xf gcc-7.2.0.tar.xz
$ cd gcc-7.2.0
$ ./contrib/download_prerequisites
```


