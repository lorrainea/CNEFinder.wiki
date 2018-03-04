**Install**

First you need to git clone the repo:

```
git clone https://github.com/lorrainea/CNEFinder.git
```

Then, cd to the directory and run:

```
./pre-install.sh
```

which installs required libraries

**Compile** for **Linux OS**
```
make -f Makefile
```

**Compile** for **MAC OS**

The standard gcc available on OS X through XCode and Clang doesn't support OpenMP. 
To install the Homebrew version of gcc with OpenMP support you need to install it with
```
brew install gcc --without-multilib
```

Then run
```
make -f Makefile_M
```

The above has been tested on Mac and works with gcc-7.3.0.high_sierra.bottle.1.tar.gz installed
