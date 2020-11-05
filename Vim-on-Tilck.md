![VIM on Tilck](http://vvaltchev.github.io/tilck_imgs/v2/screenshots/vim01.png)

The famous text editor runs smoothly on Tilck.
In order to use on Tilck, first run:

```
./scripts/build_toolchain -s build_vim
```

And ask the build scripts to install `vim` in Tilck's image with:

```
./scripts/cmake_run -DEXTRA_VIM=1
```

Finally, rebuild Tilck's image with:

```
make rem
```

## Other screenshots
![VIM on Tilck](http://vvaltchev.github.io/tilck_imgs/v2/screenshots/vim02.png)
