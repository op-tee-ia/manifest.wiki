## Currently supported platform under validations:

* Intel Broxton-P
* Intel Joule 570x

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
`make`

or enable the parallel making

`make -j5`

You will find the built binaries in out folder.

* out/ikgt is the home folder for hypervisor including evmm packed with op-tee os image (evmm_optee_pkg.bin).
* out/optee_os is the home folder for op-tee os including op-tee os image.
* out/optee_client is the home folder for op-tee client including tee-supplicant and libteec lib.
* out/optee_test is the home folder for op-tee test including xtest and TAs for test.

## Flashing
Op-tee and ikgt bundle image evmm_optee_pkg.bin can be put or flashed into your boot partition for booting up. With some Rich OS, evmm_optee_pkg.bin may need to be signed with appropriate key.

## How to run xtest
* Install libteec, tee-supplicant, xtest and all of TAs on your Rich OS file system (TA images should be put in /data/tee/optee_armtz folder).
* Run "tee-supplicant &" in Rich OS console.
* Run "xtest" in Rich OS console.
