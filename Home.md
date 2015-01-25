Welcome to the jk_test_sage wiki!

build magic for recent sage:something like

automake --add-missing
autoreconv -fiv

[jakob@vogon sage-develop]$ aclocal -I m4 --install
[jakob@vogon sage-develop]$ autoconf
autoreconf -I m4