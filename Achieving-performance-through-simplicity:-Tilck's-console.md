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
approach (solving a simpler problem) using Tilck's console implementation. Tilck's
console has been designed to support most of Linux's console applications by
implementing the most important and widely-used escape sequences.
In this [wiki page](https://github.com/vvaltchev/tilck/wiki/Tilck-console:-supported-escape-sequences)
you can see exactly what the console supports today. The console is be able to support
a fair amount of `ncurses` applications even if some applications like `vi` cannot be tested
yet because of the missing support for some Linux syscalls (like `poll()`) in the `Tilck`
kernel. Nevertheless, we can summarize Tilck console's limitations as following:

* It supports a subset of the escape sequences supported by Linux
* It is heavily optimized only for video modes with 32 bbp
* It supports only 16 colors and uses that for heavy optimizations
* It does not support any kind of Unicode encoding
* It supports only fonts having size 8x16 and 16x32

**INCOMPLETE. TODO: finish the wiki page**

