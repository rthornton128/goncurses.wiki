# UTF-8
Golang does not support UTF-8 out of box. This is because it has been linked against the standard `libncurses` library rather than the wide-character library (`libncursesw`) present on most systems. This choice was made because NCurses requires the C function `setlocale` be called in order for wide character support to work, even with the correct library linked.

Additionally, not all distributions install the `libncursesw` library by default. Often when installing the library, you must specifically select the wide-character package be installed. Goncurses seeks to be as easy as possible to use out of box with minimal work. Requiring this alternate library could be seen as a "gotcha!"

# Enabling
There following steps are untested but should be all that's necessary to enable UTF-8 characters in your Goncurses program. 

1. Clone the goncuses repository.
2. Change [goncurses.go](https://github.com/rthornton128/goncurses/blob/master/ncurses.go#L11) from `-lncurses` to `-lncursesw`.
3. Find a locale library for golang and change the locale in your program to what ncurses would expect. A popular library seems to be [go-locale](https://github.com/Xuanwo/go-locale).

# Potential Issues
It may be necessary to add, or modify calls to methods like `addch`, to use their wide-character versions, like `waddch`. There may be further complications, mileage may vary.