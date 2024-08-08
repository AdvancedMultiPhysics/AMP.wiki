```
#!/bin/bash
# AMP build script

rm -rf CMake*

# set this to the install directory for the TPLs
export TPL_INSTALL_DIR=

# set AMP_ROOT to be the main directory under which you
# have cloned amp and amp-data
export AMP_ROOT=

cmake \
    -D TPL_DIRECTORY=${TPL_INSTALL_DIR}             \
    -D AMP_DATA=${AMP_ROOT}/amp-data                \
    -D AMP_INSTALL_DIR=${PWD}                       \
     ${AMP_ROOT}/amp

```