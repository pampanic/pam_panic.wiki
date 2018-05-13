## Arch Linux
There's a rolling AUR now called `pam_panic-git`.

## Compiling from sources

You will need GCC or similar, as well as the PAM headers. Some distributions package the PAM headers as libpam0g-dev.

To compile and install it, do the following within the project's root directory:
```console
$ [ ! -e ./configure ] && autoreconf -i
$ ./configure
$ make
$ sudo make install
```
Note: the paths of the reboot, poweroff, and cryptsetup commands are passed to the module at compile-time.