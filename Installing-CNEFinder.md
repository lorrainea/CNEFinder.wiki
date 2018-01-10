**Install** CNEFinder using command _./pre-install.sh_

**Compile** CNEfinder using command _make -f Makefile_ for **Linux OS**. 

The standard gcc available on OS X through XCode and Clang doesn't support OpenMP. To install the Homebrew version of gcc with OpenMP support you need to install it with
```
brew install gcc --without-multilib
```
Then run _make -f Makefile_M_ for **Mac OS**.