# Emacs with Win32 IME patch

This repository contains `ime` branch where the IME patch from [gnupack](http://sourceforge.jp/projects/gnupack/) is applied.

It contains only IME part of the patch in [gnupack](http://sourceforge.jp/projects/gnupack/), excludes some functions, such as migemo.

## Patch History

1. Create `ime-24.3` branch from Emacs 24.3 (tag: `emacs-24.3`)
2. Apply IME part of `emacs-24.3-ime-2013-05-03.patch.tar.gz`
3. Create `ime` branch from Emacs 24.3.92 (tag: `emacs-24.3.92`)
4. Merge `ime-24.3` branch to `ime` branch with some fixes
5. Merge tag `emacs-24.3.93` to `ime` branch.
6. Merge tag `emacs-24.3.94` to `ime` branch.
7. Merge tag `emacs-24.4` to `ime` branch.
8. Merge tag `emacs-24.4.90` to `ime` branch.
9. Merge tag `emacs-24.5-rc1` to `ime` branch.
10. Merge tag `emacs-24.5-rc2` to `ime` branch.
11. Merge tag `emacs-24.5-rc3` to `ime` branch.
12. Merge tag `emacs-24.5` to `ime` branch.
13. Merge tag `emacs-25.0.90` to `ime` branch.
14. Merge tag `emacs-25.0.91` to `ime` branch with some fixes.
15. Merge tag `emacs-25.0.92` to `ime` branch with fix for PATH_INFO.
16. Merge tag `emacs-25.0.93` to `ime` branch.
17. Merge tag `emacs-25.0.94` to `ime` branch.
18. Merge tag `emacs-25.0.95` to `ime` branch.
19. Merge tag `emacs-25.1-rc1` to `ime` branch.
20. Merge tag `emacs-25.1-rc2` to `ime` branch.
21. Merge tag `emacs-25.1` to `ime` branch.
22. Merge tag `emacs-25.1.90` to `ime` branch.
23. Merge tag `emacs-25.1.91` to `ime` branch.
24. Merge tag `emacs-25.2-rc1` to `ime` branch.
25. Merge tag `emacs-25.2-rc2` to `ime` branch.
26. Merge tag `emacs-25.2` to `ime` branch.
27. Merge tag `emacs-25.3` to `ime` branch.
28. Merge `ime` branch to `emacs-26` branch at the point of tag `emacs-26.0.90`.

## Building

* Basically, follow [NTEmacs64](https://github.com/chuntaro/NTEmacs64)
* Add `--enable-win32-ime` option to argument of configure.

```bash
$ ./autogen.sh
$ CFLAGS='-O2 -pipe' ./configure --enable-win32-ime --prefix=/usr/local
$ make bootstrap
$ make install
```