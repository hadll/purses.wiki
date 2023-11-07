Purses is a framework built ontop of the curses python library which itself is built ontop of the ncurses C library.

Purses differs from curses by offering a simpler experience with built in threads which handle input and update loops

to create a window use the purses.Screen() class
```
import purses

w = 20
h = 20

screen = purses.Screen((w,h))
```
