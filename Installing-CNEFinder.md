**Install**

First you need to git clone the repo:

```
git clone https://github.com/lorrainea/CNEFinder.git
```

```
./pre-install.sh
```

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