In abstract terms, one way to achieve performance is by writing algorithmically
efficient code. The other complimentary way is to reduce the hidden constants
in your code by using some low-level optimizations. Another completely different
approach is just to solve a *simpler* problem, when possible (and than, of course,
write an efficient implementation for that). Someone might call that *cheating*,
but if solving a simpler problem is *enough* to cover the use-cases of a given
software, that approach is *definitively* **not** cheating, but actually avoiding
any kind of over-engineering. Clearly loosing generality (and features) might be
a huge price for general-purpose kernels like `Linux`, but for smaller-scope projects
like `Tilck` that is perfectly acceptable.

The purpose of this article is to briefly show one example of such optimization
approach (solving a simpler problem) using Tilck's console implementation. The
console has been designed to support Linux applications by implementing the most
important and widely-used escape sequences.
In this [wiki page](https://github.com/vvaltchev/tilck/wiki/Tilck-console:-supported-escape-sequences)
you can see exactly what the console supports today. The console is be able to support
a fair amount of `ncurses` programs even if some applications like `vi` cannot be tested
yet because of the missing support for some Linux syscalls (like `poll()`) in the `Tilck`
kernel. Nevertheless, we can summarize Tilck console's limitations as following:

* It supports a subset of the escape sequences supported by Linux
* It is heavily optimized only for video modes with 32 bbp
* It supports only 16 colors and uses that for heavy optimizations
* It does not support any kind of Unicode encoding
* It supports only 8x16 and 16x32 fonts

By taking advantage of these limitations, Tilck's console has been able to get
significantly faster than the Linux one. The test used to compare their performance
it pretty straightforward: it just fills the screen several times with plain ASCII
characters and measures how many CPU cycles were required to do that. Here's the code:

```C
void console_perf_test(void)
{
   static const char letters[] =
      "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";

   const int iters = 10;
   struct winsize w;
   char *buf;

   ioctl(1, TIOCGWINSZ, &w);

   buf = malloc(w.ws_row * w.ws_col);

   if (!buf) {
      printf("Out of memory\n");
      return;
   }

   for (int i = 0; i < w.ws_row * w.ws_col; i++) {
      buf[i] = letters[i % (sizeof(letters) - 1)];
   }

   printf("%s", CSI_ERASE_DISPLAY CSI_MOVE_CURSOR_TOP_LEFT);

   uint64_t start = RDTSC();

   for (int i = 0; i < iters; i++) {
      write(1, buf, w.ws_row * w.ws_col);
   }

   uint64_t end = RDTSC();
   unsigned long long c = (end - start) / iters;

   printf("Term size: %d rows x %d cols\n", w.ws_row, w.ws_col);
   printf("Screen redraw:       %10llu cycles\n", c);
   printf("Avg. character cost: %10llu cycles\n", c / (w.ws_row * w.ws_col));
   free(buf);
}
```

This function is part of the [termtest] userapp, which is built with `Tilck` itself,
but it can be built easily outside of project's build system:
```
$ gcc tilck/usermode_apps/termtest.c -o termtest
```

By running the same binary as compiled for `Tilck` (32-bit ELF, arch: i686) both on
`Linux` and on two machines, we got the following results:

### Linux (Dell XPS 13" 9360)
![Linux console on a Dell XPS 13" machine](https://vvaltchev.github.io/tilck_wiki/console_perf/dell_linux.jpg)

### Linux (Lenovo Ideapad 700)
![Linux console on a Lenovo Ideapad 700 machine](https://vvaltchev.github.io/tilck_wiki/console_perf/lenovo_linux.jpg)

### Tilck (Dell XPS 13" 9360)
![Tilck console on a Dell XPS 13" machine](https://vvaltchev.github.io/tilck_wiki/console_perf/dell_tilck.jpg)

### Tilck (Lenovo Ideapad 700)
![Tilck console on a Lenovo Ideapad 700 machine](https://vvaltchev.github.io/tilck_wiki/console_perf/lenovo_tilck.jpg)

### Summarizing the avg. per-character cost (cycles)

 Machine/OS | Linux   | Tilck     | Ratio 
------------|--------:|----------:|--------:
 Dell XPS   | 110327  | 10052     | 10.97 
 Lenovo     |  62037  | 16487     |  3.76

In other words, the console of `Tilck` is almost **11x faster** than the Linux
one on the Dell machine and almost **4x faster** on the Lenovo machine according
to the `console_perf_test()` above.


[termtest]: https://github.com/vvaltchev/tilck/blob/master/usermode_apps/termtest.c
