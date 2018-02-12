# In cl/ecl

Switch on debugging
```
cl> d_on
```
Switch on tracing
```
cl> d_trace
```
Both show the parameters when calling an executable, f.e.:
```
	----- connect to bin$x_plot.e -----
	    implot\nimage="img"\nwcs="logical"\nstep=0\n
	    device="stdgraph"\nmode="ql"\n$nargs=1\n
	--------------------------------
```
This can be used to run this executable with gdb (the `\n` may be replaced with spaces), f.e.
```
$ echo 'implot image="img" wcs="logical" step=0 device="stdgraph" mode="ql" $nargs=1' | \
  gdb -ex run $iraf/bin.linux64/x_plot.e
```

# Compilation

## Enable debugging symbols during compilation
* xc: `-x` flag
* mkpkg: add `-x` to `XFLAGS` and `XVFLAGS` in [`unix/hlib/mkpkg.inc`](https://github.com/olebole/iraf-v216/blob/2fad3b32fdbb0880845f6effb2341e3dac48f94a/unix/hlib/mkpkg.inc#L9-L11)

To effectively debug, rpp needs a fix ([#98](https://github.com/iraf/iraf-v216/pull/98))

## Allow executables to crash (disable signal IRAF specific signal handling)
Set `int debug_sig = 1;` in [`unix/os/zxwhen.c`](https://github.com/olebole/iraf-v216/blob/2fad3b32fdbb0880845f6effb2341e3dac48f94a/unix/os/zxwhen.c#L27)

# Address sanitizer

Mainly see [`deb9c3e2`](https://github.com/olebole/iraf-v216/commit/deb9c3e2ce0e56d8f59eef16e6c504e19f58061f) -- it is about adding `-fsanitize=address` everywhere.

# Coverage check

Mainly see [`77594147`](https://github.com/olebole/iraf-v216/commit/77594147dd375b86a7d04eb5c2bf62877c4c363f) -- it is mainly adding `-coverage` everywhere.

