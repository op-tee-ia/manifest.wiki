## Currently supported platform under validations:

* Intel Broxton-P
* Intel Kaby Lake NUC
* QEMU/KVM on Intel platform

More open platforms are being added.

## Downloading the source code
The source code is managed with same repo tool chain as Google AOSP (Android Open Source Project).

### Getting the repo script
`curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo`

`chmod a+x ~/bin/repo`

### Using https protocols:
`mkdir op-tee-ia`

`cd op-tee-ia`

`repo init -u https://github.com/op-tee-ia/manifest`

### Sync Code
`repo sync -j5`

## Building the image
we recommend to use gcc-10.2.0 toolchain to build optee. If you want to use your Linux own gcc, you can remove the following lines in op-tee-ia/Makefile.

`export PATH := /usr/local/gcc-10.2.0/bin:$(PATH)`

`export LD_LIBRARY_PATH := /usr/local/gcc-10.2.0/lib:$(LD_LIBRARY_PATH)`

Below are steps to build gcc 10.2.0 toolchain.

### Download and compile gcc toolchain

`wget https://ftp.gnu.org/gnu/gcc/gcc-10.2.0/gcc-10.2.0.tar.xz`

`tar xvf gcc-10.2.0.tar.xz`

`cd gcc-10.2.0`

`./contrib/download_prerequisites`

`if [ `uname -m` == "x86_64" ];then sed -i.orig '/m64=/s/lib64/lib/' gcc/config/i386/t-linux64 ;fi`

`mkdir build && cd build`

`../configure --prefix=/usr/local/gcc-10.2.0 --disable-multilib --with-system-zlib --enable-languages=c,c++,d,fortran,go,objc,obj-c++`

`make -jN` (N is your host core number)

Install gcc toolchain

`sudo make install`

### Building optee os and test

`cd op-tee-ia`

`make -jN`

You will find the built binaries in out folder.

* out/ikgt is the home folder for hypervisor including evmm packed with op-tee os image (evmm_optee_pkg.bin).
* out/optee_os is the home folder for op-tee os including op-tee os image.
* out/optee_client is the home folder for op-tee client including tee-supplicant and libteec lib.
* out/optee_test is the home folder for op-tee test including xtest and TAs for test.

## Flashing
Op-tee and ikgt bundle image evmm_optee_pkg.bin can be put or flashed into your boot partition for booting up. With some Rich OS, evmm_optee_pkg.bin may need to be signed with appropriate key.

## How to run xtest
* Install libteec, tee-supplicant, xtest and all of TAs on your Rich OS file system (TA images should be put in /lib/optee_armtz folder).
* Run "sudo tee-supplicant &" in Rich OS console.
* Run "sudo xtest" in Rich OS console.
