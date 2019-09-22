This document is written by @sangyun-han

LXC(LinuX Container) is well-known low level linux container runtime. It used to be a part of Docker runtime, but not now.

**1. Download LXC source code**
```
$ git clone https://github.com/lxc/lxc.git
$ cd lxc/
```

**2. Install dependencies of build system**
```
$ sudo apt-get install automake
$ sudo apt-get install autotools-dev
```
if occurs some errors, please install these modules

**3. Build LXC**
```
$ ./autogen.sh
$ ./configure CFLAGS='-pg -g'
$ make
$ sudo make install
```



sudo cp /usr/local/lib/liblxc* /usr/lib/x86_64-linux-gnu