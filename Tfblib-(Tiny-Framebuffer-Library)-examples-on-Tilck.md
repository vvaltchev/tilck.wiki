Tilck fully supports Linux's framebuffer interface `/dev/fb0` for user applications.
Some nice and simple applications using it are the examples part of the [tfblib](https://github.com/vvaltchev/tfblib) library.
Downloading it is simple as running:

```
./scripts/build_toolchain -s build_tfblib
```

Of course, re-running `./scripts/cmake_run` and then `make rem` is mandatory after
that in order to update the CMake project and to rebuild the image.

![tfblib examples](http://vvaltchev.github.io/tilck_imgs/v2/screenshots/tetris02.png)
![tfblib examples](http://vvaltchev.github.io/tilck_imgs/v2/screenshots/drawing03.png)
![tfblib examples](http://vvaltchev.github.io/tilck_imgs/v2/screenshots/drawing01.png)