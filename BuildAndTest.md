# Dependency

AMP depends on the TPL builder being already installed. If you are loading the packages installed by someone else through the TPL builder, ensure you have the correct cmake, mpi, and compiler versions in your path. 

# Clone or update necessary packages

export AMP_ROOT=

cd ${AMP_ROOT}

git clone git@bitbucket.org:AdvancedMultiPhysics/amp.git

git clone git@bitbucket.org:AdvancedMultiPhysics/amp-data-all.git

OR

git pull git@bitbucket.org:AdvancedMultiPhysics/amp.git

git pull git@bitbucket.org:AdvancedMultiPhysics/amp-data-all.git

# Create build and install directories.

AMP is built and installed out of source, i.e. not in the amp/src directory. However, one can create build and install directories under the main AMP directory, e.g. amp/build/debug and amp/install/debug for a debug build and install. If no install directory is specified the install directory is the build directory. While developing this is often convenient. Ideally, use descriptive names for build and install directories to reflect combination of compilers, debug/opt, mpi, versions etc

export AMP_BUILD_DIR=

export AMP_INSTALL_DIR=

mkdir ${AMP_BUILD_DIR} ${AMP_INSTALL_DIR}

cd ${AMP_BUILD_DIR}

# Create and run configure script in build directory
 
[Example script](https://bitbucket.org/AdvancedMultiPhysics/amp/wiki/ExampleBuildScript)

chmod u+x my_conf_script

./my_conf_script

# Build and install

make install -j 32

If the build goes well, the AMP library and include files should be installed under ${AMP_INSTALL_DIR}

# Build tests (in build directory itself)

make build-test -j 4

# Run tests

ctest -j 32

# Alternative useful ways of running tests

## Run all tests that have pattern in their name
ctest -R pattern

## Run all tests that have pattern in their name and obtain verbose output
ctest -R pattern -V

ctest -R pattern -VV

## Run only tests that failed at previous ctest run
ctest --rerun-failed

## Run only tests that exclude pattern
ctest -E pattern

## Even more options!!
ctest -help