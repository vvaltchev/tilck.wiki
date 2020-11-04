![micropython on Tilck](http://vvaltchev.github.io/tilck_imgs/v2/screenshots/micropython.png)

The UNIX port of the micropython runs smoothly on Tilck as well.
In order to build it, run:

```
./script/build_toolchain -s build_micropython
```

Then ask the build scripts to install it in Tilck's image by re-running
the CMake wrapper script like:

```
./script/cmake_run -DEXTRA_MICROPYTHON=1
```

And finally, rebuild Tilck's image with:

```
make rem
```