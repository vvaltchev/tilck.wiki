## General screenshots

![Tilck's first screen with devshell's help](http://vvaltchev.github.io/tilck_imgs/screen1.png)

Tilck's first screen with devshell's help message.

***

![Tilck's contents in / and in /bin](http://vvaltchev.github.io/tilck_imgs/screen2.png)

Tilck's contents in / and in /bin, showing the symlinks to busybox.

***

![Tilck running ASH](http://vvaltchev.github.io/tilck_imgs/screen3.png)

Tilck running `ASH`, showing the environment variables and the contents of /dev.
NOTE: `ash` complains that the job control cannot be turned on: that's because
Tilck does not support yet process groups and sessions. At some point such features
will be implemented.

***

![Tilck running VI](http://vvaltchev.github.io/tilck_imgs/screen4.png)

Tilck running BusyBox's `vi`. The file opened for editing is the `start` script.

***

![Tilck running fb_tetris](http://vvaltchev.github.io/tilck_imgs/tetris2.png)

Tilck running fb_tetris, a simple Tetris implementation based on the [Tiny Framebuffer Library].
The game's executable, runs smoothly both on `Linux` and on `Tilck`, of course on real modern
hardware as well as on hypervisors.

[Tiny Framebuffer Library]: https://github.com/vvaltchev/tfblib

***

## Screenshots of Tilck's debug panel

![Debug panel: options](http://vvaltchev.github.io/tilck_imgs/dp1.png)

Debug panel: options

***

![Debug panel: memory map](http://vvaltchev.github.io/tilck_imgs/dp2.png)

Debug panel: memory map

***

![Debug panel: kmalloc heaps](http://vvaltchev.github.io/tilck_imgs/dp3.png)

Debug panel: kmalloc heaps

***

![Debug panel: tasks](http://vvaltchev.github.io/tilck_imgs/dp4.png)

Debug panel: tasks