The following notes refer to code currently on a branch:

* The compiler gave an error when compiling C++ in a '.c' file, but renaming the file to `.c++' prevented this.

* The option `-static-libgcc` is not supported on Mac OS X. Its purpose is to statically link `libgcc`. Omitting this option on Max OS X enables the tests to pass.

* There is no direct equivalent of `clock_gettime` on Mac OS X, so it was necessary to simulate it using `mach_absolute_time` from `mach/mach_time.h'. 