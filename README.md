libossia for sparck
===

This is a fork of libossia for the sole purpose to create a version of ossia that is working with sparcks implementation of ossia.

This fork is based on V1.2.4, since all the following official releases of libossia were unable to fix the breaking changes that were introduced and broke the way sparck was using the library.

## TODO

- [ ] Receiving OSC messages is broken.

##### Building libossia for SPARCK on OSX

After cloning run the following commands from the terminal:

```
cd libossia-folder
mkdir build-max 
cd build-max

cmake ../libossia -DOSSIA_MAX_ONLY=1 \
        -DCMAKE_INSTALL_PREFIX="$PWD/ossia-install" \
        -DCMAKE_CXX_STANDARD=17 \
        -DCMAKE_CXX_STANDARD_REQUIRED=ON \
        -DCMAKE_CXX_FLAGS="-D_LIBCPP_ENABLE_CXX17_REMOVED_UNARY_BINARY_FUNCTION" \
        -DCMAKE_OSX_ARCHITECTURES="x86_64;arm64"

make -j8
make install -j8
```

Then you should find the ossia-max under `build-max/ossia-install/sparck-max-package` folder. 

```
xattr -rd com.apple.quarantine `~/build-max/ossia-install/sparck-max-package/sparck/externals`
```

### Building the Max implementation on Windows:
#### Setup

Ensure that you have the latest Visual Studio installed and **up-to-date** (at least 2019).

Max implementation of `libossia` on Windows can be built following these steps. (Note that this assumes you want the Max implementation only. If you are interested in other implementations, please follow the steps at the top of this page.)

Clone the `libossia` repository:

```
git clone --recursive https://github.com/OSSIA/libossia
```

#### fix old requirement

Edit the file 3rdparty/oscpack/CMakeLists.txt and change the first line from:

```
cmake_minimum_required(VERSION 2.6)
```

to

```
cmake_minimum_required(VERSION 3.5)
```

#### Optional Max SDK setup

[Max's SDK](https://cycling74.com/downloads/sdk) will be downloaded by CMake at configure time. If you want another version, place it into Max's package folder.

#### Building libossia for Max

Then run the following commands from the terminal:
```
mkdir build-max 
cd build-max
cmake ../libossia -G"Visual Studio 16 2019" -T host=x64 -DOSSIA_MAX_ONLY=1 -DCMAKE_INSTALL_PREFIX=ossia-install -Wno-dev
cmake --build . --config Release
cmake --build . --config Release --target INSTALL
```

Then you should find the ossia-max package under `build-max/ossia-install/sparck-max-package` folder. 
Copy the contents of the `sparck/externals` folder and the `sparck/support` folder into the respective SPARCK2 package folders so that SPARCK2 has access to the externals.

License
=======
Available under both LGPLv3 and CeCILL-C

[![FOSSA Status](https://app.fossa.io/api/projects/git%2Bhttps%3A%2F%2Fgithub.com%2FOSSIA%2Flibossia.svg?type=shield)](https://app.fossa.io/projects/git%2Bhttps%3A%2F%2Fgithub.com%2FOSSIA%2Flibossia?ref=badge_shield)
