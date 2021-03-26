# Emacs with Win32 IME patch

This repository contains `ime` branch where the IME patch from [gnupack](http://sourceforge.jp/projects/gnupack/) is applied.

It contains only IME part of the patch in [gnupack](http://sourceforge.jp/projects/gnupack/), excludes some functions, such as migemo.

## Patch History

1. Create `ime-24.3` branch from Emacs 24.3 (tag: `emacs-24.3`)
1. Apply IME part of `emacs-24.3-ime-2013-05-03.patch.tar.gz`
1. Create `ime` branch from Emacs 24.3.92 (tag: `emacs-24.3.92`)
1. Merge `ime-24.3` branch to `ime` branch with some fixes
1. Merge tag `emacs-24.3.93` to `ime` branch.
1. Merge tag `emacs-24.3.94` to `ime` branch.
1. Merge tag `emacs-24.4` to `ime` branch.
1. Merge tag `emacs-24.4.90` to `ime` branch.
1. Merge tag `emacs-24.5-rc1` to `ime` branch.
1. Merge tag `emacs-24.5-rc2` to `ime` branch.
1. Merge tag `emacs-24.5-rc3` to `ime` branch.
1. Merge tag `emacs-24.5` to `ime` branch.
1. Merge tag `emacs-25.0.90` to `ime` branch.
1. Merge tag `emacs-25.0.91` to `ime` branch with some fixes.
1. Merge tag `emacs-25.0.92` to `ime` branch with fix for PATH_INFO.
1. Merge tag `emacs-25.0.93` to `ime` branch.
1. Merge tag `emacs-25.0.94` to `ime` branch.
1. Merge tag `emacs-25.0.95` to `ime` branch.
1. Merge tag `emacs-25.1-rc1` to `ime` branch.
1. Merge tag `emacs-25.1-rc2` to `ime` branch.
1. Merge tag `emacs-25.1` to `ime` branch.
1. Merge tag `emacs-25.1.90` to `ime` branch.
1. Merge tag `emacs-25.1.91` to `ime` branch.
1. Merge tag `emacs-25.2-rc1` to `ime` branch.
1. Merge tag `emacs-25.2-rc2` to `ime` branch.
1. Merge tag `emacs-25.2` to `ime` branch.
1. Merge tag `emacs-25.3` to `ime` branch.
1. Merge `ime` branch to `emacs-26` branch at the point of tag `emacs-26.0.90`.
1. Merge tag `emacs-26.0.91` to `ime` branch.
1. Merge tag `emacs-26.1-rc1` to `ime` branch.
1. Merge tag `emacs-26.1` to `ime` branch.
1. Merge tag `emacs-26.1.90` to `ime` branch.
1. Merge tag `emacs-26.1.91` to `ime` branch.
1. Merge tag `emacs-26.1.92` to `ime` branch.
1. Merge tag `emacs-26.2` to `ime` branch.
1. Merge tag `emacs-26.3` to `ime` branch.
1. Merge `ime` branch to `emacs-27` branch at the point of tag `emacs-27.0.90`.
1. Merge tag `emacs-27.1-rc1` to `ime` branch.
1. Merge tag `emacs-27.1.90` to `ime` branch.
1. Merge tag `emacs-27.1.91` to `ime` branch.
1. Merge tag `emacs-27.2` to `ime` branch.

## Building

* Basically, follow [NTEmacs64](https://github.com/chuntaro/NTEmacs64)
* Add `--enable-win32-ime` option to argument of configure.

```bash
$ ./autogen.sh
$ CFLAGS='-O2 -pipe' ./configure --enable-win32-ime --prefix=/usr/local
$ make bootstrap
$ make install
```