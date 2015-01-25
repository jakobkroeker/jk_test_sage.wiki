Welcome to the jk_test_sage wiki!

build magic for recent sage:something like
```
automake --add-missing
autoreconv -fiv
 aclocal -I m4 --install
 autoconf
autoreconf -I m4
```